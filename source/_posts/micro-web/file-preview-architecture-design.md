---
title: 微前端文件预览组件的架构设计：从 9 宗设计债到可插拔预览平台
date: 2026-04-19 20:34:46
tags: [micro-frontend, architecture, vue3, plugin-system, design-pattern]
category: 微前端架构
---

## 一、问题的起点

在一个多租户的微前端系统里，文件预览是一个看似简单但极易积累技术债的模块。它同时涉及：

- 多种文件类型（CSV / TXT / 图片 / XML / Markdown / PDF / DOCX / XLSX…）
- 多个子应用（数据管理 / 协同仿真 / 路由校验…）都要预览
- 签名 URL 的时效性、租户隔离、工作空间隔离
- 大文件的加载门禁与性能保护
- 用户在任意时刻关闭 / 切换预览的中止语义

在很多团队里，这个模块从"写个弹窗"开始，慢慢演化成一堆分散在各子应用、各业务页面的重复代码。直到某一天 QA 提了一个跨租户串数据的 bug，大家才意识到要重新设计。

这篇文章完整记录了我们把一个**有 9 处已知设计债的预览模块**重构为**可插拔、可扩展、跨子应用复用**的预览平台的全部设计思路。涉及：

- 现状痛点盘点（9 宗罪）
- 分层架构设计（契约 → 基建 → 外壳 → 渲染器）
- Registry 插件化的设计决策
- Scope-aware 缓存 + AbortGroup 生命周期控制
- Host 状态机 + Dialog 作用域插槽
- 微前端场景下的集成模式（Shell vs 子应用）
- 关键取舍与踩坑

读完你应当能在自己的项目里复制这套架构，或拿来评审现有预览实现的缺陷。

## 二、旧方案的 9 宗设计债

先看看重构前典型老方案长什么样。一个业务页面同时挂 4 个预览弹窗：

```vue
<template>
  <CsvPreviewDialog v-model:visible="csvVisible" :url="csvUrl" />
  <TxtImagePreviewDialog v-model:visible="txtVisible" :url="txtUrl" :type="txtType" />
  <XmlPreviewDialog v-model:visible="xmlVisible" :url="xmlUrl" />
  <WordExcelPdfDialog v-model:visible="officeVisible" :url="officeUrl" :type="officeType" />
</template>
```

通过 mitt / 事件总线触发：

```typescript
emitter.emit('preview:csv', { id, name });
emitter.emit('preview:txtImage', { data: { id, name }, fileType: 'PNG' });
emitter.emit('preview:pdf', { id, name, fileType: 'DOCX' });
emitter.emit('preview:xml', { id, name });

const fileDownloadMap = new Map<string, string>();   // 全局缓存

function openFile(type: string, data: FileItem): void {
  switch (type) {                                     // 硬编码分发
    case 'CSV':
      emitter.emit('preview:csv', data); break;
    case 'PDF':
    case 'DOCX':
    case 'XLSX':
      emitter.emit('preview:pdf', data); break;
    // ...
  }
}
```

### 2.1 9 处具体设计债

| # | 问题 | 具体影响 |
|---|------|----------|
| 1 | 模块级全局 `Map` 做 URL 缓存，没有 scope 隔离 | 切换工作空间 / 租户后，有概率命中旧 URL，数据串户 |
| 2 | 签名 URL 没有过期检测，拿到一次就用一辈子 | URL 过期后弹窗卡死或显示 403 |
| 3 | 没有 AbortController，用户关闭弹窗请求还在跑 | 浪费带宽，且后到的响应可能污染 state |
| 4 | 曾经打算在资源类型里挂 `blob` 字段 | 大文件直接驻留内存，OOM 风险 |
| 5 | `switch (fileType)` 分发渲染器，硬编码在核心函数 | 新增格式必须改核心代码，散弹修改 |
| 6 | 4 个弹窗各自实现 loading / error UI，表现不一致 | 用户体验割裂，维护成本 ×4 |
| 7 | 对超大文件无门禁，直接塞给三方库 | 浏览器崩溃或长时间卡死 |
| 8 | 预览与"编辑文档"混在同一个入口 | 职责不清，权限难做 |
| 9 | 大量早期遗留的 `previewStatus` 等字段已成死代码 | 误导后续维护者 |

### 2.2 根源分析

这 9 条表面上是不同问题，本质归为三类：

1. **缺乏分层**：业务、展示、数据获取、生命周期混在一起
2. **缺乏契约**：没有稳定的类型边界，加字段就是改天下
3. **缺乏扩展点**：新格式 = 改核心代码，而不是注册一个插件

所以重构不是"修 bug"，是重新设计边界。

## 三、设计目标

把 9 宗罪反推为 5 条设计原则：

1. **单一职责**：组件只做"拿到文件 → 拉取资源 → 渲染"，不涉及业务数据、权限、编辑
2. **数据源可插拔**：预览组件不直接调 API，调用方注入 `DataSource`
3. **渲染器可扩展**：新格式通过 Registry 注册，无需改核心代码
4. **跨子应用复用**：基建（Registry / Cache / Abort）在各子应用间保持一致语义
5. **安全可控**：Abort 贯穿全链路，Scope 隔离缓存，签名 URL 过期校验，文件大小门禁可配

几个**明确的非目标**（防止范围蔓延）：

- 不做文件编辑
- 不做文件上传
- 不做权限判定（由调用方在数据源内完成）
- 不做 SSR
- 不做水印 / 禁复制等合规增强（只留 hook 位）

## 四、整体架构

### 4.1 分层架构

```
┌──────────────────────────────────────────────────────────────┐
│                   Public API Surface                         │
│  Host / Dialog / usePreview / createRegistry / 类型契约        │
├──────────────────────────────────────────────────────────────┤
│                      Shell Layer                             │
│  FilePreviewHost.vue   FilePreviewDialog.vue                 │
│  （状态机宿主 + 作用域插槽 + 默认 UI 壳）                        │
├──────────────────────────────────────────────────────────────┤
│                   Controller Layer                           │
│  createPreviewController                                     │
│  （编排 Registry × Cache × Validator × AbortGroup × DataSource）│
├──────────────────────────────────────────────────────────────┤
│                     Infra Layer                              │
│  Registry  |  Cache  |  AbortGroup  |  ResourceValidator     │
│  （纯函数式基建，可单测、可替换）                                 │
├──────────────────────────────────────────────────────────────┤
│                    Renderer Layer                            │
│  内置渲染器 × N（csv / txt / image / xml / markdown / office）    │
│  （每个渲染器独立异步加载，不进主包）                              │
├──────────────────────────────────────────────────────────────┤
│                    Contract Layer                            │
│  types.ts — PreviewFile / PreviewResource / PreviewScope /   │
│             PreviewDataSource / PreviewRenderer / PreviewState│
└──────────────────────────────────────────────────────────────┘
```

五层职责清晰：

- **Contract**：稳定的类型边界，所有层对它写入
- **Infra**：无状态基建，不 import Vue 也能单测
- **Renderer**：每个格式一个组件，通过 Registry 注册，懒加载
- **Controller**：把基建编排成"开一次预览"的完整流程（状态机）
- **Shell**：Vue 组件层，提供默认弹窗 UI 和 composable API

### 4.2 跨子应用架构图

```mermaid
flowchart TB
  subgraph Shell["基座 Shell"]
    SB[bootstrap] --> SR[创建 Registry]
    SB --> SS[创建 Shell 作用域]
    SB --> SP[app.provide × 2]
    SP --> SH[可选 Host]
  end

  subgraph SubApp1["子应用 A"]
    B1[bootstrap] --> R1[独立 Registry]
    B1 --> C1[子应用作用域]
    B1 --> D1[业务 DataSource A]
    B1 --> P1[app.provide × 3]
    P1 --> H1[Host + Dialog]
    H1 --> U1[usePreview]
  end

  subgraph SubApp2["子应用 B"]
    B2[bootstrap] --> H2[Host + Dialog]
  end

  subgraph Package["@your-org/file-preview"]
    Infra[Infra: Registry/Cache/Abort/Validator]
    Ctrl[Controller 状态机]
    Ren[内置渲染器]
  end

  SH --> Ctrl
  H1 --> Ctrl
  H2 --> Ctrl
  Ctrl --> Infra
  Ctrl --> Ren
```

**关键约束**：Vue 的 `provide / inject` 不跨越 micro-app 沙箱边界。每个子应用必须各自完整装配一次（Registry + Scope + DataSource + Host）。Shell 只服务自己的入口（比如全局搜索点附件），不替代子应用装配。

### 4.3 包内部模块分层

```
file-preview/
├── src/
│   ├── keys.ts                     # InjectionKey 定义
│   ├── types.ts                    # 公共契约（全部 readonly）
│   ├── index.ts                    # Public API 出口
│   ├── controller/
│   │   └── controller.ts           # 状态机编排
│   ├── composables/
│   │   └── use-preview.ts          # usePreview() 入口
│   ├── shell/
│   │   ├── FilePreviewHost.vue     # 状态机宿主
│   │   └── FilePreviewDialog.vue   # 默认 UI 壳
│   ├── factories/
│   │   └── create-preview-registry.ts
│   ├── infra/
│   │   ├── registry.ts             # 插件注册表
│   │   ├── cache.ts                # LRU + scope.onInvalidate
│   │   ├── abort-group.ts          # AbortController 独占池
│   │   └── resource-validator.ts   # expiresAt + skewMs
│   ├── components/
│   │   └── ErrorBoundary.vue
│   └── renderers/
│       ├── register-builtin.ts
│       ├── CsvRenderer.vue
│       ├── TxtImageRenderer.vue
│       ├── XmlRenderer.vue
│       ├── MarkdownRenderer.vue
│       └── OfficeRenderer.vue
└── package.json
```

每个文件 < 200 行，单一职责。Infra 层可以独立于 Vue 单元测试（Node 环境直接跑）。

### 4.4 预览生命周期时序

```mermaid
sequenceDiagram
  autonumber
  participant Biz as 业务组件
  participant UP as usePreview()
  participant Ctrl as Controller
  participant Reg as Registry
  participant AG as AbortGroup
  participant Cache as Cache
  participant DS as DataSource
  participant Dlg as Dialog + Renderer

  Biz->>UP: open(file)
  UP->>Ctrl: open(file)
  Ctrl->>Reg: resolve(file)
  alt 未命中渲染器
    Ctrl-->>Biz: state = unsupported
  else 命中
    Ctrl->>AG: spawn() 旧 controller 自动 abort
    Ctrl-->>Dlg: state = resolving
    Ctrl->>Cache: get(scope.key:file.id)
    alt 缓存命中 + 未过期
      Cache-->>Ctrl: resource
    else 未命中 / 过期
      Ctrl->>DS: resolve(file, { signal })
      DS-->>Ctrl: resource { url, expiresAt }
      Ctrl->>Cache: set(key, resource)
    end
    Ctrl->>Ctrl: shouldPreview 守卫（大小门禁等）
    alt 守卫拒绝
      Ctrl-->>Dlg: state = unsupported(reason)
    else 放行
      Ctrl-->>Dlg: state = rendering
      Dlg->>Dlg: defineAsyncComponent(loader)
      Dlg-->>Ctrl: emit('ready')
      Ctrl-->>Biz: state = ready
    end
  end

  Note over Biz,Dlg: 关闭 / 切换 / 卸载
  Biz->>UP: close()
  UP->>Ctrl: close()
  Ctrl->>AG: abort()
  AG-->>DS: signal.aborted = true
  AG-->>Dlg: signal.aborted = true
  Ctrl-->>Dlg: state = idle
```

核心状态机：

```
idle ──open──▶ resolving ──resolved──▶ rendering ──ready──▶ ready
  ▲                │                        │                │
  │                └──error/abort──▶ error  └──error──▶ error
  │                                                          │
  │                                                          │
  └───────────────────── close/dispose ─────────────────────┘
                                  │
                                  ▼
                              unsupported（资源无渲染器 / 守卫拒绝）
```

## 五、核心契约设计

类型契约是这套架构最稳定的部分。所有字段 `readonly`，强制不可变。

```typescript
import type { Component } from 'vue';

/** 文件描述符（调用方传入 open()） */
export interface PreviewFile {
  readonly id: string;
  readonly name: string;
  readonly fileType: string;                   // 业务自定义的类型编码
  readonly size?: number;                      // 可选，用于大小门禁
  readonly [extra: string]: unknown;           // 业务扩展字段
}

/** 预览资源（DataSource 返回；禁止 blob 字段） */
export interface PreviewResource {
  readonly url: string;
  readonly mimeType?: string;
  readonly expiresAt?: number;                 // ms since epoch，后端下发
  readonly encoding?: 'utf-8' | 'gbk' | 'auto';
  readonly meta?: Readonly<Record<string, unknown>>;
}

/** 数据源（调用方实现，通过 provide 注入） */
export interface PreviewDataSource {
  resolve(
    file: PreviewFile,
    ctx: { signal: AbortSignal }
  ): Promise<PreviewResource>;
}

/** 作用域（给缓存分租 + 身份失效广播） */
export interface PreviewScope {
  getKey(): string;                            // 通常 `${tenantId}::${workspaceId}`
  onInvalidate(cb: () => void): () => void;
}

/** 渲染器插件 */
export interface PreviewRenderer {
  readonly name: string;
  readonly accepts: readonly string[] | ((file: PreviewFile) => boolean);
  readonly priority?: number;
  readonly loader: () => Promise<{ default: Component }>;
  readonly shouldPreview?: (
    file: PreviewFile,
    resource: PreviewResource
  ) => boolean | string;                       // string 作为"不可预览"理由展示
}

/** 渲染器组件必须接收的 props */
export interface PreviewRendererProps {
  readonly file: PreviewFile;
  readonly resource: PreviewResource;
  readonly signal: AbortSignal;
}

/** 渲染器组件必须声明的 emits */
export type PreviewRendererEmits = {
  (e: 'ready'): void;
  (e: 'error', err: Error): void;
  (e: 'request-close'): void;
};

/** Host 对外暴露的状态机 */
export type PreviewState =
  | { readonly kind: 'idle' }
  | { readonly kind: 'resolving'; readonly file: PreviewFile }
  | { readonly kind: 'rendering'; readonly file: PreviewFile; readonly resource: PreviewResource }
  | { readonly kind: 'ready';     readonly file: PreviewFile; readonly resource: PreviewResource }
  | { readonly kind: 'error';     readonly file: PreviewFile; readonly error: Error }
  | { readonly kind: 'unsupported'; readonly file: PreviewFile; readonly reason?: string };
```

### 5.1 五个设计要点

**要点 1：禁止 `blob` 字段**

如果允许 `PreviewResource.blob: Blob`，大文件会被整份加载进内存，GC 不回收。改成**只走 URL**，渲染器自己决定怎么 fetch（流式、range、虚拟滚动都在渲染器内部完成）。

**要点 2：`shouldPreview` 返回 string 作为拒绝理由**

比 `boolean` 多一种表达："不是不支持，是有条件地拒绝"。例如 Office 渲染器返回 `"文件过大（120MB），请下载后查看"`，UI 直接把这串文案展示给用户，语义比"不支持该文件类型"准确。

**要点 3：signal 必传到渲染器**

渲染器内部 fetch / WebWorker / setTimeout 都要尊重这个 signal，这是全链路 abort 的前提。

**要点 4：`fileType` 不绑扩展名**

后端可能给 `fileType: 'CSV'`、也可能给 `'text/csv'`、甚至自定义编码。`accepts` 支持谓词（函数）可以任意匹配。

**要点 5：`PreviewState` 是 discriminated union**

```typescript
if (state.kind === 'ready') {
  state.file;        // OK
  state.resource;    // OK
}
if (state.kind === 'idle') {
  state.file;        // 编译错误
}
```

TypeScript 会自动收窄字段可见性，UI 层无需手动判空。

## 六、Registry 插件机制

### 6.1 接口设计

```typescript
export interface PreviewRegistry {
  register(renderer: PreviewRenderer): () => void;   // 返回反注册函数
  resolve(file: PreviewFile): PreviewRenderer | null;
  readonly size: number;
}
```

三个方法覆盖所有场景：

- `register` 返回反注册函数（**自带清理**），适合在 `onMounted` 注册 + `onUnmounted` 清理
- `resolve` 返回 `PreviewRenderer | null`，匹配不到直接进入 unsupported 态
- `size` 暴露只读计数，便于调试和单测断言

### 6.2 匹配策略

```typescript
export const createPreviewRegistry = (): PreviewRegistry => {
  const renderers = new Map<string, PreviewRenderer>();

  return {
    register(renderer) {
      if (renderers.has(renderer.name)) {
        throw new Error(`[preview] 渲染器名称冲突: ${renderer.name}`);
      }
      renderers.set(renderer.name, renderer);
      return () => {
        renderers.delete(renderer.name);
      };
    },
    resolve(file) {
      const candidates: PreviewRenderer[] = [];
      for (const r of renderers.values()) {
        const match = typeof r.accepts === 'function'
          ? r.accepts(file)
          : r.accepts.some(t =>
              t.toLowerCase() === file.fileType.toLowerCase() ||
              file.name.toLowerCase().endsWith('.' + t.toLowerCase())
            );
        if (match) candidates.push(r);
      }
      if (candidates.length === 0) return null;
      candidates.sort((a, b) => (b.priority ?? 0) - (a.priority ?? 0));
      return candidates[0];
    },
    get size() { return renderers.size; }
  };
};
```

**三个决策**：

1. **同名注册直接抛错**：避免静默覆盖造成的"幽灵 bug"
2. **优先级大者胜**：业务方可以用更高 priority 覆盖内置渲染器
3. **`accepts` 支持 string[] 或谓词**：string[] 足够简单场景，谓词覆盖复杂匹配（如 `(file) => /\.(mo|modelica)$/i.test(file.name)`）

### 6.3 运行期扩展示例

```typescript
import { inject, onMounted, onUnmounted } from 'vue';
import { PreviewRegistryKey } from '@your-org/file-preview';

const registry = inject(PreviewRegistryKey)!;

onMounted(() => {
  const unreg = registry.register({
    name: 'cad',
    accepts: file => /\.(dwg|dxf)$/i.test(file.name),
    priority: 50,                       // > 内置渲染器默认的 10
    loader: () => import('./CadRenderer.vue')
  });
  onUnmounted(unreg);                   // 业务组件卸载自动清理
});
```

## 七、Controller 状态机

状态机是这套架构的心脏——把四个基建编排成"一次预览"的完整流程。

### 7.1 接口

```typescript
export interface PreviewController {
  readonly state: ComputedRef<PreviewState>;
  open(file: PreviewFile): Promise<void>;
  close(): void;
  markReady(): void;
  markError(err: Error): void;
  readonly currentRenderer: ComputedRef<PreviewRenderer | null>;
  readonly currentSignal: ComputedRef<AbortSignal | null>;
  dispose(): void;
}
```

五个角色：

- `open / close`：业务入口
- `markReady / markError`：由 Host 代渲染器调（渲染器只 emit，Host 转调）
- `dispose`：Host 卸载时调，清理所有副作用

### 7.2 open 的完整流程

```typescript
const open: PreviewController['open'] = async file => {
  // 1. 匹配渲染器
  const renderer = registry.resolve(file);
  if (!renderer) {
    setState({ kind: 'unsupported', file });
    return;
  }

  // 2. 校验数据源
  if (!dataSource) {
    setState({
      kind: 'error',
      file,
      error: new Error('[preview] PreviewDataSource 未注入。')
    });
    return;
  }

  // 3. 发放新 signal（旧 signal 自动 abort）
  const controller = abortGroup.spawn();
  const signal = controller.signal;
  rendererRef.value = renderer;
  signalRef.value = signal;
  setState({ kind: 'resolving', file });

  try {
    // 4. 取资源（走缓存 or 调 DataSource）
    const resource = await fetchResource(file, signal, dataSource);
    if (signal.aborted) return;

    // 5. shouldPreview 守卫
    if (renderer.shouldPreview) {
      const guard = renderer.shouldPreview(file, resource);
      if (guard === false || typeof guard === 'string') {
        setState({
          kind: 'unsupported',
          file,
          reason: typeof guard === 'string' ? guard : undefined
        });
        return;
      }
    }

    // 6. 进入渲染态
    setState({ kind: 'rendering', file, resource });
  } catch (err) {
    if (signal.aborted) return;              // abort 不算错
    const e = err instanceof Error ? err : new Error(String(err));
    setState({ kind: 'error', file, error: e });
  }
};
```

六步都有明确职责，任何一步失败都有对应的状态终点。

### 7.3 两条"abort 分支 early return"规则

```typescript
if (signal.aborted) return;   // 在 await 之后，在 setState 之前
```

这行代码在 `open` 里出现两次：

- 成功分支：如果等待 DataSource 期间被 abort，拿到的 resource 不要再 setState
- 失败分支：如果抛的是 AbortError，不要设置 `error` 态

**遵守这两条，整个状态机就不会被幽灵请求污染**。违反任一条就会出现"关闭弹窗后 UI 闪过一个错误状态"。

### 7.4 fetchResource 的四步

```typescript
const fetchResource = async (file, signal, source): Promise<PreviewResource> => {
  const cached = cache.get(file.id);
  if (cached && !validator.isExpired(cached)) {
    return cached;                            // 1. 命中且有效
  }
  if (cached) cache.delete(file.id);          // 2. 命中但过期 → 删
  const resource = await source.resolve(file, { signal });
  cache.set(file.id, resource);               // 3. 新值写入
  return resource;                            // 4. 返回
};
```

这个函数把"读缓存 / 过期重取 / 写缓存"三个动作收敛在一起，`open` 只需要调用一次就能拿到新鲜资源。

## 八、基建层四件套

### 8.1 Registry（见第六章）

### 8.2 Scope-aware Cache

```typescript
export const createPreviewCache = (
  scope: PreviewScope,
  opts: PreviewCacheOptions = {}
): PreviewCache => {
  const limit = opts.limit && opts.limit > 0 ? opts.limit : 20;
  const store = new Map<string, PreviewResource>();

  const buildKey = (fileId: string) => `${scope.getKey()}:${fileId}`;
  const unsubscribe = scope.onInvalidate(() => store.clear());

  const touch = (key: string, value: PreviewResource) => {
    store.delete(key);
    store.set(key, value);                    // LRU：把 key 移到 Map 尾部
  };

  return {
    get(fileId) {
      const key = buildKey(fileId);
      const v = store.get(key);
      if (v) touch(key, v);                   // 访问也算一次"使用"
      return v;
    },
    set(fileId, resource) {
      const key = buildKey(fileId);
      touch(key, resource);
      while (store.size > limit) {
        const first = store.keys().next();
        if (first.done) break;
        store.delete(first.value);            // 淘汰最老的
      }
    },
    delete(fileId) { store.delete(buildKey(fileId)); },
    clear() { store.clear(); },
    dispose() {
      unsubscribe();                          // 取消订阅，防止泄漏
      store.clear();
    },
    get size() { return store.size; }
  };
};
```

四个设计决策：

1. **原生 Map 充当 LRU**：Map 保留插入顺序 → 头部即"最老"，尾部即"最新"
2. **key 拼接 scope**：身份维度内生到 key 里，scope 变了新 key 不会命中旧 entry（被动防护）
3. **onInvalidate 清空**：scope 变化时主动清（主动防护）
4. **dispose 取消订阅**：Host 卸载后避免 scope 持有野引用

被动 + 主动 + dispose 三重保险。

### 8.3 ResourceValidator

```typescript
export const createResourceValidator = (
  opts: ResourceValidatorOptions = {}
): ResourceValidator => {
  const skew = opts.skewMs ?? 30_000;
  return {
    isExpired(resource) {
      if (resource.expiresAt === undefined) return false;
      return resource.expiresAt - Date.now() < skew;
    }
  };
};
```

三条核心决策：

1. **依赖后端下发的 `expiresAt`**：而非前端 TTL 猜测
2. **提供 `skewMs` 抖动边界**：默认 30s 提前判定，避免临界态 403
3. **`expiresAt === undefined` 视为永不过期**：兼容后端没接过期字段的场景

### 8.4 AbortGroup

```typescript
export const createAbortGroup = (): AbortGroup => {
  let current: AbortController | null = null;

  const safeAbort = (c: AbortController | null) => {
    if (!c || c.signal.aborted) return;
    c.abort();
  };

  return {
    spawn() {
      safeAbort(current);                     // 旧的自动 abort
      current = new AbortController();
      return current;
    },
    abort() { safeAbort(current); },
    get isAborted() { return current?.signal.aborted ?? false; }
  };
};
```

关键语义：**独占**。同时最多有一个"活的" controller。每次 `spawn` 自动 abort 上一个。

这一行代码直接解决了"用户快速切换文件"场景：前一次 fetch 还没回来，新一次 open 把它 abort 掉，结果不会污染 state。

## 九、Host + Dialog 外壳层

### 9.1 Host：状态机宿主

```vue
<!-- FilePreviewHost.vue -->
<template>
  <slot
    :state="controller.state.value"
    :open="controller.open"
    :close="controller.close"
  >
    <FilePreviewDialog />
  </slot>
</template>

<script setup lang="ts">
import { inject, onBeforeUnmount, provide } from 'vue';
import {
  PreviewControllerKey,
  PreviewDataSourceKey,
  PreviewRegistryKey,
  PreviewScopeKey
} from '../keys';
import { createPreviewController } from '../controller/controller';
import FilePreviewDialog from './FilePreviewDialog.vue';

const registry = inject(PreviewRegistryKey, null);
const dataSource = inject(PreviewDataSourceKey, null);
const scope = inject(PreviewScopeKey, null);

if (!registry) throw new Error('[preview] 缺少 PreviewRegistry');
if (!scope)    throw new Error('[preview] 缺少 PreviewScope');
// dataSource 允许为 null（有些 Host 在 shell 层预挂载，open 时才有业务数据源）

const controller = createPreviewController({ registry, dataSource, scope });

provide(PreviewControllerKey, controller);

onBeforeUnmount(() => {
  controller.dispose();                       // 自动清理：abort + 取消订阅 + 清缓存
});
</script>
```

三个设计决策：

1. **作用域插槽**：把 `{ state, open, close }` 暴露给父组件，方便自定义 UI（而不是只能用默认 Dialog）
2. **默认 fallback 渲染 `<FilePreviewDialog />`**：不写 slot 时也能直接用
3. **`onBeforeUnmount` 调 `dispose`**：组件级生命周期 = controller 生命周期

### 9.2 Dialog：默认 UI 壳

```vue
<template>
  <el-dialog
    v-model="visible"
    fullscreen
    :show-close="false"
    :close-on-click-modal="false"
    :destroy-on-close="true"
    @closed="onClosed"
  >
    <div class="body">
      <template v-if="state.kind === 'resolving'">
        <div>加载中…</div>
      </template>

      <template v-else-if="state.kind === 'rendering' || state.kind === 'ready'">
        <PreviewErrorBoundary v-if="signal && renderer" @error="onRendererError">
          <component
            :is="resolvedRenderer"
            :file="state.file"
            :resource="state.resource"
            :signal="signal"
            @ready="onRendererReady"
            @error="onRendererError"
            @request-close="onCancel"
          />
        </PreviewErrorBoundary>
      </template>

      <template v-else-if="state.kind === 'error'">
        预览失败：{{ state.error.message }}
      </template>

      <template v-else-if="state.kind === 'unsupported'">
        {{ state.reason ?? '暂不支持该文件类型预览，请下载后查看。' }}
      </template>
    </div>
  </el-dialog>
</template>
```

几个关键点：

- **状态驱动 UI**：没有 `if (loading) ... else if (error) ...` 散乱判断，只按 `state.kind` 分支
- **渲染器 lazy load**：`defineAsyncComponent(renderer.loader)`，不进主包
- **PreviewErrorBoundary 兜底**：渲染器 throw 也不会白屏
- **`destroy-on-close`**：关闭即销毁渲染器实例，释放内存

### 9.3 usePreview：业务入口

```typescript
export const usePreview = (): UsePreviewApi => {
  const controller = inject(PreviewControllerKey, null);
  if (!controller) {
    return {
      state: computed(() => IDLE),
      async open() {
        warnOnce('[preview] usePreview() 调用时未检测到 <FilePreviewHost>');
      },
      close() { /* no-op */ }
    };
  }
  return {
    state: controller.state,
    open: controller.open,
    close: controller.close
  };
};
```

设计亮点：**Host 缺失时返回 no-op + warnOnce**。业务组件调 `usePreview()` 不会因为上层忘挂 Host 就崩溃，只是打一条 warn。

## 十、集成模式：Shell vs 子应用

### 10.1 为什么需要两种模式

核心约束：**Vue 的 `provide / inject` 不跨 micro-app 边界**。

`provide` 实际上是在当前 Vue 应用实例的 `appContext.provides` 对象上写 key。子应用是独立的 Vue 实例，有自己的 `appContext`，完全不知道 Shell 的 provides。

所以每个子应用必须**完整装配一次**：

```
Shell:                               子应用 A / B / C:
┌───────────────┐                    ┌───────────────┐
│ Registry      │                    │ Registry      │
│ Scope         │                    │ Scope         │
│ (no DS)       │                    │ DataSource A  │  ← 业务特定
│ Host (可选)    │                    │ Host          │
└───────────────┘                    └───────────────┘
```

### 10.2 Shell 装配

Shell 装配的典型场景是"全局搜索点击附件直接预览"——这个入口在 Shell 容器里，不在子应用路由树中。

```typescript
export function setupFilePreview(app: App): void {
  const registry = createPreviewRegistry();
  registerBuiltinRenderers(registry);
  const scope = createShellScope();           // 读 Shell 自己的 store
  app.provide(PreviewRegistryKey, registry);
  app.provide(PreviewScopeKey, scope);
  // 注意：Shell 不 provide DataSource —— 那是业务子应用的职责
}
```

Shell 的 Scope 实现会 watch 租户 / 工作空间 store + 登出事件：

```typescript
export function createShellScope(): PreviewScope {
  const userStore = useUserStore();
  const wsStore = useWorkspaceStore();
  const listeners = new Set<() => void>();
  const invalidate = () => listeners.forEach(cb => cb());

  watch(() => userStore.tenantId, invalidate);
  watch(() => wsStore.currentId, invalidate);
  authEventBus.on('logout', invalidate);

  return {
    getKey: () => `${userStore.tenantId}::${wsStore.currentId}`,
    onInvalidate(cb) {
      listeners.add(cb);
      return () => listeners.delete(cb);
    }
  };
}
```

三个失效源：tenantId / workspaceId / logout。

### 10.3 子应用装配

子应用装配要完整三件套（Registry + Scope + DataSource）：

```typescript
export function setupFilePreview(app: App): void {
  const registry = createPreviewRegistry({ renderers: builtinRenderers });
  const scope = createSubAppScope();          // 读 window.$YS（Shell 只读暴露）
  const dataSource = createDataSource();      // 业务实现

  app.provide(PreviewRegistryKey, registry);
  app.provide(PreviewScopeKey, scope);
  app.provide(PreviewDataSourceKey, dataSource);
}
```

子应用的 Scope 可以简化——子应用生命周期和工作空间一致（切换 workspace 会卸载整个子应用），所以 `onInvalidate` 可以返回 noop：

```typescript
export function createSubAppScope(): PreviewScope {
  return {
    getKey() {
      const ctx = (window as any).$YS ?? {};
      return `${ctx.tenantId ?? ''}::${ctx.currentWorkspace?.id ?? ''}`;
    },
    onInvalidate() { return () => undefined; }
  };
}
```

### 10.4 DataSource 实现示例

```typescript
export function createDataSource(): PreviewDataSource {
  return {
    async resolve(file, { signal }) {
      if (signal.aborted) throw new DOMException('aborted', 'AbortError');
      const resp = await http.post('/files/preview-url', { id: file.id }, { signal });
      if (signal.aborted) throw new DOMException('aborted', 'AbortError');
      if (resp.code !== 200 || !resp.data?.url) {
        throw new Error(resp.message ?? '获取预览地址失败');
      }
      return {
        url: resp.data.url,
        expiresAt: resp.data.expiresAt        // 后端下发
      };
    }
  };
}
```

三条实现细节：

1. **abort 前后各检查一次**：网络请求开始前、返回后都检查 signal，提前退出
2. **token 刷新由 http 拦截器透明处理**：DataSource 不管 401
3. **返回 expiresAt 原样透传**：后端决定、前端不猜

### 10.5 子应用 App.vue 挂载

```vue
<template>
  <FilePreviewHost v-slot="{ open }">
    <router-view />
    <FilePreviewEventsBridge :open="open" />  <!-- 可选：兼容旧事件 -->
    <FilePreviewDialog />
  </FilePreviewHost>
</template>
```

一个 Host 包住 `router-view`，所有子路由共享这个 Host。

## 十一、关键设计决策与权衡

### 11.1 决策清单

| # | 决策 | 选择 | 备选 | 原因 |
|---|------|------|------|------|
| D1 | 缓存过期策略 | 后端 `expiresAt` + skewMs | 前端 TTL | TTL 依赖本地时钟，时钟漂移后可能拿到无效 URL |
| D2 | 资源字段是否支持 blob | 禁止 | 允许 opt-in | 大文件驻留内存风险大于收益 |
| D3 | 渲染器匹配策略 | accepts string[] + 谓词 | MIME type 精确匹配 | 后端 fileType 编码不统一 |
| D4 | 同名渲染器注册 | 直接抛错 | 静默覆盖 | 避免"幽灵覆盖"难调试 |
| D5 | Scope 构造方 | Shell / 子应用各自构造 | 预览包内置 | Scope 依赖业务 store，预览包不该耦合 |
| D6 | provide/inject 还是全局单例 | provide/inject | 全局单例 | 微前端沙箱下单例泄漏更危险 |
| D7 | Dialog 是否内置 | 内置 + 可替换 | 只给 Host | 80% 用户直接用默认，20% 用 slot 自定义 |
| D8 | 渲染器加载方式 | 每个渲染器 defineAsyncComponent | 主包内置 | 避免 Office 库让主包暴涨 |
| D9 | abort 异常处理 | 静默吞掉，不设 error 态 | 进 error 态 | abort 是用户主动行为，不是错误 |
| D10 | Host dispose 触发 | onBeforeUnmount 自动 | 业务方手动调 | 降低误用成本 |

### 11.2 为什么不用全局单例

最初考虑过"整个 window 一个预览实例"的方案，优点是子应用都不用装配。但有四个致命缺陷：

1. **微前端沙箱**：micro-app 卸载时可能不清理全局，下次启动带脏数据
2. **多租户隔离**：全局单例意味着所有租户共享一份 cache，scope 隔离失效
3. **HMR 友好性**：热更新时全局单例不会重置，dev 体验差
4. **单测困难**：全局状态跨测试用例泄漏

`provide/inject` 跟 Vue 应用实例绑定，应用卸载就自动清理，是更"干净"的选择——代价是子应用必须各自装配一次。这个代价我们认为值得。

### 11.3 为什么 scope 要由外部构造

Scope 的 `getKey` 依赖业务 store（租户、工作空间）。如果预览包自己构造 scope，它就必须 import 业务 store → 包耦合爆炸。

反过来让外部构造：预览包只定义 `PreviewScope` 接口，Shell / 子应用各自实现。预览包**零业务依赖**。

## 十二、踩坑实录

### 12.1 Vite 库模式下动态 CSS 导入变空 shim

**现象**：Office 渲染器开发时可以跑，lib 构建后预览空白，Network 报 404 加载一个空 JS chunk。

**原因**：写法是

```typescript
const OfficeX = defineAsyncComponent(async () => {
  await import('third-party/lib/style.css');   // ← 动态 CSS 导入
  return import('third-party/lib/component.mjs');
});
```

Vite 的 lib 模式对**动态 `import('*.css')`** 的处理是：产出一个空的 shim JS chunk，然后把 CSS 内容丢到其他地方。这个 shim chunk 在 dev 里找不到真实文件会 404。

**修复**：改成静态 top-level 导入，让 Vite 正常把 CSS 合并进主 `style.css`：

```typescript
import 'third-party/lib/style.css';            // ← 静态顶层

const OfficeX = defineAsyncComponent(
  () => import('third-party/lib/component.mjs')
);
```

代价：消费方必须显式 `import '@your-org/file-preview/style.css'`（因为现在 CSS 跟 JS 完全分离）。

### 12.2 Element Plus Dialog fullscreen + teleport + scoped 样式

**现象**：弹窗样式在 Component 内调整好了，一上线发现完全没生效。

**原因**：`el-dialog` 默认 `append-to-body`，Vue SFC scoped 样式基于 `data-v-xxx` 属性选择器，但 dialog 被 teleport 到 body 后，它的 DOM 里没有 `data-v-xxx`（或者祖先不在当前组件作用域）。

**修复**：样式分两段写

```vue
<style>
/* 全局样式：控制 fullscreen 下的 el-dialog 内部布局 */
.my-preview-dialog > .el-dialog__header { ... }
.my-preview-dialog > .el-dialog__body { ... }
</style>

<style scoped>
/* scoped：只作用于弹窗内容里的子组件 */
.my-preview-dialog__header { ... }
</style>
```

全局选择器管 "`.my-preview-dialog` 这个类名下的第三方结构"，scoped 管"自己 render 的节点"。

### 12.3 关闭弹窗后 "Cannot set reactive property on undefined"

**现象**：dev 控制台红字，用户关闭弹窗后后到的请求污染 state。

**原因**：fetch 返回后没检查 `signal.aborted` 就 setState。

**修复**：见第 7.3 节，两条 early return 规则。

### 12.4 签名 URL 临界态 403

**现象**：偶发 403，只在文件预览刚打开 1 秒内触发。

**原因**：URL 离过期只剩几秒，缓存命中时 `isExpired` 判为 false，但用户 fetch 时已经过期。

**修复**：`ResourceValidator.skewMs = 30_000`，提前 30 秒认定过期，触发重签。

### 12.5 场景：用户疯狂点列表切文件

**现象**：Network 面板一堆 pending 请求。

**原因**：没启用 AbortGroup 独占语义。

**修复**：每次 `open` 调用 `abortGroup.spawn()`，自动 abort 上一次的 controller。

## 十三、常见问题 FAQ

**Q1：为什么每个子应用都要重复装配？不能共享一份？**
A：Vue 的 `provide / inject` 是 Vue 应用实例作用域的，不跨 micro-app 边界。子应用是独立 Vue 实例，必须各自 `provide`。这是微前端沙箱的代价。

**Q2：渲染器必须 emit 'ready' 吗？**
A：是。Host 依靠 'ready' 从 `rendering` 跃迁到 `ready`，隐藏加载态。漏 emit 会导致 loading 一直转。

**Q3：为什么禁止 blob 字段？**
A：大文件 blob 驻留内存且 GC 不回收。如果业务真的有本地 blob，让 DataSource 自己 `URL.createObjectURL` 转 URL 并在组件卸载时 revoke。

**Q4：用户能感知缓存命中吗？**
A：应当不能。Dialog `destroy-on-close`，缓存只是让 DataSource.resolve 省掉一次网络往返，UI 流程完全一样。

**Q5：新增文件格式需要改核心代码吗？**
A：不需要。`registry.register({ name, accepts, loader })` 即可。业务代码里注册 + 在 onUnmounted 反注册。

**Q6：能替换默认 Dialog 吗？**
A：能。`<FilePreviewHost v-slot="{ state, open, close }">` 拿到作用域插槽变量，自己渲染任意 UI。默认 Dialog 只是不写 slot 时的兜底。

**Q7：SSR 能用吗？**
A：v1 不支持。渲染器大量依赖 `window` / `document` / `URL.createObjectURL`。如果要做 SSR，需要给每个渲染器加 `import.meta.env.SSR` 分支。

## 十四、最佳实践 Checklist

### 14.1 设计期

- [ ] 契约（`types.ts`）所有字段 `readonly`
- [ ] 状态机用 discriminated union（`kind` 字段）
- [ ] 渲染器的 `accepts` 同时支持 string[] 和谓词
- [ ] 渲染器返回的组件通过 `defineAsyncComponent` 懒加载
- [ ] DataSource 允许注入（便于单测 mock）

### 14.2 实现期

- [ ] 缓存 key 编码 scope 身份
- [ ] 缓存订阅 `scope.onInvalidate`
- [ ] 验证器用 `expiresAt + skewMs`，不用 TTL
- [ ] AbortGroup 独占语义（spawn 自动 abort 旧的）
- [ ] 每个 await 后检查 `signal.aborted` → early return
- [ ] Host `onBeforeUnmount` 调 `dispose`
- [ ] 同名渲染器注册直接抛错
- [ ] shouldPreview 返回 string 作为拒绝理由

### 14.3 集成期

- [ ] Shell 和子应用各自装配（不共享）
- [ ] Shell 的 Scope watch 租户 / 工作空间 / 登出
- [ ] 子应用的 Scope 读 Shell 只读暴露的上下文
- [ ] DataSource 尊重 signal，前后各检查一次
- [ ] Host 放在 App.vue 顶层，一个子应用一个
- [ ] 样式显式 import（如果采用静态 CSS 合并策略）

## 十五、附录

### 15.1 完整类型契约索引

```typescript
export interface PreviewFile { /* ... */ }
export interface PreviewResource { /* ... */ }
export interface PreviewDataSource { /* ... */ }
export interface PreviewScope { /* ... */ }
export interface PreviewRenderer { /* ... */ }
export interface PreviewRendererProps { /* ... */ }
export type PreviewRendererEmits = /* ... */;
export type PreviewState = /* discriminated union */;
export interface PreviewRegistry { /* ... */ }
export interface PreviewCache { /* ... */ }
export interface ResourceValidator { /* ... */ }
export interface AbortGroup { /* ... */ }
export interface PreviewController { /* ... */ }
export interface UsePreviewApi { /* ... */ }
```

### 15.2 Public API Surface

| 类别 | 导出 |
|---|---|
| 组件 | `FilePreviewHost`, `FilePreviewDialog`, `PreviewErrorBoundary` |
| Composable | `usePreview` |
| 工厂 | `createPreviewRegistry`, `createPreviewController`, `createPreviewCache`, `createResourceValidator`, `createAbortGroup` |
| 内置渲染器 | `csvRenderer`, `txtImageRenderer`, `xmlRenderer`, `markdownRenderer`, `officeRenderer`, `builtinRenderers`, `registerBuiltinRenderers`, `createOfficeRenderer` |
| InjectionKey | `PreviewRegistryKey`, `PreviewScopeKey`, `PreviewDataSourceKey`, `PreviewControllerKey` |
| 类型 | 全部 interface / type |

### 15.3 默认配置建议值

| 参数 | 默认 | 建议区间 | 说明 |
|---|---|---|---|
| `cacheOptions.limit` | 20 | 10-50 | 预览资源数量有限，不必过大 |
| `validatorOptions.skewMs` | 30_000 | 10_000-60_000 | 抗时钟抖动的安全带 |
| Office 渲染器 `maxSize` | 50 MB | 20-200 MB | 取决于目标浏览器内存 |
| 业务渲染器 `priority` | ≥ 50 | 覆盖内置用 | 内置默认 10-20 |

### 15.4 分层对应的单测边界

| 层 | 单测环境 | 重点 |
|---|---|---|
| Contract（types） | 类型测试 | 类型契约的稳定性 |
| Infra（4 件套） | Node / vitest | 纯函数式，无需 DOM |
| Controller | Node + 模拟 Scope/DataSource | 状态机跃迁 |
| Composable / Host | jsdom + @vue/test-utils | provide/inject + 生命周期 |
| Renderer | jsdom + mock fetch | emit ready/error |

### 15.5 架构演进脉络

```
V0: 散落各处的 4 个 Dialog  ─→  积累 9 宗债
         │
         ▼
V1: 类型契约冻结 + Registry 插件机制
         │
         ▼
V2: 基建四件套（Registry/Cache/Abort/Validator）
         │
         ▼
V3: Controller 状态机 + Host/Dialog 外壳
         │
         ▼
V4: Shell + 子应用双侧集成模式
         │
         ▼
V5（规划）: 水印 / 打印控制 / 缩略图 / SSR
```

### 15.6 延伸阅读方向

- 微前端沙箱与 Vue 应用实例隔离机制
- Vue 3 `defineAsyncComponent` + Suspense 的加载态模型
- AbortController 在浏览器 fetch / XHR / 自定义异步任务中的传递
- 签名 URL 的过期语义（AWS S3 Presigned URL / OSS STS）
- LRU 缓存的 Map 实现与 O(1) 复杂度证明

---

**这套架构的精髓**：把"一个预览弹窗"拆成五层，每层职责单一、契约稳定、可独立单测；跨子应用通过 `provide/inject` 而非全局单例解耦；缓存靠 `scope + expiresAt` 双维度隔离；生命周期靠 `AbortGroup + dispose` 兜底。九宗设计债一次性清零，后续扩展（新格式、新租户、新集成方）都只需要改插件，不改核心。
