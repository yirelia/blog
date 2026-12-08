---
title: Windows 修改网卡 MAC 地址完全指南：从 NDIS 原理到一键脚本
date: 2026-11-07 17:44:05
tags: [Windows, MAC地址, 网卡, PowerShell, 注册表, NDIS, 网络]
category: Windows
---

排查网络问题时，`ipconfig /all` 里出现了一个陌生的物理地址，比如 `52-5A-65-xx-xx-xx`。它不像任何厂商的前缀，也想不起来是哪张网卡。再深挖一步，会发现某张网卡当前用的 MAC 根本不是出厂值，而是被人（或者某个软件）改过的。

这类问题背后有几个容易混淆的事实：MAC 地址不是"写死"的，Windows 允许驱动用一个注册表值覆盖出厂地址；有线网卡和无线网卡对新地址的限制不一样；PowerShell 的几个 cmdlet 在参数设计上并不对称。另外，常有人问"TeamViewer 是怎么改 MAC 的"，答案是它根本不改，只读。

本文从 MAC 地址的位结构讲起，梳理 Windows 网络栈中 MAC 覆盖的实际机制，然后给出一个可直接使用的 PowerShell 脚本，最后整理排错过程中踩过的坑。读完之后，你应该能：

- 根据一个 MAC 地址反查到它属于本机哪张网卡，并判断它是不是被改过的；
- 理解"网络地址 / Locally Administered Address"这个设置在驱动层到底做了什么；
- 用三种方式（图形界面、PowerShell、注册表）安全地修改和恢复 MAC；
- 避开地址格式、调用方式、脚本编码等常见陷阱。

<!-- more -->

## 一、MAC 地址的位结构

MAC 地址（EUI-48）是 48 位、6 个字节，通常写成 12 位十六进制。前 3 字节是 OUI（组织唯一标识符），由 IEEE 分配给厂商；后 3 字节由厂商自行分配。

真正决定"这个地址能不能用"的，是**第一个字节的最低两位**：

```text
  第 1 字节（8 位）                        第 2~3 字节        第 4~6 字节
 ┌───┬───┬───┬───┬───┬───┬───┬───┐
 │ b7│ b6│ b5│ b4│ b3│ b2│ b1│ b0│        OUI 剩余部分        厂商自分配
 └───┴───┴───┴───┴───┴───┴───┴───┘
                           │   │
                           │   └── I/G 位：0 = 单播，1 = 组播
                           └────── U/L 位：0 = 全球唯一（厂商烧录），1 = 本地管理
```

这两位落在第一个字节的**低 4 位**里，也就是十六进制写法中的**第 2 个字符**。所以只看第 2 位就能判断地址类型：

| 第 2 位 | 二进制 | I/G（b0） | U/L（b1） | 含义 |
|---|---|---|---|---|
| 0、4、8、C | xx00 | 0 单播 | 0 全球 | 厂商出厂的单播地址 |
| 2、6、A、E | xx10 | 0 单播 | 1 本地 | 本地管理的单播地址（手动设置、随机 MAC） |
| 1、5、9、D | xx01 | 1 组播 | 0 全球 | 组播地址，网卡不能用作自身地址 |
| 3、7、B、F | xx11 | 1 组播 | 1 本地 | 组播地址，同样不能用 |

几个实际例子：

```text
00-1B-21-xx-xx-xx   第 2 位 0 → 厂商出厂地址（Intel 的 OUI）
52-5A-65-xx-xx-xx   第 2 位 2 → 本地管理地址，出现在物理网卡上时多半是被改过的
F6-12-34-xx-xx-xx   第 2 位 6 → 本地管理地址（Wi-Fi Direct 虚拟网卡常把 WLAN 地址 F4-12-34-… 的 U/L 位置 1 得到）
01-00-5E-xx-xx-xx   第 2 位 1 → IPv4 组播地址，不是网卡地址
```

这张表是后面所有判断的基础：**第 2 位为偶数的地址才能作为网卡地址；第 2 位是 2/6/A/E 的地址一定不是 IEEE 分配给厂商的全球唯一地址。** 它可能是手动设置的，也可能是虚拟网卡本来就在用的地址，比如 Wi-Fi Direct、VPN 虚拟网卡。

## 二、Windows 是怎么"改"MAC 的

### 2.1 出厂地址从来没变过

网卡芯片的出厂地址存放在 EEPROM 或 NVM 里，Windows 修改 MAC 并不会动它。修改的实质是：**让驱动在初始化时，用另一个地址代替出厂地址去收发帧**。

因此一张网卡同时有两个地址：

| 名称 | NDIS 对应的 OID（以太网） | PowerShell 字段 | 说明 |
|---|---|---|---|
| 永久地址 | `OID_802_3_PERMANENT_ADDRESS` | `PermanentAddress` | 芯片里烧录的出厂值 |
| 当前地址 | `OID_802_3_CURRENT_ADDRESS` | `MacAddress` | 驱动实际使用的地址 |

无线网卡在 Native 802.11 模型下对应的是 `OID_DOT11_*` 系列，含义相同。

两者不相等，就说明有覆盖设置在生效。

### 2.2 覆盖值的来源：注册表中的 NetworkAddress

Windows 的网卡驱动是 NDIS miniport 驱动。微软为"覆盖 MAC"定义了一个标准关键字 `NetworkAddress`。完整的数据流如下：

```text
 设备管理器 / PowerShell
            │ 写入
            ▼
 注册表 Class\{4d36e972-...}\00XX
   NetworkAddress = "021A2B3C4D5E"
            │ 网卡重启 / 开机
            ▼
 NDIS miniport 驱动初始化（MiniportInitializeEx）
            │ NdisReadNetworkAddress
            ▼
     值存在且被驱动认可？
       ┌────┴─────┐
     是│          │否
       ▼          ▼
 以新地址作为    使用 EEPROM 中
 当前地址收发帧  的出厂地址
       │          │
       ▼          ▼
 OID_802_3_CURRENT_ADDRESS = 新地址 / 出厂地址
```

关键点有三个：

1. **存放位置**：所有网卡共用一个设备类 GUID `{4d36e972-e325-11ce-bfc1-08002be10318}`（Net 类），每张网卡对应它下面的一个四位数子键（`0000`、`0001`……）。
2. **读取时机**：驱动在 `MiniportInitializeEx` 里调用 `NdisReadNetworkAddress` 读取这个值，所以**修改后必须重启网卡**（禁用再启用）才会生效。NDIS 只负责把字符串读出来，不做校验，地址是否合法由驱动自己判断。
3. **是否支持由驱动决定**：驱动的 INF 文件里如果声明了 `Ndi\params\NetworkAddress`，设备管理器的"高级"选项卡就会显示这一项。没有声明的驱动，即使手动写注册表，也可能完全不读。

驱动 INF 中的声明大致长这样：

```ini
; 驱动 INF 片段：声明 NetworkAddress 参数，设备管理器据此显示"网络地址"
HKR, Ndi\params\NetworkAddress, ParamDesc, 0, %NetworkAddress%
HKR, Ndi\params\NetworkAddress, type,      0, "edit"
HKR, Ndi\params\NetworkAddress, LimitText, 0, "12"
HKR, Ndi\params\NetworkAddress, UpperCase, 0, "1"
HKR, Ndi\params\NetworkAddress, Optional,  0, "1"
```

`Optional = 1` 表示可以留空。留空（设备管理器里显示"不存在 / Not Present"）时，驱动就使用出厂地址。

### 2.3 同一个设置，三种叫法

不同驱动给这个参数起的显示名不一样，但底层关键字都是 `NetworkAddress`：

| 驱动 | 中文显示名 | 英文显示名 |
|---|---|---|
| Intel 有线（e1d、e1r 等） | 本地管理地址 | Locally Administered Address |
| Realtek 有线 | 网络地址 | Network Address |
| 部分无线驱动 | 网络地址 | Network Address |

**写脚本时应该按 `RegistryKeyword` 定位，而不是按显示名**，否则换一台英文系统或者另一个品牌的网卡，脚本就失效了。

### 2.4 无线网卡的额外限制

从 Windows Vista/7 开始，大多数无线网卡驱动只接受**本地管理的单播地址**作为覆盖值，也就是第 2 位只能是 `2`、`6`、`A`、`E`。不满足的值通常会被忽略，网卡继续使用出厂地址，而且不会报错。这条规则来自社区长期积累的经验（例如 Technitium TMAC 的说明），微软没有在正式文档中明确记录，个别驱动的表现可能不同。

还有不少无线网卡驱动根本没有声明 `NetworkAddress`，笔者机器上的 Intel AX201 就是这样。这种网卡用任何修改方式都不会生效。

有线网卡没有这条限制，只要是单播地址（第 2 位为偶数）、不是全零即可。这个区别非常容易被忽略，后文排错部分会再提到。

### 2.5 系统自带的随机 MAC

Windows 10/11 的 Wi-Fi 有"随机硬件地址"功能（设置 → 网络和 Internet → WLAN）。开启后，系统会为每个网络生成一个本地管理地址，例如 `F6-xx-xx-xx-xx-xx`。这是另一套机制，由 WLAN 服务管理，不依赖驱动的 `NetworkAddress` 参数，只适用于无线网卡。网卡硬件不支持时，设置里不会出现这个开关。

## 三、关于 TeamViewer 与 MAC 地址

经常有人问"TeamViewer 是如何修改 MAC 地址的"。准确的说法是：**TeamViewer 不修改 MAC，只读取 MAC。**

TeamViewer ID 是根据本机硬件指纹生成的。官方没有公开算法，社区普遍认为在 Windows 上会用到主网卡 MAC、系统盘卷序列号以及安装时写入的注册表信息。一般认为 ID 第一次生成后会写入配置，以后启动时直接读取，不会每次重新计算。配置位置因版本而异：64 位系统上的 32 位版本在 `HKLM\SOFTWARE\WOW6432Node\TeamViewer`，64 位版本在 `HKLM\SOFTWARE\TeamViewer`。

TeamViewer 唯一会"产生" MAC 地址的地方是 VPN 组件。如果安装时勾选了这个可选组件，系统里会多出一块 TAP 虚拟网卡，地址由驱动生成，和物理网卡无关。

网上流传的"改 MAC 换 ID"工具是在操作系统层面修改 MAC，并清理 TeamViewer 的配置，跟 TeamViewer 本身无关。用这种方法绕过商业用途检测违反许可协议；如果确实是误判，应该走官方的商业用途重置申请。

## 四、实战一：根据 MAC 反查本机网卡

拿到一个陌生的 MAC 地址（比如路由器后台里看到的），第一步是确认它对应本机哪张网卡、是不是被改过。

```powershell
# find-mac.ps1：根据 MAC 地址查找本机网卡，并检查注册表中的覆盖设置
param([Parameter(Mandatory)][string]$Mac)

# 统一成 Get-NetAdapter 使用的 XX-XX-XX-XX-XX-XX 格式
$hex = ($Mac -replace '[-:\s]', '').ToUpper()
$target = ($hex -split '(..)' | Where-Object { $_ }) -join '-'

"== 匹配的网卡（包含隐藏网卡）=="
Get-NetAdapter -IncludeHidden |
    Where-Object { $_.MacAddress -eq $target } |
    Format-List Name, InterfaceDescription, MacAddress, PermanentAddress, Status, Virtual, PnPDeviceID

"== 注册表中设置了 NetworkAddress 覆盖的网卡 =="
$classKey = 'HKLM:\SYSTEM\CurrentControlSet\Control\Class\{4d36e972-e325-11ce-bfc1-08002be10318}'
Get-ChildItem $classKey -ErrorAction SilentlyContinue | ForEach-Object {
    $p = Get-ItemProperty $_.PSPath -ErrorAction SilentlyContinue
    if ($p.NetworkAddress) {
        [pscustomobject]@{ Key = $_.PSChildName; DriverDesc = $p.DriverDesc; NetworkAddress = $p.NetworkAddress }
    }
} | Format-Table -AutoSize
```

运行（普通权限即可）：

```powershell
.\find-mac.ps1 -Mac 52-5A-65-11-22-33
```

预期输出（地址为示例值）：

```text
== 匹配的网卡（包含隐藏网卡）==

Name                 : 以太网
InterfaceDescription : Intel(R) Ethernet Connection (11) I219-V
MacAddress           : 52-5A-65-11-22-33
PermanentAddress     : 001B21AABBCC
Status               : Disconnected
Virtual              : False
PnPDeviceID          : PCI\VEN_8086&DEV_0D4D&...

== 注册表中设置了 NetworkAddress 覆盖的网卡 ==

Key  DriverDesc                               NetworkAddress
---  ----------                               --------------
0002 Intel(R) Ethernet Connection (11) I219-V 525A65112233
```

判断地址是否被改过，以前两条为准，第三条只作参考：

1. `MacAddress` 与 `PermanentAddress` 不相等；
2. 注册表里该网卡的子键有 `NetworkAddress` 值；
3. 地址第 2 位是 `2/6/A/E`。出现在物理网卡上时多半是被改过的；但 Wi-Fi Direct、VPN 这类虚拟网卡的出厂地址本身就可能是本地管理地址，这时 `MacAddress` 与 `PermanentAddress` 相等，地址并没有被改过。

> 注意 `PermanentAddress` 的格式没有分隔符，`MacAddress` 却是 `XX-XX-...` 的格式，比较之前要先统一格式。

顺手看一眼全部网卡的 MAC 也很有用，常见的虚拟网卡一眼就能认出来：

```powershell
Get-NetAdapter -IncludeHidden | Where-Object MacAddress |
    Sort-Object Name | Format-Table Name, InterfaceDescription, MacAddress, Status -AutoSize
```

| 前缀 | 来源 |
|---|---|
| `00-50-56` | VMware 虚拟网卡（VMnet1、VMnet8） |
| `00-15-5D` | Hyper-V 虚拟交换机 |
| `0A-00-27` | VirtualBox Host-Only |
| 与 WLAN 地址相近（仅个别位不同） | Wi-Fi Direct 虚拟网卡、蓝牙 PAN |

## 五、实战二：三种修改方式

### 5.1 设备管理器（图形界面）

1. 按 `Win + X`，选"设备管理器"，或者运行 `devmgmt.msc`。
2. 展开"网络适配器"，右键目标网卡，选"属性"。
3. 打开"高级"选项卡，在左侧列表中找到"网络地址"或"本地管理地址"。
4. 选中"值"，输入 12 位十六进制，不要带分隔符，例如 `021A2B3C4D5E`。
5. 点"确定"。网卡会自动重启，断网几秒属于正常现象。

恢复出厂地址：在同一位置选"不存在 / Not Present"。

### 5.2 PowerShell

```powershell
# 判断驱动是否支持覆盖：有结果且 DisplayName 非空才算支持
Get-NetAdapterAdvancedProperty -Name "以太网" -RegistryKeyword NetworkAddress |
    Format-List DisplayName, RegistryKeyword, RegistryValue

# 设置（需要管理员权限；默认会自动重启网卡，加 -NoRestart 可以禁止）
Set-NetAdapterAdvancedProperty -Name "以太网" -RegistryKeyword NetworkAddress -RegistryValue "021A2B3C4D5E"
```

判断是否支持时不要加 `-AllProperties`。不加时只返回驱动 INF 声明过的属性；加上之后，手工写进注册表、但 INF 没有声明的值也会被返回（`DisplayName` 为空），会被误判为"支持"。

恢复时有一个坑：`Reset-NetAdapterAdvancedProperty` **没有** `-RegistryKeyword` 参数，只能按 `-DisplayName` 定位，而显示名随系统语言和驱动变化。比较稳妥的写法是先用 `Get-` 取出对象，再通过管道传给 `Reset-`：

```powershell
Get-NetAdapterAdvancedProperty -Name "以太网" -RegistryKeyword NetworkAddress |
    Reset-NetAdapterAdvancedProperty
```

可以自己核实这个差异：

```powershell
(Get-Command Set-NetAdapterAdvancedProperty).Parameters.Keys -contains 'RegistryKeyword'    # True
(Get-Command Reset-NetAdapterAdvancedProperty).Parameters.Keys -contains 'RegistryKeyword'  # False
```

另外还有一个更短的写法 `Set-NetAdapter -MacAddress`，它底层写的也是 `NetworkAddress`，效果相同。

### 5.3 注册表（高级选项里没有这一项时）

1. 运行 `regedit`，先导出备份。
2. 定位到 `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Class\{4d36e972-e325-11ce-bfc1-08002be10318}`。
3. 依次点开 `0000`、`0001`……，找到对应网卡的子键。最可靠的办法是比对 `NetCfgInstanceId` 和 `Get-NetAdapter` 返回的 `InterfaceGuid`，两者格式相同。也可以比对 `DriverDesc`，但要注意它对应的是设备名（`InterfaceDescription`），而不是"以太网"这类连接名；同型号网卡的 `InterfaceDescription` 会带 `#2` 之类的后缀，`DriverDesc` 没有。
4. 新建**字符串值**，名称为 `NetworkAddress`，数据填写 `021A2B3C4D5E`。
5. 禁用再启用网卡，或者重启电脑。

恢复：删除 `NetworkAddress` 值，再重启网卡。

> 驱动 INF 没有声明 `NetworkAddress` 时，这种方法能否生效完全取决于驱动是否调用了 `NdisReadNetworkAddress`。不少无线驱动不读这个值，写了也没有效果。

## 六、实战三：一个可复用的修改脚本

图形界面适合偶尔改一次。需要反复测试时，脚本更方便：它能校验格式、检查权限，修改后自动显示结果。

### 6.1 目录结构

```text
mac-tools/
├── find-mac.ps1     # 第四节：根据 MAC 反查网卡
└── set-mac.ps1      # 本节：修改、查看、恢复 MAC
```

### 6.2 完整代码

```powershell
<#
修改网卡 MAC 地址（默认网卡：以太网）

用法（以管理员身份打开 PowerShell，cd 到本脚本所在目录）：
  .\set-mac.ps1                       # 只查看当前 MAC 和出厂 MAC
  .\set-mac.ps1 -Mac 02AABBCCDDEE     # 设置新 MAC（可带 - 或 : 分隔）
  .\set-mac.ps1 -Restore              # 恢复出厂 MAC
  .\set-mac.ps1 -Mac 02... -Adapter "WLAN"   # 改其他网卡

用完整路径运行时：路径带引号要在前面加 & ，例如
  & "D:\tools\mac-tools\set-mac.ps1" -Mac 0C1122334455

地址规则：第 2 位必须是偶数（单播）；无线网卡还要求第 2 位是 2/6/A/E。
改完网卡会自动重启，断网几秒属正常。
#>
param(
    [string]$Mac,
    [switch]$Restore,
    [string]$Adapter = '以太网'
)
$ErrorActionPreference = 'Stop'

if ($Mac -and $Restore) { throw '-Mac 和 -Restore 不能同时使用' }

# -Name 支持通配符：必须正好匹配 1 张网卡，避免把同一个 MAC 写到多张网卡上
$nics = @(Get-NetAdapter -Name $Adapter)
if ($nics.Count -ne 1) { throw "-Adapter '$Adapter' 匹配到 $($nics.Count) 张网卡，请写准确的网卡名" }
$nic = $nics[0]
$Adapter = $nic.Name

function Show-State {
    $a = Get-NetAdapter -Name $Adapter
    $a | Format-List Name, InterfaceDescription, MacAddress, PermanentAddress, Status
    if (-not $a.PermanentAddress) { '读不到出厂 MAC，无法判断是否被改过' }
    elseif (($a.MacAddress -replace '-', '') -eq $a.PermanentAddress) { '当前使用的是出厂 MAC' }
    else { '当前使用的是自定义 MAC' }
}

if (-not $Mac -and -not $Restore) { Show-State; return }

# 先校验格式，再要求管理员权限
if ($Mac) {
    $m = ($Mac -replace '[-:\s]', '').ToUpper()
    if ($m -notmatch '^[0-9A-F]{12}$' -or $m -eq '000000000000') { throw "格式错误：$Mac，需要 12 位十六进制，例如 02AABBCCDDEE" }
    $d = $m.Substring(1, 1)
    if ('13579BDF'.Contains($d)) { throw "第 2 位是 $d，这是组播地址，网卡不能用；第 2 位必须是偶数（0/2/4/6/8/A/C/E）" }
    # 多数无线网卡驱动只接受本地管理地址（第 2 位 2/6/A/E）；有线网卡任意单播地址都可以
    if ($nic.PhysicalMediaType -eq 'Native 802.11' -and -not '26AE'.Contains($d)) {
        throw "无线网卡的第 2 位必须是 2/6/A/E，当前是 $d"
    }
}

$isAdmin = ([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole(
    [Security.Principal.WindowsBuiltInRole]::Administrator)
if (-not $isAdmin) { throw '请右键 PowerShell -> 以管理员身份运行，再执行本脚本' }

# 两个 cmdlet 默认都会自动重启网卡；按 RegistryKeyword 定位，避免中英文系统下属性显示名不同
if ($Restore) {
    Get-NetAdapterAdvancedProperty -Name $Adapter -RegistryKeyword NetworkAddress | Reset-NetAdapterAdvancedProperty
} else {
    Set-NetAdapterAdvancedProperty -Name $Adapter -RegistryKeyword NetworkAddress -RegistryValue $m
}

Show-State
```

### 6.3 代码要点

**第 23 行 互斥检查**：`-Mac` 和 `-Restore` 同时出现时直接报错，不去猜用户到底想做哪件事。

**第 25~29 行 锁定唯一网卡**：`Get-NetAdapter -Name` 支持通配符，`-Adapter '以太*'` 可能同时匹配"以太网"和"以太网 4"。不加这层检查，后面的 `Set-` 会把同一个 MAC 写到多张网卡上。确认只有一张之后，再把 `$Adapter` 换成准确的网卡名。

**第 31~37 行 `Show-State`**：同时输出 `MacAddress` 和 `PermanentAddress`，并直接给出结论。比较前要去掉 `MacAddress` 中的 `-`，因为两个字段的格式不一致。在某些虚拟化环境或驱动下 `PermanentAddress` 为空，这时只提示无法判断，避免误报"自定义 MAC"。

**第 42~51 行 地址校验**：按第一节的位结构分三层检查：

```text
输入 → 去掉分隔符并转大写
     → 12 位十六进制且不是全零？         否 → 格式错误
     → 第 2 位是奇数（组播）？           是 → 拒绝
     → 无线网卡且第 2 位不是 2/6/A/E？   是 → 拒绝
     → 通过
```

用 `PhysicalMediaType -eq 'Native 802.11'` 区分无线网卡，有线网卡的值是 `802.3`。

**第 53~55 行 先校验、后检查权限**：格式错误不需要管理员权限也能发现。这样在普通窗口里就能测完所有校验分支，不会因为误操作真的改掉 MAC。

**第 57~62 行 修改与恢复**：两个 cmdlet 都按 `RegistryKeyword` 定位，不依赖"本地管理地址"这类显示名。`Reset-` 不支持 `-RegistryKeyword`，所以通过管道传入对象。两者默认都会重启网卡，不需要再调用 `Restart-NetAdapter`。

### 6.4 运行步骤与预期输出

**第 1 步**：打开一个**普通** PowerShell 窗口（不要用管理员身份），进入脚本目录。前三步都在这个窗口里做，即使输错命令也不会真的改掉 MAC。

```powershell
cd D:\tools\mac-tools
```

**第 2 步**：查看当前状态（不需要管理员权限）。

```powershell
.\set-mac.ps1
```

```text
Name                 : 以太网
InterfaceDescription : Intel(R) Ethernet Connection (11) I219-V
MacAddress           : 00-1B-21-AA-BB-CC
PermanentAddress     : 001B21AABBCC
Status               : Up

当前使用的是出厂 MAC
```

**第 3 步**：在普通窗口里验证校验逻辑，这些情况都不会修改 MAC。

```powershell
.\set-mac.ps1 -Mac 12345                         # 格式错误：12345，需要 12 位十六进制……
.\set-mac.ps1 -Mac 01AABBCCDDEE                  # 第 2 位是 1，这是组播地址……
.\set-mac.ps1 -Mac 0C1122334455 -Adapter WLAN    # 无线网卡的第 2 位必须是 2/6/A/E，当前是 C
.\set-mac.ps1 -Mac 02AABBCCDDEE -Restore         # -Mac 和 -Restore 不能同时使用
.\set-mac.ps1 -Adapter '以太*'                   # 有多张以太网卡时：匹配到 2 张网卡，请写准确的网卡名
.\set-mac.ps1 -Mac 0C1122334455                  # 请右键 PowerShell -> 以管理员身份运行……
```

最后一条说明地址通过了校验，只是被权限检查拦了下来，这正是预期的行为。

**第 4 步**：另开一个**管理员**窗口（右键开始菜单，选"终端（管理员）"），进入同一目录后再修改。这里用的是推荐的本地管理地址：

```powershell
.\set-mac.ps1 -Mac 02-11-22-33-44-55
```

输出（节选）：

```text
MacAddress           : 02-11-22-33-44-55
PermanentAddress     : 001B21AABBCC

当前使用的是自定义 MAC
```

**第 5 步**：用系统命令交叉验证。

```powershell
getmac /v /fo list
```

**第 6 步**：恢复出厂地址。

```powershell
.\set-mac.ps1 -Restore
```

输出（节选）：

```text
MacAddress           : 00-1B-21-AA-BB-CC
PermanentAddress     : 001B21AABBCC

当前使用的是出厂 MAC
```

### 6.5 保存编码：建议使用 UTF-8 with BOM

脚本里有中文（默认网卡名"以太网"、提示信息）。Windows PowerShell 5.1 读取**没有 BOM** 的 `.ps1` 时，会按系统 ANSI 代码页解码，中文系统上是 GBK。

后果比"中文变乱码"严重。UTF-8 的中文字节按 GBK 解码时，可能把紧跟在后面的结束引号一起吞掉，例如 `'以太网'` 会被解成 `'浠ュお缃?`。字符串没有闭合，脚本在**解析阶段**就报错，一行都不会执行：

```text
Missing ')' in function parameter list.
    + FullyQualifiedErrorId : MissingEndParenthesisInFunctionParameterList
```

转换为 UTF-8 with BOM 的两行命令如下。前提是原文件本身是 UTF-8 编码；如果原文件已经是 GBK，这样转换会得到乱码：

```powershell
$f = (Resolve-Path .\set-mac.ps1).Path
[IO.File]::WriteAllText($f, [IO.File]::ReadAllText($f, [Text.Encoding]::UTF8), (New-Object Text.UTF8Encoding $true))
```

检查前 3 个字节是不是 `EF BB BF`：

```powershell
([IO.File]::ReadAllBytes($f)[0..2] | ForEach-Object { '{0:X2}' -f $_ }) -join ' '
```

PowerShell 7 默认按 UTF-8 读取，没有这个问题。在中文系统上把脚本存成 GBK 也能运行，但换到其他语言的系统就会出错。脚本通常要兼容系统自带的 5.1，所以带上 BOM 最稳妥。

## 七、踩坑与排错

### 7.1 "表达式或语句中包含意外的标记 -Mac"

报错（节选）：

```text
PS C:\WINDOWS\system32> "D:\tools\mac-tools\set-mac.ps1" -Mac 0c1122334455
表达式或语句中包含意外的标记"-Mac"。
    + FullyQualifiedErrorId : UnexpectedToken
```

**原因**：在 PowerShell 里，以引号开头的内容会被解析成**字符串表达式**，而不是命令。字符串后面再跟 `-Mac`，语法上就成了非法标记。这是解析阶段的错误，脚本根本没有运行。

**解决**：加上调用运算符 `&`，或者路径没有空格时直接去掉引号：

```powershell
& "D:\tools\mac-tools\set-mac.ps1" -Mac 0c1122334455
D:\tools\mac-tools\set-mac.ps1 -Mac 0c1122334455
```

在 `cmd` 中习惯了给路径加引号的人，最容易在这里出错。

### 7.2 改完显示成功，但地址没变（无线网卡）

**原因**：给无线网卡设置了第 2 位不是 `2/6/A/E` 的地址，比如 `0C-...`，多数无线驱动会忽略这个值。另一种可能是驱动根本不支持覆盖，见 7.4。

**排查**：

```powershell
Get-NetAdapter -Name WLAN | Format-List PhysicalMediaType, MacAddress, PermanentAddress
```

`PhysicalMediaType` 为 `Native 802.11` 时，改用 `02-...`、`06-...` 这类地址。

### 7.3 有线网卡被错误拒绝

常见的错误写法是：把"第 2 位必须是 2/6/A/E"这条无线网卡的规则套用到所有网卡上，导致有线网卡想设置 `0C-...` 这类地址（例如克隆另一台设备的 MAC）时被拒绝。

修正方法是按网卡类型区分校验：有线网卡只要求单播（第 2 位为偶数），无线网卡才要求本地管理位。**校验规则不应该比平台本身的限制更严格。**

### 7.4 高级选项卡里没有"网络地址"

**原因**：驱动 INF 没有声明 `NetworkAddress` 参数。

**排查**：

```powershell
Get-NetAdapterAdvancedProperty -Name "以太网" |
    Format-Table DisplayName, RegistryKeyword -AutoSize
```

这里不要加 `-AllProperties`，否则手工写进注册表的值也会出现在列表里。驱动不支持时，用 `-RegistryKeyword NetworkAddress` 单独查询会报"找不到任何匹配的 MSFT_NetAdapterAdvancedPropertySettingData 对象"。

列表中没有 `NetworkAddress` 时，可以依次尝试：

1. 从网卡厂商官网下载驱动，替换 Windows Update 自动安装的通用驱动；
2. 按 5.3 节手动写注册表；
3. 两种方法都无效，说明驱动不支持修改，只能换网卡或者使用 USB 网卡。

### 7.5 -Restore 之后仍然显示"自定义 MAC"

**可能的原因**：`Reset-` 恢复的是驱动 INF 中声明的默认值。常见驱动的默认值都是空值，例如 Intel I219 的 INF 写的是 `Default, 0, ""`，恢复后就是"不存在"。如果遇到默认值不为空的驱动，恢复后仍然会是一个自定义地址。

**解决**：在**管理员**窗口中直接删除注册表值：

```powershell
$guid = (Get-NetAdapter -Name "以太网").InterfaceGuid
$classKey = 'HKLM:\SYSTEM\CurrentControlSet\Control\Class\{4d36e972-e325-11ce-bfc1-08002be10318}'
$key = Get-ChildItem $classKey -ErrorAction SilentlyContinue |
    Where-Object { (Get-ItemProperty $_.PSPath -ErrorAction SilentlyContinue).NetCfgInstanceId -eq $guid }
if (-not $key) { throw '没有找到这张网卡对应的注册表子键' }
Remove-ItemProperty -Path $key.PSPath -Name NetworkAddress
Restart-NetAdapter -Name "以太网"
```

### 7.6 改完 MAC 之后上不了网

| 现象 | 原因 | 处理 |
|---|---|---|
| 获取不到 IP | DHCP 服务器或路由器绑定了 MAC | 恢复原地址，或者让管理员放行新地址 |
| 网络时断时续 | MAC 地址与网段内其他设备重复（可能连带 IP 冲突） | 换一个地址，优先使用本地管理地址 |
| 公司网络认证失败 | 802.1X / NAC 按 MAC 认证 | 恢复原地址 |
| 拿到了新的 IP | 正常现象，DHCP 按 MAC 分配地址 | 不需要处理 |

### 7.7 "无法加载文件，因为在此系统上禁止运行脚本"

**原因**：执行策略为 `Restricted`。

```powershell
Get-ExecutionPolicy -List
```

**解决**：只对当前进程放行，不修改全局设置：

```powershell
powershell -ExecutionPolicy Bypass -File .\set-mac.ps1 -Mac 021A2B3C4D5E
```

从网上下载的脚本带有 Zone.Identifier 标记，在 `RemoteSigned` 策略下也会被拦截，可以用 `Unblock-File .\set-mac.ps1` 解除。

## 八、方案对比

| 方式 | 需要管理员 | 能否脚本化 | 依赖显示名 | 驱动不支持时 | 适用场景 |
|---|---|---|---|---|---|
| 设备管理器 | 是 | 否 | 是 | 看不到选项 | 偶尔改一次 |
| `Set-NetAdapterAdvancedProperty` | 是 | 是 | 否（按关键字） | 报错（找不到该属性） | 反复测试、批量操作 |
| `Set-NetAdapter -MacAddress` | 是 | 是 | 否 | 通常报错 | 一行命令快速修改 |
| 手动写注册表 | 是 | 是 | 否 | 可能写了也不生效 | 高级选项里没有该项时的兜底 |
| WLAN 随机硬件地址 | 否 | 否 | 否 | 开关不显示 | 只想防止无线网络跟踪 |
| 第三方工具（如 TMAC） | 是 | 部分 | 否 | 同注册表方式 | 想要图形化批量管理 |

选择建议：

- 只改一次：用设备管理器；
- 需要反复切换、测试：用第六节的脚本；
- 只是为了隐私：用 WLAN 随机硬件地址，不必动驱动设置；
- 驱动不支持：先换官方驱动，再考虑注册表方式。

## 九、最佳实践

1. **改之前先记录出厂地址**。`PermanentAddress` 一般能读到，但在虚拟化环境或某些驱动下可能为空。
2. **优先使用本地管理地址**（第 2 位为 2/6/A/E）。这类地址不会和任何厂商的出厂地址冲突，有线和无线网卡都能用。
3. **按 `RegistryKeyword` 而不是 `DisplayName` 定位**参数，脚本才能跨语言、跨驱动使用。
4. **先校验、后提权**。把能在普通权限下完成的检查放在前面，测试阶段就不会误改。
5. **含中文的 `.ps1` 一律保存为 UTF-8 with BOM**，以兼容 Windows PowerShell 5.1。
6. **给出调用示例时同时写上 `& "完整路径"` 的形式**，用户经常会把脚本放到别的目录、从 `system32` 运行。
7. **校验规则与平台限制保持一致**：无线网卡要求 2/6/A/E，有线网卡只要求单播。
8. **修改后用 `getmac /v` 交叉验证**，不要只相信 cmdlet 的返回值。
9. **用 `-Name` 定位网卡时，确认只匹配到一张**。`Get-NetAdapter -Name` 支持通配符，写错一个字符就可能把同一个地址写进多张网卡。
10. **测试和修改分两个窗口**：普通窗口里测试校验逻辑，确认无误后再到管理员窗口执行修改。

## 附录 A：常用命令速查

```powershell
# 列出全部网卡及其 MAC（包含隐藏网卡）
Get-NetAdapter -IncludeHidden | Format-Table Name, InterfaceDescription, MacAddress, Status -AutoSize

# 查看当前 MAC 与出厂 MAC
Get-NetAdapter -Name "以太网" | Format-List MacAddress, PermanentAddress

# 查看网卡类型（有线是 802.3，无线是 Native 802.11）
Get-NetAdapter | Format-Table Name, PhysicalMediaType -AutoSize

# 查看覆盖值
Get-NetAdapterAdvancedProperty -Name "以太网" -AllProperties -RegistryKeyword NetworkAddress

# 设置
Set-NetAdapterAdvancedProperty -Name "以太网" -RegistryKeyword NetworkAddress -RegistryValue "021A2B3C4D5E"

# 恢复
Get-NetAdapterAdvancedProperty -Name "以太网" -RegistryKeyword NetworkAddress | Reset-NetAdapterAdvancedProperty

# 重启网卡
Restart-NetAdapter -Name "以太网"
```

```cmd
REM cmd 中可用的系统命令
getmac /v /fo list
ipconfig /all
```

## 附录 B：地址第 2 位速查

| 第 2 位 | 有线网卡 | 无线网卡 | 类型 |
|---|---|---|---|
| 0、4、8、C | 可用 | 多数驱动不接受 | 全球唯一单播 |
| 2、6、A、E | 可用 | 可用 | 本地管理单播（推荐） |
| 1、3、5、7、9、B、D、F | 不可用 | 不可用 | 组播 |

## 附录 C：注册表关键位置

| 路径 / 值 | 作用 |
|---|---|
| `HKLM\SYSTEM\CurrentControlSet\Control\Class\{4d36e972-e325-11ce-bfc1-08002be10318}` | 网络适配器设备类，所有网卡的驱动参数都在这里 |
| `...\00XX\DriverDesc` | 网卡描述，用来识别子键对应哪张网卡 |
| `...\00XX\NetCfgInstanceId` | 网卡 GUID，与 `Get-NetAdapter` 的 `InterfaceGuid` 对应 |
| `...\00XX\NetworkAddress` | MAC 覆盖值，删除即恢复出厂地址 |
| `...\00XX\Ndi\params\NetworkAddress` | 驱动 INF 声明的参数定义，决定设备管理器是否显示该选项 |
