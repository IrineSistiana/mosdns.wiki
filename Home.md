# mosdns

- [mosdns](#mosdns)
  - [功能概述](#功能概述)
  - [插件概述](#插件概述)
  - [如何配置](#如何配置)
  - [安装](#安装)
    - [Windows 一键脚本安装教程](#windows-一键脚本安装教程)
    - [Openwrt init 脚本安装教程](#openwrt-init-脚本安装教程)
    - [命令行一键安装成系统服务(多平台通用)](#命令行一键安装成系统服务多平台通用)
    - [Docker](#docker)
    - [其他](#其他)
  - [命令帮助](#命令帮助)
  - [其他项目](#其他项目)
    - [mosdns-cn](#mosdns-cn)

---

## 功能概述

mosdns 是一个插件化"可编程"的 DNS 转发/分流器。用户可以按需拼接插件，搭建专属于自己的 DNS 转发器。

## 插件概述

以下是自带插件的功能。详细参数说明在: [wiki/Plugin](https://github.com/IrineSistiana/mosdns/wiki/Plugin)

- 服务器插件:
  - `server`: 可以启动 DNS 服务器。支持常见的 UDP, TCP, DoT, DoH(RFC 8484) 协议。还支持 HTTP (没有 TLS 的 DoH, 用于配合反向代理)。
- 匹配器插件:
  - `query_matcher`: 可以匹配请求的来源 IP，域名，QTYPE 和 QCLASS。
  - `response_matcher`: 可以匹配应答的 RCODE，CNAME 域名，A 和 AAAA 的 IP。
- 可执行插件:
  - 转发请求至上游服务器
    - 有两个插件，均支持 UDP，TCP，DoT，DoH 协议。
    - `forward`: 还支持 bootstrap，IP 测速，最新的 DoQ 协议。
    - `fast_forward`: 还支持 Socks5 代理。支持自定义 CA。
  - 常用功能
    - `cache`: 可以缓存应答。
      - 支持使用 Redis 作为外部缓存。重启程序不会丢缓存。
      - 支持 lazy cache 机制，可以优化糟糕网络环境下的应答响应时间。
    - `_single_flight`: 可以去除(自动合并)重复请求。
    - `hosts`: 域名映射 IP。支持映射多 IP。域名支持正则匹配等多种匹配模式。
    - `_prefer_ipv4/6`: 让下游优先使用双栈域名的 IPv4/6 地址。
      - 相比强行屏蔽所有 IPv6/4 请求的方法，`_prefer_ipv4/6` 不会影响纯 IPv6/4 域名。
    - `ecs`: 可以在请求上附加 ECS。ECS 可以自动使用客户的 IP 地址，也可以使用预设地址。支持自定义地址掩码长度。
    - `blackhole`: 可以丢弃应答。可以生成空应答。也可以生成包含特定 IP 应答(这个功能在其他软件可能叫做 `fake ip`)。常用于屏蔽 IPv6，广告域名等。
    - `ttl`: 修改应答的 TTL。
  - 动态路由
    - `ipset`: 将应答 IP 写入 ipset。
    - `nftset`: 将应答 IP 写入 nftables set。
  - 其他
    - `arbitrary`: 自定义应答。
    - `bufsize`: 可以修改请求的 EDNS0 的 UDP 负载大小。防止 UDP 碎片。
    - `padding`: 可以将 DNS 报文填充至固定长度，防止流量分析。

如果自带插件无法满足需求，还可以添加自己编写的插件到 mosdns 内，只需实现相应 interface 即可。详见: [wiki/AddNewPlugin](https://github.com/IrineSistiana/mosdns/wiki/AddNewPlugin)

## 如何配置

配置说明和示例，详见: [wiki/Configuration](https://github.com/IrineSistiana/mosdns/wiki/Configuration)

## 安装

### Windows 一键脚本安装教程

1. 下载 release 预编译包，并将里面所有文件解压。
2. 准备好配置文件 `config.yaml` 和相关资源文件(如果有)，和 `mosdns.exe` 放在同一目录。
3. 以管理员权限运行 `service_control.bat`。按提示安装。
4. 将系统 DNS 服务器的地址设成 mosdns 的监听地址。可以使用 [YogaDNS](https://yogadns.com/)，免费易用但非开源。

### Openwrt init 脚本安装教程

*注: 以下步骤在只在官方 OpenWrt 19.07/21.02 验证过。其他修改版本不一定适用。*

1. 将这个脚本 [mosdns-init-openwrt](https://github.com/IrineSistiana/mosdns/blob/master/scripts/openwrt/mosdns-init-openwrt) 下载并保存，放在 OpenWrt 的 `/etc/init.d/`。
2. 下载 release 预编译包，并将里面所有文件解压。
3. 将 `mosdns` 程序放在 Openwrt 的 `/usr/bin/`。
4. 将配置文件和资源文件等放在 Openwrt 的 `/etc/mosdns/`。
5. 将配置文件中 mosdns 的监听地址设为为 `:5353`。
6. 执行

    ```bash
    chmod 755 /usr/bin/mosdns
    chmod 755 /etc/init.d/mosdns-init-openwrt
    /etc/init.d/mosdns-init-openwrt enable
    /etc/init.d/mosdns-init-openwrt start
    ```

7. 修改 dnsmasq 设置，使用 mosdns 作为上游。
   1. 进入 Openwrt Luci 网页控制台，找到 dnsmasq 的设置页：`Network` -> `DHCP and DNS`
   2. 在 `General Settings` 栏，找到 `DNS forwardings` 选项，填入 `127.0.0.1#5353`。
   3. 在 `Resolv and Hosts Files` 栏，勾选 `Ignore resolve file`。不让 dnsmasq 使用来自运营商通告的 DNS 服务器。

### 命令行一键安装成系统服务(多平台通用)

在 `Windows XP+, Linux/(systemd | Upstart | SysV), and OSX/Launchd` 平台。可以使用 `mosdns -s install -c config.yaml` 命令一键将 mosdns 安装至系统服务。`-s` 用法详见下文[命令帮助](#命令帮助)。

### Docker

Docker 可以 `docker pull irinesistiana/mosdns`，目前提供 `linux/amd64`, `linux/arm/v7`, `linux/arm64` 的镜像。基于 `alpine:latest`，镜像大小约 8M。详见: [Docker hub](https://hub.docker.com/r/irinesistiana/mosdns)。

### 其他

其他平台使用教程待补充。mosdns 为单一二进制文件。无依赖。理论上使用命令行即可运行。

欢迎补充....

## 命令帮助

运行主程序

- `-c string` (可选)
  - 配置文件路径，默认 `config.yaml`。
- `-dir string` (可选)
  - 指定工作目录(一般是放配置文件和格外资源的目录)。
- `-dir2exe` (可选，不可与 `-dir` 同时使用)
  - 使用程序所在的目录作为工作目录。

其他小工具命令(一次只能用一个)

- "一键"安装/控制系统服务: `-s [install|uninstall|start|stop|restart]`
  - 可用于 `Windows XP+, Linux/(systemd | Upstart | SysV), and OSX/Launchd` 平台。
  - 需要管理员或 root 权限。
  - `install` 可以和 `-c`，`-dir` 连用，作为程序启动时用的的参数。无 `-dir` 会默认使用程序所在的目录作为工作目录。
  - e.g. `mosdns -s install` (如果配置文件和资源跟 mosdns 在同一目录)
  - e.g. `mosdns -s install -c /etc/mosdns/config.yaml -dir /etc/mosdns` (如果配置文件和资源跟 mosdns 不在同一目录)
  - 安装成功后需手动 `mosdns -s start` 启动服务才能使用。(只需手动启动一次。因为服务只会跟随系统自启，安装成功后并不会)
  - 如需卸载 mosdns，`mosdns -s stop` + `mosdns -s uninstall`。
- RFC 7766 连接复用测试: `-probe-server-timeout [protocol://ip:port]`
  - 探测服务器是否支持连接复用，以及其空连接保持时间。支持 `tcp` 和 `tls` 服务器。
  - e.g. `-probe-server-timeout tcp://223.5.5.5:53`
  - e.g. `-probe-server-timeout tls://223.5.5.5:853`
- 转换 v2ray 数据文件成文本文件: `-conv-v2ray-domain/ip-dat string`
  - 如果不指明类别，则所有类别都会被转换。
  - e.g. `-conv-v2ray-domain-dat ./geosite.dat:cn`
  - e.g. `-conv-v2ray-ip-dat ./geoip.dat`
- 匹配器性能测试(仅供娱乐): `-bench-domain/ip-matcher string`
  - 可以是文本文件或 v2ray 资源文件。
  - e.g. `-bench-domain-matcher ./geosite.dat:cn`
  - e.g. `-bench-ip-matcher ./ip.list`
- 生成一个配置文件模板至该路径: `-gen string`
  - e.g. `-gen ./config-template.yaml`

## 其他项目

### [mosdns-cn](https://github.com/IrineSistiana/mosdns-cn)

mosdns-cn 的设计思路是“极简配置，极速上手”。适用于没什么特殊需求的终端设备。

- 无需专业知识，无需折腾配置文件。只需一行命令。三分钟开箱即用。
- 可作为简单转发器使用。也可以本地/远程 DNS 分流。会同时根据域名和 IP 分流，更准确。
- 因为 mosdns-cn 基于 mosdns 的插件构建，所以包括了 mosdns 诸多常用功能和特性。
  - lazy cache, 外部 cache，hosts, 修改应答的 TTL，广告屏蔽，socks5，连接复用...

---
