# mosdns

版本: v3.5.0

[历史版本](https://github.com/IrineSistiana/mosdns/wiki/Home/_history)

- [mosdns](#mosdns)
  - [功能概述](#功能概述)
  - [插件概述](#插件概述)
  - [如何配置](#如何配置)
  - [使用](#使用)
    - [命令行一键安装成系统服务(多平台通用)](#命令行一键安装成系统服务多平台通用)
    - [Docker](#docker)
    - [Windows 一键脚本安装教程](#windows-一键脚本安装教程)
    - [Openwrt 安装通用教程](#openwrt-安装通用教程)
    - [其他](#其他)
  - [命令帮助](#命令帮助)
  - [其他项目](#其他项目)
    - [mosdns-cn](#mosdns-cn)
    - [cfdohpw](#cfdohpw)

---

## 功能概述

mosdns 是一个插件化"可编程"的 DNS 转发/分流器。用户可以按需拼接插件，搭建出自己想要的 DNS 转发器。

## 插件概述

以下是自带插件的功能:

- 服务器插件:
  - `server`: 启动 DNS 服务器。支持四种协议 UDP/TCP/DoT/DoH。
- 匹配器插件:
  - `query_matcher`: 可以匹配请求的来源 IP，ECS IP，域名，QTYPE 和 QCLASS。
  - `response_matcher`: 可以匹配应答的 RCODE，CNAME 域名，A 和 AAAA 的 IP。
  - 域名和 IP 数据不和配置文件耦合，支持从独立文本文件载入。通用格式(域名就是域名，IP 就是 IP，一行一条)。
  - 支持直接从 v2ray 数据文件载入域名规则和 IP。支持 v2ray 所有匹配规则。
- 可执行插件:
  - 转发请求至上游服务器
    - `forward`: 调用了 AdguardHome 的请求模块。支持 bootstrap，最快 IP 模式，DNSCrypt，DoQ。
    - `fast_forward`: 自带模块，所有协议均支持连接复用。支持 Socks5 代理。支持 DoH3。
    - 均支持 UDP/TCP/DoT/DoH 协议。
  - 常用功能
    - `cache`: 可以缓存应答。
      - 支持使用 Redis 作为外部缓存。可以实现重启程序不会丢缓存。
      - 支持 lazy cache 机制，先返回已过期的应答，然后再去请求上游。可以优化糟糕网络环境下的应答响应时间。
    - `_single_flight`: 可以合并(不是丢弃)下游的重复请求，减少上游转发量。
    - `_prefer_ipv4/6`: 让下游优先使用双栈域名的 IPv4/6 地址。会自动判断域名是否是双栈域名，然后屏蔽，不会影响纯 IPv6/4 域名。
    - `ecs`: 可以在请求上附加 ECS。ECS 可以自动使用客户的 IP 地址，也可以使用预设地址。支持自定义地址掩码长度。
    - `hosts`: 为域名设定 IP。支持单域名设定多 IP。域名支持正则匹配等多种匹配模式。
    - `blackhole`: 可以丢弃应答。可以生成空应答。也可以生成包含特定 IP 应答(这个功能在其他软件可能叫重定向或 `fake ip`)。
      - 和匹配器插件搭配即可自由的屏蔽/重定向任何请求，比如 IPv6，广告域名等。
    - `ttl`: 修改应答的 TTL。
  - 动态路由
    - `ipset`: 将应答 IP 写入 ipset hash:net 类型的表。
    - `nftset`: 将应答 IP 写入 nftables set。支持 interval flag。
    - 均使用 netlink 直接与内核通信，不依靠 ipset/nft 命令，大流量没有性能问题。
  - 其他
    - `arbitrary`: 面向高级用户。可以手动构建包含任意记录的应答。
    - `bufsize`: 可以修改请求的 EDNS0 的 UDP 负载大小。防止 UDP 碎片。
    - `padding`: 可以将 DNS 报文填充至固定长度，防止流量分析。
    - `redirect`: 可以替换(重定向)请求的域名。请求域名 A，但返回域名 B 的记录。

自带插件详细说明在: [wiki/Plugin](https://github.com/IrineSistiana/mosdns/wiki/Plugin)

[mosdns 外围插件库](https://github.com/IrineSistiana/mosdns-plugin)，里面还有第三方或用途特殊的插件。

还可以添加自己编写的插件到 mosdns 内。详见: [wiki/AddNewPlugin](https://github.com/IrineSistiana/mosdns/wiki/AddNewPlugin)

## 如何配置

配置说明和示例，详见: [wiki/Configuration](https://github.com/IrineSistiana/mosdns/wiki/Configuration)

## 使用

### 命令行一键安装成系统服务(多平台通用)

在 `Windows XP+, Linux/(systemd | Upstart | SysV), and OSX/Launchd` 平台。可以使用 `mosdns -s install -c config.yaml` 命令一键将 mosdns 安装至系统服务。`-s` 用法详见下文[命令帮助](#命令帮助)。

### Docker

Docker 可以 `docker pull irinesistiana/mosdns`，目前提供 `linux/amd64`, `linux/arm/v7`, `linux/arm64` 的镜像。基于 `alpine:latest`，镜像大小约 8M。详见: [Docker hub](https://hub.docker.com/r/irinesistiana/mosdns)。

### Windows 一键脚本安装教程

1. 下载 release 预编译包，并将里面所有文件解压。
2. 准备好配置文件 `config.yaml` 和相关资源文件(如果有)，和 `mosdns.exe` 放在同一目录。
3. 以管理员权限运行 `service_control.bat`。按提示安装。
4. 将系统 DNS 服务器的地址设成 mosdns 的监听地址。推荐使用 [YogaDNS](https://yogadns.com/)，免费易用但非开源。

### Openwrt 安装通用教程

注: 由于 Openwrt 存在大量定制版并且网络环境较复杂，建议有条件的用户优先使用 Docker。

以下教程可将 mosdns 放在 Openwrt 并且跟随系统自启，然后让 mosdns 处理路由以及下游设备的 DNS 请求。无需任何依赖，理论上适用于所有 OpenWrt 19.07/21.02。

1. 将这个脚本 [mosdns-init-openwrt](https://github.com/IrineSistiana/mosdns/blob/master/scripts/openwrt/mosdns-init-openwrt) 下载并保存，放在 OpenWrt 的 `/etc/init.d/`。
2. 下载 release 预编译包，并将里面所有文件解压。
3. 将 `mosdns` 程序放在 Openwrt 的 `/usr/bin/`。
4. 将配置文件和资源文件等放在 Openwrt 的 `/etc/mosdns/`。
5. 将配置文件中 mosdns 的监听地址设为为 `:5353`。
6. 启动 mosdns。

    ```bash
    chmod 755 /usr/bin/mosdns
    chmod 755 /etc/init.d/mosdns-init-openwrt
    /etc/init.d/mosdns-init-openwrt enable
    /etc/init.d/mosdns-init-openwrt start
    ```

7. 修改 dnsmasq 设置。

    ```bash
    # 不让 dnsmasq 使用其他接口(运营商，上游)下发的 DNS 服务器。避免 DNS 泄漏。
    uci set dhcp.@dnsmasq[0].noresolv='1'
    # 可选。禁用 dnsmasq 的 cache。如果 mosdns 启用了 cache 的话。
    uci set dhcp.@dnsmasq[0].cachesize='0'
    # 让 dnsmasq 把 mosdns 作为唯一上游。
    uci set dhcp.@dnsmasq[0].server='127.0.0.1#5353'

    # 提交修改。重启 dnsmasq。
    uci commit dhcp
    /etc/init.d/dnsmasq restart
    ```

8. (可选) 修改 `/etc/sysupgrade.conf` 确保系统更新后 mosdns 自身和其设置会被保留。避免系统更新后需重装 mosdns。

    ```bash
    echo /etc/init.d/mosdns-init-openwrt >> /etc/sysupgrade.conf
    echo /usr/bin/mosdns >> /etc/sysupgrade.conf
    echo /etc/mosdns/ >> /etc/sysupgrade.conf
    ```

### 其他

其他平台使用教程待补充。

如果您有原创的教程希望分享，欢迎提交 issue。

## 命令帮助

```text
-c string (可选)
    配置文件路径，默认 config.yaml。
-dir string (可选)
    指定工作目录(一般是放配置文件和格外资源的目录)。
-dir2exe (可选，不可与 -dir 同时使用)
    自动使用程序所在的目录作为工作目录。

# 其他小工具命令(一次只能用一个)

-s [install|uninstall|start|stop|restart]
    安装/控制系统服务。可用于 Windows XP+, Linux/(systemd | Upstart | SysV),
    和 OSX/Launchd 平台。需要管理员或 root 权限。
    -s install 可以和 -c，-dir 参数连用，作为程序启动时用的的参数。无 -dir 会
    默认使用程序所在的目录作为工作目录。
    e.g. mosdns -s install (mosdns 主程序和配置文件资源文件放在同一目录下可以这样用)
    e.g. mosdns -s install -c /etc/mosdns/config.yaml -dir /etc/mosdns
    -s install 安装成功后需手动 mosdns -s start 启动服务才能马上使用。(因为服务
    只会跟随系统自启，安装成功后并不会)。
    卸载 mosdns: mosdns -s stop 然后 mosdns -s uninstall。

-probe-server-timeout [protocol://ip:port]
    探测服务器是否支持连接复用，以及其空连接保持时间。支持 tcp 和 tls 服务器。
    e.g. -probe-server-timeout tcp://223.5.5.5:53
    e.g. -probe-server-timeout tls://223.5.5.5:853
    支持基本连接复用会显示 "√ basic connection reuse test passed"。
    支持 RFC7766 pipeline 乱序应答会显示 "√ out-of-order pipeline test passed"。
    pipeline 乱序应答测试需要运气，如果显示 "? test finished, no out-of-order responses"。则
    表明本次测试没有收到乱序应答。建议多测试几次。如果几次测试都一样，则服务器应该不支持乱序 pipeline。

-conv-v2ray-domain/ip-dat string
    转换 v2ray 数据文件成文本文件。如果不指明类别，则所有类别都会被转换。
    e.g. -conv-v2ray-domain-dat ./geosite.dat:cn
    e.g. -conv-v2ray-ip-dat ./geoip.dat
```

## 其他项目

### [mosdns-cn](https://github.com/IrineSistiana/mosdns-cn)

没什么特殊需求，只想 DNS 分流，不想折腾？

配置 mosdns-cn 只需三分钟，可以命令行一键安装自启，开箱即用不存在折腾。适用于没什么特殊需求的终端设备，比如 PC，自用路由器等。

- 可作为简单转发器使用。支持 UDP/TCP/DoT/DoH。
- 也可以本地/远程 DNS 分流。内置了优先域名分流然后 IP 分流策略。
- 基于 mosdns 的插件构建，会随 mosdns 更新。
  - 支持 v2ray 数据，极快匹配速度，lazy cache, 外部 redis cache，hosts, 修改应答的 TTL，广告屏蔽，socks5，连接复用低延时，...

### [cfdohpw](https://github.com/IrineSistiana/cfdohpw)

一个 Cloudflare Workers 脚本。

借助 Cloudflare CDN 平台中转加速任意 DoH (RFC8484) 流量。只需一个 Cloudflare 账号，无需自备服务器和域名。用浏览器点鼠标复制粘贴就能完成配置。

---
