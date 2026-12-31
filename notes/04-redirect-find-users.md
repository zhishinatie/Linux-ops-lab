# 第 4 课 重定向、管道、find、用户管理

## 场景
把命令串成流水线查日志/统计；建账号、加组、删号；做两人共享目录。

## 三根管道
- `0` stdin 输入 · `1` stdout 正常输出 · `2` stderr 报错（和 stdout 是两条道）
- `> f` 覆盖（=1>）· `>> f` 追加 · `2> f` 只收报错 · `2>&1` 报错跟随 stdout · `&> f` 全部 · `< f` 输入 · `/dev/null` 黑洞
- 顺序从左到右：`> f 2>&1` 都进文件；`2>&1 > f` 报错漏在屏幕
- `$?` 上一条命令退出码：0 成功，非 0 失败（ls 找不到 = 2）
- 管道 `|`：左边 stdout 直接喂给右边 stdin，**不是参数**；`cmd | grep 词` 是排障第一动作
- `grep`：`-n` 行号 · `-v` 反选 · `-i` 忽略大小写 · `-c` 只计数；`wc -l` 数行
- `ss -tlnp | grep :22` 看 22 端口监听

## find
- `find /etc -name '*.conf'`：**通配符必须加单引号**，不加时 shell 会先在当前目录展开
- `-type f` 只文件 / `-type d` 只目录 · `-mtime -1` 24 小时内改过 · `-exec ls -l {} \;` 对每个结果执行命令

## 用户与组
| 命令 | 作用 |
|---|---|
| `useradd -m -s /bin/bash tom` | 建用户 |
| `passwd tom` | 设密码 |
| `groupadd devs` · `usermod -aG devs tom` | 建组 · 追加附加组（**必带 -a**） |
| `usermod -G devs tom` | 覆盖全部附加组，漏 -a 会丢 wheel |
| `usermod -L -s /sbin/nologin tom` | 锁定 + 禁登录（推荐先锁不删） |
| `userdel tom` / `userdel -r tom` | 删号留家目录 / 连家目录删 |
| `usermod -u 1001 tom` · `groupmod -g 1001 tom` | 改回 UID/GID |

- nologin ≠ 锁定：nologin 禁交互登录、服务仍可用；锁定是 `-L` / `passwd -l`
- 删号前备份：`sudo tar -czf /backup/tom_home_$(date +%F).tar.gz -C /home tom`；重建账号不还原密码/原 UID/附加组

## 共享目录
```bash
sudo mkdir -p /opt/share
sudo chgrp devs /opt/share
sudo chmod 2770 /opt/share      # 2=setgid：新建文件自动继承属组 devs
```
验证：ops、tom 各建文件属组都是 devs；`sudo -u svc ls /opt/share/` 权限不够

## 踩坑
- `wc -l /bin/bash` 数的是二进制文件；计数用 `grep 词 文件 | wc -l`
- `find -name *.conf` 在无 .conf 的目录里验证不出差别，要换到 `/etc` 下试
- `> f 2>&1` 两个重定向顺序写反，报错会漏到屏幕
