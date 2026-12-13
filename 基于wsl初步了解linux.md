# 基于 WSL 初步了解 Linux

> 写给"以前写过代码，但没怎么碰过 Linux"的人。  
> 目标不是让你成为 Linux 管理员，而是让你在 WSL 里不害怕、能自己装东西、能看懂报错、能跑起一个项目。

## 0. 学习心法（先看这段，省很多时间）

1. **Linux 没有盘符**。整个系统是一棵从 `/` 开始的树，`C:\` 在 Linux 眼里只是 `/mnt/c` 这个目录。
2. **一切皆文件**。配置是文件、设备是文件、进程信息也是文件（在 `/proc`）。
3. **命令 = 程序 + 参数 + 输入输出**。`ls -la /tmp` 就是"运行名叫 ls 的程序，给它 `-la` 参数和 `/tmp` 参数"。
4. **报错信息就是答案**。Linux 的报错通常直接告诉你"哪个文件没有权限""哪个命令不存在"。**先读完那一行，再搜。**
5. **区分大小写**。`File.txt` 和 `file.txt` 是两个文件。这是 Windows 转过来最容易犯的错。
6. **`sudo` 不是万能的**。它只是"以管理员身份执行这一条命令"。`sudo rm -rf /` 会真的删掉整个系统。

---

## 1. 文件系统长什么样

```
/
├── bin  → usr/bin        常用命令（ls, cp, grep...）
├── sbin → usr/sbin       管理员命令
├── etc/                  配置文件（相当于"注册表"，但是纯文本）
├── home/
│   └── yourname/         你的家目录（≈ C:\Users\你）
├── root/                 root 用户的家目录
├── tmp/                  临时文件，重启清空
├── var/
│   ├── log/              日志
│   └── lib/              服务的数据（数据库文件等）
├── usr/
│   ├── bin/              用户程序
│   ├── lib/              库
│   └── share/            共享数据（文档、图标）
├── opt/                  第三方软件（手动装的）
├── mnt/
│   └── c/                Windows 的 C 盘
├── proc/                 进程信息（虚拟的，不占磁盘）
├── dev/                  设备文件
└── sys/                  内核信息（虚拟）
```

要记的只有四个：

| 路径              | 是什么         | 类比 Windows               |
| ----------------- | -------------- | -------------------------- |
| `/home/你` 或 `~` | 你的东西都放这 | `C:\Users\你`              |
| `/etc`            | 系统配置       | 注册表 + `C:\Windows` 配置 |
| `/mnt/c`          | Windows C 盘   | `C:\`                      |
| `/var/log`        | 日志           | 事件查看器                 |

**最重要的一条**：`~` 是家目录的简写。你的项目、配置、下载，全部放 `~` 下面。

```bash
cd ~            # 回家
ls ~            # 看家里有什么
echo $HOME      # 家目录实际路径，通常是 /home/yourname
```

### 1.1 绝对路径 vs 相对路径

```bash
/home/me/code/app     # 绝对路径：从 / 开始
code/app              # 相对路径：从当前目录开始
./app                 # 当前目录下的 app
../app                # 上一级目录下的 app
```

`.` = 当前目录，`..` = 上级目录。`cd ..` 是"上一级"，`cd ../..` 是"上两级"。

---

## 2. 导航与查看文件

```bash
pwd                     # 我在哪
ls                      # 有什么
ls -l                   # 详细列表（权限、大小、时间）
ls -la                  # 加上隐藏文件（以 . 开头的）
ls -lh                  # 大小用人能读的单位（K/M/G）
ls -lt                  # 按时间排序
cd /etc                 # 去 /etc
cd -                    # 回到上一个目录（很实用）

cat file.txt            # 整个打印出来
less file.txt           # 分页查看（q 退出，/ 搜索）
head -n 20 file.txt     # 前 20 行
tail -n 20 file.txt     # 后 20 行
tail -f app.log         # 实时跟踪日志（Ctrl+C 退出）

file somefile           # 这个文件到底是什么类型
stat somefile           # 详细元信息（大小、权限、时间）
wc -l file.txt          # 行数
du -sh ~/code           # 这个目录占多大
df -h                   # 磁盘剩余空间
```

**`ls -l` 的输出怎么读**：

```
-rw-r--r--  1 me me  1234 Dec 13 10:00 notes.md
drwxr-xr-x  2 me me  4096 Dec 13 09:00 code/
│└┬┘└┬┘└┬┘
│ │  │  └── 其他人权限：r--
│ │  └───── 同组权限：r--
│ └──────── 所有者权限：rw-
└────────── 类型：- 普通文件，d 目录，l 链接
```

后面依次是：硬链接数、所有者、所属组、大小、修改时间、名字。

## 3. 文件操作

```bash
touch a.txt                      # 创建空文件 / 更新时间戳
mkdir code                       # 建目录
mkdir -p code/project/src        # 一次性建多级
cp a.txt b.txt                   # 复制
cp -r dir1 dir2                  # 复制目录（-r 递归）
mv a.txt b.txt                   # 重命名
mv a.txt /tmp/                   # 移动
rm a.txt                         # 删除（没有回收站！）
rm -r dir                        # 删目录
rm -rf dir                       # 强制删目录（危险）
ln -s /path/target linkname      # 软链接（≈ 快捷方式）
```

**`rm` 是永久删除**，`rm -rf /` 会毁掉系统。养成两个习惯：

1. 删除前先 `ls` 确认路径；
2. 用通配符时先 `ls *.log` 看一眼匹配到什么，再换成 `rm`。

---

## 4. 查找：`find` 和 `grep`

### 4.1 按名字找文件

```bash
find . -name "*.md"                     # 当前目录下所有 md
find . -name "*.md" -type f             # 只要文件，不要目录
find /var/log -name "*.log" -size +10M  # 大于 10M 的日志
find . -mtime -7 -type f                # 7 天内改过的文件

# 找到后执行命令
find . -name "*.tmp" -delete
find . -name "*.log" -exec gzip {} \;
```

### 4.2 按内容找

```bash
grep "error" app.log                    # 在文件里找
grep -r "TODO" src/                     # 递归目录
grep -rn "TODO" src/                    # 带行号
grep -i "error" app.log                 # 忽略大小写
grep -v "debug" app.log                 # 反选：不含 debug 的行
grep -C 2 "error" app.log               # 上下文 2 行
```

**装了 ripgrep（`rg`）就用它**，快一个数量级：

```bash
sudo apt install -y ripgrep     # 或者 Windows 侧 winget 装，WSL 里也能用
rg TODO
rg -t py "def main"
rg "error" -A 3                 # 后 3 行
```

### 4.3 `which`：这个命令在哪

```bash
which python3
which -a python                 # 所有同名的
type ls                         # ls 是别名、函数还是程序？
```

排"命令找不到"或"版本不对"时，第一步就是 `which`。

---

## 5. 权限：为什么总是 `Permission denied`

### 5.1 三个角色 × 三种权限

```
     所有者   同组    其他人
     owner   group   other
权限  rwx     r-x     r-x
```

| 字母     | 对文件              | 对目录           |
| -------- | ------------------- | ---------------- |
| `r` 读   | 能看内容            | 能列出里面有什么 |
| `w` 写   | 能改内容            | 能在里面增删文件 |
| `x` 执行 | 能运行（脚本/程序） | 能进入（`cd`）   |

**目录的 `x` 特别容易被忽略**：没有 `x` 就算有 `r` 也进不去。

### 5.2 `chmod`：改权限

数字表示法（最常用）：

```
r=4  w=2  x=1
7 = rwx
6 = rw-
5 = r-x
4 = r--
0 = ---
```

```bash
chmod 755 script.sh     # 所有者 rwx，其他人 r-x（脚本、目录常用）
chmod 644 file.txt      # 所有者 rw，其他人只读（普通文件常用）
chmod 600 ~/.ssh/id_rsa # 只有自己能读写（私钥必须这样）
chmod +x script.sh      # 加执行权限（等价 chmod u+x）
```

### 5.3 `chown`：改所有者

```bash
sudo chown me:me file.txt
sudo chown -R me:me ~/code
```

### 5.4 `sudo`

```bash
sudo apt update             # 用 root 权限执行这一条
sudo -i                     # 切到 root 的 shell（exit 退出）
sudo !!                     # 重复上一条命令，但加 sudo
```

改系统文件（`/etc` 下）必须 `sudo`。写自己的文件**不要**用 `sudo`，否则文件会变成 root 所有，之后自己都改不动。

> 如果已经误操作：`sudo chown -R $USER:$USER ~/somefile` 修回来。

### 5.5 为什么 `/mnt/c` 下全是 777

Windows 的 NTFS 没有 POSIX 权限位，WSL 默认给所有 Windows 文件 `777`。所以：

- `chmod` 对 `/mnt/c` 的文件**无效**（除非开了 metadata，见 `wsl-介绍和使用.md`）；
- `ssh` 会因为私钥"权限太宽"拒绝使用 → 把 key 放 `~/.ssh`。

---

## 6. 编辑文件

### 6.1 `nano`（新手首选，5 分钟学会）

```bash
nano file.txt
```

界面底部有提示，`^` 表示 `Ctrl`：

| 快捷键     | 作用                       |
| ---------- | -------------------------- |
| `Ctrl + O` | 保存（然后回车确认文件名） |
| `Ctrl + X` | 退出（有未保存会问 Y/N）   |
| `Ctrl + K` | 剪切整行                   |
| `Ctrl + U` | 粘贴                       |
| `Ctrl + W` | 搜索                       |
| `Ctrl + \` | 搜索替换                   |
| `Ctrl + G` | 帮助                       |

### 6.2 `vim` 生存指南（只记 5 个操作）

```bash
vim file.txt
```

| 操作         | 说明                     |
| ------------ | ------------------------ |
| 按 `i`       | 进入插入模式（可以打字） |
| 按 `Esc`     | 回到普通模式             |
| `:w` + 回车  | 保存                     |
| `:q` + 回车  | 退出（没改动时）         |
| `:wq` + 回车 | 保存并退出               |
| `:q!` + 回车 | 不保存强制退出           |

**卡住了就按 `Esc`，再输入 `:q!` 回车。** 这一条能救 90% 的情况。

### 6.3 VS Code（实际工作中最常用）

```bash
code file.txt        # 打开单文件
code .               # 打开整个目录（推荐）
```

需要 Windows 侧装了 VS Code + WSL 扩展。这样编辑器在 Windows，文件在 Linux，**没有跨文件系统的性能损失**。

## 7. 安装软件：`apt`

Ubuntu/Debian 用 `apt`（Advanced Package Tool），它是包管理器，类似 winget。

```bash
sudo apt update                  # 刷新软件列表（不升级任何东西）
sudo apt upgrade -y              # 升级已装软件
sudo apt install -y curl git     # 安装
sudo apt remove -y curl          # 卸载（保留配置）
sudo apt purge -y curl           # 卸载并删配置
sudo apt search nginx            # 搜索
apt show nginx                   # 看包信息
apt list --installed             # 已装的
sudo apt autoremove -y           # 清理不再需要的依赖
sudo apt clean                   # 清理下载缓存
```

**`apt update` 和 `apt upgrade` 是两件事**：

- `update` 只是"更新软件目录"（相当于 `winget source update`）；
- `upgrade` 才是"装新版本"。

新手最常见的坑：只跑 `update` 然后奇怪"为什么软件还是旧的"。

### 7.1 装不上怎么办

```bash
sudo apt update
sudo apt install -f          # 修复依赖
```

报 `E: Unable to locate package xxx`：包名错了，或者没 `apt update`，或者源里没有（需要加 PPA / 用 snap）。

报 `Could not get lock /var/lib/dpkg/lock-frontend`：另一个 apt 在跑（可能是后台自动更新），等一会，或：

```bash
ps aux | grep apt
sudo kill <PID>
sudo dpkg --configure -a
```

### 7.2 PPA 和 snap（知道即可）

- **PPA**：第三方软件源。`sudo add-apt-repository ppa:xxx/yyy` 然后 `apt update`。方便但有信任风险，别乱加。
- **snap**：另一种打包格式，自带依赖，体积大。`snap install code`。国内网络经常慢。

**优先用 apt**，其次官方脚本（`curl ... | bash` 要谨慎，先看脚本内容），最后才编译源码。

### 7.3 装到哪了

```bash
dpkg -L curl              # 这个包装了哪些文件
which curl                # 命令在哪
```

系统级：`/usr/bin`、`/usr/lib`。用户级（`pip install --user` 之类）：`~/.local/bin`（需要确保它在 `PATH` 里）。

---

## 8. 管道、重定向、组合命令

这是 Linux 效率的来源。

### 8.1 重定向

```bash
ls > out.txt          # 覆盖写入
ls >> out.txt         # 追加
ls 2> err.txt         # 只重定向错误
ls > all.txt 2>&1     # 标准输出 + 错误都写进去
cmd < input.txt       # 从文件读输入
ls > /dev/null        # 丢弃输出（/dev/null 是"黑洞"）
```

`1` = 标准输出，`2` = 标准错误。`2>&1` 的意思是"把 2 指向 1 现在指向的地方"。

### 8.2 管道

`|` 把左边命令的输出，作为右边命令的输入：

```bash
ls -l | grep ".log"                 # 列表里筛出 log
ps aux | grep node                  # 找 node 进程
cat app.log | grep ERROR | wc -l    # 数错误行数
history | grep git                  # 搜历史命令
du -sh * | sort -h                  # 按大小排序目录
```

### 8.3 命令连接

```bash
cmd1 && cmd2        # cmd1 成功才执行 cmd2
cmd1 || cmd2        # cmd1 失败才执行 cmd2
cmd1 ; cmd2         # 顺序执行，不管成败
```

```bash
# 典型用法
mkdir -p build && cd build && cmake .. && make -j
```

### 8.4 `xargs`：把输出变成参数

```bash
find . -name "*.tmp" | xargs rm           # 删掉找到的文件
echo "a b c" | xargs -n1 echo             # 每个参数单独一行
ls *.log | xargs -I{} gzip {}             # {} 是占位符
```

## 9. 进程与服务

### 9.1 看进程

```bash
ps aux                  # 所有进程
ps aux | grep node      # 找 node
top                     # 实时监控（q 退出）
htop                    # 更好看的 top（sudo apt install htop）
```

`top` 里几个关键列：`PID`（进程号）、`%CPU`、`%MEM`、`COMMAND`。

### 9.2 结束进程

```bash
kill 1234               # 礼貌地请求退出（SIGTERM）
kill -9 1234            # 强制杀死（SIGKILL），先用上面那个
pkill -f "node server"  # 按命令行匹配
```

### 9.3 systemd（服务管理）

需要 `/etc/wsl.conf` 里 `[boot] systemd=true`。

```bash
systemctl status docker        # 看状态
sudo systemctl start docker    # 启动
sudo systemctl stop docker     # 停止
sudo systemctl restart docker  # 重启
sudo systemctl enable docker   # 开机自启
sudo systemctl disable docker  # 取消自启
systemctl list-units --type=service --state=running   # 正在跑的服务
```

`systemctl` 的输出里 `active (running)` 是正常，`failed` 就要看日志。

### 9.4 日志

```bash
journalctl -u docker            # 某个服务的日志
journalctl -u docker -f         # 实时跟踪
journalctl -xe                  # 最近的错误
journalctl --since "10 min ago"
```

---

## 10. 环境变量与 shell 配置

### 10.1 环境变量

```bash
echo $PATH                      # 看 PATH
env                             # 所有环境变量
export FOO=bar                  # 设置（当前会话有效）
unset FOO                       # 删除
FOO=bar command                 # 只对这条命令生效
```

`PATH` 是"命令的搜索路径"，用冒号分隔：

```
/usr/local/bin:/usr/bin:/bin:/home/me/.local/bin
```

把自己装的程序放进 `~/.local/bin`，并确保它在 `PATH` 里，就能全局调用。

### 10.2 配置文件：`.bashrc` vs `.profile`

WSL 默认用 bash，所以：

| 文件                               | 什么时候加载                              |
| ---------------------------------- | ----------------------------------------- |
| `~/.bashrc`                        | **每次**开交互式 shell（包括 WSL 新终端） |
| `~/.profile` / `~/.bash_profile`   | 登录 shell（登录时一次）                  |
| `/etc/profile`、`/etc/bash.bashrc` | 系统级，影响所有用户                      |

**实际做法**：别名、`PATH`、提示符都写 `~/.bashrc`。

```bash
echo 'alias ll="ls -lah"' >> ~/.bashrc
source ~/.bashrc        # 立刻生效，不用重开终端
```

`source` = "在当前 shell 里执行这个文件"，所以里面的 `export`、`alias` 会影响当前会话。直接 `bash ~/.bashrc` 是在子 shell 里跑，改完就没了。

### 10.3 一个够用的 `.bashrc` 片段

```bash
# 别名
alias ll='ls -lah'
alias la='ls -A'
alias ..='cd ..'
alias ...='cd ../..'
alias gs='git status'
alias gd='git diff'

# 历史记录
export HISTSIZE=100000
export HISTFILESIZE=200000
export HISTCONTROL=ignoreboth      # 忽略重复和空格开头的命令
shopt -s histappend                # 多个终端共享历史

# 补全增强
bind 'set completion-ignore-case on'

# 提示符：显示当前目录和 git 分支
parse_git_branch() {
  git branch --show-current 2>/dev/null
}
export PS1='\[\e[32m\]\u@\h\[\e[0m\]:\[\e[34m\]\w\[\e[33m\]$(parse_git_branch)\[\e[0m\]\$ '
```

## 11. 网络与远程

```bash
ping -c 4 baidu.com         # 测连通
curl -I https://example.com # 看响应头
curl -o file.zip https://example.com/file.zip
wget https://example.com/file.zip

ss -tlnp                    # 看监听端口（≈ netstat -an）
ss -tlnp | grep 3000

ssh user@host               # 远程登录
scp file.txt user@host:/tmp # 传文件
rsync -avz dir/ user@host:~/dir/   # 增量同步（更推荐）

ip addr                     # 看 IP
ip route                    # 看路由
```

WSL 里的 `localhost` 是 WSL 自己；访问 Windows 上的服务要用 Windows 的 IP（见 `wsl-介绍和使用.md` 网络章节）。

## 12. 压缩与打包

Linux 上最通用的是 `tar`：

```bash
tar -czf archive.tar.gz dir/       # 压缩（c=创建 z=gzip f=文件名）
tar -xzf archive.tar.gz            # 解压
tar -tzf archive.tar.gz            # 只看内容不解压
tar -xzf a.tar.gz -C /tmp/         # 解压到指定目录

zip -r a.zip dir/
unzip a.zip
```

记法：**`czf` 压缩、`xzf` 解压、`tzf` 查看**。`tar` 的参数顺序也重要：`-f` 后面紧跟文件名。

## 13. 写第一个 shell 脚本

`backup.sh`：

```bash
#!/usr/bin/env bash
set -euo pipefail

# 用法：./backup.sh <源目录> <目标目录>
SRC="${1:?用法: $0 <源目录> <目标目录>}"
DST="${2:?用法: $0 <源目录> <目标目录>}"

DATE=$(date +%Y%m%d-%H%M%S)
ARCHIVE="$DST/backup-$DATE.tar.gz"

mkdir -p "$DST"
tar -czf "$ARCHIVE" -C "$(dirname "$SRC")" "$(basename "$SRC")"
echo "已备份到 $ARCHIVE"
```

```bash
chmod +x backup.sh
./backup.sh ~/code /tmp/bak
```

逐行解释：

| 行                    | 作用                                                                                           |
| --------------------- | ---------------------------------------------------------------------------------------------- |
| `#!/usr/bin/env bash` | shebang，告诉系统用 bash 执行                                                                  |
| `set -euo pipefail`   | `-e` 出错即停；`-u` 用未定义变量即报错；`-o pipefail` 管道中任一命令失败即失败。**写脚本必加** |
| `${1:?消息}`          | 取第一个参数，没给就报错退出                                                                   |
| `$(...)`              | 命令替换：把命令输出当值                                                                       |
| `"$VAR"`              | 变量**永远加引号**，否则有空格/通配符时会炸                                                    |

### 13.1 基本语法速览

```bash
# 变量（等号两边不能有空格！）
name="world"
echo "hello $name"
echo "hello ${name}"

# 条件
if [ -f /etc/passwd ]; then
  echo "存在"
elif [ -d /tmp ]; then
  echo "是目录"
else
  echo "都不是"
fi

# 常用判断
[ -f file ]    # 是文件
[ -d dir ]     # 是目录
[ -z "$x" ]    # 空字符串
[ -n "$x" ]    # 非空
[ "$a" = "$b" ]   # 字符串相等（注意空格）
[ "$a" -eq 1 ]    # 数字相等

# 循环
for f in *.txt; do
  echo "$f"
done

for i in $(seq 1 5); do
  echo "$i"
done

while read -r line; do
  echo "$line"
done < file.txt
```

### 13.2 调试

```bash
bash -x script.sh        # 打印每条执行的命令
bash -n script.sh        # 只做语法检查，不执行
```

## 14. 在 WSL 里练手的 10 个任务

按顺序做，做完基本就"不怕 Linux"了：

1. `cd ~` 然后 `mkdir -p practice/{a,b,c}`，用 `ls -R` 看结构
2. 用 `nano` 建 `practice/a/hello.txt`，写三行字，用 `cat` 看
3. `cp -r practice practice-bak`，再 `diff -r practice practice-bak`
4. 用 `find` 找出 `~/practice` 下所有 `.txt`
5. 用 `grep -rn` 在 `practice` 里搜某个词
6. `chmod 600 practice/a/hello.txt`，用 `ls -l` 验证
7. `ps aux | grep bash`，再用 `kill` 结束一个无关紧要的进程（或者只看不杀）
8. `tar -czf /tmp/practice.tar.gz practice`，再 `tar -tzf` 看内容
9. 写 `hello.sh`（带 `set -euo pipefail`），接受一个名字参数并输出问候，`chmod +x` 后运行
10. 在 `~/.bashrc` 里加两个别名，`source` 后验证

## 15. 常见坑速查

| 现象                                        | 原因                     | 处理                                             |
| ------------------------------------------- | ------------------------ | ------------------------------------------------ |
| `Permission denied`                         | 没执行权限 / 文件属 root | `chmod +x`；或 `sudo chown $USER`                |
| `command not found`                         | 没装 / 不在 PATH         | `which`、`apt install`、检查 `PATH`              |
| `No such file or directory`（但文件明明在） | 路径错 / 大小写错 / CRLF | `ls` 确认；`file` 看类型；`dos2unix`             |
| `cd` 进不去某目录                           | 目录缺 `x` 权限          | `ls -ld` 看权限                                  |
| 脚本报 `\r: command not found`              | Windows 换行符           | `dos2unix file.sh` 或 `sed -i 's/\r$//' file.sh` |
| `apt install` 找不到包                      | 没 `apt update` / 包名错 | 先 update，再 `apt search`                       |
| 改了配置没生效                              | 没 `source` / 没重启服务 | `source ~/.bashrc` / `systemctl restart`         |
| `/mnt/c` 下操作巨慢                         | 跨文件系统               | 项目移到 `~/`                                    |
| `sudo` 后文件改不动了                       | 文件属 root              | `sudo chown -R $USER:$USER 路径`                 |
| 中文显示方块                                | 缺字体                   | `sudo apt install fonts-noto-cjk`                |
| 磁盘满了但找不到大文件                      | vhdx 未收缩 / 日志       | `du -sh /* 2>/dev/null \| sort -h`；见 WSL 文档  |
| `rm -rf` 删错东西                           | 没有回收站               | 无法恢复。以后先用 `ls` 验证通配符               |

## 16. 术语对照表

| Linux                   | Windows                  | 说明                |
| ----------------------- | ------------------------ | ------------------- |
| `/`                     | `C:\`                    | 根目录              |
| `~`                     | `C:\Users\你`            | 家目录              |
| `/mnt/c`                | `C:\`                    | WSL 里的 Windows 盘 |
| `/etc`                  | 注册表                   | 配置文件，纯文本    |
| `/var/log`              | 事件查看器               | 日志                |
| `apt`                   | `winget`                 | 包管理器            |
| `bash`                  | `cmd` / PowerShell       | shell               |
| `systemd` / `systemctl` | 服务管理器               | 后台服务            |
| `chmod`                 | 文件属性                 | 权限                |
| `sudo`                  | "以管理员身份运行"       | 提权                |
| `.bashrc`               | `$PROFILE`               | shell 启动脚本      |
| `tar.gz`                | `.zip`                   | 压缩包              |
| `ssh`                   | 远程桌面（但只有命令行） | 远程登录            |

## 17. 下一步学什么

按收益排序：

1. **`git` 基础**：`clone` / `add` / `commit` / `push` / `pull` / `log` / `diff`。这是所有协作的地基。
2. **`ssh` 与密钥**：`ssh-keygen`、`~/.ssh/config`、`ssh-copy-id`。远程开发和 Git 都靠它。
3. **`tmux`**：终端复用，断线不丢会话。`tmux new -s work`、`Ctrl+b d` 分离、`tmux a -t work` 回来。
4. **`vim` 或 `neovim`**：至少会编辑配置文件的水平。
5. **`docker`**：一次构建到处运行，理解镜像/容器的区别。
6. **`systemd`**：自己写一个 `.service` 文件，让程序开机自启。
7. **shell 脚本进阶**：函数、数组、`trap`、`getopts`。

**不建议**一开始就学的：内核编译、SELinux、网络命名空间、发行版打包。这些东西在你需要之前都是噪音。
