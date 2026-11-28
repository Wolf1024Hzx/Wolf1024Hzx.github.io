---
title: 把 Kimi Web 服务接到公网域名（SSH 反向隧道 + nginx）
tags: HomeLab
categories: HomeLab
date: 2026-09-17 15:53
---

## 背景

实验室 GPU 服务器上跑着 kimi web（AI agent 的 Web 前端，监听在 `127.0.0.1:58627`）。之前已经用存储节点搭过校园网内的访问链路（见《用存储节点做 SSH 隧道跳板对校园网暴露 Kimi Web》），这次纯粹是手痒，想试着把它挂到公网子域名上。折腾通之后，出于安全考虑已经关掉了。

手里有一台阿里云 ECS（Ubuntu 24.04，`wolfden.website` 的公网入口，上面本来就跑着 nginx 和 certbot）。思路很直接：从实验室服务器打一条 SSH 反向隧道，把 `58627` 映射到 ECS 本机的回环端口，再由 nginx 配个子域名反代出去。

整条链路大概这样：

```
浏览器 -> https://kimi.wolfden.website (DNS -> ECS)
       -> ECS nginx (TLS 终止) -> 127.0.0.1:9001
       -> SSH 反向隧道 -> 实验室服务器 127.0.0.1:58627
```

## 具体步骤

### 1. 配 SSH 免密和别名

在实验室服务器的 `~/.ssh/config` 里加上 ECS 的连接配置：

```
Host aliyun-ecs
    HostName <ECS公网IP>
    Port <端口>
    User <用户名>
```

### 2. 拉起反向隧道

```bash
ssh -N -R 127.0.0.1:9001:127.0.0.1:58627 aliyun-ecs \
  -o ExitOnForwardFailure=yes -o ServerAliveInterval=30 -o ServerAliveCountMax=3
```

这里用的 `-R` 和之前存储节点那篇的 `-L` 方向正好反过来，是把 ECS 的 `127.0.0.1:9001` 映射回实验室服务器的 `58627`。因为 nginx 就跑在 ECS 本机，隧道口直接绑 `127.0.0.1` 就行，既不用开 `GatewayPorts`，阿里云安全组也不用多放端口。后面三个 `-o` 参数直接沿用上次的保活配置。

拉起来之后，在 ECS 上试一下能不能通：

```bash
curl -s -o /dev/null -w '%{http_code}' http://127.0.0.1:9001/
```

返回 200 就说明隧道通了。

### 3. 用 certbot 签证书

先给域名加一条 A 记录 `kimi` 指向 `<ECS公网IP>`，nginx 里先写好 80 端口的配置并 reload，然后直接跑：

```bash
sudo certbot --nginx -d kimi.wolfden.website
```

这种单个子域名走 HTTP-01 验证最省事，不用像之前 HomeLab 里用 NPM 签泛域名证书那样去配 DNS API 加 TXT 记录。只要 A 记录已经生效、80 端口公网能访问，`--nginx` 插件会自动处理 `/.well-known/acme-challenge/<token>` 的校验，后续也会自动续期。

### 4. 补全 nginx 反向代理

certbot 自动生成 443 端口的 server 块之后，往里面补上 `location /`：

```nginx
location / {
    # SSH 反向隧道 -> 实验室服务器 kimi web
    proxy_pass http://127.0.0.1:9001;

    # WebSocket 支持（kimi web 需要）
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";

    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;

    # 长连接和流式输出：关缓冲、拉长超时
    proxy_buffering off;
    proxy_read_timeout 3600s;
    proxy_send_timeout 3600s;
}
```

### 5. kimi web 允许新域名

最后别忘了在 kimi web 启动参数里加上 `--allowed-host kimi.wolfden.website`，不加的话会被它的 DNS-rebinding 检查拦下来。

跟之前存储节点那条 `-L` 正向隧道比起来，这条反向隧道多了一跳公网回源，延迟会高一点，但胜在离开校园网也能直接用域名打开。试通验证完后就把隧道和站点停掉了，留份记录备忘。
