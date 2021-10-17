# 如何配置 mosdns

- [如何配置 mosdns](#如何配置-mosdns)
  - [基本配置文件格式](#基本配置文件格式)
  - [配置模板](#配置模板)

## 基本配置文件格式

mosdns 的配置文件格式是 yaml。格式可自行搜索。以下是配置文件最基本的四大类:

```yaml
log:                  # 日志设置
  level: info           # 日志级别。可选 `debug` `info` `warn` `error`。默认 `info`。
                        # `debug` 可以看到插件运行的流程和匹配器的匹配结果。
  file: ./mosdns.log    # 记录日志到文件。

plugin:               # 插件设置
  - tag: my_server      # 插件的 tag。由用户自由设定。必须唯一。如果为空，mosdns 不会加载这个插件。
    type: server        # 插件类型。详见下文。
    args:               # 插件参数。取决于插件类型。详见下文。
      - arg1: ...
      - arg2: ...

# 从格外的配置文件继续载入 plugin 配置。如果配置文件太长不好管理，可以拆分。
include:
  - './upstream.yaml'


# 载入格外的库(golang plugin)。release 里预编译的 mosdns 没启用这个功能。
library:
  - './lib1.so'
```

可用的插件类型 `type` 和其对应的 `args` 参数设置，详见: [wiki/Plugin](https://github.com/IrineSistiana/mosdns/wiki/Plugin)。

每个初始化好了的插件都是独立的，互不影响。所以同类型的插件可以初始化任意多个，只要插件的 `tag` 不能重复就行。

一些常用的插件已经被 mosdns 预先初始化好了，`tag` 以 `_` 开头以便区分。可以直接调用。

mosdns 加载配置文件时**不会检查插件内引用的 `tag` 是否正确**(比如 `sequence` 里的某个 `tag` 是否存在，是否可以用在 `if` 匹配等等)。不正确的插件 `tag`，只有被运行时才会报错。所以程序成功加载不代表配置文件逻辑没有问题。

---

## 配置模板

<details><summary>简单转发器: 将不加密的 DNS53 通过 DoH 转发。点击展开</summary><br>

```yaml
log:
  level: info
  file: ''

plugin:
  - tag: server          # 服务器插件
    type: server
    args:
      entry:
        - mem_cache           # 启用缓存
        - forward_google      # 转发至 google
      server:
        - protocol: udp
          addr: 127.0.0.1:53
        - protocol: tcp
          addr: 127.0.0.1:53

  - tag: 'mem_cache'
    type: 'cache'
    args:
      size: 1024

  - tag: forward_google
    type: forward
    args:
      upstream:
        - addr: https://dns.google/dns-query
```

</details>

<details><summary>稍微复杂的配置: 能屏蔽广告域名，能禁用 IPv6，还可以本地/远程域名分流。点击展开</summary><br>

这个配置文件会优先域名分流然后 IP 分流。使用了 [V2Ray 路由规则文件加强版](https://github.com/Loyalsoldier/v2ray-rules-dat) 的 IP 和域名资源。下载 `geoip.dat` 和 `geosite.dat` 文件到 mosdns 的目录后，该配置就可以复制后直接使用。

关于 IP 分流: 这个配置使用的方案和原版 ChinaDNS 思路一样，并发请求 local 和 remote，然后过滤掉 local 非本地的 IP。但相比原版方案，该方案可有效避免 local 因网络延时波动被 remote 抢答。详细分流原理和过程请参考 `执行序列 fallback` 的工作流程。

```yaml
log:
  level: info
  file: ''

plugin:

  ################# 服务插件 ################

  # 启动服务器的插件
  - tag: main_server
    type: server
    args:
      entry:
        - mem_cache       # 启用缓存
        - main_sequence   # 逻辑
      server:       # 服务器监听地址与协议。
        - protocol: udp
          addr: 127.0.0.1:53
        - protocol: tcp
          addr: 127.0.0.1:53
        - protocol: udp
          addr: '[::1]:53'
        - protocol: tcp
          addr: '[::1]:53'

  ################# 可执行插件 ################

  # 包含分流的逻辑的插件
  - tag: main_sequence
    type: sequence
    args:
      exec:
        - if:
            - query_is_ad_domain    # 已知的广告域名
          exec:
            - _block_with_nxdomain  # 生成 NXDOMAIN 应答
            - _end

        - if:
            - _qtype_AAAA           # 如果请求是 AAAA (ipv6) 类型
          exec:
            - _block_with_empty_response  # 生成空白应答
            - _end

        - if:
            - query_is_local_domain   # 已知的本地域名
            - '!_query_is_common'     # 和不常见的请求类型
          exec:
            - forward_local           # 用本地服务器
            - _end

        - if:
            - query_is_non_local_domain  # 已知的非本地域名
          exec:
            - forward_remote             # 用远程服务器
            - _end

        # 剩下的未知域名用 IP 分流。详细分流原理请参考 `fallback` 的工作流程。
        - primary:
            - forward_local
            - if:
                - '!response_has_local_ip'
              exec:
                - _drop_response
          secondary:
            - forward_remote
          fast_fallback: 200  # 这里建议设置成 local 服务器正常延时的 2~5 倍。
                              # 这个延时保证了 local 延时偶尔变高时，其结果不会被 remote 抢答。
                              # 如果 local 超过这个延时还没响应，可以假设 local 出现了问题。
                              # 这时用就采用 remote 的应答。
          always_standby: true

  # 缓存
  - tag: 'mem_cache'
    type: 'cache'
    args:
      size: 1024

  # 转发请求至本地服务器的插件
  - tag: forward_local
    type: forward
    args:
      upstream:
        - addr: https://223.5.5.5/dns-query

  # 转发请求至远程服务器的插件
  - tag: forward_remote
    type: forward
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