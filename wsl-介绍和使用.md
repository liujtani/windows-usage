# WSL 介绍和使用

> WSL = Windows Subsystem for Linux。它让你在 Windows 里直接跑一个真正的 Linux，不用虚拟机软件、不用双系统。  
> 本文覆盖：它是什么、装怎么装、日常怎么用、文件/网络怎么互通、怎么调资源、怎么备份、常见坑。

## 1. 先搞清楚它是什么

### 1.1 WSL2 的架构（一句话版）

**WSL2 是一个由 Windows 托管的、超轻量的 Linux 虚拟机。**

- 有一个真正的 Linux 内核（微软编译的，跑在 Hyper-V 的轻量虚拟化层里）；
- 启动只要 1–2 秒，内存按需增长，不常驻；
- 和 Windows 的边界处理得很好：能直接跑 Windows 的 `.exe`，Windows 也能直接访问 Linux 文件。

### 1.2 WSL1 和 WSL2

| | WSL1 | WSL2 |
| --- | --- | --- |
| 实现 | 系统调用翻译层（把 Linux 调用翻译成 Windows 调用） | 真 Linux 内核 + 轻量 VM |
| 兼容性 | 部分系统调用不支持（Docker、`iptables` 等） | 几乎 100% |
| 文件性能（Linux 侧） | 快 | 快 |
| 文件性能（跨 `/mnt/c`） | 快 | **慢**（跨 VM 边界） |
| 内存占用 | 低 | 有 VM 开销（可限制） |
| 网络 | 与 Windows 共享 | 独立虚拟网卡（NAT） |

**结论：一律用 WSL2。** WSL1 只在极特殊场景（需要极低内存 + 频繁访问 Windows 文件）才考虑。

### 1.3 它不是什么

- 不是"Linux 模拟器"（不是 Cygwin/Wine 那种翻译层）；
- 不是完整的桌面 Linux（默认没有图形界面，但 WSLg 支持跑单个 GUI 程序）；
- 不是"和 Windows 隔离的安全沙箱"——Linux 里的进程能调 Windows 的 `explorer.exe`，反过来也能读写你的用户目录。**别在里面跑不明来源的脚本。**

---

## 2. 安装

### 2.1 前置条件

1. **BIOS 里开启 CPU 虚拟化**（Intel VT-x / AMD SVM）。
   检查：**任务管理器 → 性能 → CPU**，右下角应显示"虚拟化：已启用"。
   没开的话，`wsl` 命令会缺失一堆选项（比如没有 `--set-version`），装上也用不了。

2. Windows 10 2004+ 或 Windows 11。老系统要手动启用两个功能：

```powershell
# 管理员 PowerShell
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
# 重启
```

### 2.2 一条命令装完

```powershell
# 管理员 PowerShell
wsl --install
```

这会：启用所需组件 → 装 WSL 内核 → 装默认发行版（Ubuntu）→ 设为 WSL2 → 提示你创建 Linux 用户名和密码。

### 2.3 常用安装变体

```powershell
wsl --list --online          # 看有哪些发行版（别名 -l -o）
wsl --install -d Ubuntu-24.04
wsl --install -d Debian
wsl --install -d kali-linux

wsl --set-default-version 2  # 以后新装的默认用 WSL2
wsl --update                 # 更新 WSL 本身
wsl --version                # 看 WSL 版本（有输出说明是新版 Store 版 WSL）
wsl --status                 # 默认发行版、默认版本、内核版本
```

> `wsl --version` 报"无效参数"说明你用的是 Windows 内置的老版 WSL，去 `winget install --id Microsoft.WSL` 或 Store 装新版。新版 WSL 是独立应用，更新节奏和 Windows 解耦。

### 2.4 装完的第一次设置

进入 Ubuntu 后：

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y build-essential curl wget git unzip
```

`build-essential` 是编译类工具的基础包（gcc、make 等）。**不要**在 WSL 里装一堆服务器组件（nginx、mysql 之类）当生产环境用，它是开发环境。

---

## 3. 日常命令（在 Windows 侧执行）

| 命令 | 作用 |
| --- | --- |
| `wsl` | 进入默认发行版 |
| `wsl -d Ubuntu-24.04` | 进入指定发行版 |
| `wsl -u root` | 以 root 进入（改配置时用） |
| `wsl --cd ~` | 进入并切到指定目录（`--cd /home/x/code`） |
| `wsl -e ls -la` | 不进入 shell，直接执行一条命令 |
| `wsl --list --verbose` | 列出所有发行版、状态、WSL 版本 |
| `wsl --set-default Ubuntu-24.04` | 设默认发行版 |
| `wsl --terminate Ubuntu-24.04` | 强制关闭某个发行版（相当于关机） |
| `wsl --shutdown` | 关闭全部 WSL 实例（改配置后必须执行） |
| `wsl --unregister Ubuntu-24.04` | **删除**发行版及其数据（不可恢复！） |
| `wsl --export Ubuntu-24.04 D:\backup\u.tar` | 导出为 tar |
| `wsl --import Ubuntu2 D:\WSL\Ubuntu2 D:\backup\u.tar --version 2` | 从 tar 导入 |
| `wsl --update` | 更新 WSL |
| `wsl --status` | 状态总览 |

`wsl --list --verbose` 的输出长这样：

```
  NAME            STATE           VERSION
* Ubuntu-24.04    Running         2
  Debian          Stopped         2
```

`*` 是默认发行版。

---

## 4. 文件系统：两边怎么互访

### 4.1 Windows → Linux

两种方式：

**(1) 资源管理器路径**

```
\\wsl$\Ubuntu-24.04\home\你的用户名
\\wsl.localhost\Ubuntu-24.04\home\你的用户名
```

在资源管理器地址栏直接粘 `\\wsl$` 就能看到所有发行版。

**(2) 在 Linux 目录里打开资源管理器**

```bash
explorer.exe .
```

（注意 `.`，表示当前目录。WSL 会自动把路径转成 Windows 路径。）

### 4.2 Linux → Windows

Windows 的盘挂在 `/mnt/` 下：

```
/mnt/c/Users/你/Desktop
/mnt/d/
```

`/mnt/c` 就是 `C:\`。没有盘符概念，这是理解 Linux 的第一个坎（详见 `基于wsl初步了解linux.md`）。

路径转换工具：

```bash
wslpath 'C:\Users\me\code'    # → /mnt/c/Users/me/code
wslpath -w /home/me/code      # → C:\Users\me\code（WSL 里的路径给 Windows 程序用）
```

### 4.3 性能：这条最重要

**跨文件系统的访问慢 10–50 倍。** 原因：WSL2 访问 `/mnt/c` 要经过 9P 协议跨 VM 边界，每个文件操作都是一次网络往返。

具体表现：

- `git status` 在 `/mnt/c/project` 下要 10 秒，在 `~/project` 下要 0.1 秒；
- `npm install` 在 `/mnt/c` 下能跑 5 分钟；
- VS Code 打开 `/mnt/c` 的项目，搜索卡到不能用。

**规则**：

> 代码放 Linux 侧（`~/code/`），用 Linux 的工具链。
> 需要在 Windows 用的文件（文档、下载）放 `/mnt/c`。

如果你必须把代码放 Windows（比如公司要求），那就用 WSL1，或者接受慢。

### 4.4 权限：`/mnt/c` 下的文件全是 777

Windows 没有 POSIX 权限位，WSL 默认给 `/mnt/c` 下所有文件 `777`（所有人可读写执行）。后果：

- `git` 会认为文件权限全变了，产生一堆 `mode change` 的 diff；
- `ssh` 会拒绝使用权限过宽的私钥（"bad permissions"）。

修法一：让 git 忽略权限变化

```bash
git config --global core.fileMode false
```

修法二：给 `/mnt/c` 开 metadata（把权限存进 NTFS 的扩展属性）

`/etc/wsl.conf`：

```ini
[automount]
enabled = true
options = "metadata,umask=22,fmask=11"
```

然后 `wsl --shutdown` 重启。开了之后 `chmod` 会真正生效。

**SSH 私钥**：不要放 `/mnt/c`，复制到 `~/.ssh/` 并 `chmod 600`。

---

## 5. 配置：`/etc/wsl.conf` 与 `.wslconfig`

两个文件，别搞混：

| 文件 | 位置 | 管什么 | 作用范围 |
| --- | --- | --- | --- |
| `wsl.conf` | Linux 内 `/etc/wsl.conf` | 某个发行版内部的行为 | 单个发行版 |
| `.wslconfig` | Windows 的 `C:\Users\你\.wslconfig` | VM 的资源、网络、内核 | **所有**发行版 |

两个文件改完都要 `wsl --shutdown` 才生效。

### 5.1 `/etc/wsl.conf` 常用配置

```ini
[automount]
enabled = true
root = /mnt/
options = "metadata,umask=22,fmask=11"

[user]
default = yourname          # 默认登录用户，别老用 root

[boot]
systemd = true              # 启用 systemd（见下）

[interop]
enabled = true
appendWindowsPath = true    # 让 Linux 里能直接跑 notepad.exe 等
```

用 `sudo tee` 写（别用 `echo >`，权限不够）：

```bash
sudo tee /etc/wsl.conf >/dev/null <<'EOF'
[user]
default = yourname
[boot]
systemd = true
[automount]
options = "metadata,umask=22,fmask=11"
EOF

# 回 Windows 侧执行
wsl --shutdown
```

### 5.2 systemd

新版 WSL 支持 systemd（Linux 的服务管理器）。开了之后 `systemctl`、`journalctl`、`snap` 才能正常工作。

```bash
# 确认是否启用
ps -p 1 -o comm=
# 输出 systemd 就是启用了
```

不开的话 `systemctl status` 会报 "System has not been booted with systemd"。

### 5.3 `.wslconfig`：限制资源

Windows 用户目录下新建 `C:\Users\你\.wslconfig`：

```ini
[wsl2]
# 内存上限。WSL2 默认最多用到物理内存的 50%（Win11）或 80%（Win10）
memory=8GB

# CPU 核数
processors=4

# 交换分区
swap=2GB
swapFile=D:\\WSL\\swap.vhdx

# 空闲内存归还给 Windows（新版 WSL 支持）
autoMemoryReclaim=gradual

# 稀疏磁盘：删除文件后自动收缩 vhdx（新版支持）
sparseVhd=true
```

网络相关（Windows 11 22H2+）：

```ini
[wsl2]
networkingMode=mirrored     # 镜像模式：WSL 直接用 Windows 的网络栈
dnsTunneling=true           # DNS 走 Windows 解析器，VPN 友好
autoProxy=true              # 自动继承 Windows 的 HTTP 代理
firewall=true               # 应用 Hyper-V 防火墙规则
```

> 老版本 WSL 需要把这些写在 `[experimental]` 段里，并且先 `wsl --update`。新版已转正到 `[wsl2]`。写错段名不会报错，只是**静默不生效**——这是最容易白折腾半小时的坑。

`memory` 设多少：**物理内存的一半**起步。设太大会让 Windows 自己不够用；设太小会 OOM（编译大项目时）。

---

## 6. 网络

### 6.1 默认 NAT 模式下的三个事实

1. **Windows → WSL 的 localhost 是通的**。Windows 里 `curl http://localhost:3000` 能访问 WSL 里跑的服务，不需要配置。这是 WSL 的自动端口转发。
2. **WSL → Windows 的 localhost 不通**。WSL 里的 `127.0.0.1` 是 WSL 自己。要访问 Windows 上的服务，得用 Windows 的 IP：

```bash
# NAT 模式下 Windows 主机的 IP
ip route show | grep default | awk '{print $3}'
# 或者
cat /etc/resolv.conf | grep nameserver | awk '{print $2}'
```

3. **WSL 的 IP 每次重启会变**。别把 IP 写死在配置里。

### 6.2 代理

WSL 默认**不继承** Windows 的代理。三种方案：

**方案 A：镜像网络 + autoProxy（最省心，Win11 22H2+）**

`.wslconfig` 里 `networkingMode=mirrored` + `autoProxy=true`，重启后 WSL 自动用 Windows 的代理设置。此时 `127.0.0.1:7890` 在 WSL 里就能直接连到 Windows 上的代理。

**方案 B：手动 export（NAT 模式）**

```bash
# 拿到 Windows 主机 IP
export hostip=$(ip route show | grep default | awk '{print $3}')

export http_proxy="http://$hostip:7890"
export https_proxy="http://$hostip:7890"
export all_proxy="socks5://$hostip:7890"
export no_proxy="localhost,127.0.0.1,::1"
```

写进 `~/.bashrc` 的话，注意**代理端口可能变**，且**关掉代理软件后所有网络都会失败**。建议写成函数手动开：

```bash
proxy_on() {
  export hostip=$(ip route show | grep default | awk '{print $3}')
  export http_proxy="http://$hostip:7890"
  export https_proxy="http://$hostip:7890"
  echo "proxy on"
}
proxy_off() {
  unset http_proxy https_proxy all_proxy
  echo "proxy off"
}
```

**方案 C：代理软件开"允许局域网连接"**

Clash/v2rayN 默认只监听 `127.0.0.1`（Windows 本机）。WSL 是另一个"机器"，需要通过虚拟网卡访问，所以要在代理软件里勾选"允许局域网连接 / Allow LAN"。

### 6.3 常见网络故障

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| WSL 里 `apt update` 卡住 | 没代理 / DNS 坏 | 检查 `cat /etc/resolv.conf`；开代理 |
| Windows 打不开 WSL 里的服务 | 服务绑了 `127.0.0.1` | 改成 `0.0.0.0` 监听 |
| VPN 连上后 WSL 断网 | NAT 与 VPN 路由冲突 | 用 `networkingMode=mirrored` |
| DNS 每次重启被覆盖 | WSL 自动生成 `resolv.conf` | `/etc/wsl.conf` 里 `[network] generateResolvConf=false`，自己写 DNS |
| 时间不对 | 休眠后时钟漂移 | `sudo hwclock -s` |

---

## 7. 备份、迁移、清理空间

### 7.1 导出 / 导入（最可靠）

```powershell
# 先关掉
wsl --shutdown

# 导出（tar 格式，几 GB，视内容而定）
wsl --export Ubuntu-24.04 "D:\backup\ubuntu-2026-12-13.tar"

# 导入成一个新发行版（不要用原名，会冲突）
wsl --import Ubuntu-Copy "D:\WSL\Ubuntu-Copy" "D:\backup\ubuntu-2026-12-13.tar" --version 2
```

导入后**默认用户会变成 root**。改回来：

```powershell
# 在 Windows 侧，用发行版内部命令改（需要该发行版已启动过）
ubuntu2404 config --default-user yourname
# 或者进 WSL 后写 /etc/wsl.conf 的 [user] default
```

这个 tar 就是完整备份：换机器、重装系统都能还原。

### 7.2 移动到别的盘

新版 WSL：

```powershell
wsl --shutdown
wsl --manage Ubuntu-24.04 --move "D:\WSL\Ubuntu-24.04"
```

老版本不支持 `--manage`，就用 7.1 的导出 + 导入 + `--unregister`。

### 7.3 磁盘空间不回收的问题

WSL2 的磁盘是一个动态扩展的 `ext4.vhdx`，**删文件不会自动缩小**。表现：WSL 里 `df -h` 显示用了 10G，但 Windows 上 vhdx 有 80G。

两种处理：

```powershell
# 方案 A：新版 WSL 开稀疏磁盘
wsl --shutdown
wsl --manage Ubuntu-24.04 --set-sparse true

# 方案 B：手动压缩 vhdx
wsl --shutdown
diskpart
# 在 diskpart 里：
# select vdisk file="C:\Users\你\AppData\Local\Packages\CanonicalGroupLimited...\LocalState\ext4.vhdx"
# attach vdisk readonly
# compact vdisk
# detach vdisk
# exit
```

vhdx 路径可以在 `%LOCALAPPDATA%\Packages\` 下找带发行版名字的目录。

顺手清 Linux 侧垃圾：

```bash
sudo apt autoremove --purge
sudo apt clean
docker system prune -a     # 如果装了 docker
```

### 7.4 彻底删除

```powershell
wsl --unregister Ubuntu-24.04
```

**这会连数据一起删，且不进回收站。** 删之前先 export。

---

## 8. 和 Windows 的互操作

### 8.1 在 Linux 里调 Windows 程序

```bash
notepad.exe file.txt          # 用记事本打开
explorer.exe .                # 在资源管理器打开当前目录
code .                        # 用 VS Code 打开（需装 Remote-WSL 扩展）
clip.exe < file.txt           # 内容复制到 Windows 剪贴板
powershell.exe -c "Get-Date"  # 执行 PowerShell
```

`appendWindowsPath = true`（默认）时，Windows 的 `PATH` 会追加到 Linux 的 `PATH` 后面，所以能直接调 `.exe`。

副作用：某些同名命令会被 Windows 版本抢先（比如 `curl.exe`、`python.exe`）。排查方法：

```bash
which python
type -a python
```

### 8.2 剪贴板

WSLg 自带剪贴板共享，`Ctrl+Shift+C/V` 在终端里就能用。命令行方式：

```bash
echo "hello" | clip.exe                    # 写到剪贴板
powershell.exe -c "Get-Clipboard"          # 从剪贴板读
```

### 8.3 GUI 程序（WSLg）

Windows 11（和 Win10 19044+ 打了补丁）内置 WSLg，**不用装 X Server**：

```bash
sudo apt install -y firefox
firefox
```

窗口会像普通 Windows 程序一样弹出来；任务栏有图标，支持缩放和剪贴板。

老系统要装 VcXsrv / X410 并设 `DISPLAY`，麻烦且体验差。**升级系统比折腾 X Server 划算。**

### 8.4 VS Code 远程开发

最顺的开发方式：

```bash
# WSL 里，在项目目录下
code .
```

VS Code 会通过 Remote-WSL 连进来，**插件装在 Linux 侧**，终端是 Linux 的，语言服务也跑在 Linux 里。文件不需要跨文件系统，性能最好。

必须装的扩展：`WSL`（ms-vscode-remote.remote-wsl）。装完后 VS Code 左下角显示 `WSL: Ubuntu-24.04`。

---

## 9. 和 Docker 的关系

三种玩法：

| 方式 | 说明 | 适合 |
| --- | --- | --- |
| Docker Desktop（WSL2 后端） | 图形界面，自动管一个 `docker-desktop` 发行版 | 想省事、需要 GUI 管理 |
| 在 WSL 里直接装 docker-ce | `apt install docker.io` + 加用户组 | 纯命令行，轻量 |
| Podman | 无守护进程，rootless | 更安全，但要适应差异 |

WSL 里装 docker 的关键两步：

```bash
sudo apt install -y docker.io
sudo usermod -aG docker $USER      # 免 sudo
# 退出重进，或 newgrp docker
docker run hello-world
```

systemd 没开的话，`systemctl start docker` 会失败，用 `sudo service docker start`。

---

## 10. 常见坑总表

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `wsl` 没有 `--set-version` 等选项 | BIOS 虚拟化没开 | 进 BIOS 开 VT-x/SVM |
| 装完打不开，报 `WslRegisterDistribution failed` | 虚拟化/组件没启用 | 跑 `dism` 那两条命令 + 重启 |
| `git status` 极慢 | 项目在 `/mnt/c` | 移到 `~/` |
| 项目里权限全变、git 一堆 mode 变更 | `/mnt/c` 全 777 | `core.fileMode false` 或开 metadata |
| `ssh` 报 private key 权限过宽 | 同上 | key 复制到 `~/.ssh` 并 `chmod 600` |
| 磁盘只涨不降 | vhdx 不自动收缩 | 见 7.3 |
| `.wslconfig` 改了没效果 | 没 `wsl --shutdown`，或段名写错 | 关全部实例；确认是 `[wsl2]` |
| 内存被吃满 | 默认上限太高 | `.wslconfig` 设 `memory=` |
| DNS 时不时坏 | `resolv.conf` 被覆盖 / VPN | `generateResolvConf=false` + 手写 DNS |
| 时间差几小时 | 休眠后时钟漂移 | `sudo hwclock -s` |
| 中文显示成方块 | 没装中文字体 | `sudo apt install fonts-noto-cjk` |
| 终端图标变方块 | Windows 侧没装 Nerd Font | 见 `windows-配置.md` 字体章节 |
| `systemctl` 报错 | systemd 没启用 | `/etc/wsl.conf` 加 `[boot] systemd=true` |
| 端口冲突，Windows 访问不到 | 服务绑定 `127.0.0.1` | 改绑 `0.0.0.0` |
| 改了 `/etc/wsl.conf` 没变化 | 没重启发行版 | `wsl --shutdown` |
| `wsl --shutdown` 卡住 | 有进程占着 | `wsl --terminate <distro>`，或任务管理器结束 `wsl.exe` |

---

## 11. 一页速查

```powershell
# 安装 & 维护
wsl --install
wsl --list --online
wsl --install -d Ubuntu-24.04
wsl --update
wsl --status
wsl --shutdown

# 使用
wsl
wsl -d Ubuntu-24.04 -u root
wsl --cd ~/code

# 备份 / 迁移
wsl --export Ubuntu-24.04 D:\backup\u.tar
wsl --import Ubuntu2 D:\WSL\Ubuntu2 D:\backup\u.tar --version 2
wsl --manage Ubuntu-24.04 --move D:\WSL\Ubuntu-24.04

# 删除（危险）
wsl --unregister Ubuntu-24.04
```

```bash
# Linux 侧常用
explorer.exe .
code .
sudo apt update && sudo apt upgrade -y
wslpath -w .
df -h
```
