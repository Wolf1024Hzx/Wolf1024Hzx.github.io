---
title: SSH 隧道守护工具
tags:
  - HomeLab
  - 后端
categories: HomeLab
date: 2026-11-28 14:15:00
---

之前写过一篇《用存储节点做 SSH 隧道跳板对校园网暴露 Kimi Web》，那次直接在跳板机上写了个 `kimi-tunnel.service`，用 systemd 拉起 `ssh -N -T -L ...` 做常驻转发。

只有一两条隧道的时候这么干挺省事，但后面想转发的服务一多，就得复制粘贴一堆 `.service` 文件。端口散落在不同 unit 里容易撞车，看日志要一个个翻，参数改起来也琐碎。干脆用 Go 写了个小工具 [tunnelctl](https://github.com/Wolf1024Hzx/tunnelctl)：一个静态二进制、一份 YAML 配置、一个 systemd unit，把所有 `ssh -L` 隧道收拢到一个进程里管。

## 整体思路

`tunnelctl` 启动时先读配置做严格校验（拼错字段名、端口越界、重复监听地址、甚至是 `0.0.0.0:8080` 和 `127.0.0.1:8080` 这种通配覆盖冲突都会直接拦下来），校验不通过就以退出码 `1` 退出，不建任何连接。systemd unit 里配了 `RestartPreventExitStatus=1`，配置写错时不会傻傻地每 5 秒无限重启。

配置通过后，每条隧道各自起一个 goroutine 独立运行，互不干扰。某一条隧道的认证挂了、端口冲突了、或者对端断网了，只会按自己的节奏重试，不会拖垮其他隧道。

![tunnelctl 单条隧道状态机（浅色）](./state-light.svg)

![tunnelctl 单条隧道状态机（深色）](./state-dark.svg)

## 具体设计

### 1. 监听端口常驻，断线不释放

以前用 `ssh -L` 配 systemd 时，SSH 一断进程就退出，本地监听端口也跟着释放。如果这时候恰好有别的进程占了那个端口，后面每次重连都会绑定失败。

`tunnelctl` 的做法是启动时把 `local_bind` 绑死，直到进程退出才释放。SSH 断线重连期间，端口依然攥在手里，此时如果有本地请求连进来，accept 之后会直接关掉（并记一条 debug 日志），避免客户端一直挂着等超时。反过来，如果启动时端口就已经被别人占了，这条隧道只会退避重试绑定，不会盲目去拨 SSH 刷一堆无意义的日志。

### 2. 指数退避 + 60 秒稳定窗口

重连间隔从 `restart_sec` 起步，连续失败就翻倍，封顶 `max_restart_sec`，每次再加 ±20% 的随机抖动，避免网络闪断后所有隧道在同一秒一起撞向跳板机。

这里踩过一个小细节：如果只看「有没有握手成功」就复位退避，遇上服务端「握手通过但立刻踢下线」的情况，退避就会一直卡在 5 秒。所以定了一个 60 秒的稳定窗口（`StableUptime`），只有这条 SSH 连接真正存活超过 60 秒后再断开，才会把退避计数清零。

### 3. `golang.org/x/crypto/ssh` 的超时与取消

Go 官方扩展库里的 `ssh.NewClientConn` 本身不接收 `context.Context`，一旦握手卡住或者进程收到 `SIGTERM` 准备优雅停机，很难干脆地打断它。

最后的处理方式是把 `connect_timeout` 当作 TCP 拨号和 SSH 握手的总预算：先算出一个统一的 `deadline`，拨号用 `context.WithDeadline`，连上后给底层 `net.Conn` 设上同一个 `SetDeadline`；同时起一个轻量的监听 goroutine，只要外层 `ctx` 取消，立刻把 `conn.SetDeadline(time.Now())` 设成当前时间，强行唤醒阻塞中的握手读写。握手完成后再把 deadline 清掉。

同样，每条入站连接去打开远端转发通道（`client.DialContext`）时也套了 `connect_timeout`，防止服务端握手正常但一直不应答通道请求，把 goroutine 和 socket 慢慢耗光。

### 4. 保活和 TCP 半关闭

保活逻辑对齐 OpenSSH 的 `ServerAliveInterval` 和 `ServerAliveCountMax`，定时往连接里发 `keepalive@openssh.com` 全局请求。服务端哪怕不支持这个请求，只要回复了 `false` 也算连接活着；连续多次无应答就主动关掉 `ssh.Client`，触发外层重连，专门用来对付 TCP 没断但链路已经黑洞的情况。

转发本身和 `ssh -L` 一致，一条本地 TCP 连接对应一条 `direct-tcpip` 通道，两个 goroutine 双向 `io.Copy`。一端读到 EOF 后调用 `CloseWrite()` 传递半关闭，而不是粗暴直接 `Close()`，避免某些依赖半关闭语义的协议被提前截断。

### 5. 安全

因为是无人值守的后台守护进程，认证只支持无口令私钥，不支持密码登录，也没往配置文件里放密码字段。

主机密钥校验默认开启（`strict_host_key_checking: true`），只读 `known_hosts`、不做自动信任写入。首次部署前需要手动 `ssh-keyscan` 录入主机指纹；如果漏录了，错误日志里会直接打印出可复制的 `ssh-keyscan` 命令，排障省事不少。

## 用起来什么样

精简后的配置大概长这样：

```yaml
tunnels:
  # 监听本机回环，转发内网数据库
  - name: intranet-db
    ssh_host: dba@10.20.30.40
    local_bind: 127.0.0.1:13306
    remote_target: 10.20.5.12:3306
    identity_file: /etc/tunnelctl/keys/id_ed25519_db
    known_hosts_file: /etc/tunnelctl/known_hosts
    server_alive_interval: 30
    server_alive_count_max: 3
    restart_sec: 5

  # 监听 0.0.0.0，把跳板机后的 Web 服务暴露给同网段设备
  - name: bastion-web
    ssh_host: ops@bastion.example.com
    ssh_port: 2222
    local_bind: 0.0.0.0:18080
    remote_target: 127.0.0.1:8080
    identity_file: /etc/tunnelctl/keys/id_ed25519_ops
    known_hosts_file: /etc/tunnelctl/known_hosts
```

上线前先跑一下自检（只校验配置，不绑定端口也不拨号）：

```bash
sudo -u tunnel tunnelctl -config /etc/tunnelctl/config.yaml -validate
```

然后直接交给一个 systemd unit 跑就行。所有日志用 `slog` 写到 stderr（由 journald 收集），每条隧道的日志都带 `tunnel=<name>`，排查哪条隧道出问题直接 `journalctl -u tunnelctl | grep 'tunnel=bastion-web'` 就能拉出完整时间线。

构建时开 `CGO_ENABLED=0` 交叉编译出 `linux/amd64` 和 `linux/arm64` 静态二进制，丢到服务器上没有任何运行时依赖。空闲跑隧道时内存占用就个位数 MB，CPU 几乎是 0。为了验证重连和异常隔离，还用 `golang.org/x/crypto/ssh` 顺手写了个内嵌测试用 SSH Server（`internal/testssh`），把多隧道独立重连、端口冲突恢复、保活黑洞、通道挂起超时和优雅停机都跑进了端到端测试里。

## 目前缺陷

这个工具定位就是替代手写的一堆 `ssh -L` systemd unit，所以不少功能没做：

- 只支持本地转发（`-L`），不支持远程转发（`-R`）和动态代理（`-D`）；
- 不支持配置热重载，增删隧道直接 `systemctl restart`；
- 不读 `~/.ssh/config`，Host 别名和 `ProxyJump` 都不生效；
- 不支持 `ssh-agent`、密码和 FIDO 密钥。

完整的参数说明、systemd unit 和部署步骤都放在 GitHub 仓库里：[Wolf1024Hzx/tunnelctl](https://github.com/Wolf1024Hzx/tunnelctl)。
