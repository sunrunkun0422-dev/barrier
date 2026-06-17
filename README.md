# Barrier 键鼠共享配置教程

这份笔记记录如何用一台 Ubuntu 主机的鼠标键盘控制另一台笔记本。它的效果类似软件 KVM：

```text
[笔记本屏幕]  ← 鼠标跨屏 →  [Ubuntu 主机显示器]
```

它只共享鼠标、键盘和部分剪贴板，不共享视频画面，也不能把一个窗口直接拖到另一台电脑上。

## 配置模板

把下面几项替换成自己的实际值：

```text
Ubuntu 主机屏幕名: <UBUNTU_SCREEN_NAME>
笔记本屏幕名: <LAPTOP_SCREEN_NAME>
Ubuntu 主机 IP: <UBUNTU_LAN_IP>
Barrier 端口: 24800
SSL / Encryption: 关闭
屏幕位置: 笔记本在 Ubuntu 主机左边
```

鼠标移动方式：

```text
从 Ubuntu 屏幕左边滑出 -> 进入笔记本
从笔记本屏幕右边滑出 -> 回到 Ubuntu
```

## 基本原理

Barrier 分为两种角色：

```text
Server: 接鼠标键盘的那台电脑
Client: 被控制的那台电脑
```

我的使用方式是：

```text
Ubuntu 主机: Server
笔记本: Client
```

两台电脑需要在同一个局域网内，例如同一个 Wi-Fi，或者同一个路由器下的有线网络。

## Ubuntu 主机端启动

在 Ubuntu 主机打开终端，运行：

```bash
~/.local/bin/start-barrier-server
```

确认 Server 是否已经监听端口：

```bash
ss -ltnp | grep 24800
```

如果看到类似下面的输出，说明主机端已经启动：

```text
LISTEN 0 3 *:24800 *:*
```

## 笔记本客户端设置

在笔记本上打开 Barrier、Deskflow 或兼容的客户端，设置为 Client 模式。

填写：

```text
Server IP: <UBUNTU_LAN_IP>
Port: 24800
Screen name: <LAPTOP_SCREEN_NAME>
SSL / Encryption: 关闭
```

然后点击 Start / Apply。

如果连接成功，鼠标从 Ubuntu 主机屏幕左边滑出去，就会进入笔记本屏幕。

## 重启服务

如果需要重启 Ubuntu 主机端：

```bash
pkill -f 'barriers'
~/.local/bin/start-barrier-server
```

再次确认：

```bash
ss -ltnp | grep 24800
```

## 查看 Ubuntu 当前 IP

如果某天连接不上，先确认 Ubuntu 主机 IP 有没有变化：

```bash
ip -4 addr show scope global
```

找到类似这一行：

```text
inet <UBUNTU_LAN_IP>/<PREFIX>
```

如果 IP 变了，就把笔记本客户端里的 `Server IP` 改成新的 IP。

## 修改屏幕方向

配置文件位置：

```text
~/.local/share/barrier/.barrier.conf
```

当前配置含义是：笔记本在 Ubuntu 左边。

```text
section: links
    <UBUNTU_SCREEN_NAME>:
        left = <LAPTOP_SCREEN_NAME>
    <LAPTOP_SCREEN_NAME>:
        right = <UBUNTU_SCREEN_NAME>
end
```

如果要改成笔记本在 Ubuntu 右边：

```text
section: links
    <UBUNTU_SCREEN_NAME>:
        right = <LAPTOP_SCREEN_NAME>
    <LAPTOP_SCREEN_NAME>:
        left = <UBUNTU_SCREEN_NAME>
end
```

改完后重启服务。

## 常见问题

### 连接不上

优先检查三件事：

```text
1. 两台电脑是否在同一个局域网
2. 笔记本客户端的 Screen name 是否完全等于 <LAPTOP_SCREEN_NAME>
3. 笔记本客户端是否关闭了 SSL / Encryption
```

在笔记本上测试能否访问 Ubuntu：

```bash
ping <UBUNTU_LAN_IP>
```

如果能 ping 通但连不上，检查 Ubuntu 是否监听端口：

```bash
ss -ltnp | grep 24800
```

### 防火墙拦截

如果 Ubuntu 开了防火墙，需要允许 Barrier 端口：

```bash
sudo ufw allow 24800/tcp
```

### Zeroconf 报错

如果看到类似：

```text
无法启动 zeroconf: SOCKSv5 command not supported
```

可以忽略自动发现，直接手动填写 Server IP。Barrier/Deskflow 不依赖 Zeroconf 才能工作。

我的启动脚本已经清理了代理环境变量，避免 Barrier 把局域网发现流量发到 SOCKS 代理里。

### VS Code Snap 环境导致 GUI 启动异常

如果从 Snap 版 VS Code 里启动 Barrier，可能会混入 `/snap/code/...` 的动态库路径，导致 GUI 报动态库错误。

解决方式是使用已经准备好的包装脚本：

```bash
~/.local/bin/barrier-user
```

或者直接启动后台 Server：

```bash
~/.local/bin/start-barrier-server
```

## 相关文件

```text
Barrier GUI:
~/.local/bin/barrier-user

Barrier Server:
~/.local/bin/start-barrier-server

Server 配置:
~/.local/share/barrier/.barrier.conf
```

## 一句话版

Ubuntu 主机执行：

```bash
~/.local/bin/start-barrier-server
```

笔记本客户端填：

```text
Server IP: <UBUNTU_LAN_IP>
Port: 24800
Screen name: <LAPTOP_SCREEN_NAME>
SSL / Encryption: 关闭
```

然后从 Ubuntu 屏幕左边滑出鼠标即可进入笔记本。
