---
title: Jellyfin 内网高速下载导致 PVE 宿主机网卡崩溃 (Tx Unit Hang)
tags: HomeLab
categories: HomeLab
date: 2026-04-20 12:52
---

迷你主机（HP EliteDesk 800 G4 DM，Intel I219-LM 千兆网卡，`e1000e` 驱动，底层装的 PVE）在千兆内网下，只要从虚拟机里的 Jellyfin 下载大体积视频文件，下到大概 1GB 左右整台宿主机就直接失联。虚拟机和 PVE 的 SSH 全断，只能按电源键硬重启。

接上显示器翻内核日志，能看到熟悉的报错：

- `NETDEV WATCHDOG: transmit queue timed out`
- `detected Tx Unit Hang`

## 原因

这是 Intel `e1000e` 驱动在部分板载千兆网卡上的老毛病。

Linux 为了省 CPU，默认会开网卡的硬件卸载（TSO / GSO 等），不会自己把大块数据切成 1500 字节的标准小包，而是直接丢给网卡硬件去切。平时流量小看不出来，一旦千兆内网跑满速大文件下载，这块网卡在高负载硬件卸载下很容易触发驱动或固件 bug，直接卡死断网。

## 解决

把网卡的硬件卸载关掉，让宿主机 CPU 自己做分包，网卡只负责发包就行。

先看一眼 PVE 宿主机的物理网卡名（一般是 `eno1`、`enp0s31f6` 或 `eth0`）：

```bash
ip a
```

假设是 `eno1`，先用 `ethtool` 临时关掉 TSO、GSO 和 GRO 测一下：

```bash
ethtool -K eno1 tso off gso off gro off
```

关完后再从 Jellyfin 拉大文件，跑满千兆也不会再断网了。

`ethtool` 的修改重启会失效，要持久化的话，编辑 `/etc/network/interfaces`，在对应物理网卡下面补一行 `post-up`：

```text
auto eno1
iface eno1 inet manual
    post-up /sbin/ethtool -K eno1 tso off gso off gro off
```
