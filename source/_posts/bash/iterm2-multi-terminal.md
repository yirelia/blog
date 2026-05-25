---
title: iTerm2 多终端管理完全指南：从快捷键到工作流
date: 2026-05-15 10:00:56
tags: [iTerm2, 终端, macOS, 效率, 快捷键, zsh]
category: Bash/Shell
---

每天敲命令的时间加起来超过两小时的人，终端就是 IDE。多数人把 iTerm2 当作"比系统 Terminal 好看一点的替代品"，开着一个窗口、一个标签、敲命令、看完关掉 —— 这跟把保时捷当电瓶车骑没区别。

iTerm2 真正值钱的是它的**多终端模型**：你可以同时持有几十个会话，按场景分组、保存布局、热键召唤、广播命令；配合 oh-my-zsh 的提示符设计、Tango Dark 这类配色，整个开发环境从被动响应变成主动编排。

这篇文章会把 iTerm2 的核心结构、所有高频快捷键、Profile / Arrangement / Hotkey Window 这些进阶能力，以及和 tmux 的边界全部讲清楚。读完你能：

- 用 5 个核心快捷键覆盖 90% 日常场景
- 设计一套自己的 Profile + Arrangement，开机即工作
- 配置一个全局热键窗口，1 秒打开终端
- 知道什么时候该上 tmux、什么时候 iTerm2 原生就够

文章配套一份速查表放在最后，建议存到 Notion / 印象笔记里随时翻。

## 一、心智模型：Window / Tab / Pane 三层结构

不理解这三层关系，所有快捷键都是死记硬背。iTerm2 的会话组织像一棵树：

```
Window  (窗口 — macOS 系统层级，每个窗口在 ⌘+`Tab` 间切换)
  └── Tab  (标签页 — 一个窗口可以有多个标签)
       └── Pane (分屏 — 一个标签可以横竖拆分成多个 Pane)
            └── Session (会话 — 每个 Pane 跑一个 shell 进程)
```

| 层级 | 隔离强度 | 典型用途 |
|---|---|---|
| Window | 最强（独立 macOS 窗口，可拖到不同桌面/屏幕） | 项目隔离、双屏工作 |
| Tab | 中等（同窗口内切换） | 不同任务（开发 / 日志 / 数据库） |
| Pane | 最弱（同屏可见） | 同任务并行（跑服务 + 看日志 + 敲命令） |

记住这个层级，后面所有快捷键都能套进去。所有"新建"动作的快捷键也遵守一个规律：

- `⌘ N` → 新 Window（最大单位）
- `⌘ T` → 新 Tab（次大单位）
- `⌘ D` / `⌘ ⇧ D` → 新 Pane（最小单位）

## 二、标签页（Tab）操作全集

Tab 是日常使用频率最高的层级。建议把以下快捷键肌肉记忆化。

### 2.1 新建与关闭

| 操作 | 快捷键 | 说明 |
|---|---|---|
| 新建标签页 | `⌘ T` | 用当前 Profile 开新标签 |
| 用指定 Profile 新建 | `⌘ ⌥ B` | 弹出 Profile 列表选择 |
| 关闭当前 Pane（如果是单 Pane 的 Tab 就连 Tab 一起关） | `⌘ W` | 谨慎使用，未确认会丢失会话 |
| 关闭其他 Tab | `⌘ ⌥ W` | 留下当前，关掉同窗口其他 |

### 2.2 切换

| 操作 | 快捷键 |
|---|---|
| 下一个标签 | `⌘ ⇧ ]` 或 `⌘ →` |
| 上一个标签 | `⌘ ⇧ [` 或 `⌘ ←` |
| 跳到第 N 个标签 | `⌘ 1` ~ `⌘ 9` |
| 跳到最后一个标签 | `⌘ 9`（即使数量超过 9，`⌘ 9` 也是末尾） |

`⌘ 1` ~ `⌘ 9` 是最被低估的快捷键。把"日志、开发、数据库、SSH"按顺序排成 Tab 1~4，肌肉记忆后跳转零成本。

### 2.3 重命名与着色

iTerm2 自动用 `username@host: pwd` 作为 Tab 标题，但项目复杂后这种自动标题信息量太大反而无效。手动命名 + 着色是关键。

| 操作 | 方式 |
|---|---|
| 手动命名当前 Tab | 双击标签栏的标题，输入新名 |
| 着色当前 Tab | 右键标签 → **Change Tab Color** |
| 在 shell 里改 Tab 标题 | `echo -ne "\033]0;我的标题\007"` |

实战中我会做一个 zsh 函数：

```zsh
# ~/.zshrc 末尾追加
title() {
  echo -ne "\033]0;$1\007"
}
```

然后 `title 数据库` 就能给当前 Tab 改名。

### 2.4 标签栏视觉优化

`⌘ ,` → **Appearance** → **Tabs**，建议改的两项：

- **Tab bar location**: Top（默认就是顶部，习惯 Chrome 风格的可以放心）
- **Show tab numbers**: 勾选。Tab 上会显示 1、2、3，配合 `⌘ N` 跳转直觉对得上

## 三、分屏（Split Pane）实战

分屏是 iTerm2 区别于系统 Terminal 的最大杀器。日常开发的三件套：跑 dev server + 看实时日志 + 敲临时命令，一个标签内分三个 Pane 是最自然的形态。

### 3.1 创建与销毁

| 操作 | 快捷键 |
|---|---|
| 左右分屏（垂直分割，新 Pane 在右） | `⌘ D` |
| 上下分屏（水平分割，新 Pane 在下） | `⌘ ⇧ D` |
| 用指定 Profile 分屏 | `⌘ ⌥ ⇧ V` / `⌘ ⌥ ⇧ H` |
| 关闭当前 Pane | `⌘ W` |

### 3.2 在 Pane 间切换

| 操作 | 快捷键 |
|---|---|
| 下一个 Pane（按创建顺序） | `⌘ ]` |
| 上一个 Pane | `⌘ [` |
| 按方向键切换 | `⌘ ⌥ ←` / `→` / `↑` / `↓` |

按方向键这一组是分屏布局复杂后最直观的方式。比如一个 Tab 拆成"左大屏 + 右上 + 右下"，从左大屏按 `⌘ ⌥ →` 进入右半边、再 `⌘ ⌥ ↓` 到右下。

### 3.3 Pane 尺寸调整

| 操作 | 快捷键 |
|---|---|
| 当前 Pane 放大到占满 Tab（再按一次还原） | `⌘ ⇧ Enter` |
| 调整 Pane 宽度 / 高度 | `⌃ ⌘ ←` / `→` / `↑` / `↓`（每次 5 个字符宽度） |

`⌘ ⇧ Enter` 是"专注模式"。同屏 4 个 Pane 时，需要专心调试某一个就放大它，调完按一次还原。

### 3.4 经典布局：开发三件套

打开一个新 Tab，依次执行：

1. `⌘ D` —— 当前 Pane 变成左半，右半新建
2. 焦点移到右半 Pane（`⌘ ⌥ →`）
3. `⌘ ⇧ D` —— 右半再拆成右上 / 右下

得到这样的布局：

```
┌─────────────────┬─────────────────┐
│                 │                 │
│                 │  右上：跑日志    │
│                 │  tail -f log    │
│                 │                 │
│  左：开发服务    ├─────────────────┤
│  npm run dev    │                 │
│                 │  右下：临时命令  │
│                 │  git / shell    │
│                 │                 │
└─────────────────┴─────────────────┘
```

之后用 `⌘ ⌥ 方向键` 在三个区域间切换，完全不用鼠标。

## 四、热键窗口（Hotkey Window）：终端的隐藏入口

热键窗口是 iTerm2 最被忽视的高价值功能：按一个全局快捷键，一个终端从屏幕顶部滑下来；再按一次，它收回去。

类比 Alfred、Spotlight —— 终端也应该是"召之即来挥之即去"的工具。每次"打开 iTerm2 → 找到窗口 → 敲命令 → 关闭"的流程，可以缩成"按一下 → 敲命令 → 再按一下"。

### 4.1 配置步骤

1. `⌘ ,` 打开 Settings
2. **Keys** 标签 → **Hotkey** 子标签
3. 勾选 **Show/hide all apps with a system-wide hotkey**
4. 点中输入框，按下你想用的组合键。常用选择：
   - `⌥ Space`（Option + 空格）—— 和 Spotlight 不冲突
   - `` ⌃ ` ``（Control + 反引号）—— 类似 VS Code 内置终端
   - `F12`（独立功能键，不和任何应用冲突）

### 4.2 专用热键窗口

更进一步，让热键窗口使用独立的 Profile：

1. 同上界面，点 **Create a Dedicated Hotkey Window...**
2. 选一个已有 Profile 或新建
3. 该 Profile 的 **Window** 子标签可调整：
   - **Style**: Full-Width Top of Screen（顶部全宽下拉）
   - **Screen**: Screen with Cursor（在当前活动屏幕显示）
   - **Space**: All Spaces（任何桌面都能召唤）

### 4.3 配置示例（导出的 JSON 关键片段）

```json
{
  "Hotkey Activated By Modifier" : false,
  "HotKey Activated By": "Option + Space",
  "Profile": {
    "Name": "Hotkey",
    "Window Type": 12,        // 12 = Full-Width Top
    "Screen": 1,              // 1 = Cursor screen
    "Space": -1,              // -1 = All Spaces
    "Hotkey Migration Strategy": 0
  }
}
```

注意 Window Type 的取值：

| 值 | 含义 |
|---|---|
| 0 | Normal |
| 1 | Full Screen |
| 11 | Top of Screen（顶部固定，非全宽） |
| 12 | Full-Width Top |
| 13 | Full-Width Bottom |

## 五、配色与主题：让终端和 shell 协调一致

终端的颜色由两部分组成：

- **iTerm2 调色板**：16 色 ANSI + 前景/背景/光标的色值
- **Shell 输出着色**：ls / git / 提示符里硬编码的颜色编号（如 `\033[1;36m` = bold cyan）

两边其实是配对关系。比如 `oh-my-zsh` 的 `robbyrussell` 主题用了 `fg_bold[green]`、`fg[cyan]` 等抽象色名，最终具体的 RGB 是由 iTerm2 调色板决定的。

### 5.1 三个主流配色方案对比

| 方案 | 背景 | 风格 | 适用场景 |
|---|---|---|---|
| **Tango Dark** | `#2E3436` 深灰黑 | 经典、对比鲜明 | oh-my-zsh 官方截图同款，最贴近 robbyrussell |
| **Solarized Dark** | `#002B36` 深青 | 柔和、低饱和 | 长时间使用、护眼 |
| **Dracula** | `#282A36` 深紫黑 | 现代、鲜艳 | 视觉冲击强、社交流行 |

### 5.2 手工生成 Tango Dark `.itermcolors`

iTerm2 的颜色预设是 plist 文件，扩展名 `.itermcolors`。每个颜色用 0~1 的浮点数表示 RGB 分量。Tango Dark 完整代码：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Ansi 0 Color</key>
    <dict>
        <key>Alpha Component</key><real>1</real>
        <key>Blue Component</key><real>0.211765</real>
        <key>Green Component</key><real>0.203922</real>
        <key>Red Component</key><real>0.180392</real>
        <key>Color Space</key><string>sRGB</string>
    </dict>
    <key>Ansi 1 Color</key>
    <dict>
        <key>Alpha Component</key><real>1</real>
        <key>Blue Component</key><real>0</real>
        <key>Green Component</key><real>0</real>
        <key>Red Component</key><real>0.8</real>
        <key>Color Space</key><string>sRGB</string>
    </dict>
    <!-- Ansi 2 ~ Ansi 15 同结构，按 Tango 标准色值填写 -->
    <key>Background Color</key>
    <dict>
        <key>Alpha Component</key><real>1</real>
        <key>Blue Component</key><real>0.211765</real>
        <key>Green Component</key><real>0.203922</real>
        <key>Red Component</key><real>0.180392</real>
        <key>Color Space</key><string>sRGB</string>
    </dict>
    <key>Foreground Color</key>
    <dict>
        <key>Alpha Component</key><real>1</real>
        <key>Blue Component</key><real>0.925490</real>
        <key>Green Component</key><real>0.933333</real>
        <key>Red Component</key><real>0.933333</real>
        <key>Color Space</key><string>sRGB</string>
    </dict>
</dict>
</plist>
```

色值换算公式：

```
浮点分量 = hex 值 / 255
例如 #CC0000 → R=204/255=0.8, G=0, B=0
```

### 5.3 应用配色

两种方式：

**方式 A：双击 .itermcolors 文件** — iTerm2 自动注册为颜色预设，然后在 `Settings → Profiles → Colors → Color Presets...` 下拉选用。

**方式 B：命令行触发**

```bash
open -a iTerm ~/Downloads/Tango-Dark.itermcolors
```

### 5.4 让 oh-my-zsh 提示符显示用户名

`robbyrussell` 原始提示符不显示 `user@host`，单机够用，但 SSH 到多台机器时很容易搞混当前是哪台。在 `.zshrc` 末尾追加一行就够：

```zsh
# 在 source $ZSH/oh-my-zsh.sh 之后追加 user@host
PROMPT='%{$fg_bold[green]%}%n@%m%{$reset_color%} '"$PROMPT"
```

关键点：

- `%n` = 当前用户名，`%m` = 短主机名
- 单引号包裹 + `"$PROMPT"` 拼接 —— 保留原 PROMPT 在右侧
- 必须在 `source $ZSH/oh-my-zsh.sh` 之后，否则 PROMPT 还没被主题赋值

效果：

```
yangrui@MacBook ➜ project git:(master) ✗
```

## 六、Profile 体系：为不同场景定义专属环境

Profile 是 iTerm2 的"配置单元"，一个 Profile 包含：

- 字体、字号、行高
- 配色方案
- 透明度、模糊度
- 启动命令、工作目录
- 环境变量
- 标签页颜色
- 触发器（Triggers）

为不同场景建不同 Profile，能让"上下文切换"在视觉上一秒识别。

### 6.1 推荐的 Profile 分组

| Profile 名 | 颜色 | 用途 |
|---|---|---|
| Local | Tango Dark | 默认本地开发 |
| Production-SSH | Dracula + 红边框 | 登录生产服务器，红色提醒"危险" |
| Database | Solarized Dark | psql / mysql 连接 |
| Hotkey | Tango Dark + 半透明 | 全局下拉终端 |

### 6.2 创建生产环境 Profile（带视觉警告）

`Settings → Profiles → +` 新建：

- **Name**: Production-SSH
- **General → Command**: Login shell → 改为 `ssh prod-user@prod.example.com`
- **Colors**: 加载 Dracula 预设
- **Window → Transparency**: 0%（不要透明，避免误操作）
- **Terminal → Notifications**: 勾选 **Silence bell**（关闭蜂鸣，但保留视觉震动）
- **Advanced → Tab Color**: 红色（视觉危险提示）

之后 `⌘ ⌥ B` → 选 Production-SSH，标签变红，肉眼立即识别"当前在生产环境"。

### 6.3 Profile 自动选择规则（Dynamic Profiles）

把 Profile 写成 JSON 放到 `~/Library/Application Support/iTerm2/DynamicProfiles/` 下，iTerm2 启动时自动加载。优势：可纳入 dotfiles 仓库版本管理。

示例 `profiles.json`：

```json
{
  "Profiles": [
    {
      "Name": "Production-SSH",
      "Guid": "production-ssh-uuid-here",
      "Custom Command": "Custom Shell",
      "Command": "ssh prod-user@prod.example.com",
      "Tags": ["ssh", "production"],
      "Tab Color": {
        "Red Component": 0.85,
        "Green Component": 0.15,
        "Blue Component": 0.15
      },
      "Use Tab Color": true
    }
  ]
}
```

## 七、Arrangement：保存和还原工作区布局

打开两个 Window、每个 Window 三个 Tab、每个 Tab 拆四个 Pane —— 这样的复杂布局如果每天早上手动复现就是折磨。Arrangement 把整个布局快照存下来，一键还原。

### 7.1 操作快捷键

| 操作 | 快捷键 / 路径 |
|---|---|
| 保存当前布局 | `⌘ ⇧ S` |
| 还原已保存布局 | `⌘ ⇧ R` |
| 管理所有 Arrangement | Window 菜单 → Save / Restore / Edit Window Arrangement |
| 设置为默认启动布局 | Settings → General → Startup → Open default window arrangement |

### 7.2 推荐工作流

1. 周一早上摆好"开发布局"：项目 A 在 Window 1（3 个 Tab），项目 B 在 Window 2（2 个 Tab）
2. `⌘ ⇧ S` 存成 `Monday-Dev`
3. 之后任何时候 `⌘ ⇧ R` → 选 `Monday-Dev`，瞬间还原
4. Settings 里指定它为默认，开机自动恢复现场

### 7.3 关于"工作目录还原"

默认 Arrangement 不保存每个 Pane 的工作目录。要保存目录，需要在 Profile → General → Working Directory 设置为 **Reuse previous session's directory**，并启用 Shell Integration（见后文）。

## 八、广播输入：一次命令打到多个 Pane

运维批量操作 N 台服务器、或者并行测试同一段命令，"输入广播"是杀手锏。

| 操作 | 快捷键 |
|---|---|
| 广播到当前 Tab 所有 Pane | `⌘ ⇧ I`（toggle） |
| 广播到所有 Pane 所有 Tab | `⌘ ⇧ ⌥ I` |
| 关闭广播 | 再按一次同样的快捷键 |

启用后键盘输入的每个字符会**同时**送到所有目标 Pane。Pane 边框变红提示"危险模式"。

### 8.1 典型场景

四个 Pane 分别 SSH 到 `web-1` ~ `web-4`，`⌘ ⇧ I` 后：

```bash
sudo systemctl restart nginx
```

回车，四台机器同时执行。

### 8.2 使用警告

广播模式极容易误操作。规范是：

1. 开广播前，先 `⌘ ⇧ Enter` 把当前 Pane 放大，确认要执行的命令
2. 在放大状态写好命令但**不要回车**
3. `⌘ ⇧ Enter` 恢复多 Pane
4. `⌘ ⇧ I` 开广播
5. 回车
6. 立即 `⌘ ⇧ I` 关广播

养成"开广播 → 一条命令 → 关广播"的肌肉记忆，能避免 90% 的误操作。

## 九、Shell Integration 与 Marks：滚屏不再迷失

iTerm2 的 Shell Integration 是一组注入 shell 启动脚本的能力，启用后获得：

- **命令标记（Mark）**：每条命令的提示符位置自动打标
- **跳转到上 / 下一条命令**：`⌘ ⇧ ↑` / `⌘ ⇧ ↓`
- **命令状态显示**：成功 / 失败 / 运行中的图标在 Pane 边缘
- **下载远程文件**：`it2dl filename` 直接保存到本地

### 9.1 安装

在要启用的机器上执行（本地或 SSH 后的远程机）：

```bash
curl -L https://iterm2.com/shell_integration/install_shell_integration.sh | bash
```

它会在 `~/.zshrc`（或 bashrc）里追加：

```bash
test -e "${HOME}/.iterm2_shell_integration.zsh" && \
  source "${HOME}/.iterm2_shell_integration.zsh"
```

### 9.2 Mark 的实战用法

跑了一个长输出的命令（比如 `pnpm install`），输出滚屏后想找"上一条命令开始的位置"：

```
⌘ ⇧ ↑   光标跳回上一条命令的提示符行
```

比 `⌘ F` 搜索更快，因为不需要记得命令是什么。

### 9.3 命令状态指示

启用 Shell Integration 后，每条命令的提示符左侧会出现一个小图标：

- 蓝色三角 = 命令正在运行
- 绿色对勾 = 退出码 0
- 红色叉 = 退出码非 0

不需要 `echo $?` 就能一眼看到哪条命令失败了。

## 十、Triggers：让终端"理解"输出内容

Triggers 是 iTerm2 监听终端输出、按正则匹配触发动作的机制。隐藏的强大功能，配置在 Profile → Advanced → Triggers。

### 10.1 常用 Trigger 类型

| 类型 | 用途 |
|---|---|
| **Highlight Text** | 输出里出现 `ERROR` 自动高亮成红色 |
| **Bounce Dock Icon** | 编译失败时 Dock 图标跳动 |
| **Post Notification** | 远程任务完成弹 macOS 通知 |
| **Show Alert** | 监测到关键字弹模态对话框 |
| **Capture Output** | 把匹配的行捕获到独立面板 |
| **Run Command** | 触发本地命令（慎用，容易被远程注入） |

### 10.2 示例配置

监听"build succeeded"通知：

| 字段 | 值 |
|---|---|
| Regular Expression | `build succeeded\|✔ Build complete` |
| Action | Post Notification |
| Parameters | Build 完成 |

跑 `npm run build` 后切到浏览器，构建一完成 macOS 右上角就弹通知。

### 10.3 关键字红色高亮

| 字段 | 值 |
|---|---|
| Regular Expression | `(?i)(error\|fatal\|panic)` |
| Action | Highlight Text |
| Parameters | Foreground: Red, Bold |

之后任何输出里包含 error / fatal / panic（不区分大小写）的行自动变红。

## 十一、和 tmux 的关系：何时选谁

很多人问：有了 tmux 还需要 iTerm2 分屏吗？

| 维度 | iTerm2 原生 | tmux |
|---|---|---|
| 学习成本 | 低（图形操作） | 高（前缀键 + 命令） |
| 远程持久化 | 不支持（关闭窗口即丢失） | 支持（detach / attach） |
| 跨终端使用 | 仅 iTerm2 | 任何终端 + SSH |
| 鼠标支持 | 原生 | 需配置 `set -g mouse on` |
| 性能 | 好 | 极好（基于字符） |
| 复制模式 | 原生选中 | 需进入 copy-mode |

**决策原则**：

- **纯本地开发** → iTerm2 原生分屏 + Arrangement 就够
- **SSH 到服务器，需要会话持久化** → tmux（断网重连不丢进度）
- **混合场景** → iTerm2 嵌套 tmux：本地用 iTerm2 多 Tab，每个 SSH Tab 里再开 tmux session

iTerm2 还有一个特殊集成模式 `tmux -CC`，让 tmux session 显示成 iTerm2 原生 Tab：

```bash
ssh server -t tmux -CC new -A -s mywork
```

视觉是 iTerm2 标签，状态是 tmux 持久化，断网重连后所有"标签"原样恢复。

## 十二、常见踩坑

### 12.1 Option 键不能用作 Meta

很多 emacs 用户、shell 高级用户依赖 `Option + 字母` 触发 Meta 操作（如 `Option + .` 召回上一个命令的参数）。默认 iTerm2 把 Option 当成"输入特殊字符"。

**修复**：Profile → Keys → General → **Left Option Key** 改为 **Esc+**。

### 12.2 中文乱码

新装 iTerm2 跑中文输出有时变成 `\xe4\xb8\xad...`。原因：locale 未设置。

```bash
# ~/.zshrc
export LANG=en_US.UTF-8
export LC_ALL=en_US.UTF-8
```

`source ~/.zshrc` 后重开 iTerm2。

### 12.3 退出后保留输出

Profile → Session → **Status of windows and tabs that are closed** → 改为 **Move to deferred close**，可以让关闭的 Tab 进入"撤销关闭"队列，`⌘ Z` 还原。

### 12.4 SSH 后颜色丢失

远程机器没装 oh-my-zsh，提示符变成默认 `$`。两种解决：

- 在远程机器装 oh-my-zsh
- 把本地的 `.zshrc` 通过 `scp` 同步过去 + 用 SSH ProxyCommand 自动配置

### 12.5 ⌘ K 清屏后历史还在

`⌘ K` 是 iTerm2 的"清屏 + 清滚动缓冲"。如果只想清屏但保留历史（类似 `clear`），用 `⌃ L`。

| 操作 | 快捷键 | 效果 |
|---|---|---|
| 清屏（保留历史） | `⌃ L` | 当前屏幕清空，向上滚还能看到 |
| 清屏 + 清缓冲 | `⌘ K` | 彻底清掉，向上滚什么都没有 |

## 十三、推荐快捷键速查表

把这张表打印出来贴显示器边上，一周后全部肌肉记忆。

### 13.1 核心 5 键（必背）

```
⌘ T          新标签页
⌘ 1 ~ ⌘ 9    跳转到第 N 个标签
⌘ D          左右分屏
⌘ ⇧ D        上下分屏
⌘ ]  /  ⌘ [  分屏间切换
```

### 13.2 完整速查表

| 类别 | 操作 | 快捷键 |
|---|---|---|
| **Window** | 新窗口 | `⌘ N` |
| | 在窗口间切换 | `` ⌘ ` `` |
| | 关闭当前窗口 | `⌘ ⇧ W` |
| **Tab** | 新标签 | `⌘ T` |
| | 用 Profile 新建 | `⌘ ⌥ B` |
| | 关闭 | `⌘ W` |
| | 关闭其他 | `⌘ ⌥ W` |
| | 下一个 / 上一个 | `⌘ →` / `⌘ ←` |
| | 跳第 N 个 | `⌘ 1` ~ `⌘ 9` |
| **Pane** | 左右分屏 | `⌘ D` |
| | 上下分屏 | `⌘ ⇧ D` |
| | 按方向切换 | `⌘ ⌥ ←/→/↑/↓` |
| | 顺序切换 | `⌘ ]` / `⌘ [` |
| | 放大 / 还原 | `⌘ ⇧ Enter` |
| | 调整大小 | `⌃ ⌘ 方向键` |
| **编辑** | 清屏（保留历史） | `⌃ L` |
| | 清屏 + 清缓冲 | `⌘ K` |
| | 查找 | `⌘ F` |
| | 跳到上一条命令 | `⌘ ⇧ ↑` |
| | 跳到下一条命令 | `⌘ ⇧ ↓` |
| **布局** | 保存 Arrangement | `⌘ ⇧ S` |
| | 还原 Arrangement | `⌘ ⇧ R` |
| **广播** | 同 Tab 广播输入 | `⌘ ⇧ I` |
| | 全局广播 | `⌘ ⇧ ⌥ I` |
| **缩放** | 字号增大 / 减小 | `⌘ +` / `⌘ -` |
| | 字号还原 | `⌘ 0` |
| **粘贴** | 普通粘贴 | `⌘ V` |
| | 慢速粘贴（避免命令过快误执行） | `⌘ ⌥ V` |

## 十四、附录：完整配置参考

### 14.1 推荐的 `.zshrc` 末尾配置（与 iTerm2 协作）

```zsh
# 让 robbyrussell 提示符显示 user@host
PROMPT='%{$fg_bold[green]%}%n@%m%{$reset_color%} '"$PROMPT"

# 改 iTerm2 Tab 标题的工具函数
title() {
  echo -ne "\033]0;$1\007"
}

# 跑长任务后自动 macOS 通知（需要 iTerm2 Shell Integration）
alias notify='terminal-notifier -message "完成" -title "iTerm2"'

# Shell Integration（确保已通过官方脚本安装）
test -e "${HOME}/.iterm2_shell_integration.zsh" && \
  source "${HOME}/.iterm2_shell_integration.zsh"

# locale 防止中文乱码
export LANG=en_US.UTF-8
export LC_ALL=en_US.UTF-8
```

### 14.2 推荐的 Profile 模板（导出为 Dynamic Profile）

`~/Library/Application Support/iTerm2/DynamicProfiles/local-dev.json`：

```json
{
  "Profiles": [
    {
      "Name": "Local-Dev",
      "Guid": "local-dev-uuid",
      "Working Directory": "/Users/yourname/projects",
      "Custom Directory": "Yes",
      "Normal Font": "MesloLGS-NF-Regular 14",
      "Use Non-ASCII Font": false,
      "Transparency": 0.05,
      "Blur": true,
      "Blur Radius": 8,
      "Background Color": {
        "Red Component": 0.180392,
        "Green Component": 0.203922,
        "Blue Component": 0.211765
      },
      "Foreground Color": {
        "Red Component": 0.933333,
        "Green Component": 0.933333,
        "Blue Component": 0.925490
      },
      "Mouse Reporting": true,
      "Silence Bell": true,
      "Visual Bell": true,
      "Flashing Bell": false,
      "Option Key Sends": 2,
      "Right Option Key Sends": 2
    }
  ]
}
```

`Option Key Sends` 取值：

- `0` = Normal（默认，Option 输入特殊字符）
- `1` = Meta（Option = Meta，老式）
- `2` = Esc+（推荐，Option = ESC prefix）

### 14.3 iTerm2 偏好的命令行操作

iTerm2 偏好存在 `com.googlecode.iterm2` plist。批量修改可用 `defaults` 命令：

```bash
# 查询当前所有 Profile 名
defaults read com.googlecode.iterm2 "New Bookmarks" | grep "Name ="

# 设置最近会话数上限
defaults write com.googlecode.iterm2 PromptOnQuit -bool true

# 让偏好走自定义目录（便于 dotfiles 同步）
defaults write com.googlecode.iterm2 PrefsCustomFolder -string "~/dotfiles/iterm2"
defaults write com.googlecode.iterm2 LoadPrefsFromCustomFolder -bool true
```

修改完重启 iTerm2 生效。

## 总结

| 阶段 | 该做的事 |
|---|---|
| 入门 | 背熟核心 5 键（Tab + Split），关掉鼠标 |
| 进阶 | 配置一个 Hotkey Window，把"开终端"成本压到一次按键 |
| 高阶 | 为不同场景做 Profile，用 Tab Color 视觉区分本地 / 测试 / 生产 |
| 专家 | Arrangement 固化工作流；Triggers 让终端反向"通知"你；Shell Integration 让滚屏可导航 |

终端是开发者一天里使用最频繁的工具，但**多数人对它的投入与回报严重不成比例**。花一个下午把上面这套配置打磨好，未来三年每天省下来的鼠标点击和上下文切换累计起来是几百小时的复利。

下一步可以延伸的话题：

- 用 Powerlevel10k 替换 robbyrussell，实现 Git 状态 / 异步加载 / Nerd Font 图标
- 用 zoxide 替换 cd，配合 iTerm2 历史跳转
- 把整个 iTerm2 配置 + zsh 配置纳入 dotfiles，新机器一行命令还原

掌握这些后，你的终端就从"敲命令的黑框"变成了真正的开发指挥中心。
