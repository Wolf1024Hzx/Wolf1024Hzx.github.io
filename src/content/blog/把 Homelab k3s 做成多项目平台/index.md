---
title: "把 Homelab k3s 做成多项目平台"
tags: HomeLab
categories: HomeLab
date: 2026-07-30 12:56:00
pinned: true
---

家里目前跑着一套单节点 k3s v1.36.2（部署在 PVE 的 Ubuntu VM 里），公网入口是一台阿里云 ECS，中间用 frp 做内网穿透。

## 背景

上个周末把个人项目 PaperMind（Go 后端 + React 前端 + PostgreSQL/pgvector + Redis）搬上了 HomeLab 的 k3s，走 frp 暴露到了公网。这周打算把第二个项目（对象的个人主页，React + Express/Prisma + PostgreSQL）也放进同一个集群，共用现有的隧道、Ingress 和数据库。

先说下之前给 PaperMind 搭的公网链路：

`浏览器 -> 云服务器 nginx（TLS 终止）-> frp 隧道（9000）-> 家里 k3s 的 Traefik -> 各服务`

当时做这套架构时有三个图省事的决定，后面发现刚好给多项目铺好了路：
- frp 只走纯 TCP 隧道，ECS 上 frps 监听 `127.0.0.1:9000`，TLS 证书和域名分流全交给 ECS 上原本就有的 nginx。这样阿里云安全组不用动，证书也继续由 certbot 统一管。
- Traefik 的 Ingress 没配 Host，只按路径分流（`/paper_mind/` 给前端，`/paper_mind_api/` rewrite 后给后端）。公网想挂 `wolfden.website/paper_mind` 还是换子域名 `papermind.wolfden.website`，集群里一行配置都不用改。
- 当时 PostgreSQL 和 Redis 直接塞进了 `papermind` namespace，跟应用放一块，图的是好删。

## 把数据库和 Redis 抽成集群共享服务

现在上第二个项目，也要用 PostgreSQL。本来想在新项目的 namespace 里另起一套，但单节点 k3s 跑两套 PG 太浪费内存了，不如把 PG 和 Redis 抽成集群共享服务，放进单独的 `database` namespace。

麻烦的地方在于 K8s 资源没法直接跨 namespace 移动，只能在新 namespace 里重建，但数据不能丢。好在底层 PV 是独立于 namespace 的，按下面五步倒腾一遍就能无损迁过去（PG 和 Redis 各操作一次）：

1. 先把原 PV 的回收策略 patch 成 `Retain`（这步必须最先做，不然删 PVC 时数据会跟着没掉）；
2. 删掉旧 namespace 里的 Deployment 和 PVC（停机开始）；
3. 清掉 PV 的 `claimRef`，让 PV 状态变回 `Available`；
4. 在 `database` namespace 里建同名 PVC，把 `volumeName` 指回原 PV，这样会立刻重新 Bound，里面的数据原封不动；
5. 在 `database` namespace 里起新的 Deployment 和 Service，把应用的数据库连接改成 `postgres.database.svc.cluster.local`（停机结束）。

全程不用导数据，PG 和 Redis 各停了一两分钟就迁完了。隔离方式也顺便定下来：PostgreSQL 按项目建各自的库和用户，Redis 共用一个实例和密码，用逻辑库号或 key 前缀区分。

## 接入第二个项目

数据层抽出来之后，部署第二个项目（namespace 叫 `qiao-persona`）就很简单了：

1. `kubectl create namespace`，生成随机密码塞进 Secret；
2. 在共享 PG 里 `CREATE USER` 和 `CREATE DATABASE`；
3. 打镜像、导入 containerd、apply 部署清单；
4. 在 ECS 的 nginx 里加一个 vhost（`qiaoqiao.wolfden.website -> 127.0.0.1:9000`），配一条 DNS 解析。

几个组件之间也没打架：新项目的 Ingress 配了 `Host: qiaoqiao.wolfden.website`，Traefik 会优先匹配带 Host 的规则，PaperMind 原本的纯路径规则自然留在后面兜底；frp 这边因为是纯 TCP 转发，不关心域名，第二个域名进来直接复用 9000 端口，隧道和安全组都不用动；后端 `DATABASE_URL` 指到 `database` namespace 就完事了。

以后再往集群里加新项目，基本就是写一份 k8s 清单、加一个 nginx vhost 再配一条 DNS 的事。

## 目前的架构

现在这台 Ubuntu VM 上同时跑着 Docker 服务群（NPM、Jellyfin、qBittorrent 等）和 k3s 集群，统一走 frp 隧道出公网：

![Ubuntu VM 服务全景（浅色）](./service-overview-light.png)

![Ubuntu VM 服务全景（深色）](./service-overview-dark.png)

公网入口和 k3s 集群内部的分流关系大概这样：

![Homelab k3s 多项目平台架构](./architecture.png)

请求不管是哪个域名进来，都在 ECS 的 nginx 终止 TLS 后进同一条 frp 隧道，由 Traefik 按 Host 和路径分到对应项目的 namespace；两个后端共用 `database` namespace 里的 PostgreSQL 和 Redis（PV 都是 Retain）；像 PaperMind 调外部 LLM API 这类出站请求则直接从集群出去。

后面等存储节点归位了打算扩成多节点，顺便把私有镜像仓库搭起来，现在每次发版都要 `docker save | k3s ctr images import` 手动导镜像，项目一多确实挺烦的。
