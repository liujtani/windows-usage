# Windows 配置

> 读者设定：写过代码，但很久没碰，工程手感生了。所以本文不追求"最短命令"，而是追求**每一步都知道自己在改什么、改坏了怎么退回去**。

## 0. 先建立一个正确的预期

Windows 的"配置"分三种，混在一起就会乱：

| 层次              | 存在哪里                      | 例子                                              | 怎么备份             |
| ----------------- | ----------------------------- | ------------------------------------------------- | -------------------- |
| 图形界面设置      | 注册表（HKCU/HKLM）           | 深色模式、输入法、资源管理器选项                  | 系统还原点、手动记录 |
| 命令行 / 开发环境 | 你的用户目录（`C:\Users\你`） | `.gitconfig`、PowerShell `$PROFILE`、`.wslconfig` | Git 仓库（dotfiles） |
| 软件本身          | 各自安装目录 + `%APPDATA%`    | VS Code 插件、浏览器配置                          | 软件自带同步 / 云盘  |

**结论**：真正值得你花时间"配置一次、终身受用"的只有第 2 层。第 1 层点一遍就行，第 3 层尽量交给软件的账号同步。

本文按"拿到一台新机器"的顺序组织，可以当清单从上往下走。

---

## 1. 装机第一步：账号与用户名（很重要，别跳过）

### 1.1 用户名不要用中文

Windows 默认拿你**微软账号名的前 5 个字符**当用户目录名。如果账号叫"张三"，目录就是 `C:\Users\张三`。

后果不是"看起来别扭"，而是真实故障：

- 有些编译工具链、数据库（老版本 MySQL 尤其典型）、Java 工具按 ASCII 解码路径，遇到中文直接报错或生成乱码目录；
- 各种脚本里路径不带引号时，中文 + 空格双重打击；
- WSL、Docker 挂载路径出问题时排查成本极高。

**做法**：微软账号的"名字"用纯英文；或者安装时选择"工作或学校账户 / 本地账户"，手动指定英文用户名。

> 已经装完了？改名很麻烦（要改注册表 `ProfileImagePath` + 目录名），能重装就重装，不能重装就新建一个英文账户迁移数据。

### 1.2 分区：一块 C 盘就够

老习惯是"C 盘装系统、D 盘装软件"。现在没必要：

- 软件默认装 `C:\Program Files`，重装系统时反正都要重装；
- 数据放 OneDrive / 云盘 / Git，比放 D 盘更安全；
- 分区切错大小，后期调整很痛苦。

如果确实要分，**只分一个 C 盘**，需要隔离的数据用目录 + 备份解决。

### 1.3 装机时手动分区（仅重装系统需要）

进安装程序后按 `Shift + F10` 打开命令行，用 `diskpart`：

```bat
diskpart
list disk
select disk 0
clean                 :: 清空整块盘（会丢数据！）
convert gpt           :: UEFI 启动必须是 GPT
create partition efi size=200
create partition msr size=16
create partition primary
format fs=ntfs quick
exit
```

然后关掉命令行，在图形界面里选那个主分区安装。`efi` 200MB、`msr` 16MB（老教程写 128MB 也行）是 UEFI 的标准布局。

---

## 2. 系统更新与驱动：分清"必须"和"可选"

路径：**设置 → Windows 更新 → 高级选项 → 可选更新**。

这里同时混着两类东西，必须区别对待：

| 类型               | 例子                         | 建议                                                               |
| ------------------ | ---------------------------- | ------------------------------------------------------------------ |
| 驱动更新           | 触摸板、网卡、显卡           | **只在出问题时装**。比如触摸板手势失效，去找 Synaptics/ELAN 那一项 |
| 功能更新（测试版） | "Windows 配置更新"、预览功能 | **不要装**，除非你明确要试                                         |

原因：可选更新里的驱动可能是**旧版本回退项**（厂商给不支持的机型准备的备胎），也可能是你机器根本不需要的驱动。无脑全选是新手最常见的"越更新越坏"。

常规的"检查更新"可以放心点，那是安全补丁。

### 驱动正确的装法

1. 笔记本：去厂商官网按型号下载"芯片组 / 显卡 / 网卡 / 声卡 / 触摸板"驱动，优先于 Windows 更新；
2. 台式机：主板官网 + 显卡官网（NVIDIA/AMD/Intel）；
3. 不要用"驱动精灵/驱动人生"这类工具，它们会装来源不明的包。

---

## 3. 安全：UAC 与 Defender

### 3.1 UAC 别关

UAC（用户账户控制）就是那个"是否允许此应用对你的设备进行更改"的弹窗。

有些公司配发的笔记本为了省事把 UAC 关了。**这是把系统降级成"任何程序都能静默改注册表"**。自己电脑务必打开：

**控制面板 → 用户账户 → 更改用户账户控制设置 → 拉到默认（第二档）**。

顺手确认你的日常账号是"管理员"类型，而不是 Administrator 账户本身——日常用 Administrator 会让所有程序默认拿到最高权限。

### 3.2 Defender 够用，别装"安全卫士"

Windows 自带 Defender 的防护水平已经不差。第三方"安全软件"常见副作用：篡改浏览器主页、拖慢开机、和 WSL/Docker 的网络驱动冲突。

只需要做一件事：**设置 → 隐私和安全性 → Windows 安全中心 → 病毒和威胁防护 → 管理设置 → 排除项**，把编译输出目录（如 `C:\Users\你\code`）加进去，否则编译会明显变慢。

### 3.3 BitLocker（笔记本建议开）

**设置 → 隐私和安全性 → 设备加密**。开了之后硬盘被拆走也读不出数据。

**关键提醒**：开启时会把恢复密钥存到你的微软账号。**务必**在 `https://account.microsoft.com/devices/recoverykey` 确认能看到密钥，或者打印/抄下来。主板/BIOS 变更后开机会要求输入密钥，没有密钥 = 数据全丢。

---

## 4. 精简系统：卸掉用不上的预装

路径：**设置 → 应用 → 已安装的应用**，按体积排序，从大到小看。

常见可卸（不影响系统）：

- OneDrive（如果你不用它同步"桌面/文档"，**强烈建议卸**，否则它会把你的桌面偷偷搬进云盘）
- Microsoft Teams（个人版）
- Microsoft 资讯 / 新闻
- Xbox 相关（Xbox、Xbox Game Bar）——玩游戏的话保留 Game Bar
- 各类"厂商试用版"（McAfee、Dropbox 推广版等）

命令行批量看更清楚：

```powershell
# 列出所有已安装的包，按名字排序
winget list

# 只看体积大的（winget 不显示体积，用这个看目录更直观）
Get-ChildItem 'C:\Program Files','C:\Program Files (x86)' -Directory |
  ForEach-Object {
    [pscustomobject]@{
      Name = $_.Name
      MB   = [math]::Round((Get-ChildItem $_.FullName -Recurse -File -ErrorAction SilentlyContinue |
             Measure-Object Length -Sum).Sum / 1MB)
    }
  } | Sort-Object MB -Descending | Select-Object -First 20
```

> 上面这段第二条会跑几十秒，正常。它只是"看看谁占地大"，不是日常命令。

卸载：

```powershell
winget uninstall --id Microsoft.Teams
```

**不要卸**：Microsoft Store（卸了 winget 的很多包会装不上）、Windows Terminal、.NET 运行时、Visual C++ 运行库。

---

## 5. 资源管理器与右键菜单

### 5.1 三个必改项

**设置 → 系统 → 存储 → 高级存储设置** 里无关；相关设置在文件资源管理器：

1. **打开"此电脑"而不是"快速访问"**
   资源管理器 → 三个点 → 选项 → 常规 → "打开文件资源管理器时打开" → 此电脑。
   理由：快速访问的历史记录会泄露你最近打开过什么，且经常卡。

2. **显示文件扩展名**
   同一页面 → 查看 → 取消勾选"隐藏已知文件类型的扩展名"。
   理由：`.txt.exe` 这种伪装全靠看不见扩展名；写代码时也常需要改后缀。

3. **显示隐藏文件**
   同一页面 → 查看 → 勾选"显示隐藏的文件、文件夹和驱动器"。

顺手：关掉"在'开始'菜单中显示最近使用的项目"（隐私 → 常规里也有）。

### 5.2 恢复 Win11 的完整右键菜单

Win11 的右键菜单要"显示更多选项"才看到完整版。改回经典样式（`HKCU` 下加一个空键，不需要管理员）：

```powershell
reg add "HKCU\Software\Classes\CLSID\{86ca1aa0-34aa-4e8b-a509-50c905bae2a2}\InprocServer32" /f /ve
Stop-Process -Name explorer -Force
```

`InprocServer32` 的默认值必须是**存在但为空**（`/ve` 就是设默认值，留空）。重启资源管理器后生效。

想改回去：

```powershell
reg delete "HKCU\Software\Classes\CLSID\{86ca1aa0-34aa-4e8b-a509-50c905bae2a2}" /f
Stop-Process -Name explorer -Force
```

### 5.3 关闭"推荐"和广告

**设置 → 隐私和安全性 → 常规**，四个开关全关：

- 让应用使用广告 ID
- 让应用向我显示建议的内容
- 在"设置"应用中显示建议
- 在"开始"菜单中显示建议

**设置 → 个性化 → 开始**，关掉"显示最近添加的应用""显示最近打开的项目""在开始菜单中显示推荐内容"。

### 5.4 Recall / Copilot（Copilot+ PC 才有）

**设置 → 隐私和安全性 → 回忆（Recall）**，关掉。它默认会定时截屏存本地，对隐私敏感的场景是灾难。

---

## 6. 输入法：微软拼音的正确配置

不需要装第三方输入法。路径：**设置 → 时间和语言 → 语言和区域 → 中文(简体) → 语言选项 → 键盘 → 微软拼音 → 选项**。

### 6.1 双拼（可选，但强烈推荐给写代码的人）

**常规 → 选择拼音设置 → 双拼**：

- 双拼方案：**自然码**（最常见、教程最多）
- 自动扩展到全拼：**关闭**（开着会让你双拼打错时被"纠正"成全拼，学不会）

**常规**里其他项：

| 项               | 值       | 为什么                   |
| ---------------- | -------- | ------------------------ |
| 输入法默认模式   | 英语     | 敲命令时不用每次切中英文 |
| 字符集           | 简体中文 | 减少生僻字干扰           |
| 使用半角输入模式 | 开启     | 全角标点是代码杀手       |

**按键**里：

| 项              | 值      |
| --------------- | ------- |
| 中/英文模式切换 | `Shift` |
| 全/半角切换     | 无      |
| 中/英文标点切换 | 无      |
| 候选字词导航    | `[` `]` |
| 以词定字        | 关闭    |
| 简体/繁体切换   | 关闭    |

### 6.2 一个隐藏快捷键

微软拼音有 `Ctrl + Shift + X` 切换全/半角，文档里几乎不写。不小心按到会出现"输入空格变很大"，就是它。

### 6.3 排查"输入法不见了 / 变英文"

- `Win + Space` 切换输入法；
- 任务栏输入法图标右键 → 设置 → 确认只保留一个中文输入法（装多个第三方输入法会互相抢）；
- 远程桌面/虚拟机里输入法不同步，属正常。

---

## 7. 键盘映射：把 CapsLock 变成 Ctrl

### 7.1 为什么值得改

`CapsLock` 是打字最没用的键，位置却是最顺手的。`Ctrl` 是终端/编辑器里用得最多的修饰键。把它俩换掉，是投入产出比最高的一次配置。

原始笔记里的目标是：

- `CapsLock` → 左 `Ctrl`
- 左 `Ctrl` → `F13`

第二个映射的用意是：既然 CapsLock 已经顶替了 Ctrl，原来那个左 Ctrl 就空出来了，干脆把它变成一个"几乎没有软件占用"的虚拟键 `F13`，留给编辑器/终端做自定义快捷键（比如 tmux 前缀、Emacs 的 Hyper 键）。

### 7.2 方案 A：PowerToys（推荐）

```powershell
winget install --id Microsoft.PowerToys --source winget
```

打开 PowerToys → **键盘管理器** → **重新映射按键**：

1. 物理键 `Caps Lock` → 映射为 `Ctrl (Left)`
2. 物理键 `Ctrl (Left)` → 映射为 `F13`

优点：立即生效、可随时关掉、可以只对某个程序生效、不用重启。**先用这个，别折腾注册表。**

### 7.3 方案 B：注册表 Scancode Map（了解原理即可）

Windows 支持一张全局"扫描码映射表"，位置：

```
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Keyboard Layout
值名：Scancode Map
类型：REG_BINARY
```

格式（`Scancode Map` 是二进制，不是字符串）：

```
00 00 00 00  00 00 00 00     ← 8 字节头部，固定 0
03 00 00 00                  ← 条目数（含最后一条结束项），这里 3 条
64 00 1d 00                  ← 目标扫描码 F13(0x64)，源扫描码 左Ctrl(0x1D)
1d 00 3a 00                  ← 目标扫描码 左Ctrl(0x1D)，源扫描码 CapsLock(0x3A)
00 00 00 00                  ← 结束项
```

即每条 4 字节：**`新码低字节, 新码高字节, 旧码低字节, 旧码高字节`**。改完必须重启。

**为什么"实测没生效"**——这是这类教程最常见的坑，按概率排序：

1. **写到了 HKCU 但用了 `hex:` 续行格式出错**：`.reg` 文件里的 `hex:\` 续行，每行末尾必须有逗号，最后一行不能有；少一个逗号整个值就是坏的，而 regedit 不会报错，只会默默忽略。
2. **`.reg` 文件编码不对**：必须是 ANSI 或 UTF-16LE。用 VS Code 存成"UTF-8"（无 BOM）时，regedit 打开会提示"不是有效的注册表脚本"或部分乱码。
3. **链式映射只查一次**：这张表是"一次查表"，CapsLock→Ctrl 之后不会再去查 Ctrl 那一行。所以 CapsLock 实际得到的是"Ctrl"，不是"Ctrl 继续变 F13"——这是符合预期的；但反过来说，如果某个键被两个条目同时指向，行为取决于驱动。
4. **驱动/固件拦截**：不少笔记本的键盘走厂商驱动（Synaptics、Lenovo Hotkey 之类），扫描码在驱动层就被改写，注册表看不到原始码。
5. **只对 PS/2 扫描码有效**：某些外接键盘通过 USB HID 报表直传，绕过扫描码层。

**结论**：要么用 PowerToys，要么用键盘固件层方案（QMK/VIA 键盘、Keychron 之类）。注册表方案是"老办法"，兼容性差，出问题还难排查。

---

## 8. 显示、电源、触摸板

### 8.1 显示

- **缩放**：笔记本 2K/4K 屏建议 150%，不要用 100% 硬看，眼睛会废；
- **HDR**：显示器支持再开（设置 → 系统 → 显示 → HDR）。开了之后截图会偏色，这是正常现象；
- **夜间模式**：设置 → 系统 → 显示 → 夜间模式，定时 22:00–07:00；
- **多显示器**：`Win + P` 选模式；`Win + Shift + ←/→` 把窗口丢到另一块屏。

### 8.2 电源

```powershell
# 看当前电源计划
powercfg /list

# 插电时永不睡眠（做长任务时用）
powercfg /change standby-timeout-ac 0
powercfg /change monitor-timeout-ac 15
```

笔记本合盖行为：**控制面板 → 硬件和声音 → 电源选项 → 选择关闭盖子的功能**。跑编译/下载时设成"不采取任何操作"，否则合盖就断。

### 8.3 触摸板

设置 → 蓝牙和其他设备 → 触摸板：

- **滚动方向**：按 macOS 习惯改反向（老笔记里提到的就是这个）；
- 三指手势：切桌面、显示桌面；
- 如果手势失效：先去"可选更新"装 Synaptics/ELAN 驱动（见第 2 节）。

---

## 9. 终端与字体

### 9.1 Windows Terminal

Win11 自带；Win10 老版本需要装：

```powershell
winget install --id Microsoft.WindowsTerminal --source winget
```

必改的三处（`Ctrl + ,` 打开设置）：

1. **默认配置文件** → 选 PowerShell 7（见 `powershell-介绍和使用.md`），不要用"Windows PowerShell"；
2. **外观 → 字体** → 选一款等宽 Nerd Font（见下）；
3. **启动目录** → 改成 `C:\Users\你\code` 或 `~`。

常用快捷键：

| 快捷键             | 作用         |
| ------------------ | ------------ |
| `Ctrl + Shift + T` | 新建标签页   |
| `Ctrl + Shift + W` | 关闭标签页   |
| `Alt + Shift + D`  | 分屏（左右） |
| `Ctrl + Shift + P` | 命令面板     |
| `Ctrl + Shift + F` | 搜索         |

### 9.2 字体：为什么一定要在 Windows 侧装

终端里的图标（Nerd Font 的那些 `` 分支符号）来自**字体文件里的私有字形**。WSL 里的程序（如 `yazi`、`starship`）只是输出这些字符，**最终渲染字体的是 Windows 终端**。

所以：在 Ubuntu 里 `apt install fonts-...` 对终端图标**毫无作用**。必须在 Windows 装。

推荐：

| 字体                          | 用途                                    |
| ----------------------------- | --------------------------------------- |
| Cascadia Code / Cascadia Mono | 微软官方，Windows Terminal 默认，带连字 |
| MesloLGM Nerd Font            | oh-my-posh 官方推荐，图标全             |
| Maple Mono NF                 | 中文友好 + 连字，近年很流行             |
| 更纱黑体 Sarasa Mono SC       | 中英文等宽对齐最好                      |

安装方式：下载 `.zip` → 解压 → 全选 `.ttf` → 右键 → **为所有用户安装**（只要当前用户就选"安装"，但装到用户目录时某些老程序找不到）。

oh-my-posh 可以帮你装：

```powershell
oh-my-posh font install meslo
```

> 注意 Nerd Font 有 `Mono`、`Propo`、`Nerd Font` 多个变体，选 `Mono` 版本（等宽），否则终端对齐会崩。

---

## 10. 开发者相关开关

### 10.1 开发者模式

**设置 → 系统 → 开发者选项 → 开发人员模式：开**。

作用：允许 `mklink` 创建符号链接**不需要管理员权限**（dotfiles 同步、`pnpm` 全局链接都靠它）。

### 10.2 长路径支持

Windows 默认路径上限 260 字符，`node_modules` 嵌套深了就报"文件名过长"。开启：

```powershell
# 需要管理员权限的 PowerShell
reg add "HKLM\SYSTEM\CurrentControlSet\Control\FileSystem" /v LongPathsEnabled /t REG_DWORD /d 1 /f
```

还要确认 git 也开了：

```bash
git config --global core.longpaths true
```

### 10.3 文件关联与默认程序

**设置 → 应用 → 默认应用**。重点改：`.md` 给编辑器、`.pdf` 给 SumatraPDF（比 Edge 快）、图片查看器。

---

## 11. 网络与代理

### 11.1 系统代理

**设置 → 网络和 Internet → 代理**。开了代理软件（Clash/v2rayN）后，它们一般会自动设置这里。

命令行确认：

```powershell
netsh winhttp show proxy
```

注意 `WinHTTP` 和 `WinINET` 是两套代理设置：**系统设置改的是 WinINET**（浏览器、大部分软件用），`netsh winhttp` 是服务/系统组件用的。后者默认"直接访问"，所以有些命令行工具不走代理。

### 11.2 让命令行工具走代理

```powershell
# 当前会话
$env:HTTP_PROXY  = 'http://127.0.0.1:7890'
$env:HTTPS_PROXY = 'http://127.0.0.1:7890'
$env:ALL_PROXY   = 'socks5://127.0.0.1:7890'
```

想永久生效就写进 `$PROFILE`。但**不建议**永久设全局代理：会让本地服务、内网访问莫名失败。用的时候临时开。

各类工具自己的代理配置：

```bash
git config --global http.proxy http://127.0.0.1:7890
git config --global https.proxy http://127.0.0.1:7890
# 取消
git config --global --unset http.proxy
```

```bash
npm config set proxy http://127.0.0.1:7890
npm config set https-proxy http://127.0.0.1:7890
```

### 11.3 代理与 WSL

WSL2 默认是 NAT 网络，`127.0.0.1` 在 WSL 里指的是 **WSL 自己**，不是 Windows。详见 `wsl-介绍和使用.md` 的网络章节。

---

## 12. 备份与"可还原"

配置的价值在于**换机器时能复原**。三件事：

### 12.1 系统还原点

```powershell
# 需要管理员
Enable-ComputerRestore -Drive "C:\"
Checkpoint-Computer -Description "clean install" -RestorePointType MODIFY_SETTINGS
```

注意 Windows 默认限制还原点占用空间，且**安装大版本更新会删除旧还原点**。它救不了你重装系统，只救"改注册表改坏了"。

### 12.2 dotfiles 仓库

把"第 2 层配置"放进 Git：

```
dotfiles/
├── powershell/
│   ├── Microsoft.PowerShell_profile.ps1
│   └── omp_init.ps1
├── git/.gitconfig
├── wsl/.wslconfig
└── install.ps1        ← 一键还原脚本
```

在 `$PROFILE` 里 source 仓库中的文件，而不是把配置直接写在 `$PROFILE`：

```powershell
. "$HOME\dotfiles\powershell\Microsoft.PowerShell_profile.ps1"
```

这样换机器只需 `git clone` + 一行 source。

`install.ps1` 里就两件事：`winget import` 装软件（见 `windows-常用软件包安装.md`）、创建符号链接。

### 12.3 软件清单导出

```powershell
winget export -o "$HOME\dotfiles\packages.json" --include-versions
```

这是最省事的"重装后复原"手段，比手抄清单强。

---

## 13. 一次性配置清单

照着打勾即可：

- [ ] 用户名纯 ASCII，C 盘单分区
- [ ] Windows 更新跑完；可选更新**只装出问题的驱动**
- [ ] UAC 开启，日常账号是管理员类型
- [ ] BitLocker 开启并**确认恢复密钥可查**
- [ ] 卸载 OneDrive、Teams、Xbox、资讯
- [ ] 资源管理器：打开"此电脑"、显示扩展名、显示隐藏文件
- [ ] 右键菜单恢复经典（可选）
- [ ] 关闭广告推荐 / Recall
- [ ] 输入法：默认英文、半角、双拼（可选）
- [ ] PowerToys 键盘映射：CapsLock→Ctrl
- [ ] 电源：插电不睡眠；合盖不睡眠
- [ ] Windows Terminal + Nerd Font + 默认 pwsh
- [ ] 开发者模式开启；长路径开启
- [ ] 系统代理确认；命令行代理按需
- [ ] `winget export` 存到 dotfiles
- [ ] 系统还原点

---

## 14. 常见问题速查

| 现象                         | 原因              | 处理                         |
| ---------------------------- | ----------------- | ---------------------------- |
| 输入空格变得很宽             | 全角模式          | `Ctrl + Shift + X`           |
| `C:\Users\张三` 导致编译报错 | 非 ASCII 用户名   | 新建英文账户迁移             |
| 右键菜单只剩"显示更多选项"   | Win11 新菜单      | 见 5.2                       |
| 触摸板手势失效               | 驱动              | 可选更新装 Synaptics/ELAN    |
| `node_modules` 报文件名过长  | 260 字符限制      | 开长路径 + `core.longpaths`  |
| 命令行工具不走代理           | WinHTTP ≠ WinINET | 显式设 `$env:HTTPS_PROXY`    |
| 符号链接创建失败             | 无开发者模式      | 设置里开开发者模式           |
| 改了 Scancode Map 没反应     | 见 7.3            | 改用 PowerToys               |
| 桌面文件"自己跑进 OneDrive"  | OneDrive 备份     | 卸掉 OneDrive 或关"管理备份" |
