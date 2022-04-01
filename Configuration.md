# 如何配置 mosdns

- [如何配置 mosdns](#如何配置-mosdns)
  - [基本配置文件格式](#基本配置文件格式)
  - [配置示例](#配置示例)
  - [配置文件模板生成](#配置文件模板生成)

## 基本配置文件格式

mosdns 的配置文件格式是 yaml。

以下是配置文件最基本的四大类:

```yaml
log:                  # 全局日志设置
  level: info           # 日志级别。可选 `debug` `info` `warn` `error`。默认 `info`。
  file: ./mosdns.log    # 记录日志到文件。

plugin:               # 插件设置
  - tag: my_server      # 插件的 tag。由用户自由设定。必须唯一。
    log:                # 插件日志设置
      level: ''
      file: ''
    type: server        # 插件类型。详见下文。
    args:               # 插件参数。取决于插件类型。详见下文。
      - arg1: ...
      - arg2: ...

# 从格外的配置文件继续载入除 log 以外的配置。如果配置文件太长不好管理，可以拆分。
include:
  - './upstream.yaml'


# 载入格外的库(golang plugin)。实验性功能，不保证稳定。release 里预编译的 mosdns 没启用这个功能。
library:
  - './lib1.so'
```

可用的插件类型 `type` 和其对应的 `args` 参数设置，详见: [wiki/Plugin](https://github.com/IrineSistiana/mosdns/wiki/Plugin)。

---

## 配置示例

<details><summary>简单转发器: 将不加密的 DNS53 通过 DoH 转发。点击展开</summary><br>

```yaml
log:
  level: info
  file: ''

plugin:
  - tag: server          # 服务器插件。(一个正常工作的 DNS 软件至少要一个服务器插件接收客户端的请求。)
    type: server
    args:
      entry:             # <-- 在这里设定收到的请求会经过哪些插件(被哪些插件处理)。
        - mem_cache           # 启用缓存
        - forward_google      # 转发至 google 获取应答。
        # <-- 当 entry 运行结束后，会送回应答至客户端。
      server:  # 监听以下协议和端口。
        - protocol: udp
          addr: 127.0.0.1:5533
        - protocol: tcp
          addr: 127.0.0.1:5533

  - tag: mem_cache
    type: cache
    args:
      size: 1024

  - tag: forward_google
    type: forward
    args:
      upstream:
        - addr: https://dns.google/dns-query
```

</details>

<details><summary>稍微复杂的配置: 屏蔽广告域名，双栈域名优先 IPv4，修改应答 TTL。点击展开</summary><br>

这个配置文件使用了 [V2Ray 路由规则文件加强版](https://github.com/Loyalsoldier/v2ray-rules-dat) 的广告域名表。下载 `geosite.dat` 文件到 mosdns 的目录后，该配置就可以直接使用。

```yaml
log:
  level: info
  file: ''

plugin:

  - tag: main_server  # 服务器插件。(一个正常工作的 DNS 软件必需要一个服务器插件接收客户端的请求。)
    type: server
    args:
      entry:          # 这里设定收到的请求会经过哪些插件(被哪些插件处理)。
        - main_sequence   # 运行主执行序列

      server:   # 监听以下协议和端口
        - protocol: udp
          addr: 127.0.0.1:53
        - protocol: tcp
          addr: 127.0.0.1:53
        - protocol: udp
          addr: '[::1]:53'
        - protocol: tcp
          addr: '[::1]:53'

  # 主执行序列。
  # 当然这些逻辑直接写在 server 的 entry 也没问题。这里只是 `sequence` 插件的示例。让 server 配置看起来更干净。
  - tag: main_sequence
    type: sequence
    args:
      exec:
        - if:
            - query_is_ad_domain    # 已知的广告域名
          exec:
            - _block_with_nxdomain  # 生成 NXDOMAIN 应答
            - _return               # 返回。不再执行后续插件。

        - mem_cache      # 缓存
        - _prefer_ipv4   # 优先 IPv4
        - forward_google # 转发请求至上游
        - modify_ttl     # 修改应答的 ttl

  - tag: mem_cache
    type: cache
    args:
      size: 1024

  - tag: modify_ttl
    type: ttl
    args:
      minimal_ttl: 60
      maximum_ttl: 1800

  - tag: forward_google
    type: fast_forward
    args:
      upstream:
        - addr: https://8.8.8.8/dns-query

  # 匹配广告域名的插件
  - tag: query_is_ad_domain
    type: query_matcher
    args:
      domain:
        - ext:./geosite.dat:category-ads-all
```

</details>

<details><summary>本地/远程域名分流示例。点击展开</summary><br>

这个配置文件会

- 屏蔽广告域名。
- 根据域名表对类别已知的域名进行分流。
- 根据 IP 表和域名的解析到的 IP 对类别未知的域名进行分流。
- 自动探测远程域名是否是双栈，双栈域名只返回 IPv4 屏蔽 IPv6。
- 适当延长和限制应答的 TTL。

这个配置文件使用了 [V2Ray 路由规则文件加强版](https://github.com/Loyalsoldier/v2ray-rules-dat) 的 IP 和域名资源。下载 `geoip.dat` 和 `geosite.dat` 文件到 mosdns 的目录后，该配置就可以复制后直接使用。

```yaml
log:
  level: info
  file: ''

plugin:

  ################# 服务器插件 ################

  - tag: main_server  # 服务器插件。(一个正常工作的 DNS 软件必需要一个服务器插件接收客户端的请求。)
    type: server
    args:
      entry:          # 这里设定收到的请求会经过哪些插件(被哪些插件处理)。
        - main_sequence   # 运行主执行序列

      server:   # 监听以下协议和端口
        - protocol: udp
          addr: 127.0.0.1:53
        - protocol: tcp
          addr: 127.0.0.1:53
        - protocol: udp
          addr: '[::1]:53'
        - protocol: tcp
          addr: '[::1]:53'

  ################# 可执行插件 ################

  # 主执行序列。包含分流的逻辑的插件。
  # 当然这些逻辑直接写在 `server` 的 entry 也没问题。这里只是 `sequence` 插件的示例。让配置看起来更干净。 
  - tag: main_sequence
    type: sequence
    args:
      exec:
        - if:
            - query_is_ad_domain    # 已知的广告域名
          exec:
            - _block_with_nxdomain  # 生成 NXDOMAIN 应答
            - _return               # 返回。不再执行后续插件。

        - mem_cache      # 运行缓存插件。放在这里就可以避免缓存到无用的广告域名。

        - if:
            - query_is_local_domain   # 已知的本地域名
            - '!_query_is_common'     # 和不常见的请求类型
          exec:
            - forward_local           # 用本地服务器获取应答
            - _return

        - if:
            - query_is_non_local_domain  # 已知的非本地域名
          exec:
            - _prefer_ipv4               # 优先 IPv4
            - forward_remote             # 用远程服务器获取应答
            - _return

        # 剩下的未知域名用 IP 分流。原理类似 ChinaDNS，但更稳定。
        # 这里借助了 `fallback` 工作机制。分流原理请参考 `fallback` 
        # 的工作流程。
        - primary:
            - forward_local     # 本地服务器获取应答。
            - if:
                - '!response_has_local_ip'  # 应答包含非本地 IP。
              exec:
                - _drop_response            # 丢掉。
          secondary:
            - _prefer_ipv4
            - forward_remote
          fast_fallback: 200  # 这里建议设置成 local 服务器正常延时的 2~5 倍。
                              # 这个延时保证了 local 延时偶尔变高时，其结果不会被 remote 抢答。
                              # 如果 local 超过这个延时还没响应，可以假设 local 出现了问题。
                              # 这时用就采用 remote 的应答。单位: 毫秒。
          always_standby: true

        - modify_ttl      # 最后修改应答的 ttl

  # 缓存
  - tag: 'mem_cache'
    type: 'cache'
    args:
      size: 1024

  # 修改应答 ttl
  - tag: 'modify_ttl'
    type: 'ttl'
    args:
      minimal_ttl: 300
      maximum_ttl: 3600

  # 转发请求至本地服务器的插件
  - tag: forward_local
    type: fast_forward
    args:
      upstream:
        - addr: https://223.5.5.5/dns-query

  # 转发请求至远程服务器的插件
  - tag: forward_remote
    type: fast_forward
    args:
      upstream:
        - addr: https://1.1.1.1/dns-query

  ################ 匹配器插件 #################

  # 匹配本地域名的插件
  - tag: query_is_local_domain
    type: query_matcher
    args:
      domain:
        - 'ext:./geosite.dat:cn'

  # 匹配非本地域名的插件
  - tag: query_is_non_local_domain
    type: query_matcher
    args:
      domain:
        - 'ext:./geosite.dat:geolocation-!cn'

  # 匹配广告域名的插件
  - tag: query_is_ad_domain
    type: query_matcher
    args:
      domain:
        - 'ext:./geosite.dat:category-ads-all'

  # 匹配本地 IP 的插件
  - tag: response_has_local_ip
    type: response_matcher
    args:
      ip:
        - 'ext:./geoip.dat:cn'
```

</details>

更多示例:

- [多线路(多国)分流](https://github.com/IrineSistiana/mosdns/discussions/323#discussioncomment-2428749)

## 配置文件模板生成

**注意: 使用该功能会执行任意代码，请注意安全问题。**

在解析 yaml 之前，配置文件如果有 `${{ cmd }}`，里面的命令 `cmd` 会被执行，然后自身会被 stdout 输出替换。如果 stdout 输出内仍包含 `${{ }}` 解构则会继续替换下去。`cmd` 的 stderr 会重定向至 mosdns 的 stderr。如果 `cmd` 失败，则 mosdns 也会报错退出。

限制:

- 解析器是简单的搜索和替换，所以这个语法没有转义字符，`cmd` 和其 stdout 不能有单独的 `${{` 和 `}}`，否则会解析失败。
- `cmd` 会被用空格简单分隔。第一个字符串作为命令，其余作为参数。不支持用 `""` 联合带空格的字符串，所以命令和参数不能包含空格。

使用场景举例:

```yaml
# 自动获取本机外网地址作为 ECS 地址。
- tag: 'ecs'
  type: 'ecs'
  args:
    ipv4: '${{ ./get_my_ip.sh -4 }}'
    ipv6: '${{ ./get_my_ip.sh -6 }}'
```

```yaml
# 自动下载和更新资源文件。download_ad_domain.sh 负责下载和更新资源文件然后返回资源文件的地址。
- tag: query_is_ad_domain
  type: query_matcher
  args:
    domain:
      - 'ext:${{ ./download_ad_domain.sh }}'
```

`${{ cmd }}` 的 stdout 可以输出多行。所以可以生成多行甚至全部的配置文件。

```yaml
# 远程配置文件。
${{ wget -O - https://my/config.yaml }}
```