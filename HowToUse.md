# 如何使用

这里列举了一些常见的使用方式。如果您有原创的教程希望分享，欢迎提交 issue。

- [如何使用](#如何使用)
  - [Docker](#docker)
  - [Windows 一键脚本安装](#windows-一键脚本安装)
  - [安装成系统服务实现自启](#安装成系统服务实现自启)
  - [Openwrt 安装通用教程](#openwrt-安装通用教程)

## Docker

Docker 可以 `docker pull irinesistiana/mosdns`，目前提供 `linux/amd64`, `linux/arm/v7`, `linux/arm64` 的镜像。基于 `alpine`，详见: [Docker hub](https://hub.docker.com/r/irinesistiana/mosdns)。

## Windows 一键脚本安装

1. 下载 release 预编译包，并将里面所有文件解压。
2. 准备好配置文件 `config.yaml` 和相关资源文件(如果有)，和 `mosdns.exe` 放在同一目录。
3. 以管理员权限运行 `service_control.bat`。按提示安装。
4. 将系统 DNS 服务器的地址设成 mosdns 的监听地址。推荐使用 [YogaDNS](https://yogadns.com/)，免费易用但非开源。

## 安装成系统服务实现自启

在 Windows XP+, Linux/(systemd | Upstart | SysV), OSX/Launchd 平台。可以使用命令将 mosdns 安装至系统服务。`-s` 用法详见命令帮助。需要管理员或 root 权限。

```bash

mosdns -s install -c config.yaml
mosdns -s start
```

## Openwrt 安装通用教程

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
