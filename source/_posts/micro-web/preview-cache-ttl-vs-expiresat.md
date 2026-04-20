---
title: 微前端场景下的文件预览缓存设计：为什么我们抛弃了 TTL
date: 2026-04-19 20:24:33
tags: [micro-frontend, cache, LRU, AbortController, vue3, architecture]
category: 微前端架构
---

## 一、从一个诡异的 Bug 说起

某天 QA 提了一个复现概率 < 10% 的 bug：

> "切换工作空间后，点第一份 xlsx 预览，偶尔会弹出**上一个空间**的文件内容。"

看了一下老代码的"缓存"：

```typescript
// 老版本：模块级全局 Map
const fileDownloadMap = new Map<string, string>();

async function getPreviewUrl(fileId: string): Promise<string> {
  const cached = fileDownloadMap.get(fileId);
  if (cached) return cached;
  const url = await api.downloadFile(fileId);
  fileDownloadMap.set(fileId, url);
  return url;
}
```

三个问题一眼看出：

1. **key 只用 fileId**——但不同工作空间下 `fileId` 可能相同（后端按 workspace 分库分表）
2. **没有过期机制**——签名 URL 早就在 5 分钟后失效，老旧 URL 被一直留着
3. **没有失效订阅**——切租户、切工作空间、登出都不清缓存

这篇文章记录我们重写 `@co/file-preview` 缓存层时的全部决策路径：

- 为什么 **TTL（Time To Live）** 看起来简单，但在微前端场景下不成立
- 为什么要换成后端下发的 **`expiresAt` 绝对时间戳** + 时钟抖动边界
- Scope（作用域）作为**身份维度**如何与缓存协同
- AbortController 如何和缓存生命周期绑定，避免"缓存里有，但请求还在跑"的竞态

读完你应当能：

- 从源码级别理解一个 scope-aware LRU 缓存的完整实现
- 在自己的微前端 / SPA 项目里复用这套模式
- 拿到一份可直接跑的最小 Demo

## 二、概念基础：TTL 缓存是怎么工作的

TTL 的含义是 **Time To Live**，给每条缓存项附带一个"存活时长"，过期自动作废。

### 2.1 典型 TTL 实现

```typescript
interface TTLEntry<V> {
  value: V;
  createdAt: number;        // 写入时的 Date.now()
  ttl: number;              // 毫秒
}

class TTLCache<K, V> {
  private store = new Map<K, TTLEntry<V>>();

  set(key: K, value: V, ttl: number): void {
    this.store.set(key, { value, createdAt: Date.now(), ttl });
  }

  get(key: K): V | undefined {
    const entry = this.store.get(key);
    if (!entry) return undefined;
    if (Date.now() - entry.createdAt > entry.ttl) {   // 过期判定
      this.store.delete(key);
      return undefined;
    }
    return entry.value;
  }
}
```

三个假设隐含其中：

- 假设 1：**本地时钟 `Date.now()` 可信**
- 假设 2：**写入时刻就是"有效起点"**
- 假设 3：**TTL 是前端已知的量**（由调用方传入）

这三条在传统 SPA 里大多成立，于是 TTL 成为最常见的缓存方案。

### 2.2 微前端场景引入的变量

微前端架构下，**至少五个新变量**一起出现：

```mermaid
flowchart TB
  User[用户] --> Shell[Cloud Shell 基座]
  Shell --> SubApp1[sim-data-mgt 子应用]
  Shell --> SubApp2[cosim 子应用]
  Shell --> SubApp3[route-verify 子应用]
  Shell -.认证.-> API[(后端)]
  SubApp1 -.拿签名URL.-> API
  SubApp2 -.拿签名URL.-> API

  subgraph "动态身份（影响缓存 Key）"
    Tenant[tenantId 租户]
    Workspace[containerId 工作空间]
    Auth[accessToken 会话]
  end
```

新变量：

1. 多子应用共享一个预览组件，各自身份不同
2. 签名 URL 由后端签发，**过期时间由后端决定**（前端并不知道签名策略）
3. 用户随时可以切租户 / 切工作空间 / 登出
4. 浏览器标签页可能被挂起数小时后再切回（本地时钟被系统休眠"拉长"）
5. 用户可以手动改本地时钟

TTL 方案的三条假设全部塌陷。

## 三、TTL 在微前端下的四重失效

### 3.1 失效一：时钟漂移

**现象**：用户把系统时间调前 1 小时，或笔记本合盖休眠 3 小时再打开。

**后果**：

```typescript
cache.set('file-1', url, { ttl: 5 * 60_000 });
// 合盖 3 小时
cache.get('file-1');   // Date.now() 已跳前 3 小时 → 立即判定过期
// 但实际签名 URL 可能还有 4 分钟寿命，浪费一次重新签发
```

或者反过来：

```typescript
// 用户把系统时间调前 10 分钟
cache.set('file-1', url, { ttl: 5 * 60_000 });
// 真实时间 6 分钟后访问，但 Date.now() 只过了 -4 分钟
cache.get('file-1');   // 认为未过期 → 返回已失效的 URL
// 下游 fetch 403
```

**根因**：TTL 的"过期判定"锚定在前端本机时钟，前端时钟不可信。

### 3.2 失效二：前端不知道真实有效期

后端签发签名 URL 时，过期时间由后端策略决定（常见 5 min、15 min、1h、按文件类型分级）。前端强行写死 `ttl: 5 * 60_000` 只是**对后端行为的猜测**。

```typescript
// 前端猜 5 分钟
cache.set('file-1', url, { ttl: 5 * 60_000 });

// 实际后端给了 2 分钟（安全等级高的机密文件）
// → 缓存还在"生存期"内，但 URL 已失效
```

更严重的是，同一个系统里不同文件、不同操作签发的 URL 有效期可能不同。TTL 选不出一个通吃值。

### 3.3 失效三：身份维度未被编码

TTL 只表达"时间"一个维度。但缓存命中的正确性需要 ≥ 3 个维度：

- **时间**（是否过期）
- **身份**（当前 tenant / workspace / 用户是否和写入时一致）
- **内容**（资源本身有没有被后端更新）

TTL 方案里身份维度只能通过 **key 拼接**解决，而这恰恰是最容易被写错的地方——开头那个老 bug 就是 key 没拼 `workspaceId`。

### 3.4 失效四：失效广播缺失

TTL 是"懒失效"：只有在下次 `get` 时才会判定过期。但业务语义上，**切租户应该立即把所有缓存清空**——不能让 A 租户的 URL 有任何一点可能被 B 租户读到。

TTL 天然无法响应"切换工作空间"这类**瞬时事件**。

## 四、`expiresAt` 方案：后端下发绝对时间戳

### 4.1 核心思路

把"何时过期"的决定权**交还给后端**。后端每次下发 URL 时带上绝对过期时间戳：

```typescript
interface PreviewResource {
  readonly url: string;
  readonly expiresAt?: number;  // ms since epoch，后端给出
  readonly mimeType?: string;
  readonly encoding?: 'utf-8' | 'gbk' | 'auto';
}
```

前端判断是否过期：

```typescript
export const createResourceValidator = (
  opts: ResourceValidatorOptions = {}
): ResourceValidator => {
  const skew = opts.skewMs ?? 30_000;            // 默认 30s 安全边界
  return {
    isExpired(resource) {
      if (resource.expiresAt === undefined) return false;
      return resource.expiresAt - Date.now() < skew;
    }
  };
};
```

对比 TTL 的变化：

| 项 | TTL | expiresAt |
|---|---|---|
| 过期判定基准 | `Date.now() - createdAt > ttl` | `expiresAt - Date.now() < skew` |
| 谁决定有效期 | 前端猜测 | 后端权威 |
| 多子应用一致性 | 各算各的 | 共享同一个 `expiresAt` |
| 不同文件差异化 | 难 | 天然支持 |

### 4.2 时钟抖动边界（skewMs）

注意 `skew` 这个细节。严格比较 `expiresAt < Date.now()` 会导致一个临界问题：

```
T=0         : 缓存写入，expiresAt = 300s 后
T=299.9s    : isExpired? → false（还有 0.1s 寿命）
T=299.9s+ε  : 拿着这个 URL 发起 fetch
T=300s+δ    : 后端判定已过期，返回 403
```

网络 RTT + 后端时钟轻微不同步，就会在最后 1 秒产生 403。加一个 **30 秒安全边界**，让前端在离过期还剩 30s 时就主动认为"过期"，**提前触发重新签发**，避免临界态 403。

```typescript
return resource.expiresAt - Date.now() < skew;
// 离过期剩余 < 30s → 视为过期，不再使用
```

这个边界不消除时钟漂移，只是**让前端倾向于偏保守**，把可用窗口缩小 30s，用短暂的失效换更高的成功率。

### 4.3 `expiresAt` 仍然依赖 `Date.now()` 吗

是，但**只在判定"还要不要使用"时使用，不作为过期基准**。

- TTL：`Date.now()` 用来算"已经过了多久"，一旦前端时钟跳 1h，TTL 就错 1h
- expiresAt：`Date.now()` 用来回答"从现在出发，还有多少秒到 expiresAt"；即使前端时钟跳前，也只是**提前认为过期并重新签发**，最差结果是多一次网络请求，不会用到已失效 URL

后者把"时钟漂移"的代价从**拿到错误的 URL**降级为**多发一次请求**。

## 五、Scope：另一个维度的隔离

时间维度有了，身份维度怎么办？

### 5.1 `PreviewScope` 类型定义

```typescript
export interface PreviewScope {
  /** 稳定 key；通常为 `${tenantId}::${workspaceId}` */
  getKey(): string;
  /** 订阅 scope 变更；切租户 / 切工作空间 / 登出时广播 */
  onInvalidate(cb: () => void): () => void;
}
```

两个方法各自对应一个职责：

- `getKey()`：**给缓存分租**，不同 scope 不会互相命中
- `onInvalidate(cb)`：**身份变化时广播**，让所有订阅者立即清空本地缓存

### 5.2 Shell 侧实现

```typescript
// cloud/src/shell/file-preview/scope.ts
import { watch } from 'vue';
import type { PreviewScope } from '@co/file-preview';
import { useUserStore } from '@/features/auth/store/user';
import { useModelWorkspaceStore } from '@/features/workspace-switcher/store/model-workspace';
import { emitter } from '@/shared/utils/bus';
import { AUTH_EVENTS } from '@/shell/events';

export function createPreviewScope(): PreviewScope {
  const userStore = useUserStore();
  const wsStore = useModelWorkspaceStore();
  const listeners = new Set<() => void>();

  const invalidate = (): void => {
    listeners.forEach(cb => cb());
  };

  watch(() => userStore.tenantId, invalidate);
  watch(() => wsStore.modelWorkspace.containerId, invalidate);
  emitter.on(AUTH_EVENTS.LOGOUT, invalidate);

  return {
    getKey: () =>
      `${userStore.tenantId}::${wsStore.modelWorkspace.containerId}`,
    onInvalidate(cb) {
      listeners.add(cb);
      return () => listeners.delete(cb);
    }
  };
}
```

三个失效源：

1. `tenantId` 变化（切租户）
2. `workspace.containerId` 变化（切工作空间）
3. `AUTH_EVENTS.LOGOUT` 事件（登出）

只要任一触发，所有订阅者同步清空。

### 5.3 子应用侧实现（micro-app 场景）

```typescript
// apps/sim-data-mgt/src/shared/file-preview/scope.ts
import type { PreviewScope } from '@co/file-preview';

interface YSContext {
  tenantId?: string;
  currentWorkspace?: { containerId?: string };
}

function readContext(): YSContext {
  if (typeof window === 'undefined') return {};
  const ctx = (window as unknown as { $YS?: YSContext }).$YS;
  return ctx ?? {};
}

export function createSubAppPreviewScope(): PreviewScope {
  return {
    getKey() {
      const { tenantId = '', currentWorkspace } = readContext();
      return `${tenantId}::${currentWorkspace?.containerId ?? ''}`;
    },
    onInvalidate() {
      return () => undefined;   // noop
    }
  };
}
```

为什么子应用的 `onInvalidate` 是 noop？

因为在 @micro-zoe/micro-app 架构下，**切换工作空间会卸载整个子应用实例**。子应用的缓存会随 Vue app 销毁一起 GC，不需要显式订阅。Shell 侧的 Host 才需要订阅（Shell 是常驻实例）。

### 5.4 为什么 Vue provide/inject 不能跨子应用

`provide/inject` 依赖 Vue 组件树。每个 micro-app 是一个**独立的 Vue 实例**，各自有自己的根组件、自己的 inject 上下文。Shell 的 `provide` 根本不会出现在子应用的 inject 查找链里。

结果是：**每个子应用必须各自完整装配一遍 registry + scope + dataSource + Host**。这是 micro-frontend 的沙箱代价。

## 六、源码剖析：Scope-aware LRU Cache

### 6.1 完整实现

```typescript
// packages/file-preview/src/infra/cache.ts
import type { PreviewResource, PreviewScope } from '../types';

export interface PreviewCache {
  get(fileId: string): PreviewResource | undefined;
  set(fileId: string, resource: PreviewResource): void;
  delete(fileId: string): void;
  clear(): void;
  dispose(): void;
  readonly size: number;
}

export interface PreviewCacheOptions {
  /** LRU 上限，默认 20 */
  limit?: number;
}

const DEFAULT_LIMIT = 20;

export const createPreviewCache = (
  scope: PreviewScope,
  opts: PreviewCacheOptions = {}
): PreviewCache => {
  const limit = opts.limit && opts.limit > 0 ? opts.limit : DEFAULT_LIMIT;
  // Map 的 insertion order 即 LRU 顺序（最新的在尾部）
  const store = new Map<string, PreviewResource>();

  const buildKey = (fileId: string) => `${scope.getKey()}:${fileId}`;

  const unsubscribe = scope.onInvalidate(() => {
    store.clear();
  });

  const touch = (key: string, value: PreviewResource) => {
    store.delete(key);
    store.set(key, value);
  };

  return {
    get(fileId) {
      const key = buildKey(fileId);
      const v = store.get(key);
      if (v) touch(key, v);
      return v;
    },
    set(fileId, resource) {
      const key = buildKey(fileId);
      touch(key, resource);
      while (store.size > limit) {
        const first = store.keys().next();
        if (first.done) break;
        store.delete(first.value);
      }
    },
    delete(fileId) {
      store.delete(buildKey(fileId));
    },
    clear() {
      store.clear();
    },
    dispose() {
      unsubscribe();
      store.clear();
    },
    get size() {
      return store.size;
    }
  };
};
```

### 6.2 逐行解读

**第 23 行**：`const store = new Map<string, PreviewResource>();`

用原生 `Map`。JS 的 `Map` 严格保留**插入顺序**，这正是 LRU 所需的"最新访问在尾部，最老在头部"语义。无需额外的双向链表。

**第 26 行**：`buildKey(fileId) = ${scope.getKey()}:${fileId}`

每次读写都**现场求值** `scope.getKey()`。这意味着即使外部 scope 没来得及广播 invalidate，只要 scope 的 key 变了，旧缓存的 key 也不会被再次命中（新 key 拼出来不同）。这是一层**被动**防护。

**第 28 行**：`scope.onInvalidate(() => store.clear())`

订阅**主动失效**。切租户 / 切工作空间 / 登出时，Map 立刻清空。这是另一层防护。

被动 + 主动双保险：即使广播丢失，拼 key 也能拦住；即使 key 拼错，广播也能清干净。

**第 31-34 行**：`touch(key, value)` 先 delete 再 set

LRU 的核心技巧：想让某个 key "变新"，直接 delete + set，它就跳到 Map 的尾部。这是 Map 的 O(1) 操作（哈希表 + 链表）。

**第 40 行**：`get` 命中后也调用 `touch`

这是 LRU 和 FIFO 的分水岭。**访问也算一次"使用"**，否则退化成 FIFO。

**第 48-52 行**：`while (store.size > limit)` 淘汰

超限时从 `store.keys().next()`（即最老的）开始删，直到 size ≤ limit。用 `while` 而非 `if` 是为了应对极端情况下多于 1 条超限（虽然单次 `set` 通常只超 1 条）。

**第 60 行**：`dispose()` 取消订阅 + 清空

Host `onBeforeUnmount` 调用，防止内存泄漏（scope 还持有 listener 引用，Host 已经销毁）。

### 6.3 Controller 如何使用 Cache + Validator

```typescript
// packages/file-preview/src/controller/controller.ts （节选）
const fetchResource = async (
  file: PreviewFile,
  signal: AbortSignal,
  source: PreviewDataSource
): Promise<PreviewResource> => {
  const cached = cache.get(file.id);
  if (cached && !validator.isExpired(cached)) {
    return cached;                // 命中且未过期
  }
  if (cached) {
    cache.delete(file.id);        // 过期 → 主动删除（避免占 LRU 位）
  }
  const resource = await source.resolve(file, { signal });
  cache.set(file.id, resource);
  return resource;
};
```

四步：

1. 读缓存
2. 命中且未过期 → 直接返回
3. 命中但过期 → 删除后重取
4. 未命中 → 直接请求 + 存入

过期项主动删除而非"原地更新"，理由是避免"过期的 LRU 位"被新鲜项挤到后面去（LRU 的语义是"最近使用"，不是"最近写入"）。

## 七、AbortController 与缓存的协同

缓存层解决了"数据能否复用"，但还有一个容易被忽略的竞态：**缓存里已经有，但请求仍在跑**。

### 7.1 问题场景

```
T=0   : open(fileA) → 没命中缓存 → 发起 fetch(fileA)
T=1   : 用户急切点关闭弹窗
T=2   : open(fileA) 又被点开
T=3   : 第一个 fetch(fileA) 返回，写入 cache
T=4   : 第二个 open(fileA) 读 cache，命中 → 立即渲染
T=5   : 用户关闭
T=6   : （原本 T=3 的）第二个 fetch 还在跑，返回后写入一次过期 cache
```

可能出现：

- 请求泄漏（用户已经关弹窗但请求还在占带宽）
- 状态混乱（第二次 fetch 的 response 覆盖第一次的 cache）
- 组件已卸载但回调仍在 setState → Vue 控制台红字

### 7.2 `AbortGroup` 独占语义

```typescript
// packages/file-preview/src/infra/abort-group.ts
export const createAbortGroup = (): AbortGroup => {
  let current: AbortController | null = null;

  const safeAbort = (c: AbortController | null) => {
    if (!c) return;
    if (c.signal.aborted) return;
    c.abort();
  };

  return {
    spawn() {
      safeAbort(current);         // 关键：启动新的就先中止旧的
      current = new AbortController();
      return current;
    },
    abort() {
      safeAbort(current);
    },
    get isAborted() {
      return current?.signal.aborted ?? false;
    }
  };
};
```

**独占语义**：同时最多有一个"活的" controller。`spawn()` 会先把上一个 abort 掉。

Controller 每次 `open()` 调用一次 `spawn()`：

```typescript
const controller = abortGroup.spawn();    // 旧的自动 abort
const signal = controller.signal;
setState({ kind: 'resolving', file });

try {
  const resource = await fetchResource(file, signal, dataSource);
  if (signal.aborted) return;             // 请求回来时如已 abort，丢弃结果
  setState({ kind: 'rendering', file, resource });
} catch (err) {
  if (signal.aborted) return;             // abort 异常静默吞
  setState({ kind: 'error', file, error: err });
}
```

"**abort 时不设置 state**"这条规则是关键：

- 切换预览另一个文件 → 旧 controller abort → 旧分支 early return，不会污染新状态
- 关闭弹窗 → abort → state 已经被 `close()` 置为 idle，不会被旧请求倒回 `error`
- Host 卸载 → `dispose()` → abort → 幽灵请求被丢弃

### 7.3 Cache 与 Abort 的交互

有一个微妙的问题：**abort 后要不要把 cache 里对应的 entry 也删掉**？

答案：**不要**。

场景：

```
T=0  : open(file-1) → cache miss → fetch 启动
T=1  : fetch 返回，cache.set(file-1, resource)
T=2  : 渲染完成
T=3  : 用户关闭（abort）
T=4  : 用户再开 file-1 → cache hit 直接复用
```

T=3 的 abort 不应该把 T=1 写入的 cache 清掉——那份数据是有效的。**abort 中止的是"尚未完成的 I/O"，不是"已经完成的结果"**。

反过来，如果 fetch 还没完成就 abort：

```
T=0  : open(file-1) → cache miss → fetch 启动
T=1  : abort（此时 fetch 还没返回）
T=2  : fetch 被 abort 后抛出 AbortError
T=3  : 走 catch 分支，但 signal.aborted 为 true 所以不 setState
T=4  : cache 里什么都没写（cache.set 在 fetch.then 之后）
```

天然正确——因为 `cache.set` 在 `await fetchResource` 之后。abort 了就走不到那一行。

## 八、动手 Demo：最小可运行的 Scope-aware LRU Cache

一个纯粹的、可以直接 `npm i && node index.mjs` 运行的 Demo。

### 8.1 项目结构

```
scope-cache-demo/
├── package.json
├── index.mjs
└── test.mjs
```

### 8.2 package.json

```json
{
  "name": "scope-cache-demo",
  "version": "0.1.0",
  "type": "module",
  "scripts": {
    "start": "node index.mjs",
    "test": "node test.mjs"
  }
}
```

### 8.3 index.mjs（核心实现）

```javascript
// index.mjs
// 一个最小的 scope-aware LRU 缓存，演示三个核心能力：
// 1. 按 scope.getKey() 分租
// 2. scope.onInvalidate 广播触发清空
// 3. resource.expiresAt + skewMs 判定过期

export function createScope(initialTenant, initialWorkspace) {
  let tenant = initialTenant;
  let workspace = initialWorkspace;
  const listeners = new Set();

  const invalidate = () => {
    listeners.forEach(cb => cb());
  };

  return {
    getKey() {
      return `${tenant}::${workspace}`;
    },
    onInvalidate(cb) {
      listeners.add(cb);
      return () => listeners.delete(cb);
    },
    setTenant(next) {
      if (tenant === next) return;
      tenant = next;
      invalidate();
    },
    setWorkspace(next) {
      if (workspace === next) return;
      workspace = next;
      invalidate();
    }
  };
}

export function createResourceValidator(skewMs = 30_000) {
  return {
    isExpired(resource) {
      if (resource.expiresAt === undefined) return false;
      return resource.expiresAt - Date.now() < skewMs;
    }
  };
}

export function createCache(scope, limit = 20) {
  const store = new Map();
  const buildKey = id => `${scope.getKey()}:${id}`;
  const unsubscribe = scope.onInvalidate(() => store.clear());

  const touch = (key, value) => {
    store.delete(key);
    store.set(key, value);
  };

  return {
    get(id) {
      const key = buildKey(id);
      const v = store.get(key);
      if (v) touch(key, v);
      return v;
    },
    set(id, resource) {
      const key = buildKey(id);
      touch(key, resource);
      while (store.size > limit) {
        const first = store.keys().next();
        if (first.done) break;
        store.delete(first.value);
      }
    },
    delete(id) {
      store.delete(buildKey(id));
    },
    clear() {
      store.clear();
    },
    dispose() {
      unsubscribe();
      store.clear();
    },
    get size() {
      return store.size;
    },
    keys() {
      return [...store.keys()];
    }
  };
}

// ========== 演示 ==========
async function demo() {
  const scope = createScope('tenant-A', 'workspace-1');
  const cache = createCache(scope, 3);
  const validator = createResourceValidator(30_000);

  const now = Date.now();
  cache.set('file-1', { url: 'https://cdn/file-1.xlsx', expiresAt: now + 60_000 });
  cache.set('file-2', { url: 'https://cdn/file-2.pdf', expiresAt: now + 60_000 });
  cache.set('file-3', { url: 'https://cdn/file-3.docx', expiresAt: now + 10_000 });

  console.log('Keys after 3 writes:', cache.keys());

  const r3 = cache.get('file-3');
  console.log('file-3 resource:', r3);
  console.log('file-3 expired?', validator.isExpired(r3));

  console.log('\n-- 触发 LRU 淘汰：写入第 4 条 --');
  cache.set('file-4', { url: 'https://cdn/file-4.csv', expiresAt: now + 60_000 });
  console.log('Keys after 4th write:', cache.keys());

  console.log('\n-- 切换工作空间：触发 onInvalidate --');
  scope.setWorkspace('workspace-2');
  console.log('Keys after workspace switch:', cache.keys());
  console.log('cache.size =', cache.size);

  console.log('\n-- 新 scope 写入新数据 --');
  cache.set('file-1', { url: 'https://cdn/WS2/file-1.xlsx', expiresAt: now + 60_000 });
  console.log('Keys:', cache.keys());

  console.log('\n-- 切回 workspace-1，之前数据不复现（清空是不可逆的）--');
  scope.setWorkspace('workspace-1');
  console.log('Keys:', cache.keys());

  cache.dispose();
}

demo();
```

### 8.4 运行与预期输出

```bash
cd scope-cache-demo
npm start
```

```
Keys after 3 writes: [
  'tenant-A::workspace-1:file-1',
  'tenant-A::workspace-1:file-2',
  'tenant-A::workspace-1:file-3'
]
file-3 resource: { url: 'https://cdn/file-3.docx', expiresAt: ... }
file-3 expired? true                    // 因为 expiresAt - now = 10s < skew 30s

-- 触发 LRU 淘汰：写入第 4 条 --
Keys after 4th write: [
  'tenant-A::workspace-1:file-2',       // file-1 是最老的，被淘汰
  'tenant-A::workspace-1:file-3',
  'tenant-A::workspace-1:file-4'
]

-- 切换工作空间：触发 onInvalidate --
Keys after workspace switch: []
cache.size = 0

-- 新 scope 写入新数据 --
Keys: [ 'tenant-A::workspace-2:file-1' ]

-- 切回 workspace-1，之前数据不复现（清空是不可逆的）--
Keys: []
```

三条关键观察：

1. **file-3 已过期**，即使 expiresAt 还有 10s，因为 `skewMs=30s` 边界提前判定
2. **切换工作空间后 cache 清零**，不管 scope 还是不是同一个 tenant
3. **切回原工作空间不会"恢复"数据**，这是正确的——缓存只是加速，不是持久化

### 8.5 测试文件 test.mjs

```javascript
// test.mjs
// 用 Node built-in 的 assert 验证核心不变式
import assert from 'node:assert/strict';
import { createScope, createCache, createResourceValidator } from './index.mjs';

// 1. LRU 淘汰顺序
{
  const scope = createScope('t', 'w');
  const cache = createCache(scope, 2);
  cache.set('a', { url: 'a' });
  cache.set('b', { url: 'b' });
  cache.set('c', { url: 'c' });              // 淘汰 a
  assert.equal(cache.size, 2);
  assert.equal(cache.get('a'), undefined);
  assert.deepEqual(cache.get('b')?.url, 'b');
  console.log('[PASS] LRU 淘汰最老项');
}

// 2. get 后 LRU 顺序被刷新
{
  const scope = createScope('t', 'w');
  const cache = createCache(scope, 2);
  cache.set('a', { url: 'a' });
  cache.set('b', { url: 'b' });
  cache.get('a');                            // a 被刷新
  cache.set('c', { url: 'c' });              // 应该淘汰 b，不是 a
  assert.equal(cache.get('b'), undefined);
  assert.equal(cache.get('a')?.url, 'a');
  console.log('[PASS] get 刷新 LRU 顺序');
}

// 3. scope 切换触发 invalidate
{
  const scope = createScope('t', 'w1');
  const cache = createCache(scope, 10);
  cache.set('a', { url: 'a' });
  scope.setWorkspace('w2');
  assert.equal(cache.size, 0);
  console.log('[PASS] scope 切换清空 cache');
}

// 4. 过期判定（expiresAt + skewMs）
{
  const v = createResourceValidator(30_000);
  const now = Date.now();
  assert.equal(v.isExpired({ url: 'x', expiresAt: now + 60_000 }), false);
  assert.equal(v.isExpired({ url: 'x', expiresAt: now + 10_000 }), true);
  assert.equal(v.isExpired({ url: 'x' /* no expiresAt */ }), false);
  console.log('[PASS] expiresAt 过期判定');
}

// 5. dispose 后 scope 广播不再影响
{
  const scope = createScope('t', 'w');
  const cache = createCache(scope, 10);
  cache.set('a', { url: 'a' });
  cache.dispose();
  scope.setWorkspace('w2');                   // 不应抛错
  assert.equal(cache.size, 0);
  console.log('[PASS] dispose 取消订阅');
}

console.log('\nAll tests passed.');
```

运行：

```bash
npm test
```

预期：

```
[PASS] LRU 淘汰最老项
[PASS] get 刷新 LRU 顺序
[PASS] scope 切换清空 cache
[PASS] expiresAt 过期判定
[PASS] dispose 取消订阅

All tests passed.
```

## 九、踩坑与故障排查

### 9.1 用户切换工作空间后仍看到旧内容

**症状**：切 workspace 后点预览，内容还是原来的。

**可能原因**：

1. scope.onInvalidate 没订阅到事件源（checkbox：`watch` 的 source 是不是 reactive？store 的值是不是 ref？）
2. scope.getKey 返回值没变（checkbox：是否 fallback 到空串掩盖了差异？）
3. cache 被挂在 window / 全局模块级变量，不归 Host 管（checkbox：cache 是不是每次 Host mount 时新建？）

**排查命令**：

```typescript
// 临时加日志
watch(() => userStore.tenantId, (next, prev) => {
  console.log('[scope] tenantId', prev, '→', next);
  invalidate();
});
```

### 9.2 用户频繁切文件导致请求雪崩

**症状**：连续快点 10 个文件，Network 面板看到 10 个 pending 请求。

**原因**：没有用 `AbortGroup.spawn()` 的独占语义。每次 `open()` 应该 abort 掉上一次的 controller。

**修复**：参考第七章 `createAbortGroup`。

### 9.3 Dev 环境控制台红字 "Cannot set reactive property on undefined..."

**症状**：关闭弹窗后，后台仍有请求返回并试图更新 state。

**原因**：fetch 的 `.then` 回调没检查 `signal.aborted` 就 setState。

**修复**：

```typescript
try {
  const resource = await fetchResource(file, signal, dataSource);
  if (signal.aborted) return;           // ← 必须
  setState({ kind: 'rendering', ... });
} catch (err) {
  if (signal.aborted) return;           // ← 必须
  setState({ kind: 'error', ... });
}
```

### 9.4 `expiresAt` 字段后端没下发

**症状**：过期检测形同虚设。

**原因**：`isExpired` 在 `expiresAt === undefined` 时直接返回 false。

**根治**：

- 后端推动补字段
- 前端侧 fallback：对某些已知短寿命资源在 `dataSource.resolve` 内部手动打上 `expiresAt = Date.now() + 5*60_000`
- 注意：这个 fallback 只是"再退一步"，仍然不如后端下发权威

### 9.5 生产环境偶现命中"跨租户"缓存

**症状**：概率极低但确实发生。

**原因**：`scope.getKey()` 在**读写时**求值，但 listener 里已经把 store 清空了。如果 getKey 所依赖的 store 变更和 invalidate 触发之间存在微观窗口（极少见），可能写入 A、读取 B。

**修复**：

- 把 scope key 冻结到 entry 内：`store.set(key, { resource, scopeKey: scope.getKey() })`
- 读取时再 check 一遍：`if (entry.scopeKey !== scope.getKey()) return undefined`

这是"三重保险"里的第三重。生产实践里前两重已足够，第三重为过度设计（除非真的观察到问题）。

## 十、TTL vs expiresAt：完整对照表

| 对比维度 | TTL | expiresAt |
|---|---|---|
| 过期基准 | 前端本地时钟 `Date.now() - createdAt` | 后端权威时间戳 `expiresAt - Date.now()` |
| 写入方 | 前端猜一个值（如 5 分钟） | 后端签发时写入 |
| 不同资源差异化 | 难（需区分 key 用不同 TTL） | 天然支持（每个资源带自己的 expiresAt） |
| 时钟漂移代价 | 拿到错误的 URL（严重） | 多一次网络请求（可接受） |
| 系统休眠 | 醒来立即全部"过期"，雪崩重取 | 仍按 expiresAt 判断，分批重取 |
| 多子应用一致性 | 各子应用自行 TTL，可能不一致 | 同一 expiresAt，所有消费者一致 |
| 抵御时钟攻击 | 用户改系统时间可让缓存永不过期 | 仍可被改，但 skew 边界保护了关键路径 |
| 与身份维度解耦 | 仅时间维度，身份靠 key 拼 | 同样靠 scope + key 拼，但配合 onInvalidate 能主动广播 |
| 实现复杂度 | 低 | 略高（多了 validator + skew） |
| 后端负担 | 无 | 要求后端下发时间戳 |

**结论**：TTL 在 **单 SPA + 无签名 URL + 不跨身份** 的场景仍然合适。一旦引入微前端、多租户、签名 URL 任意一个，就应该切到 expiresAt + skew + onInvalidate 方案。

## 十一、最佳实践

### 11.1 缓存层设计 Checklist

1. **Key 必须包含身份维度**：`scope.key + resourceId`，不要只用 resourceId
2. **过期判定用后端时间戳**：`expiresAt` 而非前端 `ttl`
3. **加时钟抖动边界**：`skewMs ≥ 10s`，保护临界态
4. **主动失效广播**：`scope.onInvalidate` + `AUTH_EVENTS.LOGOUT`
5. **被动 key 防护**：读写时现场求值 `scope.getKey()`，不 cache 住
6. **过期项主动删除**：不要等下次访问，见到过期就 delete
7. **生命周期绑定 dispose**：Host `onBeforeUnmount` 调用，取消订阅
8. **LRU 用原生 Map**：O(1) 命中、touch、淘汰，无需双向链表
9. **AbortController 独占语义**：每次 open 自动 abort 上一次
10. **abort 分支 early return**：不写 state，不污染

### 11.2 代码结构建议

```
preview-cache/
├── types.ts               契约：PreviewResource / PreviewScope
├── cache.ts               LRU + scope.onInvalidate
├── resource-validator.ts  expiresAt + skewMs
├── abort-group.ts         独占 AbortController 池
└── controller.ts          编排：cache × validator × abort × dataSource
```

**单一职责**，每个文件 < 100 行。Controller 是唯一"知道所有基建"的地方，其他文件互相不依赖。

### 11.3 何时不要用这个方案

- **完全离线的单 SPA**：TTL 足矣
- **资源本身永不变**（如静态 CDN）：根本不需要过期判定，浏览器 HTTP 缓存就够
- **小数据 + 强一致**（如用户资料）：用 SWR / react-query 的 stale-while-revalidate 模式，每次都 revalidate

## 十二、附录

### 12.1 完整类型契约

```typescript
export interface PreviewResource {
  readonly url: string;
  readonly mimeType?: string;
  readonly expiresAt?: number;     // ms since epoch
  readonly encoding?: 'utf-8' | 'gbk' | 'auto';
  readonly meta?: Readonly<Record<string, unknown>>;
}

export interface PreviewScope {
  getKey(): string;
  onInvalidate(cb: () => void): () => void;
}

export interface PreviewCache {
  get(fileId: string): PreviewResource | undefined;
  set(fileId: string, resource: PreviewResource): void;
  delete(fileId: string): void;
  clear(): void;
  dispose(): void;
  readonly size: number;
}

export interface ResourceValidator {
  isExpired(resource: PreviewResource): boolean;
}

export interface ResourceValidatorOptions {
  skewMs?: number;
}

export interface AbortGroup {
  spawn(): AbortController;
  abort(): void;
  readonly isAborted: boolean;
}
```

### 12.2 默认配置建议值

| 参数 | 默认 | 建议区间 | 说明 |
|---|---|---|---|
| `PreviewCacheOptions.limit` | 20 | 10~50 | 预览资源较小，不宜过大 |
| `ResourceValidatorOptions.skewMs` | 30_000 | 10_000~60_000 | 过小贴近临界，过大浪费可用窗口 |

### 12.3 相关源码地址（@co/file-preview）

- `packages/file-preview/src/types.ts`
- `packages/file-preview/src/infra/cache.ts`
- `packages/file-preview/src/infra/resource-validator.ts`
- `packages/file-preview/src/infra/abort-group.ts`
- `packages/file-preview/src/controller/controller.ts`

### 12.4 延伸阅读

- RFC 7234 HTTP Caching（HTTP 层的 Cache-Control / Expires 语义参考）
- AWS S3 Presigned URL 文档（签名 URL 过期策略的典型案例）
- Vue 3 provide/inject 文档（理解为何不能跨 micro-app）
- SWR / TanStack Query（对照：stale-while-revalidate 是另一种缓存哲学）

---

**一句话带走**：在微前端 + 签名 URL 场景下，缓存的**身份维度**靠 scope 解决，**时间维度**靠后端 expiresAt + skew 解决，**生命周期维度**靠 AbortGroup + dispose 解决。三者缺一不可，但实现加起来不到 200 行。
