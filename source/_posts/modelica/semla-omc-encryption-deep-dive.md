---
title: 用开源 OpenModelica 加密 Modelica 模型库：SEMLA 规范、源码改造与全流程实操
date: 2026-05-25 15:30:00
tags:
  - Modelica
  - SEMLA
  - OpenModelica
  - 模型加密
  - LVE
  - 模型保护
categories:
  - 仿真建模
---

这篇文章面向需要把一套 Modelica 库交付给客户、但不愿意暴露源码、也不想被 Dymola 锁死的工程师。文章不停留在"用 packagetool 打个包"的层面，而是把 SEMLA 协议、OpenModelica 源码里的 4 个改造点、桥接代码 5 个导出函数契约、完整的运行时调用链全部拆开，配上一个能跑通的 HelloEncrypted demo 与 16 个实测踩坑的回顾。读完之后，你应该能独立把 OMC 改造出一个带加密能力的 fork，把自家库打包成 `.mol`，并能在 OMC 和 Dymola 2025x 中跨工具加载。

文中的源码引用都基于 OpenModelica `1.27.0-dev` 与 SEMLA `master`（2026-04 快照），所有命令在 Windows 11 x64 + UCRT64 上实测过。

<!-- more -->

## 一、问题：保护 Modelica 库源码的真实需求

商业级 Modelica 库典型有三类资产：

1. **物理模型方程**：往往是几年实验数据反推出来的经验关系式，是产品的核心壁垒。
2. **架构封装方式**：怎么把上千个组件拆成清晰的层级，本身就是知识。
3. **参数与配方**：写在模型默认值里的数字，可能就是工艺秘方。

把 `.mo` 直接发给客户等于把这三类资产一起发出去。Modelica 规范在 §18.9 给出了 `Protection(access=Access.hide)` 注解，但它只是"声明意图"——执行这套语义需要**编译器在加载阶段做访问控制**，并且**源文件必须以加密形式存在**，否则用户用 `cat` 就能看到方程。

Modelica 规范没有规定加密算法，每家工具历史上各做各的：

| 工具 | 加密格式 | 互操作性 |
|---|---|---|
| Dymola | 私有 `.mol`（早期） | 只能 Dymola 加载 |
| Dymola 2025x+ | SEMLA `.mol` | 可读 SEMLA 加密包 |
| SimulationX | 私有 + SEMLA（2025夏） | 双轨 |
| OpenModelica | SEMLA `.mol` | 需要打开 `OM_ENABLE_ENCRYPTION` |

SEMLA 是 Modelon 主导开源的"工具厂商间互通的加密协议"，目前是 Modelica Association 标准化候选（PR #2931）。本质上它定义了两件事：

- **MLC 容器**：`.mol` 文件长什么样、必填字段。
- **LVE 协议**：工具进程和库厂商提供的守护进程之间怎么对话。

下面我们一层一层剥开它。

## 二、SEMLA 的两层结构：MLC + LVE

理解 SEMLA 的关键在于看清它是个"容器格式 + 通信协议"的复合体，而不是单纯的"对称加密文件"。

```
┌─────────────────────────────────────────────────┐
│                工具进程（OMC / Dymola）            │
│  ┌───────────────────────────────────────────┐   │
│  │  Modelica 解析器（ANTLR3）                  │   │
│  └────────────────▲─────────────────▲────────┘   │
│                   │ 明文 .mo         │ 加密 .moc  │
│                   │                  │  → 走协议 │
│  ┌────────────────┴─────────────┐    │           │
│  │ parseEncryption.c 桥接代码     │    │           │
│  └────────────────────┬─────────┘    │           │
└─────────────────────┬─┴──────────────┴───────────┘
                      │ stdin/stdout pipe + TLS 1.2
                      ▼
┌─────────────────────────────────────────────────┐
│        LVE 守护进程（lve_win64.exe）              │
│  - 启动时校验 tool 公钥                            │
│  - 收 FILE 命令 → 解密 .moc → 回明文              │
│  - 收 FEATURE 命令 → 查 license                  │
│  - 嵌入：LVE 私钥 + tool 公钥白名单 + AES 密钥     │
└─────────────────────────────────────────────────┘
                      ▲
                      │ 嵌进 .mol 的 .library/
                      │
              ┌──────────────────┐
              │ MyLib.mol (zip)  │
              │ ├── MyLib/       │
              │ │   ├─ pkg.moc   │
              │ │   └─ ...       │
              │ └── .library/    │
              │     └─ lve_*.exe │
              └──────────────────┘
```

几点反直觉：

- **解密不在工具里做**，而是在 `.library/` 目录里**库厂商自己附带的 LVE 二进制**里做。这意味着每个加密库都自带一份解密器，工具只是消费者。
- **工具和 LVE 之间走 TLS 1.2 双向证书认证**。tool 私钥嵌在 OMC 里，LVE 嵌着 tool 公钥白名单。陌生工具连过来直接拒绝。
- **明文从不落盘**：LVE 把解密后的 `.mo` 文本从 stdout 流出去，工具读完直接喂给 ANTLR3。

这套设计的安全假设是：你逆向出 OMC 也拿不到任何库的私钥（LVE 里的 AES 密钥才是核心），逆向 LVE 才有机会破开它对应的库——而每个厂商可以为每个客户/每个版本生成不同的 LVE。

## 三、MLC 容器：`.mol` 文件的内部结构

`.mol` 就是一个普通的 zip 文件，标准结构如下：

```
HelloEncrypted.mol
└── HelloEncrypted/                  顶层包目录（必须和库名一致）
    ├── package.moc                  入口包加密（原 package.mo）
    ├── package.order                明文（元信息，工具靠它列子节点）
    ├── PublicAPI.moc
    ├── Internal/
    │   ├── package.moc
    │   ├── package.order
    │   └── SecretFormula.moc
    ├── Resources/                   资源目录不加密
    │   └── images/logo.png
    └── .library/                    SEMLA 关键目录
        ├── manifest.xml             库元数据（必填）
        ├── lve_win32.exe            LVE 二进制（按平台）
        ├── lve_win64.exe
        ├── lve_linux32
        └── lve_linux64
```

### manifest.xml 必填字段

```xml
<archive>
  <manifest version="1.0"/>
  <library id="HelloEncrypted" enabled="true">
    <title>Hello Encrypted Library</title>
    <description>Demo of SEMLA encryption.</description>
    <version number="1.0.0" build="1" date="2026-05-25"/>
    <language version="3.2"/>
    <copyright>(c) Acme Corp</copyright>
    <license>Proprietary</license>
    <encryption>
      <executable path=".library/lve_win64.exe"
                  platform="win64"
                  licensing="true"/>
    </encryption>
    <compatibility>
      <tool name="OpenModelica" minversion="1.23.0"/>
    </compatibility>
  </library>
</archive>
```

必填项是 `library.id`、`library.version.number`、`library.language.version`。`encryption/executable.platform` 列出本 `.mol` 内置了哪些平台的 LVE——跨平台分发就要把所有平台的 LVE 都打进来。

### package.order 为什么不加密

工具加载时需要先扫一遍包结构，决定加载顺序、解决类引用。如果 `package.order` 也加密，会陷入"要解密必须先启动 LVE，要启动 LVE 必须先读包结构"的鸡生蛋问题。所以 SEMLA 规定 `package.order` 与资源文件保持明文。这条规则意味着用户能看到**包的目录树和类名**，只是看不到方程——这正是规范允许的"接口可见，实现不可见"的边界。

## 四、SEMLA 协议：一次握手 + 解密交互

LVE 与工具走的是单连接、串行的命令流协议。一次完整加载库的对话：

```
工具 (OMC)                               LVE (lve_win64.exe)
   │                                          │
   │ ── 启动子进程 + TLS 1.2 双向证书握手 ──▶  │
   │                                          │
   │ ── VERSION 1 1 ─────────────────────▶  │
   │                                          │
   │ ◀── VERSION 1 1（或 NO <reason>） ─────  │
   │                                          │
   │ ── LIB /tmp/HE/HelloEncrypted ──────▶  │
   │                                          │
   │ ◀── YES ─────────────────────────────  │
   │                                          │
   │ ── FEATURE Standard ─────────────────▶  │
   │                                          │
   │ ◀── YES ─────────────────────────────  │
   │                                          │
   │ ── FILE PublicAPI.moc ───────────────▶  │
   │                                          │
   │ ◀── FILECONT <length>\n<bytes> ────────  │
   │                                          │
   │ ── FILE Internal/SecretFormula.moc ──▶  │
   │                                          │
   │ ◀── FILECONT <length>\n<bytes> ────────  │
   │                                          │
   │ ── (关闭 pipe，LVE 退出) ─────────────▶  │
   ▼                                          ▼
```

### 已实现 vs 规范定义

SEMLA 文档里规定了一组命令，但开源实现没全做。实际状态：

| 命令 | 状态 |
|---|---|
| `VERSION` `LIB` `FEATURE` `RETURNFEATURE` `FILE` `FILECONTENT` | 已实现 |
| `TOOLS` `LICENSEINFO` `LICENSE`/`RETURNLICENSE` | 仅规范定义，未实现 |

特别注意 `LICENSE`（整包许可证）这条没实现，意味着 `mlle_tool_license()` 函数在 SEMLA 当前 tool 端 API 里**不存在**。下面写桥接代码时这个坑必须知道，否则会编不过。

### 错误响应

LVE 在任何时候都可以发：

```
ERROR <code> <length>\n<msg>
```

| code | 含义 |
|---|---|
| 1 | 不认识的命令 |
| 2 | 协议版本太低 |
| 3 | LVE 不处理 licensing |
| 4 | 文件未找到 |
| 5 | 工具无权解密此文件 |
| 6 | 文件 I/O 错误 |
| 7 | License 错误 |
| 8 | 其他 |

## 五、密钥架构：3 组 4 类密钥

很多人第一次接触 SEMLA 会被密钥搞晕。其实就 4 类，分工很清晰：

| 名称 | 角色 | 嵌入位置 | 数量 |
|---|---|---|---|
| Tool 私钥 | 工具向 LVE 证身份的 SSL 私钥 | 工具二进制（OMC / Dymola） | 每个工具一对 |
| Tool 公钥 | LVE 端的工具白名单 | 每个 LVE 二进制 | LVE 嵌入所有受信工具公钥 |
| LVE 私钥 | 加/解密 `.moc` 内容的 RSA 私钥 | packagetool + LVE 都嵌入同一份 | 每批 MLC 一对 |
| Randomizer Key | 把上述密钥在二进制里再混淆 | packagetool / LVE / Tool 都用同一份 | 每批一份 |

**关键不变式**：同一批 `.mol` 用的 packagetool 与 LVE 必须用相同的 SSL 密钥 + 同一 Randomizer Key 编出来，否则跨设备运行时一定解密失败（这就是踩坑里的"P15 packagetool/LVE 来自不同 SEMLA build"）。

工程上的含义：

- **demo 阶段**：3 个密钥目录扔仓库里没所谓。
- **生产阶段**：移到公司 Vault，CI 构建时短期 token 拉取。**丢了 = 你已发出的所有 `.mol` 永久作废**——这是事实上的"加密自杀"。

## 六、OpenModelica 集成全景：4 个改造点

OpenModelica 主干**默认不带加密支持**，上游 `OM_ENABLE_ENCRYPTION` 选项是 `OFF`，并且代码里也只有占位的 `if` 块。要让 OMC 真正能加载 `.mol`，需要在它的 fork 里加 4 处改动：

```
OpenModelica/
├── OMCompiler/Parser/
│   ├── CMakeLists.txt      ← 改动 3：加 SEMLA 链接
│   └── parse.c             ← 改动 4：加 .moc 分支
├── CMakeLists.txt          ← 改动 1：OM_ENABLE_ENCRYPTION 选项
├── .gitignore              ← 改动 2：删除 /OMEncryption/ 忽略
└── OMEncryption/           ← 新增子目录
    ├── CMakeLists.txt      ← 必须存在（哪怕只是占位）
    ├── 3rdParty/
    │   └── SEMLA/          ← SEMLA 源码（submodule）
    └── Parser/
        ├── parseEncryption.c   ← 桥接代码（5 个导出函数）
        ├── mlle_*.h            ← 从 SEMLA install/include 复制
        ├── mlle_portability.h
        └── mlle_ssl.h
```

### 改动 1：顶层 CMakeLists.txt

如果上游已经有 `OM_ENABLE_ENCRYPTION`（多数现代版本有），就什么都不改，构建时显式开：

```bash
cmake -S . -B build_cmake -DOM_ENABLE_ENCRYPTION=ON ...
```

注意**不要**把默认值改成 ON——和上游 merge 时冲突最小。

### 改动 2：.gitignore

```bash
grep -n "OMEncryption" .gitignore
```

如果有 `/OMEncryption/` 行，删掉。否则你 push 的代码 CI 拉下来没有桥接代码。

### 改动 3：OMCompiler/Parser/CMakeLists.txt

定位 `if(OM_ENABLE_ENCRYPTION)` 块，完整替换为：

```cmake
if(OM_ENABLE_ENCRYPTION)
  if(WIN32)
    set(extra_ssl_libs crypt32 ws2_32)
  else()
    set(extra_ssl_libs dl pthread)
  endif()

  target_include_directories(omparse PUBLIC
    ${CMAKE_SOURCE_DIR}/OMEncryption/Parser
    ${CMAKE_SOURCE_DIR}/OMEncryption/3rdParty/SEMLA/src/common
    ${CMAKE_SOURCE_DIR}/OMEncryption/3rdParty/SEMLA/src/tool
    ${CMAKE_SOURCE_DIR}/OMEncryption/3rdParty/SEMLA/build/install/include)

  target_compile_definitions(omparse PUBLIC OM_ENABLE_ENCRYPTION)

  # 链接顺序必须是：libtool → libssl → libcrypto → 系统库
  target_link_libraries(omparse PUBLIC
    ${CMAKE_SOURCE_DIR}/OMEncryption/3rdParty/SEMLA/build/install/lib/libtool.a
    ${CMAKE_SOURCE_DIR}/OMEncryption/3rdParty/SEMLA/build/install/lib/libssl.a
    ${CMAKE_SOURCE_DIR}/OMEncryption/3rdParty/SEMLA/build/install/lib/libcrypto.a
    ${extra_ssl_libs})
endif()
```

几个细节：

- `libtool.a` 是 SEMLA 的 tool-side 静态库，**不是** GNU libtool。每次有人看到 `libtool` 都会犹豫一下，记一下这个名字。
- 链接顺序固定：`libtool` → `libssl` → `libcrypto` → 系统库。反了就是一堆未定义符号。
- **不要**用 `find_package(OpenSSL)`——会拿系统 OpenSSL，跟 SEMLA 自带的版本不同，链接出双套符号。
- 上游原始代码可能是 `target_link_libraries(omparse PUBLIC om::encrypt::libtool)`，这个 target 不存在，要完整替换。

### 改动 4：OMCompiler/Parser/parse.c

两块小改动。第一块是头部 include 桥接代码（约 395 行附近）：

```c
#ifdef OM_ENABLE_ENCRYPTION
#include "../../OMEncryption/Parser/parseEncryption.c"
#endif
```

这里 OMC 用了一个非常奇特的写法：**直接 include `.c` 源文件**，而不是头文件加链接。这是上游既定模式，目的是避免增加新的链接 target、保持 build graph 不变。spec 里禁止改它。

第二块是 `.moc` 后缀分支（约 432 行附近），把原来的"直接报错"改为"调用 LVE 解密、走 ANTLR 解析"：

```c
#ifdef OM_ENABLE_ENCRYPTION
  if (len > 3 && 0 == strcmp(fileName + len - 4, ".moc")) {
    char *output_data = parseEncryptedFile(
        fileName, langStd, strict, runningTestsuite, libraryPath, lveInstance);
    if (output_data != NULL) {
      fName = (pANTLR3_UINT8) fileName;
#if defined(ANTLR_C_VERSION_3_2)
      input = antlr3NewAsciiStringInPlaceStream(
          (pANTLR3_UINT8) output_data, strlen(output_data), fName);
#elif defined(ANTLR_C_VERSION_3_4)
      input = antlr3StringStreamNew(
          (pANTLR3_UINT8) output_data, ANTLR3_ENC_8BIT, strlen(output_data), fName);
#endif
      if (input == NULL) {
        fprintf(stderr, "Unable to open file %s\n", members.filename_C);
        free(output_data);
        return NULL;
      }
      void *result = parseStream(input, langStd, strict, runningTestsuite);
      free(output_data);     /* 关键：parseStream 之后才能 free */
      return result;
    } else {
      return NULL;
    }
  }
#else
  if (len > 3 && 0 == strcmp(fileName + len - 4, ".moc")) {
    c_add_message(NULL, -1, ErrorType_scripting, ErrorLevel_error,
        gettext("Cannot load the encrypted package. "
                "OpenModelica is not compiled with encryption support."),
        NULL, 0);
    return NULL;
  }
#endif
```

四个非平凡点必须记住：

1. **不能直接 `return parseEncryptedFile(...)`**。它返回 `char *`（明文 buffer），不是 parse tree。必须先建 ANTLR 流，再 `parseStream`。
2. **ANTLR 函数名按版本宏切换**。`antlr3NewAsciiStringCopyStream` 在 3.2 和 3.4 都不存在，链接时解析到错误地址，运行时 segfault。
3. **`free(output_data)` 必须在 `parseStream` 之后**。ANTLR 文档说"copy stream"，实测是"持有引用直到 parseStream 完成"。提前 free 段错误。
4. **大库 OOM 风险**：上一代桥接代码忘 free 这个 buffer，加载 Modelica Standard Library（几百个 `.moc`）OOM。新写一定要 free。

## 七、桥接代码 parseEncryption.c：5 个导出函数契约

桥接代码本身是个 ~300 行的 C 文件。它的工作只有一个：**把 OMC 的解析钩子翻译成 SEMLA 的 `mlle_tool_*` 调用**。SEMLA 给的 tool 端 API 已经把协议状态机做好了，桥接代码不实现协议，只搬数据。

### 全局状态

```c
/* parseEncryption.c 文件级 static */
static struct mlle_connections *lve = NULL;
```

整个 OMC 进程同时**只能**有一个 LVE 连接（SEMLA 的 `mlle_*` 用了文件级 static）。所以 OMC 的并行解析在看到 `lveInstance != NULL` 时**强制单线程**——这是上游 `parallelParseFilesWork` 的逻辑，不要去改。

### 函数 1：startLibraryVendorExecutableImpl

```c
/**
 * 启动 .library/lve_<platform> 子进程，做 TLS 握手 + 协议协商 + LIB 命令。
 *
 * @param path        解压后顶层包目录的 UTF-8 路径
 *                    例：/tmp/HelloEncrypted/HelloEncrypted
 * @param lveInstance OUT 参数。成功时 *lveInstance 指向 mlle_connections；
 *                    失败时 *lveInstance = NULL
 * @return 1 = 成功，0 = 失败
 */
int startLibraryVendorExecutableImpl(const char *path, void **lveInstance);
```

实际实现里 SEMLA 提供了一个高层 API `mlle_start_executable` 一行搞定 spawn + ssl + handshake，所以桥接代码很短：

```c
int startLibraryVendorExecutableImpl(const char *path, void **lveInstance) {
    char lve_path[PATH_MAX];
    struct mlle_error *error = NULL;
    struct mlle_connections *conn = NULL;

    /* 1. 拼接 lve 路径 */
    snprintf(lve_path, sizeof(lve_path), "%s/.library/%s", path, LVE_NAME);

#ifndef _WIN32
    /* Linux/macOS 需要先加执行位 */
    chmod(lve_path, S_IRUSR | S_IWUSR | S_IXUSR | S_IXGRP | S_IXOTH);
#endif

    /* 2. spawn + TLS + handshake 一步到位 */
    conn = mlle_start_executable(lve_path, &error);
    if (conn == NULL) {
        ENC_LOG_ERROR("Failed to start LVE: %s",
                      mlle_error_get_message(error));
        mlle_error_free(&error);
        *lveInstance = NULL;
        return 0;
    }

    /* 3. 协议版本协商 (major=1, minor=1) */
    if (!mlle_tool_version(conn, 1, 1, &error)) {
        ENC_LOG_ERROR("VERSION failed: %s",
                      mlle_error_get_message(error));
        mlle_error_free(&error);
        mlle_connections_free(&conn);
        *lveInstance = NULL;
        return 0;
    }

    /* 4. LIB 命令：传顶层包目录 */
    if (!mlle_tool_libpath(conn, path, &error)) {
        ENC_LOG_ERROR("LIB failed: %s",
                      mlle_error_get_message(error));
        mlle_error_free(&error);
        mlle_connections_free(&conn);
        *lveInstance = NULL;
        return 0;
    }

    *lveInstance = conn;
    return 1;
}
```

关键细节：

- `mlle_tool_libpath` 传**顶层包目录**（含 `.library` 子目录的父目录），不是 `.library` 本身。这是看 SEMLA `src/test/test_tool.c` 第 156 行确认的。
- 失败路径必须把已分配的 conn 释放——否则后续 retry 会僵死。
- `mlle_error` 是 SEMLA 的链式错误对象，每次调用后都要 `mlle_error_free` 否则内存泄漏。

### 函数 2：parseEncryptedFile

```c
char *parseEncryptedFile(const char *fileName,
                         int langStd,
                         int strict,
                         int runningTestsuite,
                         const char *libraryPath,
                         void *lveInstance);
```

主体：

```c
char *parseEncryptedFile(const char *fileName, int langStd, int strict,
                        int runningTestsuite, const char *libraryPath,
                        void *lveInstance) {
    struct mlle_connections *conn = (struct mlle_connections *)lveInstance;
    struct mlle_file_contents *file = NULL;
    struct mlle_error *error = NULL;
    char *raw = NULL;

    /* 1. 计算相对路径，统一为 '/' 分隔 */
    char relpath[PATH_MAX];
    strip_prefix_and_normalize(fileName, libraryPath, relpath);

    /* 2. 请求 LVE 解密 */
    file = mlle_tool_file(conn, relpath, &error);
    if (file == NULL) {
        ENC_LOG_ERROR("FILE %s failed: %s", relpath,
                      mlle_error_get_message(error));
        mlle_error_free(&error);
        return NULL;
    }

    /* 3. 读出明文 */
    size_t len = mlle_tool_get_file_size(file);
    raw = (char *)malloc(len + 1);
    if (raw == NULL) {
        mlle_file_contents_free(&file);
        return NULL;
    }
    mlle_tool_read_bytes(file, raw, len);
    raw[len] = '\0';

    /* 4. 释放 file 句柄 */
    mlle_file_contents_free(&file);

    return raw;   /* 调用方 free */
}
```

注意 `mlle_tool_file` 返回的不是 bytes 而是不透明句柄；要分三步：`get_file_size` → `read_bytes` → `mlle_file_contents_free`。早期的桥接代码版本忽略了 free，导致大库 OOM。

Windows 上的路径要把反斜杠转成 `/`，LVE 不认 `\`。`strip_prefix_and_normalize` 是个工具函数，负责做前缀剥离和正斜杠转换。

### 函数 3 & 4：feature / license 检查

```c
int checkLVEToolFeatureImpl(void *lveInstance, const char *feature) {
    struct mlle_connections *conn = (struct mlle_connections *)lveInstance;
    struct mlle_error *error = NULL;
    int ok = mlle_tool_feature(conn, feature, &error);
    if (!ok && error) {
        ENC_LOG_ERROR("FEATURE %s denied: %s", feature,
                      mlle_error_get_message(error));
    }
    mlle_error_free(&error);
    return ok ? 1 : 0;
}

int checkLVEToolLicenseImpl(void *lveInstance, const char *packageName) {
    /* SEMLA tool 端 API 没有 mlle_tool_license（规范有，实现没做）。
     * 永远返回 1，让上层走 feature 检查。 */
    (void)lveInstance;
    (void)packageName;
    return 1;
}
```

`checkLVEToolLicenseImpl` 是这套桥接代码里最容易写错的：旧团队的文档写它要调 `mlle_tool_license`，但这个函数在 SEMLA 当前 master 里**根本不存在**。直接返回 1 是正确做法。

### 函数 5：stopLibraryVendorExecutableImpl

```c
void stopLibraryVendorExecutableImpl(void *lveInstance) {
    struct mlle_connections *conn = (struct mlle_connections *)lveInstance;
    if (conn == NULL) return;
    mlle_connections_free(&conn);    /* SEMLA 内部完成关 pipe / waitpid / free */
}
```

注意签名：参数是 `void *`（不是 `void **`）。这点踩过坑——OMC 的 `.mo` 层对 stop/checkLicense/checkFeature 的 `lveInstance` 参数是 `input Option<Integer>`，按值传递；只有 `start` 的 `lveInstance` 是 output 参数，才是 `void **`。把 stop 写成 `void **` 会立刻 segfault。

### 函数签名总览

| 函数 | lveInstance 类型 | 说明 |
|---|---|---|
| `startLibraryVendorExecutableImpl` | `void **` | OUT 参数 |
| `parseEncryptedFile` | `void *` | IN |
| `checkLVEToolLicenseImpl` | `void *` | IN |
| `checkLVEToolFeatureImpl` | `void *` | IN |
| `stopLibraryVendorExecutableImpl` | `void *` | IN |

只有第一个是双指针。这条规则违反就 crash。

## 八、完整链路：从 loadEncryptedPackage 到方程求解

把上面的零件拼起来。一次 `loadEncryptedPackage("Foo.mol")` 在 OMC 内部走的完整路径：

```
loadEncryptedPackage("Foo.mol")
  └─ CevalScript.mo
       ├─ unZipEncryptedPackageAndCheckFile()       ;; 解压 .mol 到临时目录
       └─ loadFile() → loadModel() → loadModel1()
            └─ ClassLoader.loadClassFromMp()
                 ├─ Parser.startLibraryVendorExecutable()
                 │    └─ external "C": startLibraryVendorExecutableImpl()
                 │         ├─ mlle_start_executable(lve_path)
                 │         │    ├─ fork/spawn 子进程
                 │         │    ├─ ssl_setup_tool()
                 │         │    └─ tool_perform_handshake()
                 │         ├─ mlle_tool_version()
                 │         └─ mlle_tool_libpath()
                 │
                 ├─ Parser.parallelParseFiles()
                 │    └─ 检查 lveInstance ≠ NULL → 强制单线程
                 │         loadFileThread() → parallelParseFilesWork()
                 │              → Parser.parse() → parsebuiltin()
                 │              → ParserExt.parse() → ParserExt_parse()
                 │              → parseFile() → 检测 .moc 后缀 → parseEncryptedFile()
                 │                   ├─ mlle_tool_file()           ;; 请求解密
                 │                   ├─ mlle_tool_get_file_size()
                 │                   └─ mlle_tool_read_bytes()
                 │                        ↓ 明文 buffer
                 │                        antlr3StringStreamNew()
                 │                        parseStream() → Absyn.Program
                 │                        free(output_data)
                 │
                 └─ Parser.stopLibraryVendorExecutable()
                      └─ stopLibraryVendorExecutableImpl()
                           └─ mlle_connections_free()
                                 ├─ SSL_shutdown
                                 ├─ close pipe FD
                                 ├─ waitpid 子进程
                                 └─ free 内部缓冲
```

LVE 服务端（`lve_win64.exe`）同时在跑这个循环：

```
lve_main() / mlle_lve_receive() loop:
  ssl_setup_lve()
  lve_perform_handshake()
  while !shutdown:
    mlle_lve_validate_pubkey()      ;; 用 global_tool_pub_key 比对白名单
    mlle_lve_handle_command():
      if FILE:
        mlle_lve_file()
          ├─ mlle_io_read_file()   ;; 读 .moc
          ├─ mlle_cr_decrypt()     ;; 用 LVE 私钥解密
          └─ mlle_send_length_form()
      if FEATURE: 调 license_manager
      if VERSION / LIB / RETURNFEATURE: 走对应分支
```

关键观察：

- **并行解析强制串行**：因 LVE 连接是单连接，OMC 看到 `lveInstance != NULL` 自动切单线程。
- **解密在 LVE 进程里做**：明文从 pipe 流回 OMC，OMC 拿到的是 `char *`，不落盘。
- **LVE 退出时机**：`Parser.stopLibraryVendorExecutable()` 在 `loadClassFromMp` 末尾调用，所以一次加载完一个库 LVE 就退出。加载下个库再 spawn 一个新的。

## 九、动手 Demo：从零打包 HelloEncrypted.mol

下面是一个能跑通的最小 demo。完整流程假定你已经按 §六、§七 改完了 OMC 源码，并且 SEMLA 已经编完（产物在 `OMEncryption/3rdParty/SEMLA/build/install/`）。

### 9.1 写 demo 库源码

```bash
mkdir -p /c/dev/HelloEncrypted/HelloEncrypted/Internal
cd /c/dev/HelloEncrypted/HelloEncrypted
```

`package.mo`（顶层包，文档可见）：

```modelica
within ;
package HelloEncrypted "演示加密库（看得见这段文档）"
  extends Modelica.Icons.Package;
  annotation(
    version="1.0.0",
    Documentation(info="<html>
<p>这个包导出 <code>PublicAPI</code>，内部计算被加密。</p>
</html>"),
    Protection(access=Access.documentation));
end HelloEncrypted;
```

`package.order`：

```text
PublicAPI
Internal
```

`PublicAPI.mo`（接口可见、方程不可见）：

```modelica
within HelloEncrypted;
model PublicAPI "对外接口（接口可见，方程不可见）"
  parameter Real gain = 2.0 "增益系数";
  Modelica.Blocks.Interfaces.RealInput u "输入";
  Modelica.Blocks.Interfaces.RealOutput y "输出 = 内部秘密公式(u, gain)";
protected
  HelloEncrypted.Internal.SecretFormula sf(k=gain);
equation
  connect(u, sf.u);
  connect(sf.y, y);
  annotation(
    Documentation(info="<html>用户可读到这段说明，但 SecretFormula 内部完全不可见。</html>"),
    Protection(access=Access.documentation));
end PublicAPI;
```

`Internal/package.mo`：

```modelica
within HelloEncrypted;
package Internal "内部实现 - 用户看不到"
  extends Modelica.Icons.InternalPackage;
  annotation(Protection(access=Access.hide));
end Internal;
```

`Internal/package.order`：

```text
SecretFormula
```

`Internal/SecretFormula.mo`（核心算法）：

```modelica
within HelloEncrypted.Internal;
model SecretFormula "这就是核心算法（加密后用户看不到方程）"
  parameter Real k = 1.0;
  Modelica.Blocks.Interfaces.RealInput u;
  Modelica.Blocks.Interfaces.RealOutput y;
equation
  /* 假装这是商业秘密 */
  y = k * u + 0.5 * sin(time) - 0.1 * u^2;
  annotation(Protection(access=Access.hide));
end SecretFormula;
```

测试模型（不会进 `.mol`）`/c/dev/HelloEncrypted/TestRun.mo`：

```modelica
model TestRun "用 HelloEncrypted.PublicAPI 做仿真"
  HelloEncrypted.PublicAPI api(gain=3.0);
  Modelica.Blocks.Sources.Sine src(amplitude=1, f=1);
equation
  connect(src.y, api.u);
end TestRun;
```

`Annotation(Protection(access=...))` 这套是 Modelica 规范 §18.9 的开关：

| 值 | 用户能看到的 |
|---|---|
| `Access.hide` | 完全不可见 |
| `Access.documentation` | 图标 + 文档可见，equation 不可见 |
| `Access.packageText` | 全部可见（**绝不要用**） |

OM 和 Dymola 都遵守这套，所以一份 `.mol` 跨工具行为一致。

### 9.2 准备 LVE

packagetool 加密时需要在库的 `.library/` 目录中找到 LVE：

```bash
SEMLA_BLD=/c/dev/OpenModelica/OMEncryption/3rdParty/SEMLA/build
mkdir -p /c/dev/HelloEncrypted/HelloEncrypted/.library
cp $SEMLA_BLD/install/bin/LVE/lve_win64.exe \
   /c/dev/HelloEncrypted/HelloEncrypted/.library/
```

### 9.3 加密打包

写 `/c/dev/HelloEncrypted/build.mos`：

```modelica
loadModel(Modelica);                                          getErrorString();
loadFile("C:/dev/HelloEncrypted/HelloEncrypted/package.mo");  getErrorString();
buildEncryptedPackage(HelloEncrypted, true);                  getErrorString();
```

执行（注意 `APPDATA` 不可缺）：

```bash
export OPENMODELICAHOME=/c/dev/OpenModelica/build_cmake/install_cmake
export APPDATA=/c/Users/$(whoami)/AppData/Roaming
cd /c/dev/HelloEncrypted
$OPENMODELICAHOME/bin/omc.exe build.mos
```

期望输出：

```text
true
""
true
""
true       ← buildEncryptedPackage 成功，关键！
""
```

`HelloEncrypted.mol` 生成在当前目录，约 2 MB。

### 9.4 验证 .mol 结构

```bash
unzip -l /c/dev/HelloEncrypted/HelloEncrypted.mol
```

应当看到：

```text
HelloEncrypted/package.moc
HelloEncrypted/package.order
HelloEncrypted/PublicAPI.moc
HelloEncrypted/Internal/package.moc
HelloEncrypted/Internal/package.order
HelloEncrypted/Internal/SecretFormula.moc
HelloEncrypted/.library/manifest.xml
HelloEncrypted/.library/lve_win64.exe
```

`.mo` → `.moc`，`package.order` 与 `manifest.xml` 保持明文。

## 十、验证加密效果：源码不可见、文档可读、仿真可跑

加密最终要回答三个问题：

1. **源码够隐藏吗？**
2. **接口和文档够清晰吗？**
3. **加密后还能正常仿真吗？**

### 10.1 源码不可见

```modelica
loadModel(Modelica);                                                 getErrorString();
loadEncryptedPackage("C:/dev/HelloEncrypted/HelloEncrypted.mol");    getErrorString();
list(HelloEncrypted.PublicAPI);
list(HelloEncrypted.Internal.SecretFormula);
getDocumentationAnnotation(HelloEncrypted.PublicAPI);
```

实测结果：

| 命令 | 输出 |
|---|---|
| `list(PublicAPI)` | `""`（空） |
| `list(SecretFormula)` | `""`（空） |
| `getDocumentationAnnotation(PublicAPI)` | `{"<html>用户可读到这段说明...</html>", "", ""}` |

`list()` 返回空字符串就是 Modelica 规范要求的"hide"语义；同时文档 annotation 仍然可读，这是 `Access.documentation` 的设计意图。

### 10.2 仿真可跑

```modelica
loadModel(Modelica);                                                 getErrorString();
loadEncryptedPackage("C:/dev/HelloEncrypted/HelloEncrypted.mol");    getErrorString();
loadFile("C:/dev/HelloEncrypted/TestRun.mo");                        getErrorString();
simulate(TestRun, stopTime=2.0);                                     getErrorString();
```

`simulate` 应返回成功，`TestRun_res.mat` 生成在当前目录。仿真结果与原始 `.mo` 完全一致。

### 10.3 flat code 侧信道检查

这是很多人会忽略但**至关重要**的一步：OMC 在 `instantiateModel` 阶段会把整个模型展平。如果加密路径没有屏蔽这阶段，flat code 里仍然能看到原方程：

```bash
cat > test_flat.mos <<'EOF'
loadModel(Modelica);                                              getErrorString();
loadEncryptedPackage("C:/dev/HelloEncrypted/HelloEncrypted.mol"); getErrorString();
loadFile("C:/dev/HelloEncrypted/TestRun.mo");                     getErrorString();
instantiateModel(TestRun);
EOF
$OPENMODELICAHOME/bin/omc.exe test_flat.mos 2>&1 | grep "0.5.*sin\|0.1.*u\^2"
```

期望：grep 无输出。如果秘密方程出现在 flat code 中，说明 OM 的加密路径在 instantiate 时未屏蔽——需要 patch OM 或者在源码端补 `final` / `protected` 多加一层。

## 十一、踩坑实录：8 个非平凡的坑

这一节列的是实测才会碰到、文档里基本找不到答案的坑。完整 16 个坑在 [Step-by-step playbook](https://github.com/yourorg/omc-semla-howto) 里有，这里挑最关键的。

### P1. cmake 报 "Target is 32 bits - not supported"

**症状**：

```text
-- CMAKE_SIZEOF_VOID_P=
CMake Error at CMakeLists.txt:55 (message):
  Target is 32 bits - not supported
```

**根因**：不在 UCRT64 环境中。普通 bash / mingw64 / msys shell 下，cmake 检测不到 `CMAKE_SIZEOF_VOID_P`（空值），SEMLA 把空值当作非 64 位。

**解决**：必须在 `C:\OMDevUCRT\tools\msys\ucrt64.exe` 中运行。验证：`gcc -dumpmachine` 应输出 `x86_64-w64-mingw32`。

### P3. OpenSSL configure 报 "perl doesn't produce Unix like paths"

**症状**：

```text
This perl implementation doesn't produce Unix like paths
This Perl version: 5.38.2 for MSWin32-x64-multi-thread
```

**根因**：UCRT64 自带的 perl 是 Windows 原生版本（`/ucrt64/bin/perl`，`MSWin32-x64-multi-thread`），但 OpenSSL configure 需要 MSYS2 版本（`/usr/bin/perl`，`x86_64-msys-thread-multi`）。

**解决**：

```bash
export PATH=/usr/bin:$PATH
which perl                 # 应显示 /usr/bin/perl
perl --version             # 应显示 x86_64-msys-thread-multi
```

### P4. SEMLA packagetool 报 "conflicting types for closeZipArchive"

**症状**：编译到 89% 报：

```text
error: conflicting types for 'closeZipArchive'; have 'void(struct zip_t *)'
```

**根因**：`src/packagetool/utils.h` 在函数签名里用了 `struct zip_t *` 但没 include `zip.h` 也没前向声明。GCC 14 把每个函数参数的前向声明当作独立类型。

**解决**：在 `utils.h` 的 `#include <mlle_cr_decrypt.h>` 之后加：

```c
struct zip_t;
```

### P10. libffi cmake 报 "Unknown host"

**症状**：cmake 配置到 `OMCompiler/3rdParty/libffi/.cmake/configure_platform.cmake:42` 时报 `Unknown host.`。

**根因**：MSYS Makefiles 生成器下 `CMAKE_SYSTEM_PROCESSOR` 为空字符串，libffi 的所有 `HOST_ARCH MATCHES` 条件都不匹配。

**解决**：cmake 加 `-DTARGET_PLATFORM=X86_WIN64`，直接跳过 libffi 的自动检测：

```bash
cmake -S . -B build_cmake \
  -DCMAKE_BUILD_TYPE=Release \
  -DTARGET_PLATFORM=X86_WIN64 \      # <─ 关键
  -DOM_ENABLE_ENCRYPTION=ON \
  -DOM_USE_CCACHE=OFF
```

### P13. loadEncryptedPackage segfault（ANTLR 函数不存在）

**症状**：`loadEncryptedPackage` 立即 segfault（exit code 139）。

**根因**：`parse.c` 的 `.moc` 分支里用了 `antlr3NewAsciiStringCopyStream`——这函数在 OMC 使用的 ANTLR 3.2 和 3.4 中都**不存在**。链接时解析到错误地址，运行时 crash。

**解决**：用版本宏选择正确函数：

```c
#if defined(ANTLR_C_VERSION_3_2)
  input = antlr3NewAsciiStringInPlaceStream(
      (pANTLR3_UINT8) output_data, strlen(output_data), fName);
#elif defined(ANTLR_C_VERSION_3_4)
  input = antlr3StringStreamNew(
      (pANTLR3_UINT8) output_data, ANTLR3_ENC_8BIT, strlen(output_data), fName);
#endif
```

### P14. stopLibraryVendorExecutable segfault（`void **` vs `void *`）

**症状**：`loadEncryptedPackage` 加载成功，清理阶段 segfault。GDB backtrace：

```text
#0 mlle_connections_free()
#1 ParserExt_stopLibraryVendorExecutable()
```

**根因**：OMC 的 `.mo` 层对 `stop` / `checkLicense` / `checkFeature` 的 `lveInstance` 参数是按值传递（`void *`），但桥接代码声明成了 `void **`。把 `void *` 当 `void **` 解引用，读到垃圾地址。

GDB 现场：

```text
startLVE: *lveInstance = 0x...3ec0          ← 正确指针
stopLVE:  lveInstance  = 0x...3ec0          ← OMC 传的是值
          *lveInstance = 0x0000000500000004 ← 解引用得到垃圾 → crash
```

**解决**：除 `start` 外其他 4 个函数的 `lveInstance` 都改成 `void *`：

```c
/* 错（crash） */
void stopLibraryVendorExecutableImpl(void **lveInstance);
/* 对 */
void stopLibraryVendorExecutableImpl(void *lveInstance);
```

### P15. packagetool 报 "No LVE was found"

**症状**：`buildEncryptedPackage` 返回 false，错误 `No LVE was found. Encryption not possible.`

**根因**：`packagetool.exe` 找 LVE 时是从**自身可执行文件所在目录的 `LVE/` 子目录**读取（即 `omc-semla/LVE/lve_win64.exe`）。

**解决**：拷贝 `lve_win64.exe` 时**两个位置**都要放：

```bash
mkdir -p $OPENMODELICAHOME/bin/omc-semla
mkdir -p $OPENMODELICAHOME/bin/omc-semla/LVE
cp $SEMLA_BLD/install/bin/LVE/lve_win64.exe $OPENMODELICAHOME/bin/omc-semla/
cp $SEMLA_BLD/install/bin/LVE/lve_win64.exe $OPENMODELICAHOME/bin/omc-semla/LVE/
```

前者供 OMC 运行时使用，后者供 packagetool 加密打包时查找。

### P16. PEM 文件 CRLF 行尾导致 TLS 握手失败

**症状**：编译都过，运行时 `loadEncryptedPackage` 在 LVE 启动后立即 SSL handshake 失败。

**根因**：Windows 上 git clone 默认 `core.autocrlf=true`，PEM 文件被加了 CRLF。SEMLA 把 PEM 内嵌进二进制时把 CRLF 也嵌进去了，运行时 OpenSSL 解析 PEM 失败。

**解决**：

1. 在 Step 1 一开始就设：

```powershell
git config --global core.eol lf
git config --global core.autocrlf input
```

2. 已生成的 PEM 强制 LF：

```bash
cd /c/dev/OpenModelica/OMEncryption/3rdParty/SEMLA/build
dos2unix private_key_path/private_key_tool.pem
dos2unix private_key_lve_path/private_key_lve.pem
dos2unix public_keys_path/public_key_tool.pem
```

## 十二、跨工具：Dymola 2025x 加载

SEMLA 的卖点是跨工具，所以同一份 `.mol` 应该能在 Dymola 中加载。这条路并不平坦——Dymola 必须先把它的真实公钥加进 SEMLA LVE 白名单。

### 12.1 前置条件

- Dymola **2025x 或更高**（2024 及更早不支持 SEMLA）
- Windows x64（`.mol` 内嵌的是 `lve_win64.exe`）
- Dymola 真实公钥已加进 SEMLA `TOOLS_PUBLIC_KEYS_DIRECTORY`，并重新编 SEMLA

### 12.2 获取 Dymola 公钥

Dymola 公钥嵌在 Dymola 的可执行文件里。常规获取方式：

1. Modelon 提供的 SEMLA 公钥包（厂商可申请）
2. 反向工程从 Dymola.exe 提取（合规问题，不推荐）
3. 走 Modelon Impact 的 SEMLA SDK，里面有官方密钥分发流程

拿到 `public_key_dymola.pem` 后，放进：

```bash
cp public_key_dymola.pem \
   /c/dev/OpenModelica/OMEncryption/3rdParty/SEMLA/build/public_keys_path/
```

然后**重新编 SEMLA**——LVE 二进制要把 Dymola 公钥嵌进去：

```bash
cd /c/dev/OpenModelica/OMEncryption/3rdParty/SEMLA/build
cmake --build . --config Release --target install
```

**关键**：每次改 `public_keys_path/`，**packagetool 和 LVE 必须同一次 build 出来**，否则 `random_key_file.h` 不一致，packagetool 加密的 `.moc` LVE 解不开。

### 12.3 加载步骤

1. 启动 Dymola 2025x
2. File → Load... → 文件类型选 All files (*.*) → 选 `.mol`
3. 验证：库出现在 Packages 浏览器，Internal 节点不出现，public model 的 equation 段为空

### 12.4 常见 Dymola 错误

| 错误信息 | 含义 |
|---|---|
| "LVE does not recognize Dymola as valid tool" | Dymola 公钥未加进白名单 |
| "Suppressed errors for encrypted .moc" | Modelica 库依赖未满足（先 loadLibrary Modelica） |
| "Failed to decrypt file ... might be corrupted" | packagetool 与 LVE 来自不同 SEMLA build，密钥不匹配 |

## 十三、生产化路线：从 dummy 到真混淆

跑通 demo **绝不等于**可以发给客户。SEMLA 默认带的 obfuscator 和 license_manager 都是 dummy，离生产差三个量级。

### 13.1 替换 dummy obfuscator

默认的 `src/obfuscators/dummy/` 不混淆，AES 密钥几乎明放在 `lve_win64.exe` 里，反编译十分钟就能拿到。

```bash
mkdir -p src/obfuscators/yslab
# 实现 mlle_obfuscator.h 里规定的接口
# 至少做：把嵌入到二进制里的 key/iv 字节通过自定义 shuffle / XOR 反向加载
cmake ... -DOBFUSCATOR=.../src/obfuscators/yslab
```

策略上：**每个 release 换 obfuscator 版本**，使破解成本随版本上升而上升。

### 13.2 替换 dummy license_manager

默认的 `src/license_managers/testingdummy/` 永远返回 YES。生产替换为：

- 接 FlexNet / RLM / 自研 license server
- 或最简版"机器码 + 到期日 + feature 列表"签名文件

License 检查逻辑在 LVE 端运行，所以可以做"启动时联网激活、本地缓存到期"的策略。

### 13.3 密钥进 Vault

3 个密钥目录从 git 移除，CI 构建时短期 token 拉取。同时建立"密钥换代记录"：哪一批 `.mol` 用哪一对密钥编出来的，新版本怎么和老版本平滑迁移。

### 13.4 flat code 防泄露

按 §10.3 跑 `instantiateModel`，grep 内部方程是否泄露。如果泄露：

- 在源码端补 `final` / `protected`（最低成本）
- patch OMC 的 instantiate 阶段（复杂，但根本）

## 十四、与 Dymola 私有加密的对比

什么时候选 SEMLA、什么时候选其他方案？

| 维度 | Dymola 私有 `.mol`（旧） | SEMLA `.mol`（开源） | 不加密 `.mo` |
|---|---|---|---|
| 工具锁定 | 只能 Dymola | OMC + Dymola 2025x + Impact + SimulationX 2025 | 任意 |
| 加密算法 | 私有，黑盒 | AES-256-CBC + RSA + TLS 1.2，可审计 | 无 |
| Feature 级 license | 支持 | 支持 | 不适用 |
| 跨平台 LVE | 是 | 是（按平台打包多份） | 不适用 |
| 自研加密强度 | 不可改 | 可改 obfuscator + license_manager | 不适用 |
| 学习成本 | 低（GUI 点点） | 高（需要编 OMC + SEMLA） | 零 |
| 商业绑定 | 必须买 Dymola 授权 | 无（BSD-3-Clause） | 无 |

选 SEMLA 的典型场景：

- 想给客户多种工具选择（OMC 免费、Dymola 商用）
- 想自己控制密钥和混淆算法
- 想接自家 license server

选 Dymola 私有方案：

- 公司全套都已经买了 Dymola，且不打算给非 Dymola 用户
- 不想搞编译链路、想最快出包

## 十五、最佳实践清单

落地时直接照抄的硬规则：

### 加密前

- [ ] 每个需要保护的 class 都加 `Protection(access=Access.hide)` 或 `Access.documentation`
- [ ] `package.order` 完整列出所有子节点（packagetool 靠它确定文件列表）
- [ ] 加密前先用普通 `loadFile + simulate` 跑通，确保源码端无 bug
- [ ] `manifest.xml` 的 `compatibility/tool/minversion` 写明最低 OMC 版本

### 加密时

- [ ] packagetool 和 LVE 必须来自**同一次** SEMLA build，否则密钥不匹配
- [ ] `.library/` 下确保对应平台的 LVE 都打包了
- [ ] 跨平台分发：Linux LVE 需要 `chmod +x` 标志位（packagetool 会做，但要 verify）
- [ ] PEM 文件强制 LF 行尾（`dos2unix`）

### 加密后

- [ ] `list()` 验证 hide class 返回空
- [ ] `simulate` 验证仿真结果与原始 `.mo` 一致
- [ ] `instantiateModel` flat code 不含秘密方程
- [ ] Dymola 2025x 加载（如果跨工具）
- [ ] Manifest 中标的 `language version` 与实际 `.mo` 兼容

### 密钥管理

- [ ] 3 个密钥目录**绝不**进公开仓库
- [ ] CI 构建时短期 token 拉取，不长期凭证
- [ ] 每次密钥更新做一次"客户清单"——已发 `.mol` 必须重新打包并通知
- [ ] 建立密钥换代记录（哪个版本用哪批密钥）

### 生产前 checklist

- [ ] 替换 dummy obfuscator
- [ ] 替换 dummy license_manager（接 FlexNet / RLM / 自研）
- [ ] 移除 LVE 中的调试日志（`fopen/fprintf` 调试代码）
- [ ] flat code 防泄露已 patch
- [ ] 已在客户实际环境（不是开发机）走通整套流程

## 附录 A：核心命令速查

```bash
# 生成 3 套密钥
openssl genrsa -out private_key_path/private_key_tool.pem 4096
openssl genrsa -out private_key_lve_path/private_key_lve.pem 4096
openssl rsa -pubout -in private_key_path/private_key_tool.pem \
            -out public_keys_path/public_key_tool.pem
dos2unix private_key_path/*.pem private_key_lve_path/*.pem public_keys_path/*.pem

# SEMLA 配置
cmake "$SEMLA_SRC" \
  -DCMAKE_INSTALL_PREFIX="$SEMLA_BLD/install" \
  -DDECRYPTOR="$SEMLA_SRC/decryptors/default" \
  -DLICENSE_MANAGER="$SEMLA_SRC/license_managers/testingdummy" \
  -DOBFUSCATOR="$SEMLA_SRC/obfuscators/dummy" \
  -DTOOL_PRIVATE_KEY_DIRECTORY="$SEMLA_BLD/private_key_path" \
  -DLVE_KEYS_DIRECTORY="$SEMLA_BLD/private_key_lve_path" \
  -DTOOLS_PUBLIC_KEYS_DIRECTORY="$SEMLA_BLD/public_keys_path" \
  -DDOWNLOADED_OPENSSL_SOURCE_URL="file://C:/dev/openssl-3.0.14.tar.gz" \
  -DDOWNLOADED_ZIP_SOURCE_URL="file://C:/dev/zip-v0.3.3.tar.gz" \
  -G "MSYS Makefiles"
cmake --build . --config Release --target install

# OMC 配置
cmake -S . -B build_cmake -Wno-dev -G "MSYS Makefiles" \
  -DCMAKE_BUILD_TYPE=Release \
  -DTARGET_PLATFORM=X86_WIN64 \
  -DOM_ENABLE_ENCRYPTION=ON \
  -DOM_ENABLE_GUI_CLIENTS=OFF \
  -DOM_USE_CCACHE=OFF
make -C build_cmake -j4 install

# SEMLA 产物拷贝
mkdir -p $OPENMODELICAHOME/bin/omc-semla/LVE
cp $SEMLA_BLD/install/bin/packagetool.exe  $OPENMODELICAHOME/bin/omc-semla/
cp $SEMLA_BLD/install/bin/LVE/lve_win64.exe $OPENMODELICAHOME/bin/omc-semla/
cp $SEMLA_BLD/install/bin/LVE/lve_win64.exe $OPENMODELICAHOME/bin/omc-semla/LVE/

# 一键加密
omc.exe << 'EOF'
loadModel(Modelica);
loadFile("path/to/MyLib/package.mo");
buildEncryptedPackage(MyLib, true);
EOF
```

## 附录 B：5 个桥接函数签名速查

```c
/* lveInstance 是 void**（OUT 参数） */
int  startLibraryVendorExecutableImpl(const char *path, void **lveInstance);

/* lveInstance 是 void*（IN） */
char *parseEncryptedFile(const char *fileName, int langStd, int strict,
                         int runningTestsuite, const char *libraryPath,
                         void *lveInstance);

int  checkLVEToolLicenseImpl(void *lveInstance, const char *packageName);
int  checkLVEToolFeatureImpl(void *lveInstance, const char *feature);
void stopLibraryVendorExecutableImpl(void *lveInstance);
```

## 附录 C：诊断决策树

`loadEncryptedPackage` 失败时按这个顺序排查：

```
1. omc 二进制带 OM_ENABLE_ENCRYPTION 符号吗？
   strings omc.exe | grep mlle_start
   ├─ 否：OMC 没编出加密支持，回 §六 检查 4 处改动
   └─ 是 → 2

2. .mol 内有 .library/lve_<platform> 吗？
   unzip -l xx.mol | grep lve
   ├─ 否：打包时漏拷 LVE，回 §9.2
   └─ 是 → 3

3. LVE 子进程能启动吗？
   setCommandLineOptions("-d=encryption")
   重新 loadEncryptedPackage 看日志
   ├─ "Failed to start LVE"：路径错或权限问题
   └─ "VERSION/LIB failed" → 4

4. PEM 文件行尾对吗？
   file private_key_*.pem | grep CRLF
   ├─ 是 CRLF：dos2unix 后重编 SEMLA
   └─ LF → 5

5. packagetool 和 LVE 同一次 build 吗？
   diff <(sha256sum packagetool.exe) <(sha256sum 上次 build)
   ├─ 不同 build：重新 build SEMLA + 重新打包
   └─ 同一 build → 6

6. Dymola 公钥已加进白名单吗？（仅 Dymola 加载时）
   ls public_keys_path/
   ├─ 没有 public_key_dymola.pem：加进去重编 SEMLA
   └─ 有 → 提交 issue 到 SEMLA 仓库
```

## 收尾

SEMLA + OpenModelica 这条路的核心价值是**给 Modelica 库厂商一条不绑定 Dymola 的加密路径**。代价是要自己维护一份 OMC fork、自己管密钥、自己替换 obfuscator——但换来的是工具链的自主权，以及"开源审计的安全保证"。

如果你的库会卖给客户、客户工具栈混合、且你想长期维持产品独立性，这条路值得走。如果你只是想内部团队用 Dymola，那直接 Dymola 私有格式更省事。

完整源码模板（含 `parseEncryption.c` 参考实现、`.gitignore` patch、CI 构建脚本）我在跟进的内部知识库里维护，后续会陆续把可以公开的部分整理到 GitHub。下一步打算写两篇姊妹文：一是「自研 obfuscator 怎么做到逆向成本平方级提升」，二是「LVE 接入 License Server 的工程实践」。

### 参考资料

- SEMLA 协议规范：<https://github.com/modelon-community/SEMLA/blob/master/doc/SEMLA.md>
- Modelica Association 标准化 PR：<https://github.com/modelica/ModelicaSpecification/pull/2931>
- Modelica 规范 §18.9 Protection
- OpenModelica User Guide §Encryption：<https://openmodelica.org/doc/OpenModelicaUsersGuide/latest/encryption.html>
- 工具支持矩阵：<https://github.com/modelon-community/SEMLA/blob/master/ToolSupport.md>
