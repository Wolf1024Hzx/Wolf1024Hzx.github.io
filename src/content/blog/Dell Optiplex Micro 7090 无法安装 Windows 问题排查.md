---
title: Dell Optiplex Micro 7090 无法安装 Windows 问题排查
tags: HomeLab
categories: HomeLab
date: 2026-03-21 16:29
---

给实验室的迷你主机 Dell Optiplex Micro 7090 装系统时遇到一个挺常见的小坑：用 Windows 启动盘装系统，走到选择安装硬盘那一步，列表是空的，一块盘都识别不到；换成 Ubuntu 启动盘却能正常认出硬盘并完成安装。

## 原因

这类企业级主机在 BIOS 里默认开了硬盘 RAID 模式（即便机器里其实只有一块盘），底层走的是 Intel VMD（Volume Management Device）来接管 SATA 和 NVMe 硬盘。

微软官方的 Windows 安装镜像里默认没打包 Intel VMD 驱动，安装程序自然看不到被 VMD 接管的硬盘；而 Linux 内核早在 2018 年就内置了 VMD 支持，所以 Ubuntu 启动盘直接就能识别。

## 解决

不用费劲往 Windows 安装盘里手动注入 VMD 驱动，直接进 BIOS 把硬盘模式改掉最省事：

1. 重启进入 BIOS；
2. 找到存储设置（Storage）；
3. 把默认的 **RAID** 模式改成 **AHCI**；
4. 保存重启。

改完再从 Windows 启动盘引导，硬盘就能正常识别出来了。
