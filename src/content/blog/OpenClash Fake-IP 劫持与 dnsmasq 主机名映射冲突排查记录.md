---
title: OpenClash Fake-IP 劫持与 dnsmasq 主机名映射冲突排查记录
tags: HomeLab
categories: HomeLab
date: 2026-07-23 23:22:44
---

## 背景

先简单提一下 HomeLab 的网络环境（详细配置见《HomeLab 配置》和《HomeLab 内网 HTTPS 无感访问配置纪录》）：

- 小米路由器（`192.168.31.1`）下发 DHCP，DNS 指向 OpenWrt 旁路由（`192.168.31.2`）。
- OpenWrt 的 dnsmasq 配了部分 `*.wolfden.website` 子域名的主机名映射，指到 Ubuntu 服务节点（`192.168.31.119`）上的 Nginx Proxy Manager。
- OpenWrt 上跑着 OpenClash（Mihomo 内核，TUN + Fake-IP 模式），白名单里只加了 Ubuntu 服务节点这一台机器，它的外网流量走代理，局域网其他设备直连。

## 现象

在 Ubuntu 服务节点上准备 k3s 环境时，顺手查了下内网域名：

```bash
dig +short git.wolfden.website
# 返回 198.18.0.26，而不是主机名映射里的 192.168.31.119
```

`198.18.0.0/15` 是 Clash/Mihomo 的 Fake-IP 段，`curl -sI https://git.wolfden.website` 也直接报错。但奇怪的是，局域网里手机和电脑用同样的域名访问完全正常。

当时怀疑两种可能：要么是 `git.wolfden.website` 在 OpenWrt 里漏配了映射，查询落到了 OpenClash；要么是 OpenClash 对白名单设备的 DNS 劫持发生在 dnsmasq 主机名映射之前，哪怕配了映射也没用。

## 排查验证

直接在 Ubuntu 节点上拿 `dig` 问 OpenWrt（`192.168.31.2`），测了几个不同状态的域名：

| 域名 | 返回 IP | TTL | 判定 |
| ---- | ---- | ---- | ---- |
| git.wolfden.website | 198.18.0.26 | 1 | fake-ip |
| homepage.wolfden.website（已配映射） | 198.18.0.36 | 1 | fake-ip |
| test123.wolfden.website（肯定没配） | 198.18.0.37 | 1 | fake-ip |
| wolfden.website（apex） | 198.18.0.38 | 1 | fake-ip |

这些返回结果的 TTL 全是 1，很典型是 Mihomo Fake-IP 的特征（dnsmasq 本地映射一般是 TTL 0，公网解析通常是几百上千）。

再拿小米路由器（`192.168.31.1`）当对照组测了一遍：几个子域名都回 `NXDOMAIN`（公网本来就没配记录），根域名正常返回公网 IP（TTL 600）。说明问题只出在 OpenWrt 这一层。

接着用 `curl` 和 `ip route` 看了一下实际发包行为：

```bash
curl -sv https://git.wolfden.website
# TCP Connected to 198.18.0.26:443 ... SSL_ERROR_SYSCALL (35)

ip route get 198.18.0.26
# via 192.168.31.2
```

流量果然先到了 OpenWrt 的 Mihomo。Mihomo 拿 Fake-IP 反查出域名 `git.wolfden.website`，再去公网解析，结果公网返回 `NXDOMAIN`，握手就直接断了。

## 结论

`homepage.wolfden.website` 是明确配过主机名映射的，照样拿到 TTL=1 的 Fake-IP，所以不是漏配的问题。

对白名单里的这台 Ubuntu 节点，DNS 请求在走到 dnsmasq 主机名映射之前就被 OpenClash 劫持给了 Mihomo（53 端口重定向或 dnsmasq 上游整体指给了 Mihomo）。局域网其他设备不在白名单里，走的还是正常的 dnsmasq 流程，所以能拿到 `192.168.31.119`。

## 处理方式

其实也可以在 Mihomo 里配 `hosts`，或者用 `fake-ip-filter` 加 `nameserver-policy` 把内网域名指回 dnsmasq。但那样相当于要在 OpenWrt 和 Clash 里各维护一份内网域名映射，以后新增服务肯定会忘掉一边，配置迟早对不上。

最后决定不修了，定个简单的约定：在这台 Ubuntu VM 上（包括里面的 k3s Pod）访问本机服务，一律用 `127.0.0.1:端口` 或 `192.168.31.119:端口`，不走 `*.wolfden.website` 域名；域名留给白名单外的其他内网设备用。

## PS

这个结论顺带把 2026 年 6 月的一个旧坑也解释通了。当时给 Gitea 的 `act_runner` 注册实例，填 `--instance https://git.wolfden.website` 一直报 `"Cannot ping the Gitea instance server"`，换成 `http://127.0.0.1:3001` 立马就好。那时还以为是 NPM 对 RPC 接口兼容性有问题，现在看大概率也是 Fake-IP 导致的，域名解析成了 `198.18.x.x`，流量根本没回到本机。
