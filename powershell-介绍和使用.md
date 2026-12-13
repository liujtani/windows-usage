# PowerShell 介绍和使用

> 面向"写过代码但生疏了"的读者。先讲清楚 PowerShell 和传统 shell 的差别，再讲日常怎么用，最后讲 5.1 与 7 的区别和迁移。

## 1. PowerShell 是什么

一句话：**一个把"命令"和".NET 对象"打通的管理 shell + 脚本语言**。

和 cmd / bash 最大的差别：

|              | cmd / bash     | PowerShell                           |
| ------------ | -------------- | ------------------------------------ |
| 管道里传什么 | 文本行         | **对象**                             |
| 输出         | 字符串         | 结构化对象（有属性、有方法）         |
| 命令         | 一个个独立 exe | cmdlet（内置）+ exe + 函数 + 别名    |
| 语言         | 几乎没有       | 完整脚本语言（变量、函数、类、模块） |
| 跨平台       | 否             | PowerShell 7 跨平台                  |

"传对象"这件事的实际意义：

```powershell
# bash：拿到文本，要自己 cut/awk 切
# PowerShell：直接按属性筛
Get-Process | Where-Object { $_.CPU -gt 100 } | Select-Object Name, CPU
```

`Get-Process` 返回的不是一行行文字，而是一堆 `System.Diagnostics.Process` 对象。所以你可以直接 `.CPU`、`.Name`，不需要解析文本。

## 2. 两个 PowerShell 要分清

Windows 上**同时存在两个** PowerShell，这是所有混乱的来源：

|            | Windows PowerShell 5.1                       | PowerShell 7.x                  |
| ---------- | -------------------------------------------- | ------------------------------- |
| 可执行文件 | `powershell.exe`                             | `pwsh.exe`                      |
| 内核       | .NET Framework 4.x                           | .NET 8/9                        |
| 安装位置   | `C:\Windows\System32\WindowsPowerShell\v1.0` | `C:\Program Files\PowerShell\7` |
| 平台       | 仅 Windows                                   | Windows / Linux / macOS         |
| 状态       | 系统组件，只修安全漏洞，不加功能             | **活跃开发**，新功能都在这      |

你可以简单记成：**`powershell.exe` 是系统自带的"老版本"，`pwsh.exe` 是你自己装的新版本**。两者可以共存，互不干扰（各自的 `$PROFILE`、各自的模块目录）。

```powershell
# 看当前是哪个
$PSVersionTable

Name                           Value
----                           -----
PSVersion                      7.5.4
PSEdition                      Core
...
```

`PSEdition` 是 `Desktop` 就是 5.1，是 `Core` 就是 7.x。

## 3. 日常使用：从零到能干活

### 3.1 命令的结构

PowerShell 的命令是 `动词-名词`：

```powershell
Get-Process        # 获取进程
Set-Location       # 切换目录
New-Item           # 新建项（文件/目录/注册表键）
Remove-Item        # 删除
Copy-Item          # 复制
Get-ChildItem      # 列目录（= ls / dir）
```

动词是标准化的（`Get-Verb` 能看到全部），所以猜命令很容易：想知道"怎么获取服务"，就是 `Get-Service`。

**别名**是给常用命令起的短名：

```powershell
Get-Alias ls      # ls -> Get-ChildItem
Get-Alias cat     # cat -> Get-Content
Get-Alias curl    # 7.x 里没有（被移除了，见后文）
```

别名只适合交互式输入，**脚本里一律写全名**。否则换台机器（别名被改过）就崩。

### 3.2 帮助：不用背命令

```powershell
Get-Help Get-ChildItem            # 基础帮助
Get-Help Get-ChildItem -Examples  # 只看示例（最有用）
Get-Help Get-ChildItem -Full      # 全部章节
Get-Help Get-ChildItem -Parameter Path   # 单个参数说明
Get-Help about_Profiles           # 概念文档
Get-Help *service*                # 按名字搜
Update-Help                       # 更新帮助（首次需要下载）
```

任何 cmdlet 都可以加 `-?`：

```powershell
Get-ChildItem -?
```

### 3.3 管道与对象

这是 PowerShell 的核心，值得单独花 10 分钟。

```powershell
Get-Service                                   # 全部服务
Get-Service -Name w32time                     # 单个
Get-Service | Get-Member                      # 看这个对象有哪些属性和方法
Get-Service -Name w32time | Select-Object -Property *   # 看全部属性的值
Get-Service | Where-Object Status -eq 'Running'         # 筛选行
Get-Service | Select-Object Name, Status                # 选列
Get-Service | Sort-Object Name                          # 排序
Get-Service | Group-Object Status                       # 分组
Get-Service | Measure-Object                            # 计数/求和
```

四个最常用的管道命令，记住它们就能干 80% 的活：

| 命令             | 类比 SQL   | 作用             |
| ---------------- | ---------- | ---------------- |
| `Where-Object`   | `WHERE`    | 筛行             |
| `Select-Object`  | `SELECT`   | 选列 / 取前 N 条 |
| `Sort-Object`    | `ORDER BY` | 排序             |
| `ForEach-Object` | 循环       | 对每行做操作     |

```powershell
# 取 CPU 占用最高的 5 个进程
Get-Process | Sort-Object CPU -Descending | Select-Object -First 5 Name, CPU

# 找出监听 8080 端口的进程
Get-NetTCPConnection -LocalPort 8080 | Select-Object LocalAddress, State, OwningProcess

# 统计某个目录下各扩展名的文件数
Get-ChildItem -Recurse -File | Group-Object Extension |
  Sort-Object Count -Descending | Select-Object -First 10 Name, Count
```

`$_` 表示"管道里的当前对象"：

```powershell
Get-ChildItem *.log | Where-Object { $_.Length -gt 10MB }
Get-ChildItem | ForEach-Object { "$($_.Name) - $($_.Length)" }
```

### 3.4 变量与字符串

```powershell
$name = 'world'
"hello $name"        # 双引号会插值 → hello world
'hello $name'        # 单引号不插值 → hello $name

# 属性插值要用 $() 包起来
$f = Get-Item C:\Windows\notepad.exe
"$f.Length"          # 错：会把 .Length 当字面量
"$($f.Length)"       # 对

$env:PATH            # 环境变量
$env:HTTP_PROXY = 'http://127.0.0.1:7890'   # 设置（仅当前会话）
```

数字、数组、哈希表：

```powershell
$a = 1, 2, 3          # 数组
$a[0]                 # 1
$a.Count              # 3
$a += 4               # 追加（实际创建新数组，大数组别这么干）

$h = @{ Name = 'x'; Port = 8080 }   # 哈希表
$h.Name
$h['Port']
$h.Keys
```

### 3.5 文件与文本

```powershell
Get-ChildItem                      # ls
Get-ChildItem -Recurse -File -Filter *.md
Set-Location C:\code               # cd
New-Item -ItemType Directory foo   # mkdir
New-Item -ItemType File a.txt
Copy-Item a.txt b.txt
Move-Item a.txt dir\
Remove-Item a.txt
Get-Content a.txt                  # cat，返回行数组
Set-Content a.txt 'hello'          # 覆盖写
Add-Content a.txt 'world'          # 追加
Get-Content a.txt | Select-String 'error'   # ≈ grep
```

**搜索文件内容**，日常用 `Select-String`：

```powershell
Get-ChildItem -Recurse -Include *.ps1 | Select-String -Pattern 'TODO'
```

装了 `rg`（ripgrep）就别用上面这个了，快一个数量级：

```powershell
rg TODO -t ps1
```

### 3.6 进程、服务、网络

```powershell
Get-Process -Name code
Stop-Process -Id 1234
Start-Process notepad
Start-Process powershell -Verb RunAs        # 管理员启动

Get-Service -Name w32time
Restart-Service -Name w32time

Test-Connection baidu.com -Count 4          # ping
Test-NetConnection baidu.com -Port 443      # 测端口（5.1/7 都可以）
Get-NetIPConfiguration                      # ipconfig 的结构化版
Get-NetTCPConnection -State Listen          # netstat -an 的结构化版
```

### 3.7 执行策略（ExecutionPolicy）

PowerShell 默认不允许运行 `.ps1` 脚本，这是安全设计，不是 bug。

```powershell
Get-ExecutionPolicy -List

Scope          ExecutionPolicy
-----          ---------------
MachinePolicy  Undefined
UserPolicy     Undefined
Process        Undefined
CurrentUser    RemoteSigned
LocalMachine   Restricted
```

推荐设置：

```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```

`RemoteSigned` 的含义：**本地写的脚本可以跑，从网上下载的必须有签名**。这是安全性与可用性的平衡点。不要用 `Bypass` 全局，那等于关掉这层防护。

### 3.8 `$PROFILE`：你的启动脚本

```powershell
$PROFILE                      # 当前用户的 profile 路径
Test-Path $PROFILE            # 是否存在
New-Item -ItemType File -Path $PROFILE -Force   # 不存在就创建
code $PROFILE                 # 用 VS Code 打开
```

5.1 和 7 的 profile 是**不同文件**：

```
5.1: C:\Users\你\Documents\WindowsPowerShell\Microsoft.PowerShell_profile.ps1
7.x: C:\Users\你\Documents\PowerShell\Microsoft.PowerShell_profile.ps1
```

这正好方便迁移：先保持 5.1 原样，在 7 里重建一份。

### 3.9 提示符：oh-my-posh + zoxide

```powershell
winget install --id JanDeDobbeleer.OhMyPosh -e --source winget
winget install --id ajeetdsouza.zoxide -e --source winget
```

在 `$PROFILE` 里加：

```powershell
# oh-my-posh：生成初始化脚本到静态文件，避免每次启动都调外部程序
if (-not (Test-Path "$HOME\.omp_init.ps1")) {
  oh-my-posh init pwsh --config "$env:POSH_THEMES_PATH\jandedobbeleer.omp.json" |
    Out-File "$HOME\.omp_init.ps1" -Encoding utf8
}
. "$HOME\.omp_init.ps1"

# zoxide：z 关键词 直接跳目录
Invoke-Expression (& { zoxide init powershell | Out-String })
```

> 为什么不在 profile 里直接 `oh-my-posh init pwsh | Invoke-Expression`？  
> 因为那样每次开终端都要启动一次外部进程、解析一次配置，启动慢 200–500ms。把结果存成静态脚本，启动只做一次 `source`。主题变化时删掉 `~\.omp_init.ps1` 重新生成即可。

### 3.10 PSReadLine：命令行体验

PowerShell 7 内置 PSReadLine。加几行到 `$PROFILE`：

```powershell
Import-Module PSReadLine

Set-PSReadLineOption -PredictionSource HistoryAndPlugin
Set-PSReadLineOption -PredictionViewStyle ListView
Set-PSReadLineOption -EditMode Windows

Set-PSReadLineKeyHandler -Key Tab -Function MenuComplete
Set-PSReadLineKeyHandler -Key UpArrow -Function HistorySearchBackward
Set-PSReadLineKeyHandler -Key DownArrow -Function HistorySearchForward
```

效果：

- 输入时**灰色的历史建议**，按 `→` 或 `End` 接受；
- `Tab` 弹菜单补全（不是一个个循环）；
- `↑` 按前缀搜历史（而不是逐条翻）。

## 4. 脚本入门

### 4.1 最小脚本

`hello.ps1`：

```powershell
#Requires -Version 7.0
[CmdletBinding()]
param(
    [Parameter(Mandatory)]
    [string]$Name,

    [int]$Count = 3
)

1..$Count | ForEach-Object {
    Write-Output "hello $Name ($_)"
}
```

运行：

```powershell
.\hello.ps1 -Name world -Count 2
```

要点：

- `#Requires -Version 7.0` 让人在 5.1 里跑时立刻报错，而不是跑到一半行为不一致；
- `[CmdletBinding()]` + `param()` 让脚本支持 `-Verbose`、`-ErrorAction` 等通用参数；
- 参数类型写在 `[]` 里，PowerShell 会自动转换和校验。

### 4.2 条件与循环

```powershell
if ($n -ge 18) { 'adult' } elseif ($n -ge 13) { 'teen' } else { 'kid' }

switch ($x) {
    1       { 'one' }
    { $_ -gt 10 } { 'big' }
    default { 'other' }
}

for ($i = 0; $i -lt 10; $i++) { }
foreach ($f in Get-ChildItem) { }
while ($true) { break }
do { } while ($false)
do { } until ($true)
```

### 4.3 函数

```powershell
function Get-DiskUsage {
    [CmdletBinding()]
    param([string]$Path = $PWD)

    Get-ChildItem $Path -Directory | ForEach-Object {
        [pscustomobject]@{
            Name = $_.Name
            MB   = [math]::Round(
                (Get-ChildItem $_.FullName -Recurse -File -ErrorAction SilentlyContinue |
                    Measure-Object Length -Sum).Sum / 1MB, 1)
        }
    } | Sort-Object MB -Descending
}
```

### 4.4 错误处理

```powershell
# 让错误可捕获
$ErrorActionPreference = 'Stop'

try {
    Get-Content not-exist.txt -ErrorAction Stop
} catch {
    Write-Warning "读不到：$($_.Exception.Message)"
} finally {
    # 清理
}
```

`-ErrorAction Stop` 是把"非终止错误"变成"终止错误"的标准手法。PowerShell 默认很多错误只是打印一行继续跑，这在脚本里很危险。

### 4.5 实用脚本示例

**批量重命名**（把 `*.css` 改成 `*.full.css`，但跳过已改过的）：

```powershell
Get-ChildItem -File -Recurse *.css |
  Rename-Item -NewName { $_.Name -replace '(?<!full)\.css$', '.full.css' }
```

**批量替换文本**：

```powershell
Get-ChildItem -Recurse -Include *.md |
  ForEach-Object {
    (Get-Content $_.FullName -Raw) -replace 'old-domain\.com', 'new-domain.com' |
      Set-Content $_.FullName -NoNewline
  }
```

**清理 30 天前的临时文件**：

```powershell
$cutoff = (Get-Date).AddDays(-30)
Get-ChildItem $env:TEMP -Recurse -File |
  Where-Object LastWriteTime -lt $cutoff |
    Remove-Item -WhatIf          # 先 -WhatIf 看要删什么，确认后去掉
```

**检查端口占用**：

```powershell
$p = Get-NetTCPConnection -LocalPort 3000 -State Listen -ErrorAction SilentlyContinue
if ($p) {
  Get-Process -Id $p.OwningProcess | Select-Object Id, Name, Path
} else { 'port free' }
```

## 5. PowerShell 5.1 与 7 的差别

### 5.1 关键差异表

| 维度                            | 5.1                                     | 7.x                                     |
| ------------------------------- | --------------------------------------- | --------------------------------------- |
| 运行时                          | .NET Framework 4.x                      | .NET 8/9                                |
| 平台                            | 仅 Windows                              | 跨平台                                  |
| 可执行文件                      | `powershell.exe`                        | `pwsh.exe`                              |
| 默认编码                        | ANSI/UTF-16（`Out-File` 默认 UTF-16LE） | **UTF-8 无 BOM**                        |
| `&&` `\|\|`                     | ❌ 不支持                               | ✅ 支持                                 |
| 三目 `? :`                      | ❌                                      | ✅                                      |
| `??` / `??=`                    | ❌                                      | ✅                                      |
| `ForEach-Object -Parallel`      | ❌                                      | ✅                                      |
| `Get-ChildItem -FollowSymlink`  | ❌                                      | ✅                                      |
| `ConvertFrom-Json -AsHashtable` | ❌                                      | ✅                                      |
| `curl` / `wget` 别名            | ✅ 指向 `Invoke-WebRequest`             | ❌ 已移除（用真 curl）                  |
| ISE 图形编辑器                  | ✅                                      | ❌ 不再提供                             |
| 远程管理                        | WinRM                                   | WinRM + **SSH**                         |
| 模块兼容性                      | 全部 Windows 模块                       | 大部分兼容，少数需 WindowsCompatibility |
| 更新方式                        | Windows Update                          | winget / MSI / Store                    |
| 性能                            | 慢                                      | 明显快（尤其大量对象处理）              |
| 活跃开发                        | ❌ 仅安全修复                           | ✅                                      |

### 5.2 最常踩的三个差异

**(1) 编码**

5.1 的 `Out-File` / `>` 默认写 **UTF-16LE**，用别的工具打开是乱码。7 默认 UTF-8。

```powershell
# 5.1 里想写 UTF-8 必须显式指定
Set-Content a.txt $data -Encoding utf8

# 7 里默认就是 utf8（无 BOM）
Set-Content a.txt $data
```

反过来：**5.1 读取无 BOM 的 UTF-8 `.ps1` 会按 ANSI 解析**，中文字符串全乱。所以给 5.1 用的脚本要存成 "UTF-8 with BOM"。

**(2) `&&` 有了，但语义不同**

```powershell
# 7.x
npm install && npm run build
```

这在 7 里是真链式执行，在 5.1 里直接语法错误。

更稳的写法在两者都成立：

```powershell
npm install; if ($?) { npm run build }
```

**(3) `curl` 不再是别名**

5.1 里 `curl http://x` 实际调用 `Invoke-WebRequest`，参数和真 curl 完全不同。7 里 `curl` 就是系统自带的 `curl.exe`，`-H`、`-d` 这些参数才生效。

写脚本时用全名，别依赖别名：

```powershell
Invoke-RestMethod -Uri $url -Method Post -Body $json -ContentType 'application/json'
```

### 5.3 5.1 里能用、7 里需要绕一下的模块

少数**深度绑定 Windows 组件**的模块在 7 里没有原生版本，典型代表：

```powershell
Get-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux
Import-Module DISM  # 7 里 DISM 模块不可用
```

两种处理：

```powershell
# 方案 A：调用 WindowsCompatibility 模块（隐式跑一个 5.1 子进程）
Install-Module -Name WindowsCompatibility -Scope CurrentUser
Import-WinModule DISM
Get-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux

# 方案 B：显式用 5.1
powershell.exe -NoProfile -Command "Get-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux"
```

`Import-Module -UseWindowsPowerShell` 也能做类似的事（7.0+），本质是把命令转发给后台的 5.1 会话。

**判断标准**：报错说"模块找不到"且它是 Windows 内置模块 → 用上面两种方法；如果是普通社区模块 → `Install-Module -Scope CurrentUser` 直接装 7 版本。

## 6. 迁移到 PowerShell 7

### 6.1 迁移前先明确约束

不是所有东西都能迁。先盘点：

```powershell
# 5.1 里执行：列出已安装模块
Get-Module -ListAvailable | Select-Object Name, Version | Sort-Object Name
```

关注那些来自 `C:\Windows\System32\WindowsPowerShell\v1.0\Modules` 之外的模块（那是你自己装的），它们需要重新在 7 里安装。

### 6.2 步骤

**第 1 步：安装 7（共存，不动 5.1）**

```powershell
winget install --id Microsoft.PowerShell -e --source winget
```

想长期稳定，装 LTS 线：

```powershell
winget install --id Microsoft.PowerShell.LTS -e --source winget
```

> 说明：`Microsoft.PowerShell` 跟最新稳定版，`Microsoft.PowerShell.LTS` 是长期支持版。用 winget 装出来如果是 MSIX 形式，极少数老工具可能找不到 `pwsh.exe` 路径；遇到这种情况改用 [GitHub Releases](https://github.com/PowerShell/PowerShell/releases) 的 MSI 安装包。**不要**把它装到 5.1 的目录里覆盖——共存才是正确姿势。

**第 2 步：验证共存**

```powershell
pwsh -NoProfile -Command '$PSVersionTable.PSVersion.ToString()'
powershell -NoProfile -Command '$PSVersionTable.PSVersion.ToString()'
```

**第 3 步：重建 profile**

```powershell
# 在 pwsh 里
New-Item -ItemType File -Path $PROFILE -Force
code $PROFILE
```

把 5.1 profile 里"与环境无关"的部分复制过来（别名、函数、提示符），去掉 5.1 专属的（比如 `Import-Module` 某些 Windows 模块）。

**第 4 步：重装个人模块**

```powershell
Set-PSRepository -Name PSGallery -InstallationPolicy Trusted
Install-Module -Name PSReadLine -Scope CurrentUser -Force
```

`-Scope CurrentUser` 很关键：装到用户目录，不需要管理员，也不会污染系统。

**第 5 步：把默认终端切到 7**

Windows Terminal → 设置 → 启动 → 默认配置文件 → PowerShell 7。  
VS Code：`Ctrl + Shift + P` → "Terminal: Select Default Profile" → PowerShell 7。

**第 6 步：逐个迁移脚本**

对每个常用脚本：

```powershell
pwsh -NoProfile -File .\script.ps1
```

`-NoProfile` 能排除 profile 干扰，快速定位是脚本问题还是环境问题。跑不通就看报错：

| 报错                             | 含义                         | 处理                                    |
| -------------------------------- | ---------------------------- | --------------------------------------- |
| `The term 'X' is not recognized` | 模块/命令在 7 里不可用       | 装 7 版模块，或用 `Import-WinModule`    |
| 语法错误在 `&&` / `??`           | 用了 7 的语法，但用 5.1 跑的 | 确认调用方是 `pwsh`                     |
| 中文乱码                         | 文件编码 / 输出编码          | 存 UTF-8 BOM（给 5.1）或统一 UTF-8（7） |
| `Cannot convert ...`             | .NET 类型行为差异            | 看具体类型，通常加显式转换 `[string]`   |

**第 7 步：保留 5.1 的用途**

不需要删 5.1（也删不掉，它是系统组件）。保留它专门处理：

- `Get-WindowsOptionalFeature` / `DISM` / 组策略相关；
- 某些只支持 .NET Framework 的企业模块；
- 老软件的安装脚本。

写个包装，省得记：

```powershell
function Invoke-WinPS {
    param([Parameter(Mandatory)][string]$Command)
    powershell.exe -NoProfile -Command $Command
}
```
