# mosdns

版本: v3.7.0

[历史版本 wiki](https://github.com/IrineSistiana/mosdns/wiki/Home/_history)

- [mosdns](#mosdns)
  - [功能概述](#功能概述)
  - [插件概述](#插件概述)
  - [如何配置](#如何配置)
  - [如何使用](#如何使用)
  - [命令帮助](#命令帮助)
  - [其他项目](#其他项目)
    - [mosdns-cn](#mosdns-cn)
    - [cfdohpw](#cfdohpw)
    - [udpme](#udpme)

---

## 功能概述

mosdns 是一个插件化的 DNS 转发/分流器。用户可以按需拼接插件，搭建出自己想要的 DNS 转发器。

## 插件概述

以下是自带插件的功能:

- 服务器:
  - `server`: 启动 DNS 服务器。
- 匹配器:
  - `query_matcher`: 匹配请求的特性。域名，类型，来源 IP 等。
  - `response_matcher`: 匹配应答的特性。应答 IP，CNAME 等。
- 常用功能:
  - `forward/fast_forward`: 转发请求至其他(递归)服务器。
  - `cache`: 缓存应答。支持 redis 外部缓存。
  - `_prefer_ipv4/6`: 自动判断域名是否是双栈域名然后屏蔽 IPv4/6 请求，不会影响纯 IPv6/4 域名。
  - `ecs`: 在请求上附加 ECS。
  - `hosts`: 为域名设定 IP。
  - `blackhole`: 能丢弃应答，生成空应答，或者生成包含特定 IP 应答。
  - `ttl`: 修改应答的 TTL。
  - `_single_flight`: 合并下游的重复请求，减少上游转发量。
  - `redirect`: 替换(重定向)请求的域名。请求域名 A，但返回域名 B 的记录。
  - `padding`: 将加密 DNS 的报文填充至固定长度，防止流量分析。
  - `bufsize`: 修改请求的 EDNS0 的 UDP Size。防止 UDP 碎片。
  - `arbitrary`: 面向高级用户。可以手动构建包含任意记录的应答。
- 动态路由
  - `ipset`: 将应答 IP 写入 ipset。
  - `nftset`: 将应答 IP 写入 nftables。

自带插件详细说明在: [wiki/Plugin](https://github.com/IrineSistiana/mosdns/wiki/Plugin)

还可以添加自己编写的插件到 mosdns 内。详见: [wiki/AddNewPlugin](https://github.com/IrineSistiana/mosdns/wiki/AddNewPlugin)

## 如何配置

配置说明和示例，详见: [wiki/Configuration](https://github.com/IrineSistiana/mosdns/wiki/Configuration)

## 如何使用

mosdns 只有一个二进制文件，命令行运行即可。

一些平台的使用教程(实现自启动等)在 [这里](https://github.com/IrineSistiana/mosdns/wiki/HowToUse)

## 命令帮助

```text
-c string (可选)
    配置文件路径，默认 config.yaml。
-dir string (可选)
    指定工作目录。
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
    e.g. -probe-server-timeout tcp://8.8.8.8:53
    e.g. -probe-server-timeout tls://8.8.8.8:853
    支持基本连接复用会显示 "√ basic connection reuse test passed"。
    支持 RFC7766 pipeline 乱序应答会显示 "√ out-of-order pipeline test passed"。
    如果显示 "? test finished, no out-of-order responses"。则表明本次测试没有
    收到乱序应答。建议多测试几次。如果几次测试都一样，则服务器应该不支持乱序 pipeline。

-conv-v2ray-domain/ip-dat string
    转换 v2ray 数据文件成文本文件。如果不指明类别，则所有类别都会被转换。
    e.g. -conv-v2ray-domain-dat ./geosite.dat:cn
    e.g. -conv-v2ray-ip-dat ./geoip.dat
```

## 其他项目

### [mosdns-cn](https://github.com/IrineSistiana/mosdns-cn)

简单易用 DNS 转发/分流器。内置域名 & IP 双分流策略，只需用户提供上游服务器地址和分流用的域名 IP 表，即可实现的本地/远程域名分流。也可以不分流，作为 DNS 转发器使用。

### [cfdohpw](https://github.com/IrineSistiana/cfdohpw)

一个 Cloudflare Workers 脚本。借助 Cloudflare CDN 平台中转加速任意 DoH (RFC8484) 流量。只需一个 Cloudflare 账号，无需自备服务器和域名。

### [udpme](https://github.com/IrineSistiana/udpme)

一个能过滤掉假(抢答) UDP DNS 报文的方案。

---
