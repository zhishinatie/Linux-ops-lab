# 第 1 课 环境与基础命令

Rocky Linux 9.9 Minimal（VMware 虚拟机，用户 ops），2026-12-28。

## 本机信息
- 主机名 study，网卡 ens160，IP 192.168.44.x（NAT 内网）
- 根分区 /dev/mapper/rl-root 共 37G；`free -h` 看内存总量与 available

## 必会命令

| 命令 | 看什么 |
|---|---|
| `whoami` / `id` | 当前用户与 UID |
| `hostnamectl` | 主机名与系统版本 |
| `uname -r` | 内核版本 |
| `ip a` | 网卡与 IP |
| `df -h` | 磁盘，重点看 Avail |
| `free -h` | 内存，重点看 available |
| `history` | 敲过的命令 |

## FHS 常用目录
/etc 配置 · /var 日志 · /home 用户家目录 · /opt 第三方软件 · /tmp 临时 · /proc 内核与进程信息

## 踩坑
- Minimal 没装 vim：`sudo dnf install -y vim-enhanced`
- 输密码不回显是正常设计
- 2G 内存装图形安装器会异常退出，加到 4G 才稳
- 危险操作前先拍快照

