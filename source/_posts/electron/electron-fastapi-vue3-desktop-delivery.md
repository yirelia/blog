---
title: Electron + Vue3 + Python FastAPI 桌面端交付全方案：动态端口、启动门与打包
date: 2026-07-22 14:40:16
tags: [Electron, FastAPI, Vue3, PyInstaller, 桌面应用, 端口分配]
category: Electron
---

一个工控上位机系统要交付给客户：算法在 Python（numpy/scipy/ctypes 调 C DLL），界面要 Vue3，最终得是一个双击就能跑的 Windows 安装包，客户内网、无外网、没有 Python 环境、可能连管理员权限都没有。

这类"前端 + 后端 + 桌面壳"三体结构的交付，真正难的从来不是写业务代码，而是这几件事：

- 后端端口写死会撞车，客户机上 8765 可能被别的软件占着 —— 怎么拿到一个**保证空闲**的端口，并且让前端知道它是哪个？
- Electron 窗口开出来的瞬间后端还没起来，用户点一下就是一片报错 —— 怎么做**启动门**？
- 开发模式走 Vite proxy、生产模式走 `file://` + 绝对地址，前端代码怎么**只写一套**？
- Python 依赖怎么塞进安装包，PyInstaller 冻结后进程池为什么会疯狂自我复制？
- 应用退出时 Python 子进程怎么保证不变成僵尸，下次启动怎么办？

本文以一个项目完整源码为样本，把这套交付方案从主进程启动时序讲到 NSIS 安装包，逐行分析关键实现，包含可直接复用的最小完整 Demo。

---

## 一、整体架构：三个进程，一条主线

先把进程关系摆清楚，后面所有设计都是从这张图推导出来的。

```
┌──────────────────────────────────────────────────────────┐
│  Electron 主进程 (Node.js)                                │
│                                                          │
│  1. 探测空闲端口  ──────────────┐                          │
│  2. 写入 process.env           │                          │
│  3. 创建 BrowserWindow         │                          │
│  4. spawn Python 子进程 ───────┼──────────┐               │
│  5. 轮询 /health 直到 200      │          │               │
│  6. 推 boot:status 给渲染进程  │          │               │
└────────────┬───────────────────┼──────────┼───────────────┘
             │ preload           │          │ stdio pipe
             │ contextBridge     │          ▼
             ▼                   │   ┌────────────────────┐
   ┌────────────────────┐        │   │ Python 子进程       │
   │ 渲染进程 (Chromium) │        │   │ uvicorn + FastAPI  │
   │ Vue3 + Vue Router  │        └──▶│ 127.0.0.1:<port>   │
   │ window.iControl    │  HTTP/WS   │ ctypes → C DLL     │
   │  .apiBase          │◀──────────▶│                    │
   │  .wsBase           │            └────────────────────┘
   │  .boot.*           │
   └────────────────────┘
```

三条关键信息流：

| 流向 | 载体 | 内容 |
|---|---|---|
| 主进程 → Python | `spawn` 命令行参数 + 环境变量 | `--host 127.0.0.1 --port <port>`、`PYTHONIOENCODING`、DLL 模式 |
| 主进程 → 渲染进程 | preload `contextBridge` + IPC | 后端地址、启动进度、后端崩溃事件 |
| 渲染进程 → Python | HTTP / WebSocket | 业务请求，**不经过主进程** |

注意最后一条：渲染进程直连 uvicorn，主进程不做请求代理。这是刻意的选择 —— 走 IPC 转发会让所有 HTTP 语义（流式、超时、WebSocket）都要重新实现一遍，收益为零。主进程只做三件事：分配端口、管生命周期、报启动状态。

---

## 二、动态端口：为什么不能写死，以及怎么拿

### 2.1 写死端口的三种死法

写死 `8765` 在开发机上没问题，交付到客户机上有三种典型翻车：

1. **端口已被占用**：某个本地软件、某个 Java 服务、某个上次没退干净的自己。uvicorn 启动即 `OSError: [WinError 10048]`，进程秒退，前端一片 `ECONNREFUSED`。
2. **多开**：用户装了两个版本，或者双击了两次图标。第二个实例抢不到端口。
3. **最阴的一种：僵尸进程冒名应答**。上次退出时 Python 没杀干净，还监听在 8765。新实例 spawn 失败，但健康检查 `GET /health` 却返回 200 —— 因为回答的是那个旧进程。界面正常进入，业务全是错的，用的还是上一次的数据库连接和板卡句柄。

第三种最值得警惕，它会把"启动失败"伪装成"启动成功"。后面 2.4 节专门处理它。

### 2.2 拿空闲端口的标准姿势：listen(0)

操作系统本身就提供了"给我一个空闲端口"的原语：绑定端口 0，内核从临时端口范围（Windows 默认 49152–65535）里挑一个当前未被占用的分配给你。

Node.js 里对应 `net.createServer().listen(0)`：

```typescript
// electron/python-process.ts
import { createServer } from 'node:net'

/** 探测一个本机空闲端口（让 OS 随机分配，再读端口号）。 */
async function findFreePort(): Promise<number> {
  return new Promise((resolveP, rejectP) => {
    const srv = createServer()
    srv.unref()                       // 不阻止事件循环退出
    srv.on('error', rejectP)
    srv.listen(0, '127.0.0.1', () => {
      const addr = srv.address()
      if (addr && typeof addr === 'object') {
        const port = addr.port         // ← 内核分配的实际端口
        srv.close(() => resolveP(port))// 立刻释放，让 Python 去绑
      } else {
        rejectP(new Error('无法获取端口'))
      }
    })
  })
}
```

四个细节值得说：

**`listen(0, '127.0.0.1')` 而不是 `listen(0)`。** 只绑回环地址。绑 `0.0.0.0` 会让 Windows 防火墙弹窗询问"是否允许此应用访问网络"，客户看到这个弹窗会打电话给你。上位机只服务本机，回环足够。

**`srv.unref()`。** 探测用的 server 不应该让 Node 事件循环因为它而保持存活。虽然马上就 close 了，但异常路径下 unref 能兜底。

**`srv.address()` 的类型收窄。** Node 类型定义里 `address()` 返回 `AddressInfo | string | null`，字符串的情况是 Unix domain socket。TypeScript 下必须显式判断，不能直接 `.port`。

**close 之后才 resolve。** 如果在 `close` 的回调之前就把端口号交出去，调用方可能在 socket 真正释放前就让 Python 去绑，概率性地撞上 `EADDRINUSE`。

### 2.3 TOCTOU 窗口：这是可接受的

`findFreePort` 有一个理论缺陷：从我们 close 到 Python bind 之间存在一个时间窗口，另一个进程可能抢走这个端口。这是经典的 TOCTOU（Time-Of-Check-To-Time-Of-Use）竞态。

工程上有三种处理：

| 方案 | 做法 | 代价 |
|---|---|---|
| 忽略 | 直接 close 再交给子进程 | 窗口期约微秒级，本机单用户场景概率极低 |
| 传 socket | 父进程持有 socket，通过 fd 继承传给子进程 | Windows 上 Node → Python 的 fd 继承极其麻烦，uvicorn 需要 `--fd` 支持 |
| 子进程自选 | Python 自己 `listen(0)` 后把端口打印到 stdout，父进程解析 | 彻底消除窗口，但父进程要解析 stdout、要处理"打印前就崩了"的情况 |

本项目选第一种，并在代码里明确标注：

```typescript
/**
 * ponytail: close 到 Python bind 之间有微秒级窗口，本机单用户场景可接受。
 */
```

如果你的场景是服务器上多租户跑很多实例，选第三种。**子进程自选端口 + stdout 回传**是最健壮的，代价是父进程要写一个带超时的行解析器：

```typescript
// 方案三的骨架（本项目未采用，供参考）
function waitForPortLine(proc: ChildProcess, timeoutMs: number): Promise<number> {
  return new Promise((res, rej) => {
    const timer = setTimeout(() => rej(new Error('未在超时内输出端口')), timeoutMs)
    let buf = ''
    proc.stdout!.on('data', (c) => {
      buf += String(c)
      const m = buf.match(/ICONTROL_PORT=(\d+)/)
      if (m) {
        clearTimeout(timer)
        res(Number(m[1]))
      }
    })
  })
}
```

对应 Python 侧在 uvicorn 启动前 `print(f"ICONTROL_PORT={sock.getsockname()[1]}", flush=True)`。`flush=True` 不能省，否则管道缓冲会让父进程一直等不到。

### 2.4 开发模式为什么反而要固定端口

生产用动态端口，开发模式却固定 8765：

```typescript
export const DEV_PORT = Number(process.env.ICONTROL_DEV_PORT) || 8765

export async function resolvePort(): Promise<number> {
  return isDev ? DEV_PORT : findFreePort()
}
```

原因是 **Vite proxy 的配置是静态的**。`vite.config.ts` 在 Vite 启动时读一次，此时 Electron 还没启动、端口还没分配：

```typescript
// vite.config.ts
const DEV_API_PORT = process.env.ICONTROL_DEV_PORT || '8765'

export default defineConfig({
  server: {
    port: 5173,
    strictPort: true,
    proxy: {
      '/api': {
        target: `http://127.0.0.1:${DEV_API_PORT}`,
        changeOrigin: true,
        rewrite: (path) => path.replace(/^\/api/, ''),
      },
      '/ws': {
        target: `ws://127.0.0.1:${DEV_API_PORT}`,
        ws: true,
      },
    },
  },
})
```

要让 Vite proxy 指向动态端口，得用 `configureServer` 插件在运行时改 proxy target，或者用一个中间转发层。为了开发体验去引入这层复杂度不划算 —— 开发机是自己的，端口冲突自己能解决。

留了一个逃生口：`ICONTROL_DEV_PORT=8766 npm run dev`，两边读同一个环境变量，改一处两边同步。

**开发模式固定端口的代价，就是 2.1 节说的第三种死法。** 所以必须加前置检测。

### 2.5 端口占用前置检测：用 listen 试探，不用 connect

```typescript
/**
 * 端口是否可绑定。
 *
 * 用 listen 试探而非 connect 探测：connect 成功只说明「有人在听」，
 * listen 才直接回答我们真正关心的问题 ——「Python 待会儿能不能绑上」。
 */
export async function isPortFree(port: number): Promise<boolean> {
  return new Promise((resolveP) => {
    const srv = createServer()
    srv.once('error', () => resolveP(false))
    srv.once('listening', () => srv.close(() => resolveP(true)))
    srv.listen(port, '127.0.0.1')
  })
}
```

网上大量教程用 `net.connect(port)` 探测端口占用：连上了说明被占，连不上说明空闲。这个逻辑在本场景下是**错的**，或者说答非所问。

我们要回答的问题不是"这个端口上有没有服务"，而是"我的子进程待会儿能不能 bind 成功"。这两者不等价：

- 端口被绑在 `0.0.0.0`，你 connect `127.0.0.1` 能连上，但你要绑 `127.0.0.1` 也确实会失败 —— 这种情况两种方法结论一致。
- 端口处于 `TIME_WAIT`：connect 失败（没人在 accept），但不带 `SO_REUSEADDR` 的 bind 也会失败 —— 结论不一致，connect 法误判为空闲。
- 端口被绑在另一个网卡地址上：connect `127.0.0.1` 失败，bind `127.0.0.1` 成功 —— 结论一致但推理过程是错的。

**直接用你将来要用的方式去试探**，这是最不容易出错的原则。

在 `launchBackend` 入口处强制检测：

```typescript
export async function launchBackend(port: number, onProgress?: (p: BootProgress) => void) {
  // 端口占用前置检测：dev 固定 8765 时，被上次没杀干净的后端占着会导致
  // 健康检查被那个僵尸进程冒名应答成 200 —— 这正是「界面已起、后端离线」的根因。
  if (!(await isPortFree(port))) {
    throw new Error(
      isDev
        ? `端口 ${port} 已被占用。开发模式固定使用该端口，请先结束占用它的进程后重试。\n` +
          `PowerShell 查占用进程：Get-NetTCPConnection -LocalPort ${port} | Select-Object OwningProcess`
        : `端口 ${port} 已被占用，无法启动后端服务。`,
    )
  }
  // ... spawn
}
```

错误信息里直接给出排查命令。开发者看到 `端口 8765 已被占用` 之后的第一反应就是"怎么查谁占的"，把答案写进错误信息里能省掉一次搜索。

这段逻辑值得写测试 —— 它一旦被删掉，退回的是一个极难定位的 bug：

```typescript
// tests/features/boot-startup.spec.ts
describe('launchBackend 端口占用前置检测', () => {
  it('端口被占用时立即抛错，不进入 spawn / 健康检查', async () => {
    const port = await occupyEphemeral()
    const onProgress = vi.fn()
    await expect(launchBackend(port, onProgress)).rejects.toThrow(/已被占用/)
    // 一旦这里被调用，说明前置检测没拦住，健康检查就可能被僵尸进程冒名应答
    expect(onProgress).not.toHaveBeenCalled()
  })
})
```

测试里占端口用 `listen(0)` 拿临时端口，**不要用固定的 8765** —— 开发机上它经常真的被自己的 dev server 占着，会导致测试假通过。

---

## 三、地址注入：端口必须先于开窗确定

拿到端口只是第一步，前端得知道它。

### 3.1 注入链路

```
resolvePort()
  ↓
process.env.ICONTROL_API_BASE = 'http://127.0.0.1:54312'
  ↓  (createWindow 时 preload 被加载，读 process.env)
contextBridge.exposeInMainWorld('iControl', { apiBase, ... })
  ↓
window.iControl.apiBase
  ↓
runtime.apiBase → axios baseURL
```


主进程 `bootstrap()`：

```typescript
async function bootstrap(): Promise<void> {
  // 完全禁用代理，本应用只与 localhost 后端通信
  await session.defaultSession.setProxy({ mode: 'direct' })

  // 端口必须先于开窗确定：preload 在窗口创建时就求值 process.env，
  // 晚一步注入会让 apiBase 变成空串、请求打到 file://
  backendPort = await resolvePort()
  process.env.ICONTROL_API_BASE = `http://127.0.0.1:${backendPort}`
  process.env.ICONTROL_WS_BASE = `ws://127.0.0.1:${backendPort}`
  process.env.ICONTROL_VERSION = app.getVersion()
  emit({ phase: 'port', percent: 10, message: '正在分配服务端口…' })

  registerBootIpc({ /* ... */ })
  onBackendCrash((info) => { /* ... */ })

  await createWindow()
  void startBackend()   // ← 不 await：窗口先出来，后端在后台起
}
```

**顺序是硬约束。** preload 脚本是在 `BrowserWindow` 创建、页面加载前被求值的，那一刻 `process.env.ICONTROL_API_BASE` 是什么，`window.iControl.apiBase` 就永远是什么。如果你先 `createWindow()` 再 `resolvePort()`，preload 拿到的是 `undefined`，`apiBase` 退化成空串，axios 的 `baseURL` 变成相对路径，在 `file://` 协议下请求会打到 `file:///api/projects` —— 报错信息是 `net::ERR_FILE_NOT_FOUND`，非常具有迷惑性。

另外注意 `void startBackend()` 没有 await。这是启动门设计的核心：**窗口立刻出来，后端慢慢起**。反过来 await 的话，用户双击图标后会盯着一片空白等好几秒，还以为没点中。

### 3.2 setProxy({ mode: 'direct' })

这行容易被忽略但在企业内网环境里是救命的。客户机器上常配了公司代理（PAC 脚本或系统代理），Chromium 默认会尊重系统代理设置。虽然大部分代理配置会对 `127.0.0.1` 走直连，但遇到配错的 PAC 脚本，你对本机后端的请求会被塞进代理，然后超时。

`mode: 'direct'` 一刀切禁用所有代理。本应用只和 localhost 通信，不需要任何代理。

### 3.3 preload：只暴露字符串和白名单方法

```typescript
// electron/preload.cts
import { contextBridge, ipcRenderer } from 'electron'

// 开发模式：不注入绝对地址，让前端走 Vite proxy（相对路径），避免跨域
const isDevMode = !!process.env.VITE_DEV_SERVER_URL
const apiBase = isDevMode ? '' : process.env.ICONTROL_API_BASE || ''
const wsBase = isDevMode ? '' : process.env.ICONTROL_WS_BASE || ''

contextBridge.exposeInMainWorld('control', {
  apiBase,
  wsBase,
  version: process.env.ICONTROL_VERSION || '0.1.0',
  boot: {
    getStatus: () => ipcRenderer.invoke('boot:get-status'),
    onStatus: (cb: (s: unknown) => void) =>
      ipcRenderer.on('boot:status', (_e, s) => cb(s)),
    onBackendLost: (cb: (info: unknown) => void) =>
      ipcRenderer.on('boot:backend-lost', (_e, info) => cb(info)),
    retry: () => ipcRenderer.invoke('boot:retry'),
    restartBackend: () => ipcRenderer.invoke('boot:restart-backend'),
    getLogs: () => ipcRenderer.invoke('boot:logs'),
    quit: () => ipcRenderer.invoke('boot:quit'),
  },
})
```

安全要点：

- **绝不暴露 `ipcRenderer` 本体**。`exposeInMainWorld('ipc', ipcRenderer)` 这种写法等于把整个主进程 IPC 面暴露给渲染进程，任意注入的脚本可以调用任意通道。
- **通道名写死在 preload 文件里**，不接受渲染进程传入的通道名。`invoke: (channel, ...args) => ipcRenderer.invoke(channel, ...args)` 是同样的问题，只是包了一层。
- 文件扩展名是 `.cts`。项目 `package.json` 是 `"type": "module"`，但 Electron 的 preload 在 `sandbox: false` 下要求 CommonJS。`.cts` 让 tsc 编译出 `.cjs`，主进程里 `preload: join(__dirname, 'preload.cjs')`。

### 3.4 开发模式故意不注入地址

`isDevMode` 分支里 `apiBase = ''`，这不是偷懒。

开发模式下页面是从 `http://localhost:5173` 加载的，如果注入绝对地址 `http://127.0.0.1:8765`，浏览器会认为这是跨域请求（端口不同即跨域），需要后端配 CORS、需要处理 preflight。而走空串 + Vite proxy，请求是同源的 `http://localhost:5173/api/xxx`，由 Vite 转发到后端，零跨域问题，还顺便能在 Vite 的终端里看到请求日志。

前端侧的回退逻辑：

```typescript
// src/shared/config/runtime.ts
const FALLBACK_API = import.meta.env.VITE_API_BASE || ''
const FALLBACK_WS =
  import.meta.env.VITE_WS_BASE ||
  `${location.protocol === 'https:' ? 'wss:' : 'ws:'}//${location.host}`

export const runtime = {
  apiBase: window.iControl?.apiBase || FALLBACK_API,
  wsBase: window.iControl?.wsBase || FALLBACK_WS,
  version: window.iControl?.version || 'dev',
}

/** Electron 壳内才有启动门；纯浏览器跑 dev:web 时为 undefined。 */
export const boot = window.iControl?.boot
```

`window.iControl?.` 的可选链是为了支持 `npm run dev:web` —— 只跑 Vite、不起 Electron，纯浏览器调 UI。这时 `window.iControl` 是 `undefined`，全部走回退值，页面照样能用。

axios 那层：

```typescript
// src/shared/api/http.ts
// dev 模式：baseURL = '/api'，走 Vite proxy（rewrite 去掉 /api 前缀后转发到后端）
// prod 模式：baseURL = Electron 注入的实际后端地址（如 http://127.0.0.1:54312）
const http = axios.create({
  baseURL: runtime.apiBase || '/api',
  timeout: 10000,
})
```

于是形成一条约定：**所有业务 API 路径写相对路径，不带前导 `/api`**。

```typescript
// entities/project/api.ts
export const projectApi = {
  list(params) { return apiGet<PageData<ProjectInfo>>('projects', params) },
  get(id)      { return apiGet<ProjectInfo>(`projects/${id}`) },
}
```

- 开发：`'projects'` + baseURL `'/api'` → `/api/projects` → Vite rewrite → `http://127.0.0.1:8765/projects`
- 生产：`'projects'` + baseURL `'http://127.0.0.1:54312'` → `http://127.0.0.1:54312/projects`

后端 router 里就是裸的 `/projects`，不带 `/api` 前缀。这个约定必须在团队里写进文档 —— 我见过太多人在后端也加 `/api` 前缀，然后开发模式下变成 `/api/api/projects`。

---

## 四、启动门：窗口先出来，后端慢慢起

### 4.1 为什么必须有启动门

打包后的 Python 后端冷启动有多慢？实测：PyInstaller onedir 产物第一次启动要遍历 `_internal/` 下上千个依赖文件、import numpy/scipy/pandas、初始化 SQLAlchemy 建表、加载 C DLL —— 在客户的机械硬盘 + 实时杀软扫描环境下，**15 秒到 40 秒**都见过。

没有启动门的话，这 40 秒里用户能干的事：点登录（报错）、点菜单（报错）、以为软件坏了并重启（雪上加霜，两个 Python 实例）。

启动门的设计目标：

1. 窗口立刻出现，给用户明确的"在启动中"反馈
2. 有进度条，让等待有预期
3. 后端就绪前不允许进入任何业务页面
4. 失败时给出可操作的错误信息 + 重试 + 日志
5. 运行期后端崩了要能感知并恢复

### 4.2 状态机与 IPC 契约

```
  ┌──────┐   ┌──────────┐   ┌────────┐   ┌───────┐
  │ port │──▶│ spawning │──▶│ health │──▶│ ready │──▶ 跳转 /login
  │ 10%  │   │   25%    │   │ 25→95% │   │ 100%  │
  └──────┘   └────┬─────┘   └───┬────┘   └───┬───┘
                  │             │            │
                  ▼             ▼            ▼ (运行期崩溃)
              ┌───────────────────┐    ┌──────────────┐
              │  error  (停在启动页)│    │ backend-lost │
              │  重试 / 日志 / 退出 │    │ 全局弹窗重启  │
              └───────────────────┘    └──────────────┘
```

状态源在主进程，单一份：

```typescript
// electron/boot-status.ts
export interface BootStatus {
  phase: 'port' | 'spawning' | 'health' | 'ready' | 'error'
  percent: number
  message: string
  detail?: string
}

let current: BootStatus = { phase: 'port', percent: 0, message: '正在初始化…' }
let win: BrowserWindow | null = null

export function bindWindow(w: BrowserWindow | null): void { win = w }

function send(channel: string, payload: unknown): void {
  if (win && !win.isDestroyed()) win.webContents.send(channel, payload)
}

export function emit(status: BootStatus): void {
  current = status
  send('boot:status', status)
}

export function registerBootIpc(handlers: BootHandlers): void {
  ipcMain.handle('boot:get-status', () => current)
  ipcMain.handle('boot:retry', () => handlers.retry())
  ipcMain.handle('boot:restart-backend', () => handlers.restartBackend())
  ipcMain.handle('boot:logs', () => getBackendLogs())
  ipcMain.handle('boot:quit', () => { app.quit() })
}
```

**`send` 里的 `!win.isDestroyed()` 是必需的。** 用户在启动过程中直接关窗口，健康检查的 `emit` 还在跑，往已销毁的 `webContents` 发消息会抛 `Object has been destroyed`。

### 4.3 最容易踩的坑：事件丢失

启动页组件的挂载和后端就绪是两个独立的异步过程，谁先谁后不确定。如果启动页只订阅 `boot:status` 事件：

```
时间轴 A（正常）：             时间轴 B（后端超快 / 页面超慢）：
  页面挂载 → 订阅               后端就绪 → emit ready（没人听）
  后端就绪 → emit ready         页面挂载 → 订阅（永远等不到下一个事件）
  页面收到 → 跳转               页面卡死在 0%
```

时间轴 B 在开发模式下极易出现 —— 后端已经在跑（热重载），健康检查 300ms 就通过了，而 Vue 应用要加载 chunk、初始化 Pinia、路由懒加载启动页组件。

解法是**先拉当前态，再订阅增量**：

```typescript
onMounted(async () => {
  // 无 Electron 壳（npm run dev:web 纯浏览器调试）：跳过启动门
  if (!boot) {
    router.replace('/login')
    return
  }
  boot.onStatus(apply)              // 先订阅
  apply(await boot.getStatus())     // 再补当前态
})
```

顺序也有讲究：**先订阅再拉取**。反过来的话，在 `await getStatus()` 期间到达的事件会丢失。先订阅可能导致同一个状态被 apply 两次，但 `apply` 是幂等的（下面会看到），重复无害。

### 4.4 进度条：单调不减

健康检查是轮询，无法知道真实进度。用已耗时线性映射：

```typescript
export const HEALTH_TIMEOUT_MS = 60_000

/** 健康检查阶段的进度：按已耗时线性推进，钳制在 [25, 95]，只增不减。 */
export function progressPercent(elapsedMs: number, timeoutMs = HEALTH_TIMEOUT_MS): number {
  const ratio = Math.min(1, Math.max(0, elapsedMs / timeoutMs))
  return Math.round(25 + 70 * ratio)
}
```

为什么上限是 95 不是 100：**进度条到 100% 但页面没跳转，用户会认为卡死了**。留 5% 的余量，100% 只在 `phase: 'ready'` 时给。

前端再加一层单调保护：

```typescript
const shown = ref(0)

function apply(s: BootStatus): void {
  status.value = s
  shown.value = s.phase === 'error' ? 0 : Math.max(shown.value, s.percent)
  if (s.phase === 'ready') {
    // replace 而非 push：禁止用户回退到启动页
    router.replace('/login')
  }
}
```

`Math.max` 保证进度条永远不倒退（重试时显式归零）。`router.replace` 而非 `push` —— 否则用户按浏览器后退（Electron 里是 `Alt+←` 或鼠标侧键）能回到启动页，那时状态已经是 ready，页面停在 100% 死住。

`HEALTH_TIMEOUT_MS = 60_000` 这个值是被现实教育出来的。最初写的 15 秒，在开发机上绰绰有余，到客户的老机器上（HDD + 全盘实时扫描）频繁超时。PyInstaller onedir 冷启动要触碰上千个文件，每个都过一遍杀软。

### 4.5 路由级强制

只靠启动页组件不够 —— 用户可以手改 hash。在路由模块加载时就把 hash 钉死：

```typescript
// src/app/providers/router.ts
import { boot } from '@shared/config/runtime'

// Electron 壳内一切从启动门开始：后端就绪前不允许进入任何业务页面。
// 必须在 createWebHashHistory() 之前改 hash —— history 在创建时就读一次 location。
if (boot) window.location.hash = '#/splash'

export const router = createRouter({
  history: createWebHashHistory(),
  routes,
})
```

注释里那句是血泪：`createWebHashHistory()` 在构造时读取 `location.hash` 作为初始路由。放到之后改 hash 会触发一次多余的导航，肉眼可见地闪一下上一次的页面。

用 hash 模式而非 history 模式，是因为生产环境页面从 `file://` 加载，history 模式的 `pushState` 在 `file://` 下行为不一致，且刷新会 404。

---

## 五、Python 子进程管理

### 5.1 spawn：开发与生产两条路径

```typescript
const args = ['--host', '127.0.0.1', '--port', String(port)]
let command: string, cwd: string, extraArgs: string[]

if (isDev) {
  // 开发模式：优先使用 ICONTROL_PYTHON 环境变量指定的路径，否则用系统 python
  command = process.env.ICONTROL_PYTHON || (process.platform === 'win32' ? 'python' : 'python3')
  cwd = resolve(__dirname, '..')          // 项目根，保证 `-m server.main` 能找到包
  extraArgs = ['-m', 'server.main', ...args]
} else {
  // 生产模式：PyInstaller 产物 resources/python/main.exe
  const exeName = process.platform === 'win32' ? 'main.exe' : 'main'
  const resBase = process.resourcesPath
  const candidate = join(resBase, 'python', exeName)
  if (!existsSync(candidate)) {
    throw new Error(`未找到 Python 后端可执行文件：${candidate}`)
  }
  command = candidate
  cwd = join(resBase, 'python')           // cwd 决定相对路径资源（DLL / 数据文件）的解析基准
  extraArgs = args
}

const proc = spawn(command, extraArgs, {
  cwd,
  env: {
    ...process.env,
    PYTHONIOENCODING: 'utf-8',
    ICONTROL_DLL_CLIENT_KIND: process.env.ICONTROL_DLL_CLIENT_KIND ?? (isDev ? 'mock' : 'real'),
  },
  windowsHide: true,
  stdio: ['ignore', 'pipe', 'pipe'],
})
```

逐项说明：

**`ICONTROL_PYTHON`：** 开发模式下裸调 `python` 会走系统 PATH，可能不是项目的 conda 环境。`scripts/dev.mjs` 在启动 Electron 前主动探测：

```javascript
function detectCondaPython() {
  try {
    const pythonPath = execSync(
      'conda run -n icontrol python -c "import sys; print(sys.executable)"',
      { encoding: 'utf-8', timeout: 10000 },
    ).trim()
    if (pythonPath) return pythonPath
  } catch { /* conda 不可用则回退 */ }
  return undefined
}
```

注意不是用 `conda run -n icontrol python -m server.main` 直接跑后端。`conda run` 会多包一层进程，你 kill 掉 `conda run` 之后里面的 python 可能还活着 —— 又是一个僵尸进程来源。所以只用它**问出解释器的绝对路径**，然后直接 spawn 那个 exe。

**`PYTHONIOENCODING: 'utf-8'`：** Windows 控制台默认 GBK（cp936），Python 打印中文日志会 `UnicodeEncodeError` 直接崩掉进程。这个环境变量 + Python 侧的双保险：

```python
# server/main.py
if sys.platform == "win32":
    sys.stdout = io.TextIOWrapper(sys.stdout.buffer, encoding="utf-8")
    sys.stderr = io.TextIOWrapper(sys.stderr.buffer, encoding="utf-8")
```

**`windowsHide: true`：** 不加这个，Windows 上 spawn 一个 console 程序会弹出黑框。用户会去点那个黑框的关闭按钮，然后后端就没了。

**`stdio: ['ignore', 'pipe', 'pipe']`：** stdin 设 `ignore` 而非 `inherit` —— 后端不需要交互输入，继承 stdin 会让子进程在某些情况下阻塞等待。stdout/stderr 必须 pipe，用于日志收集。

**`??` 而非 `||` 的默认值：** `process.env.ICONTROL_DLL_CLIENT_KIND ?? (isDev ? 'mock' : 'real')`。用 `||` 的话，显式设置的空串会被覆盖；用 `??` 只在 `undefined`/`null` 时兜底，尊重外部显式设置。

### 5.2 日志尾部缓冲

后端崩了，用户看到"启动失败"，然后呢？必须能看到 Python 的报错。

```typescript
const LOG_TAIL = 200
const logLines: string[] = []

function pushLog(chunk: string): void {
  for (const line of chunk.split(/\r?\n/)) {
    if (line.trim()) logLines.push(line)
  }
  if (logLines.length > LOG_TAIL) logLines.splice(0, logLines.length - LOG_TAIL)
}

export function getBackendLogs(): string {
  return logLines.join('\n')
}
```

只留内存里最后 200 行，不落盘。理由：落盘要处理路径权限、要处理日志轮转、要处理用户手动删除，而排障真正需要的就是崩溃前那几十行 traceback。200 行足够放下一个完整的 Python traceback 加上下文。

三个数据源都要接：

```typescript
proc.on('error', (e) => {
  // 命令不存在等 spawn 层错误：进不了 stderr，手动记进日志缓冲
  pushLog(`[spawn error] ${e.message}`)
})
proc.stdout?.on('data', (chunk) => {
  const s = String(chunk)
  pushLog(s)
  process.stdout.write(`[py] ${s}`)      // 同时转发到主进程终端，方便开发
})
proc.stderr?.on('data', (chunk) => {
  const s = String(chunk)
  pushLog(s)
  process.stderr.write(`[py-err] ${s}`)
})
```

`proc.on('error')` 这条容易漏。当 `command` 指向的可执行文件不存在时（PATH 里没有 python、或者打包漏了 exe），spawn 直接在 Node 层失败，**根本不会有 stderr 输出**。不接这个事件的话，用户看到的错误是"健康检查超时（60秒）"，实际原因是"python 命令不存在"，中间隔了 60 秒的无效等待和完全错误的归因。

### 5.3 健康检查：进程退出即刻失败

```typescript
async function waitForHealthy(
  port: number,
  proc: ChildProcess,
  timeoutMs = HEALTH_TIMEOUT_MS,
  onTick?: (elapsedMs: number) => void,
): Promise<void> {
  const start = Date.now()
  const deadline = start + timeoutMs
  while (Date.now() < deadline) {
    // 子进程已退出 → 立即失败，不空等满超时
    if (proc.exitCode !== null || proc.signalCode !== null) {
      throw new Error(
        `后端进程已退出（code=${proc.exitCode} signal=${proc.signalCode}），未能就绪。请查看日志。`,
      )
    }
    try {
      await new Promise<void>((resolveP, rejectP) => {
        const req = http.get({ host: '127.0.0.1', port, path: '/health', timeout: 1000 }, (res) => {
          if (res.statusCode === 200) {
            res.resume()      // 必须消费响应体，否则 socket 不释放
            resolveP()
          } else {
            rejectP(new Error('status ' + res.statusCode))
          }
        })
        req.on('error', rejectP)
        req.on('timeout', () => { req.destroy(new Error('timeout')) })
      })
      return
    } catch {
      onTick?.(Date.now() - start)
      await new Promise((r) => setTimeout(r, 300))
    }
  }
  throw new Error(`后端健康检查超时（${Math.round(timeoutMs / 1000)} 秒）。请查看日志排查启动错误。`)
}
```

关键点：

**每轮循环先查 `proc.exitCode`。** 这是"秒退"场景的救命逻辑：命令不存在、端口绑定失败、import 报错 —— Python 在 0.5 秒内就退出了，但如果只靠轮询超时，用户要盯着进度条爬 60 秒才看到错误。检查进程状态能把反馈时间从 60 秒压到 1 秒以内。

`exitCode` 和 `signalCode` 都要查：正常退出用前者，被信号杀死用后者，两者互斥（另一个为 `null`）。

**`res.resume()`。** Node 的 http 响应流如果不消费，底层 socket 不会释放。轮询几十次之后会耗尽连接，健康检查开始莫名其妙地超时。这个坑很隐蔽，因为在快速成功的场景下（1-2 次轮询）根本不会暴露。

**单次请求 `timeout: 1000` + 轮询间隔 300ms。** 单次超时防止某次请求 hang 住整个循环。300ms 是响应速度和 CPU 占用的折中 —— 更短没意义（后端不会在 100ms 内从"没起来"变成"起来了"），更长会让快速启动的场景白等。

**主进程直连 uvicorn，不经 Vite proxy。** 路径是 `/health` 不是 `/api/health`。主进程是 Node 环境，没有浏览器的同源限制，也不经过 Vite。这一点和渲染进程的路径规则不同，别搞混。

后端侧的 `/health` 要足够轻：

```python
@router.get("/health")
async def health() -> dict:
    return ok({"status": "ok", "ts": int(time.time() * 1000)})
```

不查数据库、不查 DLL 状态。健康检查回答的是"HTTP 服务能响应了吗"，不是"业务全部就绪了吗"。而且 FastAPI 的 `lifespan` 在 uvicorn 开始 accept 之前就跑完了，能响应 `/health` 就意味着 lifespan 里的初始化（建表、种子数据、DLL open）已经完成。

### 5.4 崩溃感知与"主动停止"的区分

进程 `exit` 事件既会在崩溃时触发，也会在我们主动 kill 时触发。不区分的话，用户点"退出应用"会先弹一个"后端崩溃了！"。

```typescript
let pythonProc: ChildProcess | null = null
/** 应用主动停止后端时置位，避免 exit 事件被误报成「后端崩溃」。 */
let stopping = false
let crashHandler: ((info: { code: number | null; signal: string | null }) => void) | null = null

proc.on('exit', (code, signal) => {
  console.warn(`[python-process] 子进程退出 code=${code} signal=${signal}`)
  if (pythonProc === proc) pythonProc = null
  if (!stopping) crashHandler?.({ code, signal })
})
```

`if (pythonProc === proc)` 这个身份检查也不多余：重启场景下可能存在新旧两个 proc 对象，旧的 exit 事件不应该把新的引用置空。

主进程侧还要区分"启动阶段失败"和"运行期崩溃"：

```typescript
onBackendCrash((info) => {
  // 启动阶段的退出由 waitForHealthy 感知并走 error 分支，这里只管「已就绪之后崩了」
  if (bootReady) {
    bootReady = false
    emitBackendLost(info)
  }
})
```

否则启动失败会同时触发启动页的 error 态和全局崩溃弹窗，两个 UI 打架。

### 5.5 优雅退出

```typescript
export async function stopPython(): Promise<void> {
  if (!pythonProc) return
  const proc = pythonProc
  pythonProc = null
  stopping = true

  return new Promise<void>((resolveP) => {
    let resolved = false
    const done = () => { if (!resolved) { resolved = true; resolveP() } }
    proc.once('exit', done)
    try {
      // Windows 上 SIGTERM 实际是 kill，子进程可能无法做清理；保留以兼容跨平台
      proc.kill('SIGTERM')
    } catch (e) {
      console.warn('[python-process] SIGTERM 失败:', e)
    }
    // 3 秒兜底强杀
    setTimeout(() => {
      if (!resolved) {
        try { proc.kill('SIGKILL') } catch { /* 忽略 */ }
        done()
      }
    }, 3000)
  }
}
```

主进程钩子：

```typescript
app.on('before-quit', async (event) => {
  if (isBackendRunning()) {
    event.preventDefault()      // 拦下退出，等后端停干净
    try {
      await stopPython()
    } finally {
      app.exit(0)               // 用 exit 不用 quit，避免再次触发 before-quit
    }
  }
})
```

`event.preventDefault()` + `app.exit(0)` 这对组合是必须的：`before-quit` 是同步事件，你在里面 await 的话 Electron 不会等你，进程照样退出，Python 变孤儿。先 preventDefault 拦下，异步清理完再 `app.exit(0)` 强制退出。用 `app.quit()` 会再走一遍 `before-quit`，死循环。

**Windows 上的现实：** `proc.kill('SIGTERM')` 在 Windows 上底层调的是 `TerminateProcess`，进程被直接干掉，Python 的 `atexit` / `finally` / FastAPI 的 `lifespan` shutdown 都不会执行。想要真正的优雅关闭，得走别的路：

| 方案 | 做法 | 适用性 |
|---|---|---|
| 直接 kill | `proc.kill()` | 最简单；后端没有必须清理的状态时够用 |
| HTTP 关机端点 | `POST /shutdown` 触发 `server.should_exit = True` | 需要防护（只监听回环 + 校验来源） |
| stdin 信号 | 父进程写一行到子进程 stdin，Python 侧监听 | 要把 stdin 改成 pipe，Python 侧要起读线程 |
| Job Object | Windows 把子进程加入 Job，父进程死时自动清理 | 需要 native 模块，能解决"父进程被强杀"的孤儿问题 |

本项目走第一种。SQLite 是 WAL 模式，进程被强杀不会损坏数据库；录制中的 TDMS 文件最坏丢最后一个缓冲块，业务可接受。如果你的后端有必须 flush 的状态（比如写了一半的二进制文件），至少要上第二种。

**父进程被强杀怎么办？** 用户在任务管理器里结束 Electron，`before-quit` 根本不会跑，Python 就成了孤儿，继续占着端口。生产模式下这不致命（下次启动会分配新端口），开发模式下就是 2.1 节的第三种死法。彻底解决要用 Windows Job Object（`JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`），需要引入 native 模块，本项目权衡后没做，而是用前置端口检测 + 明确的错误提示来兜底。

### 5.6 重启后端：复用同一端口

```typescript
registerBootIpc({
  retry: startBackend,
  restartBackend: async () => {
    if (isBackendRunning()) await stopPython()
    try {
      // 原进程已退出，端口已释放，复用同一端口 —— 否则 apiBase 变了前端拿不到新地址
      await launchBackend(backendPort)
      bootReady = true
      return { ok: true }
    } catch (e) {
      return { ok: false, message: (e as Error).message }
    }
  },
})
```

**重启必须复用同一端口。** `window.iControl.apiBase` 在页面加载时就固化了，重新分配端口的话前端还在往旧地址发请求。要换端口就得刷新页面（`webContents.reload()`），但那样会丢失用户的所有页面状态。

前端的崩溃恢复 UI：

```vue
<script setup lang="ts">
// src/app/App.vue —— 放这里而不是 AppLayout：登录页/检测页不在 AppLayout 内，同样需要覆盖
let alerting = false

async function onBackendLost(): Promise<void> {
  if (alerting || !boot) return
  alerting = true
  try {
    // 循环到重启成功或用户选择退出：后端不在时留在界面上做任何操作都会失败
    for (;;) {
      try {
        await ElMessageBox.confirm(
          '后端服务已断开，当前所有操作都无法完成。可尝试重启后端服务。',
          '后端服务已断开',
          {
            confirmButtonText: '重启后端',
            cancelButtonText: '退出应用',
            type: 'error',
            closeOnClickModal: false,     // 不给"点外面关掉"的逃生口
            closeOnPressEscape: false,
            showClose: false,
          },
        )
      } catch {
        await boot.quit()
        return
      }
      const r = await boot.restartBackend()
      if (r.ok) {
        ElMessage.success('后端服务已恢复')
        return
      }
      ElMessage.error(r.message || '重启失败')
    }
  } finally {
    alerting = false
  }
}

onMounted(() => { boot?.onBackendLost(onBackendLost) })
</script>
```

`alerting` 标志防止崩溃事件重入弹多个框。弹框禁用所有关闭途径 —— 后端没了，界面上任何操作都会失败，让用户"关掉提示继续用"是欺骗。

主进程侧也要防连点：

```typescript
/** 防止「重试」连点并发 spawn 出多个 Python。 */
let launching = false

async function startBackend(): Promise<void> {
  if (launching) return
  launching = true
  bootReady = false
  try {
    await launchBackend(backendPort, emit)
    bootReady = true
    emit({ phase: 'ready', percent: 100, message: '启动完成' })
  } catch (e) {
    emit({ phase: 'error', percent: 0, message: '后端服务启动失败', detail: (e as Error).message })
  } finally {
    launching = false
  }
}
```

### 5.7 单实例锁

```typescript
if (!app.requestSingleInstanceLock()) {
  app.quit()
  process.exit(0)
}

app.on('second-instance', () => {
  if (mainWindow) {
    if (mainWindow.isMinimized()) mainWindow.restore()
    mainWindow.focus()
  }
})
```

必须放在文件最顶层，在 `app.whenReady()` 之前。用户双击两次图标是常态，没有这个锁就会起两个 Electron + 两个 Python。

`app.quit()` 后又 `process.exit(0)`：`quit()` 是异步的，第二个实例应该立刻消失，不给它任何执行机会。

---

## 六、打包交付

### 6.1 构建流水线

```bash
npm run build
# = vue-tsc --noEmit && vite build      → dist/web/
# + tsc -p electron/tsconfig.json       → dist-electron/
# + node scripts/build-python.mjs       → resources/python/
# + electron-builder                    → release/*.exe
```

四个产物的去向：

```
release/iControl Setup 0.1.0.exe   ← NSIS 安装包
  └─ 安装后目录
      ├─ iControl.exe               ← Electron
      └─ resources/
          ├─ app.asar               ← dist-electron/ + dist/web/ + package.json
          └─ python/                ← extraResources，不进 asar
              ├─ main.exe
              ├─ _internal/         ← PyInstaller onedir 的依赖
              ├─ third_party/       ← C DLL
              └─ design/test/...    ← 演示数据
```

`electron-builder.yml`：

```yaml
appId: com.shangfei.icontrol
productName: iControl

directories:
  output: release
  buildResources: build

files:
  - dist-electron/**
  - dist/web/**
  - package.json

extraResources:
  - from: resources/python
    to: python
    filter:
      - "**/*"

win:
  target: [nsis]
  icon: build/icon.ico

nsis:
  oneClick: false
  perMachine: false                        # 装到用户目录，不要管理员权限
  allowToChangeInstallationDirectory: true
  createDesktopShortcut: true
  createStartMenuShortcut: true
```

**`extraResources` 而不是 `files`。** 放进 `files` 的内容会被打进 `app.asar`（一个只读归档），Python 的 exe 在 asar 里**无法执行** —— 它不是真实文件系统路径。`extraResources` 把目录原样复制到 `resources/`，主进程用 `process.resourcesPath` 定位。

**`perMachine: false`。** 装到 `%LOCALAPPDATA%`，不需要管理员权限。工控客户的机器经常是域账号无管理员权限，`perMachine: true` 会让安装直接失败。

**`base: './'`（vite.config.ts）。** 生产页面从 `file://` 加载，绝对路径 `/assets/index.js` 会解析成 `file:///assets/index.js`（盘符根目录），全部 404。必须用相对路径。

### 6.2 PyInstaller：onedir 而非 onefile

```javascript
// scripts/build-python.mjs
const args = [
  '-m', 'PyInstaller',
  '--noconfirm', '--clean',
  '--distpath', PY_DIST,
  '--workpath', PY_BUILD,
  SPEC_FILE,          // 打包配置固化在版本化的 main.spec 里
]
const r = spawnSync(PYTHON, args, {
  stdio: 'inherit',
  shell: process.platform === 'win32',
  // PYTHONNOUSERSITE：屏蔽用户级 site-packages，避免污染依赖收集
  env: { ...process.env, PYTHONNOUSERSITE: '1' },
})
```

**onedir vs onefile：**

| | onefile | onedir |
|---|---|---|
| 产物 | 单个 exe | 目录（exe + `_internal/`） |
| 启动 | 每次解压到 `%TEMP%`，慢且被杀软盯 | 直接跑 |
| 冷启动 | 数十秒（numpy/scipy 尤其慢） | 秒级 |
| 反病毒 | 自解压行为高度可疑，误报率高 | 低 |
| 分发 | 反正都要塞进 NSIS 安装包 | 一样 |

对 Electron 场景，**onefile 没有任何优势**：产物最终都会被 electron-builder 打进安装包，用户看不到目录结构。而 onefile 的解压开销是每次启动都付的。

**`PYTHONNOUSERSITE: '1'`。** 这个坑很隐蔽：如果你不小心在 conda 环境外用 `pip install --user` 装过某个依赖，它会落在 `%APPDATA%\Python\Python311\site-packages`。PyInstaller 分析时能找到它（因为 `sys.path` 里有），打包成功；但打包环境和运行环境的 user site 不同，运行时可能缺东西。设了这个环境变量，PyInstaller 只从 conda 环境收集，装包时也要 `pip install --no-user`。

**为什么用 `.spec` 文件而不是命令行参数。** 一旦项目里出现 `hiddenimports`（动态 import 的模块 PyInstaller 静态分析不到）、`collect_data_files`（包内的非 .py 资源）、手动补 `binaries`（conda 的 libssl/libcrypto/libexpat 这类），命令行会长到无法维护，而且这些配置是踩坑踩出来的、需要版本控制的知识。固化到 `main.spec` 之后，`build-python.mjs` 只负责选对 Python 解释器和复制产物。

注意从 spec 构建时不能再传 `--name` / `--collect-*` 等生成期选项，PyInstaller 会直接报错拒绝。

### 6.3 冻结后的 multiprocessing 陷阱

这个坑值得单独一节。

```python
# server/main.py
import multiprocessing

# PyInstaller 冻结后，评估进程池（ProcessPoolExecutor）用 spawn 启动 worker，会重新
# 拉起本 exe。必须在 app 构建 / main() 之前调用 freeze_support()，否则 worker 子进程
# 会重跑 main()（再起一个后端），导致进程池损坏、评估接口 500。dev 模式下为无操作。
multiprocessing.freeze_support()
```

原理：Windows 没有 fork，`multiprocessing` 的 spawn 方式是**重新启动解释器**并 import 主模块。正常 Python 环境下，子进程执行 `python -c "from multiprocessing... "` 加载你的模块；但 PyInstaller 冻结后，"解释器"就是 `main.exe` 本身 —— 子进程会重新执行整个 `main.exe`，也就是**再起一个 FastAPI 服务**。

症状极其诡异：调用某个用了进程池的接口 → 500 → 端口冲突日志 → 进程数暴涨。

`freeze_support()` 的作用是在冻结环境下检测"我是不是被 multiprocessing 拉起来的 worker"，如果是就走 worker 逻辑然后退出，不继续执行后面的代码。**必须在任何模块级副作用之前调用** —— 放在 `if __name__ == "__main__":` 里是不够的，因为 `app = create_app()` 这种模块级语句会在它之前执行。

### 6.4 冻结后的路径解析

Python 代码里用相对路径读资源，在冻结后会失效，因为 `__file__` 指向的是临时解压目录或 exe 内部路径。

统一用一个 runtime base：

```python
import sys
from pathlib import Path

def runtime_base_dir() -> Path:
    """冻结后为 exe 所在目录，开发时为项目根。"""
    if getattr(sys, "frozen", False):
        return Path(sys.executable).parent
    return Path(__file__).resolve().parent.parent
```

配合 spawn 时设的 `cwd`（生产模式 = `resources/python`），所有资源路径都以这个目录为基准。`build-python.mjs` 里复制 DLL 和数据文件时也按这个结构组织：

```javascript
// C DLL
copyFileSync(DLL_SRC, resolve(RES_DIR, 'third_party', 'mylib.dll'))
// 板卡驱动整目录
cpSync(MTRIO_SRC, resolve(RES_DIR, 'third_party', 'mtrio'), { recursive: true })
// 演示数据（只复制真正被引用的 4 个文件，全量 700MB 不能进安装包）
for (const rel of TESTDATA_FILES) { /* ... */ }
```

另外 `--reload` 在冻结后必须禁用：

```python
# PyInstaller 打包后不支持 reload（模块路径不存在）
if args.reload and getattr(sys, "frozen", False):
    logger.warning("PyInstaller 环境下不支持 --reload，已忽略")
    args.reload = False
app_ref = "server.main:app" if args.reload else app
```

uvicorn 的 reload 靠 import string（`"server.main:app"`）重新加载模块，冻结环境里没有这个模块路径。用 app 对象直接传入。

### 6.5 CORS

```python
# 生产模式下页面从 file:// 加载，HTTP 请求到 http://127.0.0.1 是跨域的
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_methods=["*"],
    allow_headers=["*"],
)
```

`file://` 页面发起的请求，`Origin` 头是 `null`（或在某些 Chromium 版本下缺失）。`allow_origins=["*"]` 在这里是可接受的：服务只监听 `127.0.0.1`，外部机器根本连不上；且 `allow_credentials` 没开（开了的话 `*` 会失效，浏览器要求明确的 origin）。

如果你要更严格，可以 `allow_origins=["null", "http://localhost:5173"]`，但收益很小 —— 真正的边界是 `--host 127.0.0.1`。

---

## 七、最小可运行 Demo

一个能跑的骨架，把上面所有关键机制串起来。目录结构：

```
mini-desktop/
├── package.json
├── vite.config.ts
├── index.html
├── electron/
│   ├── tsconfig.json
│   ├── main.ts
│   ├── preload.cts
│   └── backend.ts
├── src/
│   └── main.ts
└── server/
    ├── __init__.py
    └── main.py
```

### 7.1 package.json

```json
{
  "name": "mini-desktop",
  "version": "0.1.0",
  "main": "dist-electron/main.js",
  "type": "module",
  "scripts": {
    "dev:web": "vite",
    "dev:electron": "tsc -p electron/tsconfig.json && electron .",
    "build": "vite build && tsc -p electron/tsconfig.json"
  },
  "devDependencies": {
    "@types/node": "^22.7.4",
    "electron": "^32.1.2",
    "typescript": "^5.6.2",
    "vite": "^5.4.8"
  }
}
```

### 7.2 electron/tsconfig.json

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "outDir": "../dist-electron",
    "rootDir": ".",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true
  },
  "include": ["**/*.ts", "**/*.cts"]
}
```

`.cts` 会被 tsc 编译成 `.cjs`，正好是 preload 需要的格式。

### 7.3 electron/backend.ts

```typescript
import { spawn, type ChildProcess } from 'node:child_process'
import { createServer } from 'node:net'
import * as http from 'node:http'
import { app } from 'electron'

const isDev = !app.isPackaged
export const DEV_PORT = Number(process.env.MINI_DEV_PORT) || 8765
export const HEALTH_TIMEOUT_MS = 60_000

const LOG_TAIL = 200
const logLines: string[] = []
function pushLog(chunk: string): void {
  for (const line of chunk.split(/\r?\n/)) if (line.trim()) logLines.push(line)
  if (logLines.length > LOG_TAIL) logLines.splice(0, logLines.length - LOG_TAIL)
}
export function getLogs(): string {
  return logLines.join('\n')
}

function findFreePort(): Promise<number> {
  return new Promise((res, rej) => {
    const srv = createServer()
    srv.unref()
    srv.on('error', rej)
    srv.listen(0, '127.0.0.1', () => {
      const addr = srv.address()
      if (addr && typeof addr === 'object') srv.close(() => res(addr.port))
      else rej(new Error('无法获取端口'))
    })
  })
}

export function isPortFree(port: number): Promise<boolean> {
  return new Promise((res) => {
    const srv = createServer()
    srv.once('error', () => res(false))
    srv.once('listening', () => srv.close(() => res(true)))
    srv.listen(port, '127.0.0.1')
  })
}

export function resolvePort(): Promise<number> {
  return isDev ? Promise.resolve(DEV_PORT) : findFreePort()
}

export function progressPercent(elapsedMs: number, timeoutMs = HEALTH_TIMEOUT_MS): number {
  const ratio = Math.min(1, Math.max(0, elapsedMs / timeoutMs))
  return Math.round(25 + 70 * ratio)
}

function healthOnce(port: number): Promise<void> {
  return new Promise((res, rej) => {
    const req = http.get({ host: '127.0.0.1', port, path: '/health', timeout: 1000 }, (r) => {
      if (r.statusCode === 200) {
        r.resume()
        res()
      } else rej(new Error('status ' + r.statusCode))
    })
    req.on('error', rej)
    req.on('timeout', () => req.destroy(new Error('timeout')))
  })
}

let proc: ChildProcess | null = null
let stopping = false
let crashCb: ((i: { code: number | null; signal: string | null }) => void) | null = null

export function onCrash(cb: typeof crashCb): void {
  crashCb = cb
}
export function isRunning(): boolean {
  return proc !== null
}

export interface Progress {
  phase: 'port' | 'spawning' | 'health' | 'ready' | 'error'
  percent: number
  message: string
  detail?: string
}

export async function launch(port: number, onProgress?: (p: Progress) => void): Promise<void> {
  if (!(await isPortFree(port))) {
    throw new Error(
      `端口 ${port} 已被占用。` +
        (isDev ? `\nPowerShell 查占用：Get-NetTCPConnection -LocalPort ${port}` : ''),
    )
  }
  onProgress?.({ phase: 'spawning', percent: 25, message: '正在启动后端服务…' })

  const args = ['--host', '127.0.0.1', '--port', String(port)]
  const command = isDev
    ? process.env.MINI_PYTHON || (process.platform === 'win32' ? 'python' : 'python3')
    : `${process.resourcesPath}/python/${process.platform === 'win32' ? 'main.exe' : 'main'}`
  const extraArgs = isDev ? ['-m', 'server.main', ...args] : args
  const cwd = isDev ? process.cwd() : `${process.resourcesPath}/python`

  stopping = false
  const child = spawn(command, extraArgs, {
    cwd,
    env: { ...process.env, PYTHONIOENCODING: 'utf-8' },
    windowsHide: true,
    stdio: ['ignore', 'pipe', 'pipe'],
  })
  proc = child

  child.on('error', (e) => pushLog(`[spawn error] ${e.message}`))
  child.stdout?.on('data', (c) => { pushLog(String(c)); process.stdout.write(`[py] ${c}`) })
  child.stderr?.on('data', (c) => { pushLog(String(c)); process.stderr.write(`[py-err] ${c}`) })
  child.on('exit', (code, signal) => {
    if (proc === child) proc = null
    if (!stopping) crashCb?.({ code, signal })
  })

  const start = Date.now()
  const deadline = start + HEALTH_TIMEOUT_MS
  while (Date.now() < deadline) {
    if (child.exitCode !== null || child.signalCode !== null) {
      throw new Error(`后端进程已退出（code=${child.exitCode} signal=${child.signalCode}）`)
    }
    try {
      await healthOnce(port)
      return
    } catch {
      onProgress?.({
        phase: 'health',
        percent: progressPercent(Date.now() - start),
        message: '正在等待后端就绪…',
      })
      await new Promise((r) => setTimeout(r, 300))
    }
  }
  throw new Error(`后端健康检查超时（${HEALTH_TIMEOUT_MS / 1000} 秒）`)
}

export function stop(): Promise<void> {
  if (!proc) return Promise.resolve()
  const child = proc
  proc = null
  stopping = true
  return new Promise((res) => {
    let done = false
    const fin = () => { if (!done) { done = true; res() } }
    child.once('exit', fin)
    try { child.kill('SIGTERM') } catch { /* ignore */ }
    setTimeout(() => {
      if (!done) { try { child.kill('SIGKILL') } catch { /* ignore */ } ; fin() }
    }, 3000)
  })
}
```

### 7.4 electron/main.ts

```typescript
import { app, BrowserWindow, ipcMain } from 'electron'
import { dirname, join } from 'node:path'
import { fileURLToPath } from 'node:url'
import { launch, stop, resolvePort, isRunning, onCrash, getLogs, type Progress } from './backend.js'

const __dirname = dirname(fileURLToPath(import.meta.url))
const isDev = !app.isPackaged
const VITE_DEV_URL = process.env.VITE_DEV_SERVER_URL || 'http://127.0.0.1:5173'

let win: BrowserWindow | null = null
let port = 0
let ready = false
let launching = false
let current: Progress = { phase: 'port', percent: 0, message: '正在初始化…' }

if (!app.requestSingleInstanceLock()) {
  app.quit()
  process.exit(0)
}

function emit(s: Progress): void {
  current = s
  if (win && !win.isDestroyed()) win.webContents.send('boot:status', s)
}

async function startBackend(): Promise<void> {
  if (launching) return
  launching = true
  ready = false
  try {
    await launch(port, emit)
    ready = true
    emit({ phase: 'ready', percent: 100, message: '启动完成' })
  } catch (e) {
    emit({ phase: 'error', percent: 0, message: '后端启动失败', detail: (e as Error).message })
  } finally {
    launching = false
  }
}

async function createWindow(): Promise<void> {
  win = new BrowserWindow({
    width: 1024,
    height: 700,
    show: false,
    backgroundColor: '#1e293b',
    webPreferences: {
      preload: join(__dirname, 'preload.cjs'),
      contextIsolation: true,
      nodeIntegration: false,
      sandbox: false,
    },
  })
  win.once('ready-to-show', () => win?.show())
  win.on('closed', () => { win = null })
  if (isDev) await win.loadURL(VITE_DEV_URL)
  else await win.loadFile(join(__dirname, '..', 'dist', 'web', 'index.html'))
}

app.whenReady().then(async () => {
  port = await resolvePort()
  process.env.MINI_API_BASE = `http://127.0.0.1:${port}`
  emit({ phase: 'port', percent: 10, message: '正在分配服务端口…' })

  ipcMain.handle('boot:get-status', () => current)
  ipcMain.handle('boot:retry', () => startBackend())
  ipcMain.handle('boot:logs', () => getLogs())
  ipcMain.handle('boot:quit', () => app.quit())

  onCrash(() => {
    if (ready) {
      ready = false
      if (win && !win.isDestroyed()) win.webContents.send('boot:backend-lost', {})
    }
  })

  await createWindow()
  void startBackend()
})

app.on('window-all-closed', () => { if (process.platform !== 'darwin') app.quit() })

app.on('before-quit', async (event) => {
  if (isRunning()) {
    event.preventDefault()
    try { await stop() } finally { app.exit(0) }
  }
})
```

### 7.5 electron/preload.cts

```typescript
import { contextBridge, ipcRenderer } from 'electron'

const isDevMode = !!process.env.VITE_DEV_SERVER_URL

contextBridge.exposeInMainWorld('mini', {
  apiBase: isDevMode ? '' : process.env.MINI_API_BASE || '',
  boot: {
    getStatus: () => ipcRenderer.invoke('boot:get-status'),
    onStatus: (cb: (s: unknown) => void) => ipcRenderer.on('boot:status', (_e, s) => cb(s)),
    onBackendLost: (cb: () => void) => ipcRenderer.on('boot:backend-lost', () => cb()),
    retry: () => ipcRenderer.invoke('boot:retry'),
    getLogs: () => ipcRenderer.invoke('boot:logs'),
    quit: () => ipcRenderer.invoke('boot:quit'),
  },
})
```

### 7.6 src/main.ts（不依赖框架的最小启动页）

```typescript
interface Status {
  phase: string
  percent: number
  message: string
  detail?: string
}

const mini = (window as any).mini as
  | { apiBase: string; boot: any }
  | undefined

const root = document.getElementById('app')!
let shown = 0

function render(s: Status): void {
  shown = s.phase === 'error' ? 0 : Math.max(shown, s.percent)
  if (s.phase === 'error') {
    root.innerHTML = `
      <h2 style="color:#f56c6c">${s.message}</h2>
      <pre style="white-space:pre-wrap">${s.detail ?? ''}</pre>
      <button id="retry">重试</button>
      <button id="logs">查看日志</button>
      <button id="quit">退出</button>
      <pre id="logbox"></pre>`
    document.getElementById('retry')!.onclick = () => mini!.boot.retry()
    document.getElementById('logs')!.onclick = async () => {
      document.getElementById('logbox')!.textContent = await mini!.boot.getLogs()
    }
    document.getElementById('quit')!.onclick = () => mini!.boot.quit()
    return
  }
  if (s.phase === 'ready') {
    root.innerHTML = '<h2>已就绪</h2><pre id="out">加载中…</pre>'
    const base = mini?.apiBase || '/api'
    fetch(`${base}/ping`)
      .then((r) => r.json())
      .then((d) => (document.getElementById('out')!.textContent = JSON.stringify(d, null, 2)))
    return
  }
  root.innerHTML = `
    <h2>mini-desktop</h2>
    <div style="height:6px;background:#334155;border-radius:3px;overflow:hidden">
      <div style="height:100%;width:${shown}%;background:#2f9bff;transition:width .3s"></div>
    </div>
    <p>${s.message} ${shown}%</p>`
}

async function main(): Promise<void> {
  if (!mini?.boot) {
    // 纯浏览器模式：跳过启动门
    render({ phase: 'ready', percent: 100, message: 'browser' })
    return
  }
  mini.boot.onStatus(render)          // 先订阅
  render(await mini.boot.getStatus()) // 再补当前态
  mini.boot.onBackendLost(() => {
    root.innerHTML = '<h2 style="color:#f56c6c">后端已断开</h2>'
  })
}

main()
```

### 7.7 server/main.py

```python
"""mini-desktop 后端。"""
from __future__ import annotations

import argparse
import io
import multiprocessing
import sys
import time

import uvicorn
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

if sys.platform == "win32":
    sys.stdout = io.TextIOWrapper(sys.stdout.buffer, encoding="utf-8")
    sys.stderr = io.TextIOWrapper(sys.stderr.buffer, encoding="utf-8")

# 冻结后 multiprocessing spawn 会重跑本 exe，必须在模块级副作用之前调用
multiprocessing.freeze_support()

app = FastAPI(title="mini API")
app.add_middleware(
    CORSMiddleware, allow_origins=["*"], allow_methods=["*"], allow_headers=["*"]
)


@app.get("/health")
async def health() -> dict:
    """健康检查：只回答「HTTP 服务能响应了吗」，不查任何业务依赖。"""
    return {"code": 200, "message": "success", "data": {"ts": int(time.time() * 1000)}}


@app.get("/ping")
async def ping() -> dict:
    return {"code": 200, "message": "success", "data": {"pong": True, "pid": __import__("os").getpid()}}


def main() -> None:
    parser = argparse.ArgumentParser()
    parser.add_argument("--host", default="127.0.0.1")
    parser.add_argument("--port", type=int, default=8765)
    args = parser.parse_args()
    uvicorn.Server(
        uvicorn.Config(app, host=args.host, port=args.port, access_log=False)
    ).run()


if __name__ == "__main__":
    main()
```

### 7.8 vite.config.ts / index.html

```typescript
import { defineConfig } from 'vite'

const DEV_API_PORT = process.env.MINI_DEV_PORT || '8765'

export default defineConfig({
  base: './',
  build: { outDir: 'dist/web', emptyOutDir: true },
  server: {
    port: 5173,
    strictPort: true,
    proxy: {
      '/api': {
        target: `http://127.0.0.1:${DEV_API_PORT}`,
        changeOrigin: true,
        rewrite: (p) => p.replace(/^\/api/, ''),
      },
    },
  },
})
```

```html
<!doctype html>
<html lang="zh-CN">
  <head>
    <meta charset="UTF-8" />
    <title>mini-desktop</title>
    <style>
      body { font-family: system-ui; background: #0f172a; color: #e2e8f0; padding: 40px; }
      button { margin-right: 8px; }
    </style>
  </head>
  <body>
    <div id="app"></div>
    <script type="module" src="/src/main.ts"></script>
  </body>
</html>
```

### 7.9 跑起来

```bash
# 依赖
npm install
pip install fastapi uvicorn

# 终端 1：Vite
npm run dev:web

# 终端 2：Electron（VITE_DEV_SERVER_URL 告诉主进程走 dev 分支）
# PowerShell:
$env:VITE_DEV_SERVER_URL="http://127.0.0.1:5173"; npm run dev:electron
# bash:
VITE_DEV_SERVER_URL=http://127.0.0.1:5173 npm run dev:electron
```

预期输出：窗口立刻出现，进度条从 10% → 25% → 爬升 → 100%，然后显示 `/ping` 的返回。主进程终端能看到 `[py] INFO: Uvicorn running on http://127.0.0.1:8765`。

验证几个关键行为：

```bash
# 1. 端口占用检测：先手动占住 8765 再启动 Electron
python -c "import socket;s=socket.socket();s.bind(('127.0.0.1',8765));s.listen();input()"
# → 启动页显示「端口 8765 已被占用」+ PowerShell 排查命令

# 2. 秒退检测：把 backend.ts 里 command 改成 'python-not-exist'
# → 1 秒内报错，不是等 60 秒超时

# 3. 崩溃恢复：应用跑起来后在任务管理器里结束 python 进程
# → 界面出现「后端已断开」

# 4. 优雅退出：关闭窗口后检查
Get-Process python -ErrorAction SilentlyContinue
# → 应该没有残留
```

---

## 八、常见坑与排查

| 现象 | 真实原因 | 排查/修复 |
|---|---|---|
| `net::ERR_FILE_NOT_FOUND` 请求 `file:///api/xxx` | `resolvePort()` 在 `createWindow()` 之后，preload 拿到空 apiBase | 调换顺序；DevTools 里 `window.iControl.apiBase` 应是完整 URL |
| 生产包白屏，控制台 404 全部资源 | `vite.config.ts` 少了 `base: './'` | 加上；检查 `dist/web/index.html` 里 script src 是相对路径 |
| 启动页停在 0%，进度条不动 | 只订阅事件没拉当前态，后端先就绪导致事件丢失 | `onStatus()` 后立刻 `getStatus()` 补一次 |
| 健康检查通过但所有业务接口都失败 | 8765 上是上次没杀干净的僵尸后端 | 前置 `isPortFree` 检测；`Get-NetTCPConnection -LocalPort 8765` 查 PID |
| 等满 60 秒才报错，日志一片空白 | `command` 指向的 exe 不存在，spawn 层失败无 stderr | 接 `proc.on('error')`；健康检查每轮查 `proc.exitCode` |
| Python 打印中文直接崩 | Windows 控制台 GBK 编码 | `PYTHONIOENCODING=utf-8` + Python 侧 `TextIOWrapper` |
| 冻结后调某接口 → 进程数暴涨 + 端口冲突 | multiprocessing spawn 重跑了整个 exe | 模块顶部 `multiprocessing.freeze_support()` |
| 关闭窗口后 python.exe 残留 | `before-quit` 里 await 但没 `preventDefault()` | preventDefault + await stop + `app.exit(0)` |
| 打包后 `main.exe` 找不到 | 放进了 `files`（进 asar 不可执行） | 用 `extraResources`，`process.resourcesPath` 定位 |
| 安装时提示需要管理员权限 | `nsis.perMachine: true` | 改 `false`，装到用户目录 |
| 打包机能跑，客户机缺模块 | 依赖装在 user site 被漏收集 | `PYTHONNOUSERSITE=1`；装包用 `pip install --no-user` |
| 健康检查偶发超时，重启后正常 | 未 `res.resume()` 导致 socket 泄漏 | 加 `res.resume()` |
| dev 模式请求被 CORS 拦 | preload 在 dev 也注入了绝对地址 | dev 分支 `apiBase = ''`，走 Vite proxy |
| 后端在客户机上启动要 40 秒 | onefile 每次解压 + 杀软扫描 | 改 onedir；超时上限调到 60s |

Windows 上查端口占用：

```powershell
Get-NetTCPConnection -LocalPort 8765 | Select-Object OwningProcess
Get-Process -Id <PID> | Select-Object Name, Path
# 确认无误后
Stop-Process -Id <PID> -Force
```

---

## 九、方案对比

### 9.1 后端进程放哪

| 方案 | 优点 | 缺点 | 适用 |
|---|---|---|---|
| **Electron spawn 子进程**（本文） | 生命周期同生共死；端口动态；零安装依赖 | 打包体积大（Python runtime ~150MB） | 桌面交付，本文场景 |
| Windows 服务 | 后台常驻；多客户端共享 | 需管理员权限安装；升级麻烦；端口只能固定 | 服务器/多用户 |
| 独立进程手动启动 | 简单 | 用户要开两个东西；忘了启后端就报错 | 内部工具 |
| 纯前端 + WASM | 单进程 | numpy/scipy/ctypes 调 DLL 全部无解 | 纯计算类应用 |

### 9.2 前后端通信

| 方案 | 优点 | 缺点 |
|---|---|---|
| **渲染进程直连 HTTP/WS**（本文） | 零额外抽象；WebSocket/流式天然支持；后端可独立用 curl 测 | 需要处理 CORS（一行中间件） |
| 主进程 IPC 代理 | 渲染进程不接触网络 | 要重新实现超时/流式/WS；后端无法独立测试 |
| Unix socket / 命名管道 | 无端口冲突问题 | 浏览器 fetch 不支持；必须走主进程代理 |

### 9.3 端口分配

| 方案 | 冲突概率 | 复杂度 | 前端如何得知 |
|---|---|---|---|
| **固定端口** | 高 | 最低 | 硬编码 |
| **`listen(0)` 父进程探测**（本文生产） | 极低（微秒窗口） | 低 | 环境变量 → preload |
| 子进程自选 + stdout 回传 | 零 | 中 | 解析 stdout → preload |
| 端口范围顺序试探（8765→8766→…） | 低 | 中 | 环境变量 |
| 文件锁 + 端口记录文件 | 低 | 高 | 读文件 |

顺序试探法比 `listen(0)` 唯一的优势是端口可预测（方便手动 curl 调试）。如果这对你重要，可以这样写：

```typescript
async function findPortFrom(start: number, tries = 50): Promise<number> {
  for (let p = start; p < start + tries; p++) {
    if (await isPortFree(p)) return p
  }
  throw new Error(`${start}~${start + tries} 无可用端口`)
}
```

代价是多次系统调用，且在极端情况下（有人在你检测后抢走）同样有竞态。

---

## 十、最佳实践清单

**端口**

1. 生产用 `listen(0, '127.0.0.1')` 让 OS 分配，开发固定端口以配合 Vite proxy 静态配置
2. 绑定地址永远写 `127.0.0.1`，不写 `0.0.0.0` —— 避免防火墙弹窗，也是最基本的安全边界
3. 检测端口可用性用 `listen` 试探，不用 `connect`
4. spawn 前必须做端口占用前置检测，错误信息里带上排查命令
5. 重启后端复用同一端口，否则前端固化的 apiBase 会失效

**启动时序**

6. 顺序不可变：`resolvePort()` → 写 `process.env` → `createWindow()` → 异步 `launchBackend()`
7. 窗口立刻显示，后端在后台起，不要 await 后端就绪
8. 启动页先订阅事件再拉当前态，两者都要有
9. 进度条单调不减，健康检查阶段上限 95%，100% 只给 ready
10. 路由层强制入口在启动页，改 hash 要在 `createWebHashHistory()` 之前

**子进程**

11. `stdio: ['ignore', 'pipe', 'pipe']` + `windowsHide: true`
12. 三个日志源都要接：`error` 事件、stdout、stderr
13. 健康检查每轮先查 `proc.exitCode`，秒退场景 1 秒内失败而不是等满超时
14. `res.resume()` 消费响应体，防 socket 泄漏
15. 用 `stopping` 标志区分主动停止与崩溃
16. `before-quit` 里 `preventDefault()` + await stop + `app.exit(0)`
17. 单实例锁放在文件最顶层
18. 日志尾部缓冲 200 行放内存，通过 IPC 给启动页看

**安全**

19. `contextIsolation: true` + `nodeIntegration: false`
20. preload 只暴露字符串和写死通道名的白名单方法，绝不暴露 `ipcRenderer` 本体
21. `session.setProxy({ mode: 'direct' })` 避开企业代理
22. 内网交付禁止任何 CDN / 外部 API 依赖

**打包**

23. PyInstaller 用 onedir，不用 onefile
24. 打包配置固化到版本化的 `.spec` 文件，构建脚本只管调用和复制
25. `PYTHONNOUSERSITE=1`，装包用 `pip install --no-user`
26. 模块顶部 `multiprocessing.freeze_support()`
27. Python 产物走 `extraResources`，不进 asar
28. `vite base: './'`，路由用 hash 模式
29. `nsis.perMachine: false`
30. 冻结环境下禁用 uvicorn `--reload`

---

## 附录 A：完整启动时序

```
用户双击图标
  │
  ├─ requestSingleInstanceLock() ── 失败 ──▶ 立即退出
  │
  ├─ app.whenReady()
  │
  ├─ session.setProxy({mode:'direct'})
  │
  ├─ resolvePort()
  │     dev  → 8765（固定）
  │     prod → listen(0) → 例如 54312
  │
  ├─ process.env.ICONTROL_API_BASE = 'http://127.0.0.1:54312'
  │     emit({phase:'port', percent:10})
  │
  ├─ registerBootIpc() / onBackendCrash()
  │
  ├─ createWindow()
  │     preload 求值 process.env → window.iControl
  │     加载页面 → router 强制 hash = #/splash
  │     启动页 onMounted: onStatus(apply) → apply(await getStatus())
  │     ready-to-show → 窗口显示（此时后端还没起）
  │
  └─ startBackend()  ← 不 await
        │
        ├─ isPortFree(port) ── false ──▶ throw ──▶ emit({phase:'error'})
        │                                            启动页显示重试/日志/退出
        ├─ emit({phase:'spawning', percent:25})
        │
        ├─ spawn(python, ['-m','server.main','--port','54312'])
        │     stdout/stderr → pushLog（尾部 200 行）
        │
        ├─ waitForHealthy() 循环（间隔 300ms，上限 60s）
        │     ├─ proc.exitCode !== null ──▶ throw「进程已退出」
        │     ├─ GET /health === 200 ──▶ 成功返回
        │     └─ 否则 emit({phase:'health', percent: 25→95})
        │
        └─ emit({phase:'ready', percent:100})
              启动页 router.replace('/login')

运行期：
  Python 崩溃 → proc.on('exit') 且 !stopping → crashHandler
    → bootReady ? emitBackendLost() : （启动阶段已由 waitForHealthy 处理）
    → App.vue 弹框：重启后端（复用同端口）/ 退出应用

退出：
  before-quit → preventDefault() → stopPython()
    → SIGTERM → 3s 未退 → SIGKILL → app.exit(0)
```

## 附录 B：环境变量速查

| 变量 | 设置方 | 消费方 | 说明 |
|---|---|---|---|
| `VITE_DEV_SERVER_URL` | `scripts/dev.mjs` | main.ts / preload.cts | 存在即判定为开发模式 |
| `ICONTROL_DEV_PORT` | 用户 | vite.config.ts + python-process.ts | 开发端口逃生口，两边读同一个 |
| `ICONTROL_PYTHON` | `dev.mjs` 探测 conda | python-process.ts | 开发模式 Python 解释器绝对路径 |
| `ICONTROL_API_BASE` | main.ts（开窗前） | preload.cts | 注入给前端的 HTTP 地址 |
| `ICONTROL_WS_BASE` | main.ts（开窗前） | preload.cts | 注入给前端的 WS 地址 |
| `ICONTROL_VERSION` | main.ts | preload.cts | `app.getVersion()` |
| `PYTHONIOENCODING` | spawn env | Python | 固定 `utf-8`，防中文崩溃 |
| `PYTHONNOUSERSITE` | build-python.mjs | PyInstaller | 固定 `1`，屏蔽 user site |
| `ICONTROL_DLL_CLIENT_KIND` | spawn env（可被外部覆盖） | Python settings | `mock` / `real` |

## 附录 C：IPC 通道契约

| 通道 | 方向 | 载荷 | 用途 |
|---|---|---|---|
| `boot:get-status` | invoke（渲染 → 主） | `() => BootStatus` | 拉当前启动态，防事件丢失 |
| `boot:status` | send（主 → 渲染） | `BootStatus` | 启动进度增量推送 |
| `boot:backend-lost` | send（主 → 渲染） | `{code, signal}` | 运行期后端崩溃 |
| `boot:retry` | invoke | `() => void` | 启动失败后重试 |
| `boot:restart-backend` | invoke | `() => {ok, message?}` | 运行期重启后端（同端口） |
| `boot:logs` | invoke | `() => string` | 拉后端日志尾部 |
| `boot:quit` | invoke | `() => void` | 退出应用 |

```typescript
interface BootStatus {
  phase: 'port' | 'spawning' | 'health' | 'ready' | 'error'
  percent: number    // 0-100
  message: string    // 面向用户的中文文案
  detail?: string    // error 态的技术细节
}
```

## 附录 D：关键常量

| 常量 | 值 | 位置 | 理由 |
|---|---|---|---|
| `DEV_PORT` | 8765 | python-process.ts | 与 vite proxy target 同源 |
| `HEALTH_TIMEOUT_MS` | 60000 | python-process.ts | 慢盘 + 杀软扫描下 15s 不够 |
| 健康检查轮询间隔 | 300ms | waitForHealthy | 响应速度 vs CPU 折中 |
| 单次健康请求超时 | 1000ms | http.get | 防单次 hang 住整个循环 |
| 进度区间 | [25, 95] | progressPercent | 留 5% 余量，100% 只给 ready |
| `LOG_TAIL` | 200 行 | python-process.ts | 够放一个完整 traceback |
| SIGKILL 兜底延时 | 3000ms | stopPython | 给 lifespan shutdown 的时间 |
| Vite dev 端口 | 5173 + strictPort | vite.config.ts | 主进程要用固定 URL 加载 |
