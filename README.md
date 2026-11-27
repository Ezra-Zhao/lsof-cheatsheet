# lsof 命令速查表

[![GitHub](https://img.shields.io/badge/GitHub-Ezra--Zhao%2Flsof--cheatsheet-blue?logo=github)](https://github.com/Ezra-Zhao/lsof-cheatsheet) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/Ezra-Zhao/lsof-cheatsheet/pulls)

觉得有用？点个 ⭐ 支持一下，也欢迎提 Issue 和 PR。

> 🌍 **语言 / Language**：**中文** · [English](CHEATSHEET.md) · [Español](README.es.md) · [Português](README.pt.md)

一页纸。三十条：谁打开了某个文件、目录或端口；lsof 的选择条件怎么组合（默认 OR、`-a` 才是 AND、`^` 排除项另有一套规则）；给脚本解析的输出形式（`-t`、`-F`）；以及决定你到底看见了什么的权限与退出码行为。没有口口相传的说法：每条命令都拿真实夹具**实跑验证**过——一个 Python 常驻进程打开普通文件、攥着已删除的文件、监听 TCP 端口、保持一对 ESTABLISHED 连接，外加 UDP 套接字和 IPv6 监听，再以无权限用户 `nobody` 复跑一遍；环境为 lsof 4.95.0，语义与 lsof 手册页逐项对照。本机实测与常见说法不一致的两处（`+D` 的退出码、`-s` 吞参数），表里如实写明。

官方文档：https://github.com/lsof-org/lsof/blob/master/Lsof.8

## 面向谁

- 服务起不来、日志说 "Address already in use"，想立刻知道端口在谁手里的人
- 磁盘满了 `du` 却找不到大文件，怀疑"删了没释放"的人
- 写脚本和巡检的人：`-t`/`-F` 怎么喂给 kill 和解析器、退出码什么时候可信
- 被默认 OR 坑过的人：明明加了 `-i` 想缩小范围，结果越查越多

## 怎么用

- **打印出来贴墙上**——就一页，排版就是为打印设计的。
- **存手机里**，线上排障时掏出来对着敲。
- **当索引用**——三十条覆盖 lsof 的日常工作集：基础 9 条、网络 9 条、选择逻辑与脚本 7 条、输出权限与退出码 5 条。

## 先跑起来（30 秒）

```bash
lsof -v                       # 先确认版本（本表实测环境：4.95.0）
python3 -m http.server 8000 & # 起一个真监听
lsof -i :8000                 # 谁在 8000 端口上——进程名和 PID 都在这行里
```

## 黄金组合

```bash
lsof -i :8080    # 服务报 "Address already in use" 时的第一条命令：占用者当场现形
```

## 收录了什么

| 分区 | 条数 | 内容 |
|---|---|---|
| 🧱 基础 | 9 | 全部打开文件、按文件/目录查占用、按 PID/用户/命令名筛选、删了没释放的文件（+L1）、NFS |
| 🌐 网络 | 9 | 端口占用、只看监听、连接状态过滤、UDP、IPv4/IPv6、数字模式、按主机查、-t 取 PID |
| 🧩 选择逻辑与脚本 | 7 | 默认 OR 的坑、-a 的 AND、^ 排除项是前置过滤、进程组、按 FD 类筛选、-F 字段输出、-r/+r 重复模式 |
| 🔧 输出、权限与退出码 | 5 | SIZE/OFF 列、-b 防阻塞、退出码与 -Q、root 与普通用户的可见性差、-w 关警告 |
| **合计** | **30** | |

## 为什么是这 30 条

1. **默认 OR 是 lsof 第一大坑。** 不加 `-a`，每加一个条件都是往结果里*加*东西；`-p 1 -i :8080` 查出来的是并集，不是"1 号进程的套接字"。本表拿真进程实测过并集、AND 和排除前置三种行为，逐条对照。
2. **退出码有两处反直觉，脚本里最要命。** `+D` 哪怕打印出了匹配也可能退出 1（树里只要有一个没人打开的文件）；`-Q` 能把"没匹配"变成退出 0。两处都在本机复现过两次才写进来。
3. **"删了没释放"是 lsof 的招牌案子。** `df` 满、`du` 找不到——进程攥着已删除的大文件不放。本表的夹具专门养了一个这样的文件，`+L1` 与普通 `-p` 列表都实测能把它揪出来，NAME 后面带着 ` (deleted)`。
4. **`^` 排除项不在 OR/AND 里运算。** 它是先行执行的前置过滤，能把本该匹配的结果悄悄清空——查询莫名为空时，先回头查有没有一个 `^` 吃掉了目标。

## 欢迎 PR

发现错误，或者有值得补的条目？欢迎开 Issue 或 PR。提交命令前请务必真的运行一遍，并注明你的 `lsof -v` 版本——本表只收录实跑过的命令。

## 更多速查表（同一作者）

- [grep 速查表](https://github.com/Ezra-Zhao/grep-cheatsheet) — 57 项断言全过
- [awk 速查表](https://github.com/Ezra-Zhao/awk-cheatsheet) — 65 项断言全过
- [find + xargs 速查表](https://github.com/Ezra-Zhao/find-xargs-cheatsheet) — 65 项断言全过
- [systemd 速查表](https://github.com/Ezra-Zhao/systemd-cheatsheet) — 76 项断言全过
- [kubectl 速查表](https://github.com/Ezra-Zhao/kubectl-cheatsheet) — 75 项断言全过
- [tmux 速查表](https://github.com/Ezra-Zhao/tmux-cheatsheet) — 73 项断言全过
- [正则表达式速查表](https://github.com/Ezra-Zhao/regex-cheatsheet) — 100 项断言全过
- [jq 速查表](https://github.com/Ezra-Zhao/jq-cheatsheet) — 48 项断言全过
- [curl 速查表](https://github.com/Ezra-Zhao/curl-cheatsheet) — 46 项断言全过
- [Docker 速查表](https://github.com/Ezra-Zhao/docker-cheatsheet) — 44 项断言全过
- [ffmpeg 速查表](https://github.com/Ezra-Zhao/ffmpeg-cheatsheet) — 37 项断言全过
- [Git 速查表](https://github.com/Ezra-Zhao/git-cheatsheet) — 30 项断言全过
- [SQL 速查表](https://github.com/Ezra-Zhao/sql-cheatsheet) — 30 项断言全过
- [SSH 速查表](https://github.com/Ezra-Zhao/ssh-cheatsheet) — 26 项断言全过
- [Vim 速查表](https://github.com/Ezra-Zhao/vim-cheatsheet) — 22 项断言全过

## License

MIT © 2026 Guangyi Zhao

---

📬 讨论与新表预告：Telegram [t.me/EzraZhao777](https://t.me/EzraZhao777)（新表发布、勘误与选题投票都在这里）
