# winget 介绍和使用

## 1. winget 是什么

`winget` 是微软官方的 Windows 命令行包管理器（Windows Package Manager）。它随 **应用安装程序（App Installer）** 一起分发，Win10 1809 之后可以在 Microsoft Store 里更新。

它解决的问题很朴素：

> 装软件不用再"打开浏览器 → 搜官网 → 分辨哪个是广告 → 下载 → 下一步下一步 → 取消捆绑勾选"。

一条命令：

```powershell
winget install --id 7zip.7zip -e
```

### 1.1 它装的是什么

winget 本身**不托管安装包**。它维护的是一份**清单仓库（manifest）**，清单里写着：

- 软件 ID、名称、版本
- 安装包下载地址（通常是厂商官网/CDN）
- 安装包 SHA256（用于校验）
- 静默安装参数
- 支持的范围（user/machine）

装的时候，winget 下载厂商的安装包 → **校验哈希** → 用清单里的静默参数调用安装器。

所以：

- ✅ 来源是厂商，不是"某个网盘"；
- ✅ 哈希校验能防止下载被篡改；
- ❌ 但**清单是社区维护的**，微软做 CI 校验（格式、URL 可达、哈希匹配），**不做安全审计**。清单里写的静默参数如果让安装器顺带装了别的东西，winget 也照装。

这就是为什么"装完检查一遍"是必要的。

### 1.2 和 Microsoft Store、控制面板的关系

| 入口 | 管理什么 | 数据来源 |
| --- | --- | --- |
| Microsoft Store | MSIX/APPX 打包的应用 | msstore 源 |
| 控制面板 / 设置 | 传统 exe/msi 应用 | 注册表卸载项 |
| winget | 以上**两者都能管** | `winget` + `msstore` 两个源 |

`winget list` 能把 Store 应用、传统应用、绿色软件（部分）都列出来，这是它比控制面板好用的地方。

---

## 2. 两个源

```powershell
winget source list
```

典型输出：

```
Name    Argument
---------------------------------------------------
msstore https://storeedgefd.dsx.mp.microsoft.com/v9.0
winget  https://cdn.winget.microsoft.com/cache
```

| 源 | 内容 | 特点 |
| --- | --- | --- |
| `winget` | 社区清单仓库（GitHub: microsoft/winget-pkgs） | 包多，更新快，传统 exe/msi 为主 |
| `msstore` | Microsoft Store 目录 | 只有 Store 上架的应用，需 Store 协议 |

**默认优先用 `winget` 源**。两个源可能有同名软件的不同版本，混装会出现"装了两份"。

```powershell
# 刷新源（清单是缓存的，搜不到新软件时先做这个）
winget source update

# 重置源（缓存损坏时）
winget source reset --force
```

---

## 3. 核心命令

先记住一个规律：**winget 的每个子命令都接受 `--id` 精确匹配**，这比按名字模糊匹配可靠得多。

### 3.1 搜索

```powershell
winget search vscode
winget search "visual studio code"
winget search --id Microsoft.VisualStudioCode
winget search --name "7-Zip"
winget search --tag editor            # 按标签
winget search --moniker vscode        # 按别名
```

输出的 `Id` 列才是你要的东西。`Source` 列告诉你它来自哪个源。

```powershell
# 看某个包的详情：版本、安装器类型、支持范围、哈希
winget show --id Microsoft.VisualStudioCode
```

### 3.2 安装

```powershell
# 最稳的写法：ID + 精确匹配
winget install --id Git.Git -e --source winget

# 允许交互（会弹出安装器界面，可以手动取消捆绑勾选）
winget install --id Tencent.WeChat.Universal -e --interactive

# 指定范围
winget install --id 7zip.7zip -e --scope machine   # 装到 Program Files，需要管理员
winget install --id 7zip.7zip -e --scope user      # 装到用户目录，不需要管理员

# 指定版本
winget install --id NodeJS.NodeJS --version 20.11.0 -e

# 指定安装目录（只有部分安装器支持，MSI 通常可以）
winget install --id Some.App --location "D:\Apps\SomeApp"
```

参数解释：

| 参数 | 含义 | 什么时候用 |
| --- | --- | --- |
| `-e` / `--exact` | ID 必须完全相等 | **总是加**。否则 `Git` 可能匹配到 `GitHubDesktop` |
| `-s` / `--source` | 限定源 | 同名包冲突时 |
| `--scope` | `user` / `machine` | 想免管理员用 user；想全局可用用 machine |
| `--silent` | 强制静默 | 默认多数包已静默，极少需要 |
| `--interactive` | 强制交互 | 需要选安装路径、要取消捆绑时 |
| `--accept-package-agreements` | 自动同意许可 | 脚本里必加，否则会卡住 |
| `--accept-source-agreements` | 自动同意源协议 | 首次用 `msstore` 源时必加 |
| `--force` | 已安装也重装 | 修复损坏的安装 |
| `--no-upgrade` | 已装则跳过 | 批量脚本里避免"降级/升级" |
| `--disable-interactivity` | 禁止一切交互 | CI 里用 |

**`--scope` 的坑**：不是所有包都同时提供 user 和 machine 两种安装器。指定了不支持的范围会报 "No applicable installer"。这时去掉 `--scope`，让它自己选。

### 3.3 查看已安装

```powershell
winget list                      # 全部
winget list git                  # 按名字过滤
winget list --upgrade-available  # 只列可升级的
winget list --source msstore     # 只看 Store 应用
```

### 3.4 升级

```powershell
winget upgrade                    # 列出可升级的（不执行）
winget upgrade --id Git.Git       # 升级单个
winget upgrade --all              # 全部升级
winget upgrade --all --include-unknown   # 连"版本号读不出来"的也升
winget upgrade --all --include-pinned    # 连被 pin 住的也升
```

`winget upgrade` 不带参数时列出的表格里，`Version` 是已装版本、`Available` 是可用版本。

**建议**：`--all` 谨慎用。一次升 30 个包，坏了不知道是哪个的锅。日常用 `winget upgrade` 看列表，挑着升。

### 3.5 卸载

```powershell
winget uninstall --id Git.Git -e
winget uninstall "WeChat"          # 模糊匹配
winget uninstall --id X --purge    # 连应用数据一起删（主要对 MSIX 有效）
```

卸载走的是软件自己的卸载器。如果安装器本身没写卸载逻辑，winget 只能调控制面板里那个卸载项。

### 3.6 导出 / 导入（换机器神器）

```powershell
# 导出（只导出 winget 源能识别的包）
winget export -o "$HOME\dotfiles\packages.json" --include-versions

# 导入
winget import -i "$HOME\dotfiles\packages.json" --accept-package-agreements --accept-source-agreements --ignore-unavailable
```

导出的 JSON 可以直接手改（增删包、改版本），格式见 `windows-常用软件包安装.md`。

`--include-versions` 的取舍：

- 加了：环境可复现，但旧版本可能已从源里下架 → 导入失败；
- 不加：总装最新，但"昨天还好好的今天编不过"。

建议：**开发机不加版本号，生产/实验环境加**。

### 3.7 锁定版本（pin）

```powershell
winget pin add --id Microsoft.VisualStudioCode --version 1.85.2 --blocking
winget pin list
winget pin remove --id Microsoft.VisualStudioCode
```

`--blocking` 表示连 `winget upgrade --all` 都跳过它。适合"这个版本能跑，别动"的场景。

### 3.8 其他

```powershell
winget --info          # 版本、日志路径、配置路径
winget settings         # 用编辑器打开 settings.json
winget hash .\setup.exe # 算安装包哈希（写 manifest 用）
winget validate .\manifest.yaml  # 校验清单
```

---

## 4. 配置：settings.json

`winget settings` 会调用系统的 JSON 编辑器（装了 VS Code 就是它）打开：

```
%LOCALAPPDATA%\Packages\Microsoft.DesktopAppInstaller_8wekyb3d8bbwe\LocalState\settings.json
```

常用配置：

```json
{
  "$schema": "https://aka.ms/winget-settings.schema.json",

  "installBehavior": {
    "preferences": {
      "scope": "machine"
    }
  },

  "telemetry": {
    "disable": true
  },

  "network": {
    "downloader": "do"
  }
}
```

| 配置 | 作用 |
| --- | --- |
| `installBehavior.preferences.scope` | 默认安装范围。设 `machine` 后不用每次写 `--scope` |
| `installBehavior.preferences.locale` | 优先语言 |
| `telemetry.disable` | 关遥测 |
| `network.downloader` | `default` / `wininet` / `do`。代理有问题时切换试试 |
| `experimentalFeatures` | 实验特性开关 |

**关于默认 `scope`**：设成 `machine` 更符合"装一次全局可用"的直觉，但每次安装都会弹 UAC。设成 `user` 则相反。老笔记里选的是 `machine`。

---

## 5. 代理与网络

winget **默认走系统代理（WinINET）**，不需要额外配置。如果你的代理软件已经设了系统代理，winget 就能用。

出问题时的排查顺序：

```powershell
# 1. 系统代理
netsh winhttp show proxy

# 2. winget 自己的网络设置
winget settings   # 看 network.downloader

# 3. 源本身是否可达
winget source update
```

如果代理是 SOCKS5 且系统代理设的是 PAC，winget 可能不认。改用全局模式（TUN/系统代理）即可。

---

## 6. 与 scoop、chocolatey 的对比

| | winget | scoop | chocolatey |
| --- | --- | --- | --- |
| 官方性 | 微软官方 | 社区 | 社区（商业版付费） |
| 默认源规模 | 大（1 万+） | 中 | 大 |
| 权限 | 多数需要管理员（machine 范围） | 完全不需要 | 需要管理员 |
| 安装位置 | Program Files / 用户目录 | `~/scoop` 下，便携 | `C:\ProgramData\chocolatey` |
| 适合 | GUI 应用、系统组件 | 命令行小工具 | 企业批量部署 |
| 依赖处理 | 基本不管 | 有 | 有 |

**实践建议**：只用 winget + 手动。三个包管理器并存，同一个软件被装三份，升级时互相踩，排查成本远大于收益。

如果你的工作是"大量命令行工具"，可以加 scoop，但**明确分工**：winget 管 GUI，scoop 管 CLI。

---

## 7. 安全注意事项

1. **优先用官方 ID**。`winget search` 结果里如果有多个同名包，看 `Id` 是否是厂商域名的倒写（`Microsoft.*`、`Google.*`）。
2. **安装前 `winget show` 一眼**。看 `Publisher`、`Installer Url` 是不是官方域名。
3. **警惕静默安装捆绑**。静默模式下安装器的"推荐安装 XXX"会被自动同意。
4. **不要用 `--force` 掩盖错误**。它跳过的是"已安装"检查，不是安装失败。
5. **别拿 winget 装来源可疑的"破解版"**。清单是社区提交的，有人会提交带后门的包，哈希只保证"你下到的和清单里写的一致"。

---

## 8. 故障排查表

| 返回码 / 现象 | 含义 | 处理 |
| --- | --- | --- |
| `0x8A15000F` | 找不到匹配的清单 | 检查 ID 拼写；`winget source update`；换关键字搜 |
| `0x8A15002B` | 包已安装（或无可升级版本） | 加 `--force` 强制重装；或先 uninstall |
| `0x8A150011` | 安装程序执行失败 | 看日志 `%LOCALAPPDATA%\Packages\Microsoft.DesktopAppInstaller_8wekyb3d8bbwe\LocalState\DiagOutputDir` |
| `0x80073D02` | MSIX 包被占用 | 关掉相关程序，或重启 |
| `0x80073CF3` | MSIX 依赖缺失 | 装 VCLibs / .NET 运行时 |
| 一直卡在"正在安装" | 安装器在等交互 | 加 `--interactive` 手动点 |
| 搜不到某个软件 | 源缓存旧 / 不在源里 | `winget source update`；或去官网下载 |
| 装完找不到命令 | PATH 未刷新 | 重开终端；检查 `$env:PATH` |
| 下载极慢 | 走 CDN，代理未覆盖 | 开系统代理；改 `network.downloader` |
| `winget` 命令不存在 | App Installer 太旧/损坏 | Store 更新"应用安装程序" |

日志目录是排查的第一现场，**每次失败都去那里看实际调用命令和安装器输出**。

---

## 9. 进阶：声明式配置

winget 支持用 YAML 描述"一台机器应该是什么样"，由 DSC（Desired State Configuration）执行：

```yaml
# configuration.dsc.yaml
$schema: https://raw.githubusercontent.com/PowerShell/DSC/main/schemas/2023/08/config/document.json
resources:
  - type: Microsoft.Windows/WindowsPowerShell
    name: Install tools
    properties:
      resources:
        - type: PSDesiredStateConfiguration/WindowsFeature
          properties:
            Name: Microsoft-Windows-Subsystem-Linux
```

```powershell
winget configure .\configuration.dsc.yaml
```

这套东西对个人用户**收益不大**，配置写起来比 `import` 麻烦。它的价值在企业：一次性定义开发机镜像。知道有这个能力即可，不用现在学。

---

## 10. 一页速查

```powershell
# 查
winget search <关键字>
winget show --id <ID>
winget list --upgrade-available

# 装
winget install --id <ID> -e --source winget

# 升
winget upgrade --id <ID>
winget upgrade --all

# 卸
winget uninstall --id <ID> -e

# 备份 / 还原
winget export -o packages.json --include-versions
winget import -i packages.json --accept-package-agreements --accept-source-agreements

# 维护
winget source update
winget --info
```
