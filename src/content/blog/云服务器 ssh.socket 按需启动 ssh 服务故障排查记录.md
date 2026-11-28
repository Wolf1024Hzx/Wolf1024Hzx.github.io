---
title: 云服务器 ssh.socket 按需启动 ssh 服务故障排查记录
tags: HomeLab
categories: HomeLab
date: 2026-04-07
---

阿里云 ECS（Ubuntu 24.04.2 LTS），SSH 端口改成了 2022，之前一直是靠 `ssh.socket` 按需拉起 `ssh.service`，用得好好的。今天本地 SSH 客户端突然连不上了，报错如下：

- `由于目标计算机积极拒绝，无法连接。(os error 10061)`
- `Agent auth selected, but no running Agent process is found`

确认阿里云安全组已经放行 2022，只好先从控制台走救援模式登进去查。

## 排查过程

先看下 SSH 相关的服务和安装包状态：

```bash
systemctl list-unit-files | grep -i ssh
dpkg -l | grep openssh-server
```

`openssh-server` 装得好好的，状态是 `ssh.service`（disabled）、`ssh.socket`（enabled），确实是 systemd 的 socket 按需启动模式。

接着查 `ssh.socket` 的状态和 2022 端口监听情况：

```bash
systemctl status ssh.socket
ss -tulnp | grep 2022
```

`ssh.socket` 是 `active (listening)`，但端口只监听了 `[::]:2022`（只有 IPv6，没有 `0.0.0.0:2022`）。公网 SSH 连接基本走的都是 IPv4，服务器没在 IPv4 上监听，自然直接拒绝连接。

于是试着修改 `/etc/systemd/system/ssh.socket.d/override.conf`，把 IPv4 监听加上（顺手踩了个坑，多写了一行 `Accept=yes`）：

```ini
[Socket]
ListenStream=
ListenStream=0.0.0.0:2022
ListenStream=[::]:2022
Accept=yes
```

重载重启后看端口：

```bash
sudo systemctl daemon-reload
sudo systemctl restart ssh.socket
ss -tulnp | grep 2022
```

这时 `0.0.0.0:2022` 和 `[::]:2022` 都监听起来了，`ssh.socket` 也是 `active (listening)`，但本地还是连不上。

为了排除 sshd 本身、防火墙或安全组的问题，先临时切回常驻的 `ssh.service` 试一下：

```bash
sudo systemctl stop ssh.socket
sudo systemctl disable ssh.socket
sudo sshd -t
```

`sshd -t` 报了句 `Missing privilege separation directory: /run/sshd`，先不管它，直接起 `ssh.service`：

```bash
sudo systemctl start ssh
sudo systemctl enable ssh
ss -tulnp | grep 2022
```

端口监听正常，本地客户端立刻就连通了。说明 sshd 本身和网络链路都没问题，坑全在 `ssh.socket` 的配置上。

回头翻了一下当天的日志：

```bash
sudo journalctl -u ssh.socket -u ssh.service --since today | grep -i 'error\|fail\|warn'
```

看到三条报错：

1. `ssh.socket: Failed to set socket on service: Invalid argument`
2. `ssh.socket: Failed with result 'resources'`
3. `dispatch_protocol_error: type 80 seq 3 [preauth]`

前两条是因为我在 `override.conf` 里加了 `Accept=yes`。这个参数表示按单连接启单实例，需要配套的 `ssh@.service` 模板，Ubuntu 默认并没有这个模板，systemd 没法把连接交给 sshd，直接就拒了。至于客户端那句 `protocol_error` / Agent 提示，只是本地没开 SSH Agent，跟服务端没关系。

其他日志里没看到更有价值的报错，所以最初为什么好端端的 `ssh.socket` 突然只剩 IPv6 监听、导致今天连不上，暂时也没法确定。

## 临时处理

懒得继续跟 `ssh.socket` 纠缠了，直接把它屏蔽掉，改成常驻的 `ssh.service`：

```bash
# 彻底屏蔽 socket 模式，避免冲突
sudo systemctl stop ssh.socket
sudo systemctl disable ssh.socket
sudo systemctl mask ssh.socket

# 启用常驻 ssh.service，设置开机自启
sudo systemctl unmask ssh
sudo systemctl enable --now ssh

systemctl status ssh
ss -tulnp | grep 2022
```

跑完 `ssh.service` 处于 `active (running)`，`0.0.0.0:2022` 和 `[::]:2022` 都正常监听，本地 SSH 恢复连接。
