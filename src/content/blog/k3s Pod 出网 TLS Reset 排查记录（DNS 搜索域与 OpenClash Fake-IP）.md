---
title: "k3s Pod 出网 TLS Reset 排查记录：DNS 搜索域与 OpenClash Fake-IP"
tags: HomeLab
categories: HomeLab
date: 2026-07-26 12:08:00
---

HomeLab 的 Ubuntu VM（`192.168.31.119`）上同时跑着 k3s v1.36.2 和 Docker，网关是 OpenWrt 旁路由上的 OpenClash（fake-ip 模式，`198.18.0.0/16`）。

## 现象

周末把 PaperMind（Go 后端 + React 前端 + PostgreSQL + Redis）迁到 k3s 上。部署挺顺利，四个 Pod 全是 Running，前端也能打开，结果一联调就出问题：上传论文报处理失败，AI 对话也没反应。这也是这套 OpenClash fake-ip 环境让我踩的第二个坑。

翻后端日志，前面几步都正常，唯独最后调阿里云 dashscope 的 Embedding API 时连接断了（EOF）：

```text
论文 d8845d12-... 解析完成，识别出 18 个章节
论文 d8845d12-... 切片完成，共 18 个 chunks
论文 d8845d12-... Embedding 失败: 请求 Embedding API 失败:
  Post "https://dashscope.aliyuncs.com/api/v1/services/embeddings/...": EOF
```

AI 对话也是调 dashscope，所以一起挂了。

## 排查过程

先钻进 Pod 里手动测了一下：

```bash
kubectl -n papermind exec deploy/papermind -- sh -c \
  'wget -q -O /dev/null -T 10 https://dashscope.aliyuncs.com'
# SSL_connect: Connection reset by peer（3/3 复现）
```

访问 dashscope、aliyun.com 全是 TLS reset。但用 `nc -z <IP> 443` 测端口却能通，也就是说 TCP 握手能过去，一发 TLS ClientHello 就被掐断。

第一反应还是怀疑 OpenClash fake-ip 劫持，于是分几种出口路径做了个对照测试：

| 出口路径 | dashscope（国内直连） | google（走代理） |
|---|---|---|
| 宿主机 | 正常 | 正常 |
| Docker 容器（docker0 NAT） | 正常 | 正常 |
| k3s Pod + `hostNetwork: true` | 正常 | 正常 |
| k3s 普通 Pod（cni0 NAT） | TLS reset | TLS reset |

Docker 容器同样经过 OpenClash，连走代理的 google 都没问题，唯独普通 k3s Pod 走 cni0 这一条路不通，说明 OpenClash 代理本身是正常的，问题出在 k3s Pod 网络这边。

排查的时候还注意到一个很怪的现象：在 Pod 里反复解析 `dashscope.aliyuncs.com`，有时候拿到真实 IP，有时候拿到 `198.18.x.x` 的 fake-ip。难怪之前刚部署完测着能通，联调时又突然挂了。

查了下宿主机的 DNS 配置：

```bash
resolvectl dns ens18
# Link 2 (ens18): 192.168.31.2  8.8.8.8  192.168.31.1   <- 三个上游
```

问题出在 netplan 上：当时 `dhcp4: true` 和静态 DNS 配置同时存在，静态写了 `192.168.31.2` 和 `8.8.8.8`，DHCP 又从路由器领回来一个 `192.168.31.1`。三个上游被 `systemd-resolved` 轮着查，问到 OpenClash（`.2`）就回 fake-ip，问到 `.1` 或 `8.8.8.8` 就回真实 IP。

把 netplan 改成 `dhcp4: false`、DNS 只留 `192.168.31.2` 之后，顺带发现宿主机 `/etc/resolv.conf` 里的 `search lan` 也不见了（它原本是 DHCP 下发的本地域名）。建个新 Pod 复测了一下，dashscope 和 google 居然全通了。绕了一圈，真正搞事的是这个 `search lan`。

## 原因分析

把整个链路串起来看就很清楚了：

1. 路由器下发 DHCP 时，除了 IP 还会附带一个本地域名选项（OpenWrt 和不少路由器默认就是 `lan`）；
2. `systemd-resolved` 会把 `lan` 写进宿主机 `/etc/resolv.conf` 的 `search lan`；
3. kubelet 创建 Pod 时会直接继承宿主机的搜索域，Pod 里的 `/etc/resolv.conf` 长这样：

   ```text
   search papermind.svc.cluster.local svc.cluster.local cluster.local lan
   options ndots:5
   ```

4. 受 `ndots:5` 影响，点号数量不到 5 个的域名都会先拼接搜索域逐个查一遍。解析 `dashscope.aliyuncs.com` 时，实际查询顺序是：

   ```text
   dashscope.aliyuncs.com.papermind.svc.cluster.local  -> NXDOMAIN
   dashscope.aliyuncs.com.svc.cluster.local            -> NXDOMAIN
   dashscope.aliyuncs.com.cluster.local                -> NXDOMAIN
   dashscope.aliyuncs.com.lan                          -> 被直接应答，搜索停在这
   ```

5. 正常 DNS 遇到 `dashscope.aliyuncs.com.lan` 这种不存在的域名会回 `NXDOMAIN`，解析器才会继续去查绝对域名。但在 mihomo 的 fake-ip 模式下，只要没命中 DIRECT 规则，它不管域名存不存在都会直接回一个 `198.18.x.x`。解析器拿到这个假 IP 后以为查到了，不再继续往下查，直接拿它建连；OpenClash 反查 fake-ip 映射表，发现对应的是个压根不存在的 `.lan` 域名，直接掐断连接，应用层就收到了 EOF/RST。

PS：`.cluster.local` 不会被 OpenClash 拦截，是因为这类域名在 k8s 集群内就被 CoreDNS 直接处理响应了，根本不会发给 OpenClash。

顺便把排查过程中的几个疑问也对上了号：
- 为什么只有 k3s Pod 中招：Docker 容器和宿主机默认是 `ndots:1`，`dashscope.aliyuncs.com` 超过 1 个点，直接查绝对域名，压根不走搜索域。
- 为什么 `nc -z` 能通：透明代理会自己先代答 TCP SYN，握手看着成功了，等真正发 TLS ClientHello、需要反查域名映射时才断开。
- 为什么时好时坏：之前三个 DNS 上游混着查，正好命中 `.1` 或 `8.8.8.8` 的时候就不会撞上 fake-ip。

## 修复

```bash
# 1. 修改 netplan：关掉 DHCP（dhcp4: false），nameservers 只留 192.168.31.2
sudo netplan apply

# 2. 防止 cloud-init 重启后把网络配置改回去
echo 'network: {config: disabled}' | sudo tee /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg

# 3. 重建 Pod（resolv.conf 是在 Pod 创建时生成的，不重建不会更新）
kubectl -n papermind rollout restart deploy/papermind
```
