---
title: 用存储节点做 SSH 隧道跳板对校园网暴露 Kimi Web
tags: HomeLab
categories: HomeLab
date: 2026-09-03 17:13:00
---

## 背景

实验室有一台 GPU 服务器，平时在上面跑实验，最近挂了一个 kimi web（AI agent 的 Web 前端，监听在 `127.0.0.1:58627`）。

想在校园网里的其他设备（实验室电脑、宿舍电脑）上用浏览器直接连上去，但服务器的业务端口不对外开放，校园网里没法直连它的 58627 端口。

实验室同网段正好有一台 24 小时开机的存储节点 `wolf-storage-node`（Ubuntu Server，就是 HomeLab 系列里那台）。干脆让它当跳板机，用 SSH 隧道把服务器的 58627 端口转发到存储节点上。

## 网络结构

GPU 服务器藏在一个 NAT 网关后面，网关对外地址是 `172.31.233.37`，把 `8022` 端口映射到了服务器的 `22` 端口。

![SSH 隧道网络拓扑（浅色）](./topology-light.png)

![SSH 隧道网络拓扑（深色）](./topology-dark.png)

流量路径就是：`浏览器 -> 存储节点:58627 -> SSH 隧道 -> 服务器 127.0.0.1:58627`。

如果跳板机连不上服务器，才需要反过来让服务器发起 `ssh -R` 反向隧道。这里存储节点能直接访问网关的 8022，所以用跳板机主动发起的正向隧道（`ssh -L`）就行，配置全放在存储节点这边，不用折腾 GPU 服务器。

## 配置过程

### 1. 免密登录

先在存储节点上生成 SSH 密钥对，把公钥塞进服务器的 `~/.ssh/authorized_keys`，然后在存储节点测试一下免密登录：

```bash
ssh -p 8022 <服务器用户名>@172.31.233.37 echo ok
```

### 2. 手动拉隧道测试

先手动跑一次看看通不通：

```bash
ssh -N -p 8022 -L 0.0.0.0:58627:127.0.0.1:58627 <服务器用户名>@172.31.233.37
```

`-N` 表示只做转发、不执行远程命令，敲完回车终端停住不动是正常的，别按 Ctrl-C。本地地址绑 `0.0.0.0` 是为了让校园网里其他机器也能通过存储节点访问；如果只想本机用，改成 `127.0.0.1:58627:...` 就行。

浏览器访问 `http://<存储节点IP>:58627/#token=<token>`，能正常打开页面就说明链路没问题。

### 3. 交给 systemd 常驻

这里没装 autossh，直接用 systemd 的 `Restart=always` 配上 SSH 自带的心跳检测就够用了，少引一个工具：

```bash
sudo tee /etc/systemd/system/kimi-tunnel.service > /dev/null <<'EOF'
[Unit]
Description=SSH tunnel to lab server (kimi web)
After=network-online.target
Wants=network-online.target

[Service]
User=wolf
ExecStart=/usr/bin/ssh -N -T \
    -o ExitOnForwardFailure=yes \
    -o ServerAliveInterval=30 \
    -o ServerAliveCountMax=3 \
    -p 8022 \
    -L 0.0.0.0:58627:127.0.0.1:58627 \
    <服务器用户名>@172.31.233.37
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now kimi-tunnel
```

顺手记一下里面三个 `-o` 参数的作用：
- `ExitOnForwardFailure=yes`：端口转发没建起来时让 ssh 直接退出，交给 systemd 重启，免得进程还活着但隧道其实已经废了；
- `ServerAliveInterval=30`：每 30 秒发一次心跳，防止校园网或 NAT 会话超时把空闲连接掐掉；
- `ServerAliveCountMax=3`：连续 3 次心跳没回应就判定断线并退出重连。

### 4. 检查状态

```bash
systemctl status kimi-tunnel     # active (running)
ss -tln | grep 58627             # 0.0.0.0:58627
```

断网恢复或者存储节点重启后，过几秒隧道会自动拉起来。

## 服务器侧注意

kimi web 那边基本保持默认配置就行：继续监听 `127.0.0.1`（不直接对外暴露端口），保留 bearer token 认证。另外它有 DNS-rebinding 检查，启动时记得加上 `--allowed-host <存储节点IP>`。

以后不用的话，停掉服务并删掉 unit 文件就行（需要的话顺手把服务器 `authorized_keys` 里的公钥也清了）：

```bash
sudo systemctl disable --now kimi-tunnel
sudo rm /etc/systemd/system/kimi-tunnel.service
sudo systemctl daemon-reload
```
