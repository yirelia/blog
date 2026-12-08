---
title: 一次单节点 K8s 控制面雪崩复盘：从 88 个 Pod 目录到 etcd WAL 撕裂写
date: 2026-12-05 11:34:14
tags: [Kubernetes, etcd, WAL, 故障排查, 运维, 复盘]
category: Kubernetes
---

一台单节点 K8s 的 `/var/lib/kubelet/pods/` 下有 88 个目录，实际运行的 Pod 只有 10 个左右。想清理，结果发现 `kubectl` 已经全挂、apiserver 起不来、etcd 在崩溃循环——整个控制面雪崩了。

根因藏得很深：**磁盘写满的瞬间，etcd 往 WAL 写一条记录，帧头落盘了、数据没写完**。etcd 3.5.6 重启时读到这条半截记录，判定不可修复直接退出；而 3.5.7 以后的版本遇到同样的损坏会自动截断尾部、照常启动。

## 一、现象与症状链

最先看到的现象（Pod 目录堆积）离根因最远。控制面故障的典型特征就是：你看到的往往是最下游的受害者。把现象按因果串起来：

```mermaid
flowchart TB
  D["磁盘写满"] --> W["etcd 写 WAL：帧头落盘、数据没写完（撕裂写）"]
  W --> R["etcd 重启解码 WAL 失败 → Exited(1) 崩溃循环"]
  R --> A["kube-apiserver 连不上 etcd → Exited"]
  A --> C["controller-manager → Exited；kubectl 全部失效"]
  D --> P["kubelet 无法与 API 对账 → Pod 目录无人回收（最先被看到）"]
```

关键依赖：apiserver 是唯一直接读写 etcd 的组件，etcd 挂则 apiserver 必挂，kubectl 随之失效，此后排查只能走 Docker / 文件系统 / systemd。

## 二、定位：问题出在 etcd

`docker ps -a` 显示 etcd、apiserver `Exited(1)`，controller-manager `Exited(255)`，而 scheduler 和 pause 正常——问题集中在 etcd，其余是连锁反应。

etcd 日志里两条最关键：

```text
"msg":"opened backend db","path":"/var/lib/etcd/member/snap/db"           ← 后端数据库能打开
"msg":"discovery failed","error":"wal: max entry size limit exceeded,
    recBytes: 7884, fileSize(64000000) - offset(63993944) - padBytes(4) = entryLimit(6052)"   ← WAL 解码失败
```

一句话定性：**数据库是好的，坏的是日志**。所以恢复方向是丢弃损坏的 WAL、用完好的 `db` 重建。（`discovery failed` 是 etcdmain 的兜底文案，和集群发现无关。）

## 三、根因：WAL 撕裂写，且 3.5.6 不自愈

**为什么会撕裂写。** WAL 段文件预分配为 `64 * 1000 * 1000 = 64,000,000` 字节（日志里 `fileSize(64000000)` 的来历）。磁盘满时，最后一条记录要跨过这个边界：边界之前是预留好的磁盘块，帧头和前半段能写进去；边界之后需要扩展文件、申请新块，磁盘已满写不下。于是文件大小停在 64,000,000，而最后一个长度字段却要求越过末尾——这是“扩展文件时磁盘满”的指纹。

**为什么 3.5.6 不自愈。** etcd 本来有 WAL 修复逻辑（截断最后一个段的残帧）。但 3.5.6 启动时先调用 `ValidSnapshotEntries` 从头解码 WAL，这一步只容忍 `io.EOF` / `io.ErrUnexpectedEOF`，而“max entry size limit exceeded”是个普通错误，于是在走到修复逻辑之前就直接 Fatal 退出。3.5.7（回移 PR #15068）把这个错误用 `%w` 包成 `io.ErrUnexpectedEOF`，才接上了自动修复。

| etcd 版本 | 遇到此类撕裂写 |
|---|---|
| ≤ 3.5.4 | 没有这道长度检查 |
| 3.5.5、3.5.6 | 报错，**无法自动修复**，启动失败 |
| ≥ 3.5.7 | 包成 `ErrUnexpectedEOF`，**自动截断修复** |

**为什么偏偏踩中。** kubeadm v1.23.17 给 1.22～1.24 默认装的就是 etcd 3.5.6-0。没单独升级过 etcd 的这类集群，全部落在 3.5.5～3.5.6 的窗口里。

## 四、恢复：从完好的 db 重建

`db` 能打开，就以它为快照重建一个干净的数据目录，丢掉损坏的 WAL。`db` 最多比 WAL 少最后一个批量提交窗口的写入（默认不超过 100ms 或 10000 次操作）。全程 root、在故障节点执行，原目录只重命名不删除，可回退。

```bash
# 1. 停住崩溃循环
systemctl stop kubelet

# 2. 冷备份整目录，并取出完好的 db
mkdir -p /root/k8s-rescue
cp -a /var/lib/etcd /root/k8s-rescue/etcd-current-$(date +%F-%H%M)
cp /var/lib/etcd/member/snap/db /root/k8s-rescue/etcd-snap.db

# 3. 从 db 重建到新目录（--name/--initial-cluster 等与 etcd.yaml 保持一致）
docker run --rm -e ETCDCTL_API=3 \
  -v /root/k8s-rescue:/backup -v /var/lib:/var/lib \
  --entrypoint etcdctl registry.internal:5000/etcd:3.5.6-0 \
  snapshot restore /backup/etcd-snap.db \
    --skip-hash-check --name master \
    --initial-cluster master=https://192.168.1.10:2380 \
    --initial-advertise-peer-urls https://192.168.1.10:2380 \
    --data-dir /var/lib/etcd-restore

# 4. 替换目录（原目录改名保留，可回退）
mv /var/lib/etcd /var/lib/etcd-broken-$(date +%F-%H%M)
mv /var/lib/etcd-restore /var/lib/etcd

# 5. 启动并验证；恢复后立刻补一份正规快照
systemctl start kubelet
kubectl get nodes
```

几个要点：

- `--skip-hash-check` **必须加**——直接从数据目录拷出的 `db` 没有 `snapshot save` 附加的校验值。
- 快照文件名放在 `restore` 之后、所有 `--` 参数之前；`--data-dir` 必须是不存在的新目录。
- 会打印一行 `Deprecated: Use etcdutl ...`，这是**正常告警**；该镜像里没有 `etcdutl`，`etcdctl snapshot restore` 内部就是转发给 `etcdutl` 的实现，直接用即可。
- 禁止 `--force-new-cluster`（启动同样要解码 WAL）、禁止 `rm -rf /var/lib/etcd`、禁止 `kubeadm reset`。

## 五、踩过的坑

| 报错 | 原因与处理 |
|---|---|
| `snapshot restore requires exactly one argument` | 文件路径漏写；或从富文本复制导致 `--` 变成长破折号；或多行命令里反斜杠后多了空格。**写成单行、别从富文本里复制。** |
| `Unable to find image 'etcdutl:latest'` | `--entrypoint` 漏了或镜像名占位没填，`etcdutl` 被 Docker 当成镜像名去拉。 |
| `exec: "etcdutl": not found` | 镜像里只有 `etcd`/`etcdctl`，没有 `etcdutl`；用 `etcdctl` 即可。 |
| `snapshot missing hash ...` | 见上：拷出的 db 没校验值，加 `--skip-hash-check`。 |
| `data-dir "..." not empty` | restore 只写新的空目录；重建到新目录后再 `mv` 替换。 |

另一个教训：排查前执行了 `docker system prune -a -f` 和 `rm -rf /var/lib/cni/networks/*`。前者抹掉了已退出容器的日志、还可能删掉未运行组件的镜像（控制面恢复后 kube-proxy/flannel 可能因此拉不到镜像）；后者清空了 CNI 的 IP 分配台账，给业务 Pod 埋下 IP 冲突。**先取证、再清理**，别一把 `prune -a`。

## 六、预防

- etcd 至少升到 **3.5.7**，并跟进 3.5 系列最新补丁。kubeadm 默认版本不等于安全版本。
- `/var/lib/etcd` 用**独立磁盘/分区**，不与 `/var/lib/docker` 共用。
- **定时 `etcdctl snapshot save`** 并把快照拷到节点之外；单节点没有其他成员兜底，备份是唯一保险。
- 对根分区、`/var`、inode 设**水位告警**；配置 kubelet 的镜像回收与驱逐阈值。
- K8s 节点上禁用 `docker system prune -a`，清理只用 `docker container prune` / `docker image prune`。
- Job 配 `ttlSecondsAfterFinished`，CronJob 配 `successfulJobsHistoryLimit`，从源头控制 Pod 目录与磁盘膨胀。
