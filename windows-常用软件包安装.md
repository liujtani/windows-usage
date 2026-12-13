# Windows 常用软件包安装

> 目标：一台新机器，**半小时内**把常用软件装齐，并且下次换机器能原样复原。  
> 依赖：`winget`（Win10 1809+ / Win11 自带）。原理和命令细节见 `winget-介绍和使用.md`。

## 0. 三条原则

1. **能用包管理器就用包管理器**。不是为了炫技，而是：来源可追溯、卸载干净、能导出清单。
2. **一个软件只装一次**。同时装"官网版 + Store 版 + winget 版"是升级冲突的头号来源。
3. **警惕静默安装**。`winget install` 默认静默，安装器里那些"顺便装个浏览器"的勾选会被自动接受。装完检查一遍。

---

## 1. 确认 winget 可用

```powershell
winget --version
```

预期输出形如 `v1.11.x`。

报"无法将 winget 项识别为 cmdlet"时：

```powershell
# 以管理员身份运行
Add-AppxPackage -Register "C:\Program Files\WindowsApps\Microsoft.DesktopAppInstaller_*_x64__8wekyb3d8bbwe\AppxManifest.xml" -DisableDevelopmentMode
```

还不行就在 Microsoft Store 里搜"应用安装程序"（App Installer）更新一次。极老的系统先装 [App Installer](https://aka.ms/getwinget)。

---

## 2. 方案 A：一键批量安装（推荐）

### 2.1 准备清单文件

新建 `packages.json`（放在 `~/dotfiles/` 下最方便）：

```json
{
  "$schema": "https://aka.ms/winget-packages.schema.2.0.json",
  "CreationDate": "2026-12-13T00:00:00.000-00:00",
  "Sources": [
    {
      "Packages": [
        { "PackageIdentifier": "Microsoft.WindowsTerminal" },
        { "PackageIdentifier": "Microsoft.PowerShell" },
        { "PackageIdentifier": "Microsoft.PowerToys" },
        { "PackageIdentifier": "Microsoft.WSL" },
        { "PackageIdentifier": "7zip.7zip" },
        { "PackageIdentifier": "Git.Git" },
        { "PackageIdentifier": "Google.Chrome" },
        { "PackageIdentifier": "Microsoft.VisualStudioCode" },
        { "PackageIdentifier": "OpenJS.NodeJS.LTS" },
        { "PackageIdentifier": "pnpm.pnpm" },
        { "PackageIdentifier": "JanDeDobbeleer.OhMyPosh" },
        { "PackageIdentifier": "ajeetdsouza.zoxide" },
        { "PackageIdentifier": "voidtools.Everything" },
        { "PackageIdentifier": "liule.Snipaste" },
        { "PackageIdentifier": "Pylogmon.pot" },
        { "PackageIdentifier": "SumatraPDF.SumatraPDF" },
        { "PackageIdentifier": "IrfanSkiljan.IrfanView" },
        { "PackageIdentifier": "LocalSend.LocalSend" },
        { "PackageIdentifier": "CrystalDewWorld.CrystalDiskInfo" },
        { "PackageIdentifier": "VideoLAN.VLC" },
        { "PackageIdentifier": "Netease.CloudMusic" },
        { "PackageIdentifier": "Tencent.WeChat.Universal" }
      ],
      "SourceDetails": {
        "Argument": "https://cdn.winget.microsoft.com/cache",
        "Identifier": "Microsoft.Winget.Source_8wekyb3d8bbwe",
        "Name": "winget",
        "Type": "Microsoft.PreIndexed.Package"
      }
    }
  ],
  "WinGetVersion": "1.11.430"
}
```

> 这个格式就是 `winget export` 的输出格式，手写完全合法。`WinGetVersion` 随便写个版本号即可，导入时不校验。

### 2.2 执行

```powershell
winget import -i .\packages.json --accept-package-agreements --accept-source-agreements
```

参数说明：

| 参数 | 作用 |
| --- | --- |
| `-i` / `--import-file` | 指定清单 |
| `--accept-package-agreements` | 自动同意包许可协议（不填会卡在交互） |
| `--accept-source-agreements` | 自动同意源协议 |
| `--ignore-unavailable` | 某个包下架时跳过，不中断整批 |
| `--ignore-versions` | 忽略清单里锁定的版本号 |
| `--no-upgrade` | 已装的不升级 |

批量装时建议加 `--ignore-unavailable`，否则一个包不存在整批就停了。

### 2.3 装完核对

```powershell
winget list --upgrade-available
```

### 2.4 换机器时反向操作

```powershell
winget export -o "$HOME\dotfiles\packages.json" --include-versions
```

`--include-versions` 会锁定版本号（想锁定环境就加，想永远装最新就别加）。  
注意：**导出只包含 winget 源能识别的包**，Store 独占应用（如某些游戏）、手动装的应用不会出现在里面。

---

## 3. 方案 B：逐类安装 + 说明

下面按用途分类。每条都给"装完之后还必须做什么"，这才是真正花时间的部分。

### 3.1 系统与终端基础

```powershell
winget install --id Microsoft.WindowsTerminal -e --source winget
winget install --id Microsoft.PowerShell -e --source winget
winget install --id Microsoft.PowerToys -e --source winget
winget install --id 7zip.7zip -e --source winget
```

| 软件 | 装完必做 |
| --- | --- |
| Windows Terminal | 设默认配置文件为 PowerShell 7、设字体见下 |
| PowerShell 7 | 配 `$PROFILE`（见 `powershell-介绍和使用.md`） |
| PowerToys | 开键盘管理器做 CapsLock→Ctrl；开"始终置顶"、"窗口布局" |
| 7-Zip | 关联 `.7z`；在 7-Zip 设置里把"关联"全选 |

### 3.2 开发工具链

```powershell
winget install --id Git.Git -e --source winget
winget install --id Microsoft.VisualStudioCode -e --source winget
winget install --id OpenJS.NodeJS.LTS -e --source winget
winget install --id pnpm.pnpm -e --source winget
winget install --id Python.Python.3.12 -e --source winget
```

装完：

```bash
git --version
node -v
pnpm -v
python --version
```

**VS Code** 第一件事是打开设置同步（账号登录，插件自动跟随），再装 Remote-WSL 扩展。

**Node 版本切换**：不要用 `nvm-windows` 和 `volta` 混用。选一个：

```powershell
winget install --id Volta.Volta -e --source winget
volta install node@lts
```

或者干脆在 WSL 里用 `fnm`/`nvm`（见 `wsl-介绍和使用.md`），Windows 侧只留一个 LTS 给 GUI 工具用。

### 3.3 浏览器与通讯

```powershell
winget install --id Google.Chrome -e --source winget
winget install --id Mozilla.Firefox -e --source winget
winget install --id Tencent.WeChat.Universal -e --source winget
```

浏览器登录账号即同步书签/插件。**别装"Chrome 增强插件全家桶"**，它们多数在偷数据。

### 3.4 效率小工具

```powershell
winget install --id voidtools.Everything -e --source winget      # 秒级文件名搜索
winget install --id liule.Snipaste -e --source winget            # 截图 + 贴图
winget install --id Pylogmon.pot -e --source winget              # 划词翻译
winget install --id LocalSend.LocalSend -e --source winget       # 局域网传文件
```

| 软件 | 说明 |
| --- | --- |
| Everything | 建 NTFS 索引，搜文件名是"输入即出结果"。搜**内容**要用 `rg`（见下） |
| Snipaste | `F1` 截图、`F3` 贴图到屏幕。写文档/对代码时极有用 |
| pot | 选中文字按快捷键翻译，比网页翻译省事 |
| LocalSend | 手机 ↔ 电脑传文件，同 Wi-Fi 即可，不经过服务器 |

### 3.5 阅读与影音

```powershell
winget install --id SumatraPDF.SumatraPDF -e --source winget
winget install --id IrfanSkiljan.IrfanView -e --source winget
winget install --id VideoLAN.VLC -e --source winget
```

SumatraPDF 打开 PDF 是"瞬间"，Edge 要等两秒。看技术文档差别巨大。

### 3.6 磁盘健康

```powershell
winget install --id CrystalDewWorld.CrystalDiskInfo -e --source winget
```

看 SSD 的 SMART 状态和通电时间。二手本/长期运行的机器建议装。

### 3.7 命令行增强（可选但值得）

```powershell
winget install --id JanDeDobbeleer.OhMyPosh -e --source winget
winget install --id ajeetdsouza.zoxide -e --source winget
winget install --id BurntSushi.ripgrep.MSVC -e --source winget
winget install --id junegunn.fzf -e --source winget
```

| 工具 | 作用 |
| --- | --- |
| oh-my-posh | 提示符（显示 git 分支、耗时、退出码） |
| zoxide | `z 关键词` 直接跳到常去的目录，替代反复 `cd` |
| ripgrep (`rg`) | 秒级全文搜索，比 `Select-String` 快一个量级 |
| fzf | 模糊选择：`Ctrl+T` 找文件、`Ctrl+R` 搜历史命令 |

配置方法见 `powershell-介绍和使用.md` 的 profile 章节。

---

## 4. 字体（必须手动，别指望 winget）

终端图标、编程连字都靠字体文件。**装在 Windows 侧**，装在 WSL 里无效。

| 字体 | 获取 | 用途 |
| --- | --- | --- |
| Cascadia Code | [GitHub microsoft/cascadia-code](https://github.com/microsoft/cascadia-code/releases) | 微软官方，Windows Terminal 默认字体升级版 |
| Meslo Nerd Font | [nerd-fonts releases](https://github.com/ryanoasis/nerd-fonts/releases) | oh-my-posh 官方推荐 |
| Maple Mono NF | [GitHub subframe7536/maple-font](https://github.com/subframe7536/maple-font/releases) | 中文友好 + 连字 |
| Sarasa Mono SC | [GitHub be5invis/Sarasa-Gothic](https://github.com/be5invis/Sarasa-Gothic/releases) | 中英文等宽对齐最好 |

安装：解压 → 全选 `.ttf`/`.otf` → 右键 → **为所有用户安装**。

oh-my-posh 也能代劳：

```powershell
oh-my-posh font install meslo
```

装完在 Windows Terminal → 设置 → 外观 → 字体里选，**注意选带 `Nerd Font` 字样的那个名字**（例如 `MesloLGM Nerd Font Mono`）。选错了图标会显示成方框。

---

## 5. 那些"没有 winget 源"的软件

| 软件 | 为什么特殊 | 建议 |
| --- | --- | --- |
| 各类输入法（搜狗/QQ） | 官网 exe，无可靠源 | 可不装，用微软拼音 |
| 驱动（显卡/芯片组） | 各厂商 | 官网按型号下 |
| 企业 VPN | 内部软件 | 找 IT |
| 绿色/便携软件 | 免安装 | 放 `~/apps/`，自建快捷方式；或用 scoop |
| 大型 IDE（JetBrains） | 有 winget 包但更新频繁 | `winget install JetBrains.Toolbox`，用它管理 |

**便携软件的管理思路**：`C:\Users\你\apps\<软件名>\`，每个目录里放版本号子目录，外面放一个 `.cmd` 启动脚本。这样升级 = 换目录，回滚 = 切回去。

---

## 6. scoop：什么时候需要它

winget 装的是"系统级应用"，scoop 装的是"便携命令行工具"，不需要管理员权限，全部落在 `~/scoop`。

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned -Force
irm get.scoop.sh | iex
scoop install ripgrep fd bat jq yq
```

适用：`fd`、`bat`、`jq`、`yq`、`delta` 这类小工具，`winget` 里要么没有、要么 ID 很奇怪。

不适用：需要注册服务、驱动、右键菜单集成的软件。

**不要三个包管理器管同一批软件**。建议分工：

- `winget`：GUI 应用、系统组件
- `scoop`：命令行小工具（可选）
- 手动：驱动、企业内部软件

---

## 7. 安装顺序建议

顺序有讲究，因为后面依赖前面的：

```
1. winget 自身更新（Store → 应用安装程序）
2. 7-Zip（后面解压安装包要用）
3. 浏览器 + 输入法/字体（下载大文件、看文档）
4. Windows Terminal + PowerShell 7（之后的命令行工作都在这里做）
5. Git（clone dotfiles 仓库）
6. dotfiles 还原 → 得到 $PROFILE 和各软件配置
7. 开发工具链（Node/Python/VS Code）
8. WSL（见 wsl-介绍和使用.md）
9. 效率小工具（Everything/Snipaste）
```

---

## 8. 常见坑

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 装完发现装了两份 | 以前手动装过 + winget 又装 | `winget list` 看重复项，卸掉一个 |
| `winget install` 秒退，什么都没装 | 需要交互（许可/路径选择） | 加 `--interactive`，或看返回码 |
| 装到一半报 0x80073D02 | 有进程占用该包 | 关掉相关程序/重启后重试 |
| Store 应用搜索不到 | 源是 winget，不含 Store | 加 `--source msstore` |
| 包 ID 找不到 | 源里 ID 变了 | `winget search 关键词` 核对，别信教程里的旧 ID |
| 装完命令行找不到命令 | 没进 PATH | 重开终端；仍不行就手动加 PATH |
| 静默安装塞了垃圾 | 安装器捆绑 | 卸载重装，改 `--interactive` 手动取消勾选 |
| 升级后软件坏了 | 自动升到大版本 | `winget pin add --id X --version 旧版本` |
| 字体装了不显示 | 只装到了当前用户 | 改用"为所有用户安装"，重启终端 |

---

## 9. 收尾清单

- [ ] `winget --version` 正常
- [ ] `winget import` 批量装完，`winget list` 无重复项
- [ ] 所有命令行工具在新终端里能跑（`git`/`node`/`pnpm`/`rg`）
- [ ] 字体已装，Windows Terminal 已选 Nerd Font
- [ ] `winget export` 输出已提交到 dotfiles 仓库
- [ ] 检查有没有被静默装上奇怪的东西（`winget list` 按安装时间排序看一眼）
