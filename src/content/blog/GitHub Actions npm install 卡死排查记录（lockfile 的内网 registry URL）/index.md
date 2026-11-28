---
title: GitHub Actions npm install 卡死排查记录（lockfile 的内网 registry URL）
tags: 前端
categories: 前端
date: 2026-07-31 15:08:00
---

这个博客是用 Astro 生成、走 GitHub Actions（`ubuntu-latest`，Node 22）部署到 GitHub Pages 的。某次 push 之后，部署流程卡死在了 `Install dependencies` 这一步，日志页面一片空白，干转了 8 分钟后 npm 自己崩了：

```text
npm error Exit handler never called!
npm error This is an error with npm itself. Please report this error at:
npm error   <https://github.com/npm/cli/issues>
```

没有任何下载进度，也没报具体是哪个包出错。连续重跑了几次，每一次都卡得一模一样。

## 排查踩坑

这个报错看着像 npm 自己的 bug，加上当天我正好动过 CI 配置，最开始排查方向完全歪了。

先是怀疑 action 升大版本出的问题（那天把 `checkout`、`setup-node` 从 v4 升到了 v7），结果回滚回 v4 照样挂。同一次提交里 astro 从 7.1.4 升到 7.1.6，diff 了一下 lockfile 也只是十来个包升了小版本，没加新依赖，不太可能让原本 20 秒的安装直接卡死。接着又把 `npm install` 换成 `npm ci`，补了 fetch 超时和重试参数，还去看了眼 GitHub Status（全绿），全都没用。

五次尝试的结果放一起看就更奇怪了：

| 时间 | actions | 安装方式 | 结果 |
| --- | --- | --- | --- |
| 06:05 | v4 | install | 成功（全程 42 秒） |
| 06:12 | v7 | install | 挂死 8 分钟后崩溃 |
| 06:22 | v7 | ci | 挂死 |
| 06:29 | v7 | ci + fetch 超时 | 挂死 |
| 06:34 | v4（回滚） | install | 挂死 |

06:05 成功那次和 06:12 失败那次，runner 镜像版本（`20260720.247.2`）和 Node 版本（`22.23.1`）完全一样。说明锅不在 action 版本，也不在 npm 子命令上，肯定另有原因。

## 定位根因

转机是在 Action 页面转圈的时候，日志里偶尔闪过了几行公司内网 npm registry 的域名。GitHub 的 runner 怎么会去连我公司内网的源？

马上翻了一下 `package-lock.json`：

```text
$ grep -o '"resolved": "https\?://[^/"]*' package-lock.json | sort | uniq -c
 208 "resolved": "https://registry.npmmirror.com
  96 "resolved": "https://npm.internal.example.com
```

里面有 96 个包的下载地址指向了公司内网源（这里脱敏成 `npm.internal.example.com`）。回头看挂死前最后一次成功部署的 lockfile，304 个包全都是 `registry.npmmirror.com`，时间线完全对得上。

为了彻底确认，专门跑了一次诊断 workflow，用 `timeout 300` 兜底，开了 `--loglevel=http` 打印每个请求，失败后把 npm debug 日志吐出来，果然全是超时：

```text
http fetch GET https://npm.internal.example.com/unist-util-is/-/unist-util-is-6.0.1.tgz attempt 3 failed with ETIMEDOUT
http fetch GET https://npm.internal.example.com/web-namespaces/-/web-namespaces-2.0.1.tgz attempt 3 failed with ETIMEDOUT
...（几十个包，全部 ETIMEDOUT）
```

原因到这就很清楚了：`package-lock.json` 的 `resolved` 字段会直接记录安装时用的 registry 地址。我那天在公司网络下跑了 `npm update`，就把内网源地址带进了 lockfile 并提交到了仓库；CI 拿着这份 lockfile 去下包，自然连不上公司内网。

之所以排查了这么久，主要是 npm 本身的两个坑把现象掩盖了。一是 npm 没有请求级超时，遇到 TCP 不可达的地址不会快速报错，而是闷声挂起重试，默认日志级别下又一行不打，页面上看着就像卡死（官方仓库里 `npm/cli#7657`、`#8294`、`#9386` 几个 issue 挂了好几年了）。二是 `Exit handler never called!` 其实只是异常退出时的附带 bug，把真正的网络超时错误吞掉了，导致一开始全往 npm 和 Node 版本上去猜。

## 解决

先把 `package-lock.json` 里那 96 条内网地址统一替换回公共镜像（包内容一致，integrity 哈希不会变），本地 `npm ci` 验证通过。

顺手在仓库根目录加了个 `.npmrc` 把源写死，省得以后换台电脑或换个网络环境跑更新时又把内网地址混进 lockfile：

```text
registry=https://registry.npmmirror.com
```

提交 push 后，部署 42 秒跑完，恢复正常。
