---
title: 网络慢、时快时慢、偶发超时：一套 5 分钟定位到层的排查方法学
date: 2026-06-13 21:37:11
tags: [网络排查, curl, DNS, 性能诊断, 运维]
category: 网络排查
---

线上一个站点 `git.simtek.cc` 偶发卡 10 多秒，但同机同入口的另一个站点 `yssim.simtek.cc` 却飞快。运维群里最常见的一句话是"网络是不是又抖了"——然后大家开始凭感觉猜：是不是 DNS？是不是带宽？是不是代理？是不是后端？猜一轮，重启一轮，问题时好时坏，谁也说不清根因。

这篇文章给一套**不靠猜**的排查方法学。核心只有一句话：**把一次请求切成 5 段，逐段计时，看时间卡在哪一段，再针对那一段深挖。** 一行 `curl` 就能打出这 5 段耗时，5 分钟就能把"慢"定位到具体某一层，而不是停留在"网络慢"这种没法行动的结论上。

文章用一个真实案例贯穿：`git.simtek.cc` 的偶发卡顿。最终会用数据证明——它跟"网络抖动"、跟我们刚做完的边缘代理改造**都没关系**，根因是后端 GitLab 应用的请求排队。读完你会掌握：一次 HTTP 请求的耗时构成、每一段慢分别该用什么命令查什么指标、以及一个能定位"是哪一跳"的万能手法。

## 一、先建立心智模型：一次 HTTP 请求的 5 个阶段

"慢"之所以难排查，是因为"一次请求"在大多数人脑子里是一个黑盒。但它其实是严格分阶段的，每个阶段对应一段明确的物理过程：

```
客户端                                                          服务端
  │                                                              │
  │ ① DNS 解析   域名 → IP                                        │
  │─────────────► (问 DNS server)                                │
  │                                                              │
  │ ② TCP 握手   三次握手建连 (≈ 一个 RTT)                         │
  │─────────────────────────────────────────────────────────────►│
  │                                                              │
  │ ③ TLS 握手   证书交换 + 密钥协商 (≈ 1~2 个 RTT)                │
  │═════════════════════════════════════════════════════════════►│
  │                                                              │
  │ ④ 发请求 → 等服务端处理 → 收到第一个字节 (TTFB)                  │
  │──────────req───────────►│ 服务端干活(查DB/渲染/排队) │         │
  │◄─────────第一个字节──────┤                                    │
  │                                                              │
  │ ⑤ 传输   把响应体收完                                          │
  │◄═════════════════════ body ═════════════════════════════════│
```

这 5 段各自的"慢"，根因完全不同、排查工具也完全不同：

| 阶段 | 物理含义 | 慢了通常意味着 |
| --- | --- | --- |
| ① DNS | 域名解析成 IP | DNS server 慢 / 配置错 / coredns 抖动 |
| ② TCP 握手 | 建立 TCP 连接，约一个网络往返 | 网络 RTT 大 / 丢包 / 路径绕远 |
| ③ TLS 握手 | 证书与密钥协商 | 证书链问题 / OCSP / 握手 RTT |
| ④ TTFB | 服务端收到请求到吐出第一个字节 | **后端应用慢 / 排队 / DB 慢** |
| ⑤ 传输 | 下载响应体 | 带宽不足 / body 太大 / 丢包重传 |

记住这张表，后面所有命令都是围绕"先定位到是哪一段，再去查对应的那一列"。

## 二、master skill：一行 curl 打出 5 段耗时

`curl` 内置了每个阶段的计时变量，用 `-w`（write-out）就能打出来。这是整套方法学的入口，务必背下来：

```bash
curl -o /dev/null -s -w '\
dns_解析   = %{time_namelookup}\n\
tcp_握手   = %{time_connect}\n\
tls_握手   = %{time_appconnect}\n\
ttfb_首字节 = %{time_starttransfer}\n\
total_总   = %{time_total}\n\
code = %{http_code}  size = %{size_download}  ip = %{remote_ip}\n' \
  --no-keepalive https://目标域名/路径
```

参数说明：

- `-o /dev/null`：丢弃响应体，只看计时。
- `-s`：静默，不打印进度条。
- `--no-keepalive`：每次都新建连接，避免连接复用让你测不到真实的握手耗时。
- `-w '...'`：按模板输出计时变量。

### 关键陷阱：这些时间是"累计值"，不是"分段值"

`curl` 的 `time_*` 全部是**从请求开始累计到该阶段结束**的时间，不是每段单独耗时。所以**真正的分段耗时要做减法**：

```
DNS 段     = time_namelookup
TCP 握手段 = time_connect      − time_namelookup
TLS 握手段 = time_appconnect   − time_connect
后端处理段 = time_starttransfer − time_appconnect   ← 这就是 TTFB 的"纯服务端"部分
传输段     = time_total        − time_starttransfer
```

**看相邻两段的差值，差值最大的那一段就是病灶。** 这是整篇文章最值钱的一句话。

举个例子，下面这组数据：

```
dns_解析   = 0.000090
tcp_握手   = 0.000330
tls_握手   = 0.031713
ttfb_首字节 = 14.196355
total_总   = 14.440447
```

做减法：DNS 0.09ms、TCP 0.24ms、TLS 31ms、**后端处理 = 14.196 − 0.032 = 14.16 秒**、传输 0.24s。一眼就看出：14 秒全花在"服务端处理"这一段，跟 DNS、网络、TLS 一点关系都没有。

### 进阶：curl 7.70+ 直接吐 JSON

如果 `curl` 版本够新，`%{json}` 能把所有计时和元信息一次性输出成 JSON，配合 `jq` 很适合脚本化采集：

```bash
curl -o /dev/null -s -w '%{json}' https://目标 | jq '{
  dns: .time_namelookup, tcp: .time_connect, tls: .time_appconnect,
  ttfb: .time_starttransfer, total: .time_total, code: .response_code
}'
```

### 必须连跑多次

单次测量会骗你——可能正好命中缓存、正好赶上空闲。**永远连跑 3~5 次看抖动**：

```bash
for i in 1 2 3 4 5; do
  curl -o /dev/null -s -w "[$i] tls=%{time_appconnect} ttfb=%{time_starttransfer} total=%{time_total} code=%{http_code}\n" \
    --no-keepalive https://目标/路径
done
```

如果 5 次里有的 0.1s 有的 13s，这个"双峰"分布本身就是一条重要线索（见第六节）。

## 三、逐段深挖：每一段慢，查什么、看什么指标

定位到是哪一段之后，进入对应的深挖流程。

### ① DNS 段慢

```bash
# 看解析耗时（Query time）
dig +stats 目标域名 | grep "Query time"

# 换不同 DNS server 对比，锁定是哪个 DNS 慢
dig @8.8.8.8       目标域名
dig @114.114.114.114 目标域名

# 看本机用的是哪个 DNS、ndots、search 域
cat /etc/resolv.conf
```

健康阈值：`Query time` 一般个位数到几十毫秒。上百毫秒、或者时快时慢，就是 DNS 这一层有问题。

**K8s 集群内的 DNS 还有两个高频坑**：

```bash
# 集群内解析测试
kubectl run -it --rm dnstest --image=busybox --restart=Never -- \
  nslookup 服务名.命名空间.svc.cluster.local

# coredns 是否在抖/重启
kubectl -n kube-system get pods -l k8s-app=kube-dns -o wide
```

- **`ndots:5` 放大效应**：K8s 默认 `resolv.conf` 带 `ndots:5`，意味着域名里点数少于 5 个时，会先按 search 域逐个拼接尝试（`a.b.svc.cluster.local`、`a.b.cluster.local`…）才轮到真正的域名。一个外部域名可能要查 5~6 次 DNS 才命中，解析延迟成倍放大。解决：给外部域名加结尾的点（FQDN，如 `git.simtek.cc.`），或调小 ndots。
- **coredns 抖动穿透业务**：coredns 偶发重启的那几十秒，本节点 Pod 解析会间歇失败。表现就是 DNS 段"时好时坏"。根治是部署 NodeLocal DNSCache（每节点本地 DNS 缓存），让 coredns 抖动对业务透明。

### ② TCP 握手段慢（最常被叫成"网络慢"）

TCP 握手约等于一个网络往返（RTT）。这一段慢，要么 RTT 本身大，要么在丢包。

```bash
# RTT + 抖动 + 丢包，一条命令全有
ping -c 20 目标
#   关注三个值：
#   - packet loss：丢包率，>0 就是链路在丢
#   - avg：平均 RTT
#   - mdev（Linux）/ stddev（macOS）：抖动，越大越不稳

# 逐跳定位是"哪一跳"在丢包/变慢（排查链路问题最强工具）
mtr -rwzbc 50 目标
#   -r 报告模式 -w 宽格式 -z 显示 ASN -b 同时显示 IP 和域名 -c 50 发 50 个包
#   看每一跳的 Loss%：从某一跳开始持续丢包，问题就在那一跳/那段链路

# 没有 mtr 时退而求其次
traceroute 目标
```

`ping` 的输出长这样，重点看最后一行：

```
20 packets transmitted, 20 received, 0% packet loss, time 19030ms
rtt min/avg/max/mdev = 7.812/8.401/9.233/0.402 ms
```

`mdev = 0.402ms` 很小，说明很稳；如果 mdev 跟 avg 一个量级（比如 avg 8ms 但 mdev 50ms），就是明显抖动。

**已建连接的质量**也能看——丢包会触发 TCP 重传，直接拖长传输时间：

```bash
# 看具体连接的 RTT、重传次数
ss -ti dst 目标IP
#   关注 rtt:、retrans:（重传计数，越多说明丢包越严重）

# 全局 TCP 重传/丢弃统计
nstat -az 2>/dev/null | grep -iE 'retrans|drop'
```

**高并发节点还有一个隐形杀手——conntrack 表满**。表满之后新连接直接被丢，表现为偶发连不上、TCP 握手段超时：

```bash
sysctl net.netfilter.nf_conntrack_count net.netfilter.nf_conntrack_max
# count 逼近 max（比如 26 万 / 26.2 万）就是快满了
```

### ③ TLS 握手段慢

TLS 握手正常在 30~100ms（含 1~2 个 RTT）。超过 500ms 要查：

```bash
# 看证书链是否完整、握手是否正常
openssl s_client -connect host:443 -servername host </dev/null 2>/dev/null \
  | openssl x509 -noout -issuer -subject -dates
```

常见原因：

- **证书链不全**：服务端只发了叶子证书没发中间证书，客户端要自己去拉中间证书补链，慢。
- **OCSP 未做 stapling**：客户端要单独去 CA 查证书吊销状态（OCSP），多一次外网往返。开启 OCSP stapling 由服务端代查并缓存。
- **握手 RTT 大**：本质还是网络问题，回到第②段。

### ④ TTFB 段慢（后端应用慢）—— 本案的根因

TTFB（time to first byte，纯服务端部分 = `time_starttransfer − time_appconnect`）高，说明 TCP/TLS 都连上了，但**服务端迟迟不吐第一个字节**——卡在后端干活。

**杀手锏：绕过所有代理，直连后端对比。**

```bash
# 经代理/边缘访问
curl -o /dev/null -s -w 'ttfb=%{time_starttransfer} total=%{time_total}\n' \
  https://域名/动态页

# 直连后端（用 Host 头 + 后端真实 IP:端口，绕过 DNS 和所有中间代理）
curl -o /dev/null -s -w 'ttfb=%{time_starttransfer} total=%{time_total}\n' \
  -H 'Host: 域名' http://后端IP:端口/动态页
```

判读逻辑：

- **直连后端仍然慢** → 铁定是后端问题，跟代理/边缘/网络无关。这是甩锅与背锅的分水岭。
- **TTFB 高但静态资源快** → 动态渲染慢（应用逻辑、DB 查询、模板渲染），不是网络。
- **双峰分布（要么 0.1s 要么十几秒）= 请求排队**。后端的 worker/线程池被打满时，新请求在队列里干等，直到有 worker 空出来才被处理。等的那十几秒全记在 TTFB 上。

后端侧深挖（以 GitLab 为例）：

```bash
gitlab-ctl status          # 各组件是否正常
gitlab-ctl tail puma       # puma worker 是否频繁排队/超时
free -h                    # 内存/swap（GitLab 是内存大户，swap 一上就剧慢）
top                        # CPU 是否打满
# GitLab 自带 /-/metrics 能看 puma queue 长度、请求时延分位
```

通用排队信号：worker 数 vs 实际并发、队列长度、CPU/内存/swap、DB 慢查询日志、后台任务（如 Sidekiq）是否在抢资源。

### ⑤ 传输段慢

`total` 比 `ttfb` 大很多，说明第一个字节来得不慢，但响应体收得慢：

- body 本身大（未开 gzip/zstd 压缩、传了未压缩的大 JSON/HTML）。
- 带宽不足。
- 丢包导致 TCP 反复重传（回到第②段，`ss -ti` 看 retrans）。

## 四、万能手法：分层 bisect 定位"是哪一跳"

前面的分段计时回答的是"慢在哪个**阶段**"。当链路上有多层代理（CDN → 边缘 → 网关 → 后端）时，还要回答"慢在哪一**跳**"。手法是用 `curl --resolve` 把同一个请求**依次打到链路的每一层**，对比耗时，**哪一层耗时突增就是哪一层**。

`--resolve` 的作用是手工指定"这个域名:端口 解析到哪个 IP"，从而绕过 DNS、强制连到你指定的那一跳：

```bash
# ① 全链路：打到边缘入口
curl --resolve 域名:443:<边缘IP> \
  -o /dev/null -s -w 'edge:   ttfb=%{time_starttransfer} total=%{time_total}\n' \
  https://域名/页面

# ② 中间代理：打到本机的内层代理端口（比如本机 Caddy 监听 8444）
curl --resolve 域名:8444:127.0.0.1 -k \
  -o /dev/null -s -w 'caddy:  ttfb=%{time_starttransfer} total=%{time_total}\n' \
  https://域名:8444/页面

# ③ 最终后端：直接打后端 IP:端口（绕过所有代理）
curl -H 'Host: 域名' \
  -o /dev/null -s -w 'backend:ttfb=%{time_starttransfer} total=%{time_total}\n' \
  http://后端IP:端口/页面
```

三组数据一摆，时间在哪一层开始变大，根因就在那一层与上一层之间。

## 五、实战复盘：git.simtek.cc 偶发卡 10 秒的完整定位

把上面的方法学套到真实案例上。背景：一次边缘代理改造后，运维反馈 `git.simtek.cc` 访问"特别慢"。当前链路是：

```
浏览器 → ingress-nginx :443 (ssl-passthrough 裸 TLS 透传)
       → 本机 Caddy:8444
       → GitLab 后端 218.94.64.50:55558（一台独立的外部服务器）
```

第一反应很容易甩锅给"刚改完的边缘"。但用方法学走一遍，数据说话。

### 第 1 步：分段计时，先看慢在哪个阶段

对比 git（动态页）和 yssim（同入口的另一个站点）：

```
# yssim 动态页（经同一个 ingress 入口）
yssim/cloud:  tls=0.033  ttfb=0.047  total=0.047     ← 飞快

# git 静态资源（不走应用渲染）
git/assets:   tls=0.034  ttfb=0.061  total=0.061     ← 也快

# git 动态登录页 /users/sign_in，连测 3 次
git sign_in [1]: tls=0.031  ttfb=14.196  total=14.440
git sign_in [2]: tls=0.035  ttfb=0.329   total=1.969
git sign_in [3]: tls=0.032  ttfb=0.621   total=3.533
```

做减法立刻清晰：

- TLS 段稳定在 30~35ms——**边缘的 ssl-passthrough + Caddy 的 TLS 一点不慢**。
- 静态资源、yssim 动态页 TTFB 都 < 60ms——**入口和网络层是健康的**。
- git 动态页的 TTFB 在 0.1s 和 14.2s 之间剧烈抖动——**慢全部集中在 TTFB（后端处理）这一段**。

方向已经定了：不是 DNS、不是网络、不是 TLS、不是边缘代理，是**后端生成响应慢**。

### 第 2 步：分层 bisect，直连后端确认

为了把"后端慢"钉死，绕过整条 HW60 边缘，直接打 GitLab 后端 `218.94.64.50:55558`：

```
# 直连后端（绕过 ingress + Caddy），连测 3 次
backend sign_in [1]: conn=0.009  ttfb=0.110   total=1.640
backend sign_in [2]: conn=0.008  ttfb=13.700  total=13.721
backend sign_in [3]: conn=0.008  ttfb=2.651   total=3.674

# 本机到后端的 TCP 连接 RTT
conn = 0.008  （8 毫秒，网络非常快）
```

结论锁死：**连后端都绕过边缘直接打了，TTFB 照样飙到 13.7 秒**。到后端的网络 RTT 只有 8ms，网络毫无问题。所以慢 100% 是 GitLab 应用本身，跟刚做的边缘改造彻底无关。

### 第 3 步：读懂"双峰"——这是排队

无论经边缘还是直连后端，TTFB 都呈现明显的双峰：要么 0.1~0.6 秒（快），要么 13~14 秒（极慢），中间值很少。这正是**请求排队**的典型特征：

- GitLab 用 Puma 多进程多线程跑 Ruby 应用。worker 数量有限。
- 并发一上来，worker 全忙，新请求进入队列等待。
- 等到有 worker 空出来，请求才开始处理——队列里干等的十几秒全部计入 TTFB。
- 一旦轮到，渲染本身很快（所以快的时候 0.1s）。

### 最终结论与处置

根因：**后端 GitLab 应用（218.94.64.50:55558，一台独立外部服务器）请求排队**，最可能是 Puma worker 数不够或服务器资源（CPU/内存/swap）吃紧。处置在那台 GitLab 服务器上：查 `gitlab-ctl status` / `free -h` / puma 队列，按需加 worker 或加资源——与我们的边缘集群无关。

整个定位从开始到下结论，靠的就是"分段计时 + 直连对比"两招，没重启任何服务，没改任何配置，用数据排除了 DNS、网络、TLS、边缘四个嫌疑。

## 六、速记决策树

把整套方法压缩成一张可以贴在工位上的决策树：

```
站点慢 / 时快时慢 / 偶发超时
        │
        ▼
 跑一行 curl 分段计时（连跑 3~5 次）
        │
   时间卡在哪一段？
        │
   ┌────┼─────────────┬──────────────┬───────────────┐
   ▼    ▼             ▼              ▼               ▼
  DNS  TCP握手        TLS握手        TTFB(后端)       传输
   │    │             │              │               │
  dig  ping/mtr      openssl        直连后端对比      ss -ti 看 retrans
 换DNS  ss -ti        证书链/OCSP    双峰=排队         body大小/压缩/带宽
 coredns conntrack                  服务端 worker/资源
        │
   不确定是哪一跳？→ --resolve 分层 bisect，逐层打耗时在哪层突增
```

一句话总纲：**切段 → 计时 → 看差值 → 直连对比。**

## 七、常见误区

- **用浏览器"感觉"代替测量**：浏览器还掺杂渲染、JS 执行、并发请求、缓存，测不准网络。一定用 `curl` 拿干净的分段数据。
- **不带 `--no-keepalive` 测握手**：连接被复用时 `time_connect`/`time_appconnect` 会接近 0，让你误以为握手很快。
- **只测一次**：偶发问题单次必然漏掉，要连跑多次抓抖动。
- **把"网络慢"当结论**：那不是结论，是没排查完。至少要落到"DNS / TCP / TLS / 后端 / 传输"中的某一段。
- **ICMP 不通就以为机器挂了**：很多云安全组默认禁 ping。`ping` 100% 丢包不代表机器宕机，要用 TCP 层探测（`nc -z host port` 或 `curl` 到业务端口）确认。
- **拿首页（302 跳转）当性能样本**：跳转响应体极小、常不走应用渲染，测不出真实慢。要测真正渲染内容的动态页。

## 八、命令速查卡

```bash
# —— 分段计时（入口，背下来）——
curl -o /dev/null -s -w 'dns=%{time_namelookup} tcp=%{time_connect} tls=%{time_appconnect} ttfb=%{time_starttransfer} total=%{time_total} code=%{http_code}\n' --no-keepalive https://目标/路径

# —— DNS ——
dig +stats 域名 | grep "Query time"
dig @8.8.8.8 域名
cat /etc/resolv.conf

# —— 网络 RTT / 抖动 / 丢包 ——
ping -c 20 目标                       # loss% + avg + mdev(抖动)
mtr -rwzbc 50 目标                    # 逐跳丢包定位
ss -ti dst 目标IP                     # rtt / retrans
sysctl net.netfilter.nf_conntrack_count net.netfilter.nf_conntrack_max

# —— TLS ——
openssl s_client -connect host:443 -servername host </dev/null

# —— 后端排队（直连对比）——
curl -o /dev/null -s -w 'ttfb=%{time_starttransfer}\n' -H 'Host: 域名' http://后端IP:端口/动态页

# —— 分层 bisect ——
curl --resolve 域名:443:边缘IP https://域名/页面
curl --resolve 域名:内层端口:127.0.0.1 -k https://域名:内层端口/页面
curl -H 'Host: 域名' http://后端IP:端口/页面

# —— TCP 端口探活（ICMP 被禁时）——
nc -z -G 5 host port && echo open || echo closed/timeout
```

## 九、把排查变成监控：从一次性排查到持续探测

手动 `curl` 适合"出问题后定位"。但更好的做法是把这 5 段计时**持续采集成指标**，问题发生时自动告警、并且历史数据能直接告诉你"哪一段在恶化"。

巧的是，Prometheus 的 **blackbox_exporter** 做 HTTP 探测时，吐出的 `probe_http_duration_seconds` 正好就是按我们这 5 段拆分的——方法学和监控天然同构：

```yaml
# blackbox_exporter 探测后产生的指标（phase 标签即我们的 5 段）
probe_http_duration_seconds{phase="resolve"}      # ① DNS
probe_http_duration_seconds{phase="connect"}      # ② TCP 握手
probe_http_duration_seconds{phase="tls"}          # ③ TLS 握手
probe_http_duration_seconds{phase="processing"}   # ④ 后端处理（≈ TTFB）
probe_http_duration_seconds{phase="transfer"}     # ⑤ 传输
probe_duration_seconds                            # 总耗时
probe_success                                      # 是否成功（0/1）
probe_ssl_earliest_cert_expiry                     # 证书最早到期时间（顺便监控续期）
```

Prometheus 抓取配置（用 blackbox module 探目标 URL）：

```yaml
scrape_configs:
- job_name: blackbox-http
  metrics_path: /probe
  params: { module: [http_2xx] }
  static_configs:
  - targets:
    - https://git.simtek.cc/users/sign_in
    - https://yssim.simtek.cc/
  relabel_configs:
  - source_labels: [__address__]
    target_label: __param_target
  - source_labels: [__param_target]
    target_label: instance
  - target_label: __address__
    replacement: blackbox-exporter:9115   # blackbox_exporter 地址
```

有了这些指标，告警规则就能精确到"哪一段在恶化"，而不是笼统的"站点慢"：

```yaml
groups:
- name: web-latency
  rules:
  # 后端处理段（TTFB）持续偏高 —— 排队/应用慢
  - alert: BackendProcessingSlow
    expr: probe_http_duration_seconds{phase="processing"} > 3
    for: 5m
    annotations:
      summary: "{{ $labels.instance }} 后端处理段 > 3s（疑似应用排队，非网络）"
  # DNS 段偏高 —— 解析层问题
  - alert: DNSResolveSlow
    expr: probe_http_duration_seconds{phase="resolve"} > 0.2
    for: 5m
  # 证书 14 天内到期（顺手把证书续期也纳入告警）
  - alert: CertExpiringSoon
    expr: (probe_ssl_earliest_cert_expiry - time()) / 86400 < 14
```

如果环境里还没有 Prometheus，一个最小的 bash 探针也能跑起来——周期性采集 5 段耗时写日志，超阈值就喊：

```bash
#!/usr/bin/env bash
# probe.sh —— 周期探测并按段记录，TTFB 超阈值告警
URL="https://git.simtek.cc/users/sign_in"
THRESHOLD=3.0
while true; do
  read dns tcp tls ttfb total code < <(curl -o /dev/null -s \
    -w '%{time_namelookup} %{time_connect} %{time_appconnect} %{time_starttransfer} %{time_total} %{http_code}' \
    --no-keepalive --max-time 30 "$URL")
  ts=$(date '+%F %T')
  echo "$ts dns=$dns tcp=$tcp tls=$tls ttfb=$ttfb total=$total code=$code"
  # awk 做浮点比较：TTFB 超阈值就告警（接飞书/钉钉 webhook）
  if awk "BEGIN{exit !($ttfb > $THRESHOLD)}"; then
    echo "$ts [ALARM] TTFB=$ttfb 超过 ${THRESHOLD}s —— 查后端"
    # curl -X POST <飞书机器人 webhook> -d "{\"msg_type\":\"text\",\"content\":{\"text\":\"$URL TTFB=$ttfb\"}}"
  fi
  sleep 30
done
```

这样"慢"从被动救火变成主动可观测：哪一段在涨、涨了多久、是不是只在高峰期涨（印证排队），历史曲线一目了然。

## 十、附录：curl -w 计时变量参考

| 变量 | 含义 | 累计起点 |
| --- | --- | --- |
| `time_namelookup` | DNS 解析完成 | 请求开始 |
| `time_connect` | TCP 握手完成 | 请求开始 |
| `time_appconnect` | TLS 握手完成（https 才有） | 请求开始 |
| `time_pretransfer` | 准备发请求前 | 请求开始 |
| `time_starttransfer` | 收到第一个字节（TTFB） | 请求开始 |
| `time_total` | 整个请求结束 | 请求开始 |
| `time_redirect` | 所有重定向耗时之和 | — |
| `speed_download` | 平均下载速度（字节/秒） | — |
| `num_connects` | 本次实际新建的连接数 | — |
| `remote_ip` | 实际连接的对端 IP | — |

全部 `time_*` 均为**从请求开始的累计秒数**，分段耗时一律靠相邻两者相减。

健康参考值（同机房/低延迟链路）：DNS < 50ms、TCP 握手 ≈ 一个 RTT、TLS 30~100ms、TTFB 静态 < 100ms / 动态视应用而定。任何一段明显偏离同环境基线（比如同入口另一个站点），那一段就是下一步深挖的方向。
