# 如何配置 mosdns

- [如何配置 mosdns](#如何配置-mosdns)
  - [基本配置文件格式](#基本配置文件格式)
  - [配置模板](#配置模板)
    - [并发 IP 分流示例(执行序列片段)](#并发-ip-分流示例执行序列片段)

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
    args:               # 插件参数。取决于插件类型。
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

每个插件都是独立的，互不影响。同类型的插件可以配置任意多个，只要插件的 `tag` 不能重复就行。

一些常用的插件配置已经被 mosdns 预先初始化好了，`tag` 以 `_` 开头以便区分。可以直接调用。

mosdns 加载配置文件时**不会检查插件内引用的 `tag` 是否正确**(比如 `sequence` 里的某个 `tag` 是否存在，是否可以用在 `if` 匹配等等)。不正确的插件 `tag`，只有被运行时才会报错。所以程序成功加载不代表配置文件逻辑没有问题。

---

## 配置模板

<details><summary>简单转发器: 将不加密的 DNS53 通过 DoH 转发。点击展开</summary><br>

```yaml
log:
  level: info
  file: ''

plugin:
  - tag: main_server          # 服务器插件
    type: server
    args:
      entry:
        - _default_cache      # 启用缓存
        - forward_google      # 转发至 google
      server:
        - protocol: udp
          addr: 127.0.0.1:53
        - protocol: tcp
          addr: 127.0.0.1:53

  - tag: forward_google
    type: forward
    args:
      upstream:
        - addr: https://dns.google/dns-query
```

</details>

<details><summary>本地/远程域名分流外加广告域名屏蔽。点击展开</summary><br>

这个配置文件会优先域名分流然后 IP 分流。两种分流模式可以互相弥补不足，分流更精准:

- 相比于单域名分流(如 dnsmasq，AdGuardHome 等)，不在域名表内的域名会根据 IP 进一步分流。因此即使域名表不全或长时间未更新，也不会分流错。因为 IP 相对于域名不会非常频繁的变换而且是按地域分配的。
- 相比于单 IP 分流，使用域名表分流可以防止使用了任播 IP 技术的域名不会分流错。

这个配置示例使用了 [V2Ray 路由规则文件加强版](https://github.com/Loyalsoldier/v2ray-rules-dat) 的 IP 和域名资源。下载 `geoip.dat` 和 `geosite.dat` 文件到 mosdns 的目录后，该配置就可以复制后直接使用。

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
        - _default_cache  # 启用缓存
        - main_sequence   # 分流逻辑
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
            - _block_with_nxdomain  # 用 NXDOMAIN 屏蔽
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

        # 剩下的未知域名用 IP 分流。以下是"顺序 IP 分流"方案。先转发至本地服务器，然后
        # 判断应答 IP 再决定是否转发至远程服务器。没有竞争，很稳定，分流不易出错。
        # <高级> 如果想用"并发 IP 分流"方案，从下文的 <并发 IP 分流示例> 里选择一个方案，
        # 然后将下面几行替换掉。复制时注意缩进。
        # 并发分流会同时请求本地和远程服务器，延时稍低些，但存在竞争，可能出现非期望的分流结果。
        - forward_local               # 先请求转发至本地服务器
        - if:
            - response_has_local_ip   # 如果(本地)应答包含本地 IP
          exec:
            - _end                    # 就直接采用结果
        - forward_remote              # 否则去请求远程服务器的结果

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

### 并发 IP 分流示例(执行序列片段)

<details><summary>利用 fallback 实现分流。点击展开</summary><br>

并发请求 local 和 remote。相比上文"顺序 IP 分流"的方案延时更低。相比其他并发分流方案 (如 ChinaDNS 等)可有效避免本地上游因网络延时波动被远程上游抢答分流原理请参考 fallback 的工作流程。

```yaml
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
```

</details>

<details><summary>用 parallel 实现原版 ChinaDNS 的分流。点击展开</summary><br>

```yaml
- parallel:
    - - forward_local
      - if:
          - '!response_has_local_ip'
        exec:
          - _drop_response
    - - forward_remote
```

</details>
