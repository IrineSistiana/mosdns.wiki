- [写在最前](#写在最前)
  - [配置文件中的插件](#配置文件中的插件)
  - [什么是执行序列](#什么是执行序列)
- [可执行插件](#可执行插件)
  - [sequence 包装执行序列的插件](#sequence-包装执行序列的插件)
  - [常用功能](#常用功能)
    - [cache 缓存](#cache-缓存)
    - [hosts 域名映射 IP](#hosts-域名映射-ip)
    - [_single_flight 去除重复请求](#_single_flight-去除重复请求)
    - [_prefer_ipv4/6 优先使用 ipv4/6](#_prefer_ipv46-优先使用-ipv46)
  - [修改请求或应答](#修改请求或应答)
    - [ecs 为请求附加 ECS](#ecs-为请求附加-ecs)
    - [_no_ecs 删除请求和应答中的 ECS](#_no_ecs-删除请求和应答中的-ecs)
    - [ttl 修改应答的生存时间](#ttl-修改应答的生存时间)
    - [blackhole 丢弃应答或生成假应答](#blackhole-丢弃应答或生成假应答)
  - [转发请求](#转发请求)
    - [fast_forward](#fast_forward)
    - [forward](#forward)
    - [不正经的性能测试](#不正经的性能测试)
  - [动态路由](#动态路由)
    - [ipset 写入应答 IP 到系统 ipset](#ipset-写入应答-ip-到系统-ipset)
    - [nftset 写入应答 IP 到系统 nftables](#nftset-写入应答-ip-到系统-nftables)
  - [其他](#其他)
    - [arbitrary 返回任意应答 (实验性)](#arbitrary-返回任意应答-实验性)
    - [bufsize 限制请求的 EDNS0 的 UDP 负载大小](#bufsize-限制请求的-edns0-的-udp-负载大小)
    - [padding 填充 DNS 报文至固定长度 (实验性)](#padding-填充-dns-报文至固定长度-实验性)
    - [sleep 延时执行](#sleep-延时执行)
- [服务插件](#服务插件)
  - [server 启动 DNS/DoT/DoH 服务器](#server-启动-dnsdotdoh-服务器)
- [匹配器插件](#匹配器插件)
  - [query_matcher 匹配请求的特征](#query_matcher-匹配请求的特征)
  - [response_matcher 匹配应答的特征](#response_matcher-匹配应答的特征)
  - [域名匹配器](#域名匹配器)
  - [IP 匹配器](#ip-匹配器)
- [补充](#补充)
  - [域名匹配规则](#域名匹配规则)

---

# 写在最前

## 配置文件中的插件

mosdns 会按照配置文件中的设置将插件初始化。每个初始化的插件都是独立的，互不影响。所以同 `type` 的插件可以初始化任意多个，只要插件的 `tag` 不能重复就行。

一些常用的插件配置已经被 mosdns 预先初始化好了，`tag` 以 `_` 开头以便区分。可以直接调用。

mosdns 加载配置文件时**不会检查插件内引用的 `tag` 是否正确**(比如执行序列里的某个 `tag` 是否存在，是否可以用在 `if` 匹配等等)。不正确的插件 `tag`，只有被运行时才会报错。所以程序成功加载不代表配置文件逻辑没有问题。

## 什么是执行序列

"执行序列"数组用来定义插件运行(生效)的顺序。不止一个插件可以定义"执行序列"，因此将这部分单独写在这里。本 wiki 中除非特别说明，否则所有需要填"执行序列"的参数都是指这种数组。

插件运行的顺序其实分为 `从前到后`，`从后到前` 两个过程。大部分插件只在从前到后的过程中做事情，从后到前的过程中什么也不做。小部分插件从后到前时会处理一下应答(比如 `cache` 会缓存应答)，这部分插件会有单独说明。

格式说明:

```yaml
# 命令可以是一个可执行插件的 tag。比如:
- 'hosts'
- 'cache'
- 'ecs'

# 可以是 if 条件。
# 执行方式: 条件为真 -> 执行 `exec` 内的序列。
# 条件必须是匹配器插件的 tag。
# if 和 if_and 只会生效一个，优先 if。
- if: # `或`条件。任意匹配器为真即为真。
    - 'query_matcher'
    - '!query_matcher'  # 加 `!` 前缀可实现取反。
  if_and: # `与`条件。所有匹配器为真才为真。
    - 'query_matcher'
    - '!query_matcher'
  exec:  # 条件为真后，运行的分支执行序列。
    - 'forward'
    - 'ttl'
  else_exec: # 否则执行的分支执行序列
    - 'forward'
    - 'ttl'

# 可以是 load_balance。
# 轮换执行其内部的序列。
- load_balance:
    - - 'ecs_1'     # 分支执行序列 #1。
      - 'forward_1'
    - - 'ecs_2'     # 分支执行序列 #2。
      - 'forward_2'
    # ...           # 不限数量，可继续添加。
```

`_end` 是一个特殊的预初始化插件，当运行到 `_end` 时，将不再执行本条执行序列的后续的插件。

<details><summary>高级操作: 并发</summary><br>

```yaml
# 可以是 parallel。
# 并行运行其内部的执行序列。取最先返回的应答。
- parallel:
    - - 'ecs_1'     # 执行序列 #1。
      - 'forward_1'
    - - 'ecs_2'     # 执行序列 #2。
      - 'forward_2'
    # ...           # 不限数量，可继续添加。

# 可以是 fallback。
# fallback 有两种触发方式。详见下文。
- primary:            # 主要执行序列。
    - 'ecs_1'
    - 'forward_1'
  secondary:          # 次要执行序列。
    - 'ecs_2'
    - 'forward_2'
  stat_length: 10   # 常规 fallback 统计长度。默认 0，禁用常规 fallback。可省略。
  threshold: 5      # 常规 fallback 触发阈值。不可大于统计长度。默认 0。可省略。
  fast_fallback: 200    # 快速 fallback 触发阈值。单位: 毫秒。默认: 0，禁用快速 fallback。可省略。
  always_standby: true # 快速 fallback secondary 始终待命。可省略。
```

`fallback`，`parallel` 内部的序列是独立的，在序列内对请求或应答的修改，不会影响其他并行的序列。同样 `_end`，`cache` 等能提前终止序列运行的插件，也只会终止自身序列，不会对其他序列产生影响。

fallback 两种触发方式:

- 常规 fallback: 监控主序列最近 `stat_length` 次的请求状态，如果出现 `threshold` 次问题，则下次请求会一并执行次序列。取最先返回的应答。
- 快速 fallback: 对于每一个请求，如果主序列运行结束了但没有返回应答，或者在 `fast_fallback` 毫秒后仍在运行无应答，则立即开始执行次序列，取最先返回的应答。如果任意序列返回了应答，这个请求就不会失败。比常规 fallback 策略更激进，次序列可能运行的更频繁。
  - secondary 始终待命: 如果设为 `true`，则对于每一个请求，次序列都会和主序列一并执行，其结果将会在需要回滚时(没有返回应答或超时)，直接被使用。进一步降低响应时间。
- 快速和常规 fallback 可以同时启用。

</details>

# 可执行插件

## sequence 包装执行序列的插件

`sequence` 将一条执行序列包装成可执行插件。方便重复使用。执行序列说明详见: [什么是执行序列](#什么是执行序列)

初始化参数说明:

```yaml
tag: ''
type: 'sequence'
args:
  exec: # 执行序列
    - 'hosts'
    - 'cache'
    - if:
      # ...
    - parallel:
      # ...
```

## 常用功能

### cache 缓存

缓存 DNS 应答的插件。

运行流程:

- 从前到后: 如果缓存命中，则返回应答并跳过后续插件。如果没有命中，则继续执行后续插件。
- 从后到前: 缓存应答。

以下预初始化的插件 `tag` 可直接使用:

- `_default_cache`: 默认配置的内存缓存。

初始化参数说明:

```yaml
tag: ''
type: 'cache'
args:
  size: 1024  # 内存缓存大小。单位: 条。默认: 1024。

  # redis 外部缓存地址。
  # 如果非空，将使用外部 redis 作为缓存。size 参数将不会有用。缓存大小由 redis 控制。
  # TCP 连接: `redis://<user>:<password>@<host>:<port>/<db_number>`
  # Unix 连接: `unix://<user>:<password>@</path/to/redis.sock>?db=<db_number>`
  redis: 'redis://localhost:6379/0'

  # lazy cache 设定。
  # 所有应答都会在缓存中存留 lazy_cache_ttl 秒。
  # 如果命中过期的应答，则会立即返回 TTL 为 lazy_cache_reply_ttl 的应答，然后后台去更新该应答。
  lazy_cache_ttl: 0        # lazy cache 生存时间。单位: 秒。默认: 0 (禁用 lazy cache)。
                                  # RFC 8767 的建议值 86400（1天）~ 259200（3天）
  lazy_cache_reply_ttl: 30 # 返回过期应答的 TTL。默认 30 (RFC 8767 的建议值)。
```

`cache` 只缓存有且只有一个 Question 的请求的应答。

在 `cache` 的前面运行会添加 EDNS0 Option 到请求的插件(比如 `padding`, `ecs`)会导致 `cache` 不缓存应答。尽量将它们放在 `cache` 后。

### hosts 域名映射 IP

如果域名在 hosts 内，则生成应答并跳过后续插件。如果不在，则继续执行后续插件。

初始化参数说明:

```yaml
tag: ''
type: 'hosts'
args:
  hosts:
    - 'google.com 108.177.122.113' # 可以是一条记录
    - 'ext:./hosts'                # 可以 `ext:` 为前缀，从外部文件导入。
```

格式:

- 域名规则在前，IP 在后。支持一行多个 IP，支持 IPv6。支持多行合并。
- 如果域名匹配方式被省略，则默认是 `full` 完整匹配。
- 其他域名匹配方式详见: [这里](#域名匹配规则)

格式示例:

```txt
# 支持一行多个 IP
dns.google 8.8.8.8 2001:4860:4860::8888 ...
# 支持多行合并，会和上面的数据合并在一起，而不是覆盖。
dns.google 8.8.4.4
```

### _single_flight 去除重复请求

`_single_flight` 是预初始化插件，可直接使用。如果同时有多个相同的请求经过 `_single_flight` 插件，则只有第一个请求会继续执行后续序列。其他的请求会原地等待然后使用第一个请求的结果。可以减少转发量，降低负载。

`_single_flight` 会抑制向上游发送重复请求，但并不是把下游的重复请求丢弃，下游的重复请求依旧会得到重复的应答。因此对下游无任何影响。

如果上游连接可靠，下游存在大量多发。使用该插件能减少不必要的转发，减少负载。(比如部署在服务器上)

如果上游连接不可靠，因为该插件会抑制所有重试连接，会使情况变得更糟。(比如本地宽带网络状况很糟)

### _prefer_ipv4/6 优先使用 ipv4/6

`_prefer_ipv4` 和 `_prefer_ipv6` 是预初始化插件，可直接使用。

下面为了表述方便，仅以 `_prefer_ipv4` 为例。 `_prefer_ipv6` 同理。

`_prefer_ipv4` 可以让下游优先使用双栈域名的 IPv4 地址。只会在域名存在 A 地址的前提下屏蔽 AAAA 请求。相比强行屏蔽所有 AAAA 请求，不会影响纯 IPv6 域名的解析。

`_prefer_ipv4` 处理 AAAA 请求时会格外产生一个 A 请求(该请求也会继续执行后续序列)。如果成功获得域名的 A 记录，则原 AAAA 请求会被用空应答屏蔽。因此理论上会使上游流量增加 50%。(支持双栈的客户端会同时发送 A 和 AAAA 两个请求，但插件在处理 AAAA 时会格外产生一个 A 请求，共三个请求被发送至上游)。

## 修改请求或应答

### ecs 为请求附加 ECS

初始化参数说明:

```yaml
tag: ''
type: 'ecs'
args:
  auto: false             # 是否自动将用户请求的来源地址作为 ECS 附加到请求。
                          # 如果为 true，则预设地址不会被使用。
                          # 仅适用于公网的服务器。本地运行不要启用这个功能。
  ipv4: '1.2.3.4'         # 预设的 IPv4 地址。会优先附加在 A 请求里。
  ipv6: '2001:dd8:1a::'   # 预设的 IPv6 地址。会优先附加在 AAAA 请求里。
  force_overwrite: false  # 如果请求已有 ECS，是否强制覆盖。
  mask4: 24               # 用于 ipv4 地址的掩码。默认: 24。
  mask6: 48               # 用于 ipv6 地址的掩码。默认: 48。
```

### _no_ecs 删除请求和应答中的 ECS

`_no_ecs` 是预初始化插件的 tag，可直接使用。

运行流程:

- 从前到后: 删除请求的 ECS。
- 从后到前: 删除应答的 ECS。

### ttl 修改应答的生存时间

初始化参数说明:

```yaml
tag: ''
type: 'ttl'
args:
  minimal_ttl: 300  # 最小TTL。如果非零，小于这个数的应答的TTL会被修改成这个值。
  maximum_ttl: 3600 # 最大TTL。如果非零，大于这个数的应答的TTL会被修改成这个值。
```

### blackhole 丢弃应答或生成假应答

`blackhole` 会丢弃应答，或生成特定应答来屏蔽请求。

以下预初始化的插件 `tag` 可直接使用:

- `_drop_response`: 将应答设为空值(丢弃已存在的应答)。
- `_block_with_empty_response`: 生成 Rcode 为 0 的空应答。(模拟域名存在但没有所请求类型的记录)
- `_block_with_servfail`: 生成 Rcode 为 2 (SERVFAIL: 服务器失败)应答。
- `_block_with_nxdomain`: 生成 Rcode 为 3 (NXDOMAIN: 域名不存在)应答。

初始化参数说明:

```yaml
tag: ''
type: 'blackhole'
args:
  rcode: 0          # 生成`Rcode`为该值的应答。如果负数，则将应答设为空值(丢弃已存在的应答)。
  ipv4: '127.0.0.1' # 如果请求类型是 A，则生成 IP 为该地址的应答。
  ipv6: '::1'       # 如果请求类型是 AAAA，则生成 IP 为该地址的应答。
```

- `ipv4` 和 `ipv6` 的优先级高于 `rcode`。也就是说，如果都配置了， A/AAAA 会请求生成 IP 应答，其余类型会生成状态为 RCODE 的应答。

## 转发请求

### fast_forward

mosdns 自带模块。TCP/DoT 支持 RFC 7766 的 pipeline 连接复用。`fast` 意思是该插件偏向性能。

初始化参数说明:

```yaml
tag: ''
type: 'fast_forward'
args:
  # 上游服务器。至少要配置一个。可配置多个，会并发请求全部服务器。
  upstream:
    - addr: 'https://dns.google/dns-query'
      dial_addr: '8.8.8.8:443'
      socks5: '127.0.0.1:1080'
      trusted: true
      idle_timeout: 30
      max_conns: 1
      insecure_skip_verify: false
    - addr: 'tcp://8.8.8.8'
      idle_timeout: 5
      trusted: true

  timeout: 5
  ca: [ ]
```

- `addr` 必需。服务器地址。支持四种协议。省略 scheme 默认为 UDP 协议。省略端口号会使用默认值。格式示例:
  - UDP: `8.8.8.8`, `208.67.222.222:443`
  - TCP: `tcp://8.8.8.8`
  - DoT: `tls://dns.google`
  - DoH: `https://dns.google/dns-query`
- `dial_addr`: 手动指定服务器的实际网络地址，格式 `host:port`，端口号不可省略。会和此地址建立连接而不是 `addr` 中指示的网络地址。
  - 比如: `addr: 'tls://dns.google'`，`dial_addr: '127.0.0.1:853'`，会和 `127.0.0.1:853` 建立连接，但仍采用 `dns.google` 作为 SNI。
  - 如果服务器地址包含域名
    - 建议设定该参数来指定其 IP 地址，可以免去每次连接服务器还要解析服务器地址带来的格外消耗。
    - 当本机运行 mosdns 并且将 DNS 指向自己时，必须为域名地址指定 IP 地址，否则会出现解析死循环。
  - 可以用来配合端口转发。
- `socks5`: socks5 服务器地址。格式 `host:port`。暂不支持用户名密码认证。不支持 UDP 协议。
  - 当本机运行 mosdns 并且将 DNS 指向自己时，必须使用 IP 地址，否则会出现解析死循环。
- `trusted`: 是否是可信服务器。
  - 可信服务器的任何应答都会被接受。其余服务器只接受 RCODE 为 0 (SUCCESS) 的应答。这里的"可信" = "稳定"，指服务器不会频繁的返回 SERVFAIL，不会滥用 NXDOMAIN 之类的错误应答。和服务器有没有污染没有关系。
  - 第一个服务器默认是可信服务器且不可修改。其余默认不可信。
- `idle_timeout` 连接复用空连接最长保持时间。单位: 秒。非零值会启用连接复用。默认 DoH: 30 ，TCP/DoT: 0 (默认禁用连接复用)。
  - DoH 的连接复用由 HTTP 协议层实现。
  - TCP/DoT 的连接复用不是什么黑科技，是 RFC 7766 标准，几乎所有知名公共服务器都支持。由于 RFC 7766 的连接复用是建议并不是强制要求，服务器可以不支持。所以对于 TCP/DoT 默认禁用连接复用。启用 TCP/DoT 连接复用前必须确定服务器是否支持，强行启用可能会出现请求错误。Tips: mosdns 自带一个小工具命令能检查 TCP/DoT 服务器是否支持连接复用和服务器的空连接保持时间。
- `max_conns` 连接复用最大连接数。默认: 1。
  - 个人用户一般不需要改。盲目调大 `max_conns` 影响连接复用的效率。
  - 服务器建议根据平均并发请求数(平均每秒请求数x平均响应时间)调整。比如平均并发数的十分之一 (平均一条连接内有十个请求)。
- `insecure_skip_verify`: 禁用 TLS 验证。
- `timeout`: 请求超时时间。单位: 秒。默认 5。
- `ca`: 用于 TLS 验证的 CA 证书路径。是数组，可填入多个证书。默认使用系统证书池。

<details><summary>TCP/DoT 的 pipeline 连接复用和连接"重"用 (e.g. coredns，dnsproxy，forward 插件) 的区别</summary><br>

- 连接复用: 每条连接可同时处理多个请求。可以限定最大连接数。
- 连接"重"用: 每条连接内只能同时处理一个请求。连接数 = 并发请求数。

连接复用的连接利用率更高，负载更稳定。比如当并发请求数从 100 突增到 200 时。连接"重"用没有连接可以重用，需要为新增的请求建立 100 个新连接。建立连接需要时间，这增加了请求的响应时间。以向 TCP 连接发送一个 DNS 数据包为基准，新建一个 TCP 连接需要消耗其 20 倍的 CPU，新建一个 TLS 连接需要消耗其 500 倍的 CPU。所以连接"重"用的负载会因流量变大 1 倍而增加 20 到 500 倍。而连接复用只需将新增的请求分发到已有连接内。不会增加请求的响应时间，负载也只会增加 1 倍。

</details>

### forward

使用了 AdguardHome 的请求模块 [AdguardTeam/dnsproxy/upstream](https://github.com/AdguardTeam/dnsproxy/tree/master/upstream)。支持 AdguardHome 的 bootstrap 和 fastest_ip (测试所有解析到的 IP 的延时，然后仅返回延时最低的)。

初始化参数说明:

```yaml
tag: ''
type: 'forward'
args:
  # 上游服务器。可配置多个。至少要配置一个。会并发请求全部服务器。
  upstream:
    - addr: 'https://dns.google/dns-query' # 必需。服务器地址。
      ip_addr:  # 当服务器地址为域名时，手动指定服务器的 IP 地址。可以配置多个。
                # 如果配置了，则不会使用 bootstrap 服务器。
        - '8.8.8.8'
        - '2001:4860:4860::8888'
      trusted: true # 是否是可信服务器。mosdns 的移植功能，说明详见 `fast_forward` 插件。
    - addr: 'https://1.1.1.1/dns-query'
      ip_addr:
        - '1.1.1.1'
        - '2606:4700:4700::1111'
      trusted: true

  # 用于解析上游服务器域名的 bootstrap 服务器地址。可配置多个。为空会使用系统默认方式解析域名。
  # 服务器地址不能包含域名。
  bootstrap:
    - 'tls://1.1.1.1'
    - 'https://223.5.5.5/dns-query'
    # ...

  timeout: 5          # 请求超时时间，单位: 秒。
  fastest_ip: false   # 最快 IP 模式。测试所有解析到的 IP 的延时，然后仅返回延时最低的。
                      # (注意: 测试需要时间，启用这个功能会导致 DNS 响应时间变长，可能很长。)
  insecure_skip_verify: false  # 禁用 TLS 身份验证。
```

`addr` 地址格式和 AdguardHome 一样。来自 AdguardHome 的示例:

- UDP: `8.8.8.8`, `208.67.222.222:443`
- TCP: `tcp://8.8.8.8`
- DoT: `tls://dns.google`
- DoH: `https://dns.google/dns-query`
- DoQ: `quic://dns.adguard.com`
- DNS stamp: `sdns://...` 详见 [dnscrypt.info](https://dnscrypt.info/stamps-specifications)

<details><summary>Linux 上使用 DoQ 出现<code>failed to sufficiently increase receive buffer size</code> 报错的解决办法</summary><br>

有sysctl的情况下，用 `sysctl -w net.core.rmem_max=2500000`。

没有sysctl，用 `echo 2500000 > /proc/sys/net/core/rmem_max` 来解决。

</details>

### 不正经的性能测试

以下是 mosdns 使用这两个插件和其他常见 DNS 转发器的不正经的性能测试，仅供参考。

环境: 单核 i7-7700HQ @ 2.80Ghz CPU，有 AES 硬件加速。同机回环 IO，没有延时。并发 32 个请求。所有软件都是最简配置，仅转发至一个上游。

|     | `forward` | `fast_forward` | dnsproxy | smartdns | overture | dnsmasq |
| --- | --------- | -------------- | -------- | -------- | -------- | ------- |
| UDP | 6300      | 24000          | 4900     | 60000+   | 7000     | 39000   |
| TCP | 8200      | 27000          | 3800     | 48000+   | 8600     | ?       |
| DoT | 21000     | 25000          | 11000    | 56000+   | ?        | /       |
| DoH | 14000     | 14000          | 6500     | 24000+   | ?        | /       |

说明: `/` 表示不支持这个协议。`?` 表示未测试。单位: 每秒处理数 `op/s`。`+` 表示 smartdns 的性能爆表已超测试程序上限。

## 动态路由

### ipset 写入应答 IP 到系统 ipset

初始化参数说明:

```yaml
tag: ''
type: 'ipset'
args:
  set_name4: ''   # 将 ipv4 地址写入这个 set。这个 set 的 family 类型需为 `inet`。
  set_name6: ''   # 将 ipv6 地址写入这个 set。这个 set 的 family 类型需为 `inet6`。
  mask4: 0        # 写入 ipv4 地址时使用的掩码。默认: 24。
  mask6: 0        # 写入 ipv6 地址时使用的掩码。默认: 32。
```

- 仅支持 Linux 系统，其他平台使用该插件不报错，但也不会有作用。
- 插件添加新 IP 时相当于执行了 `ipset add <set_name> <IP>/<mask>` 命令。
- 插件使用 netlink 直接与内核通信，并不依靠 `/sbin/ipset` 命令。大流量时不会有性能问题。
- 该插件不会创建 set。set 需要由用户提前创建。必须为 `hash:net` 类型。建议设置非零的 `timeout` 属性。实现自动清除长时间没有用到的地址。

创建 ipset 表命令示例:

```bash
ipset create <set_name4> hash:net family inet timeout 86400 maxelem 130050
ipset create <set_name6> hash:net family inet6 timeout 86400 maxelem 130050
```

### nftset 写入应答 IP 到系统 nftables

初始化参数说明:

```yaml
tag: ''
type: 'nftset'
args:
  table_family4: '' # table family 类型。'ip', 'ip6', 'inet' 其中之一。
  table_family6: ''
  table_name4: ''   # table 的名字。
  table_name6: ''
  set_name4: ''     # set 的名字。
  set_name6: ''
  mask4: 0       # 如果 set 带有 interval flag。写入 IP 地址时使用的掩码。默认: 24。
  mask6: 0       # 默认: 32。
```

- 仅支持 Linux 系统，其他平台使用该插件不报错，但也不会有作用。
- 参数结尾 `4/6` 对应存储 `ipv4/6` 使用的参数。
- 插件添加新 IP 时相当于执行了 `nft add element <table_family> <table_name> <set_name> {<IP>/<mask>...}` 命令。
- 插件使用 netlink 直接与内核通信，并不依靠 `/sbin/nft` 命令。大流量时不会有性能问题。
- 该插件不会创建对应的 set。set 需要由用户提前创建。
- set 建议设置 `timeout` 来实现自动清除长时间没有用到的地址。
- set 建议设置 `interval` flag。插件会自动识别这个 flag，然后会以 IP 段的方式存储 IP。

创建 nftables set 命令示例:

```bash
nft add table inet <table_name>
nft add set inet <table_name> <set_name4> {type ipv4_addr\; timeout 7d3h8m45s \; flags interval\;}
nft add set inet <table_name> <set_name6> {type ipv6_addr\; timeout 7d3h8m45s \; flags interval\;}
```

## 其他

### arbitrary 返回任意应答 (实验性)

`arbitrary` 可以构建任意应答。如果请求成功匹配规则，则生成应答并跳过后续插件。如果不在，则继续执行后续插件。

初始化参数说明:

```yaml
tag: ''
type: 'arbitrary'
args:
  rr:   # resource record
    - 'dns.google IN A ANSWER dns.google. IN A 8.8.8.8'
    - 'dns.google IN AAAA ANSWER dns.google. IN AAAA 2001:4860:4860::8888'
    - 'ext:./rr.txt'  # 以 `ext:` 开头，从外部文件导入。
```

格式示例:

```txt
# [qName]   [qClass]  [qType] [section] [RFC 1035 resource record ...]
dns.google  IN        A       ANSWER    dns.google. IN A 8.8.8.8
dns.google  IN        A       ANSWER    dns.google. IN A 8.8.4.4
dns.google  IN        AAAA    ANSWER    dns.google. IN AAAA 2001:4860:4860::8888
example.com IN        A       NA        example.com.  IN  SOA   ns.example.com. username.example.com. ( 2020091025 7200 3600 1209600 3600 )
```

- `qName`: 域名匹配规则。如果匹配方式被省略，则默认是 `full` 完整匹配。
  - 其他域名匹配方式详见 [域名匹配规则](#域名匹配规则)。
- `qClass`, `qType`: 请求的类型。可以是字符，比如 `A`，`AAAA` 等，必须大写，理论上支持所有类型。如果遇到不支持，也可以换成对应数字。
- `section`: 该资源记录在应答的位置。可以是 `ANSWER`, `NS`, `EXTRA`。
- `RFC 1035 resource record`: RFC 1035 格式的资源记录 (resource record)。不支持换行，域名不支持缩写。具体格式可以参考 [Zone file](https://en.wikipedia.org/wiki/Zone_file) 或自行搜索。

运行方式: 如果 `qName`,  `qClass`, `qType` 成功匹配请求，则将所有对应的 `RFC 1035 resource record` 的记录放在应答 `section` 部分。然后终止插件执行，返回应答。

### bufsize 限制请求的 EDNS0 的 UDP 负载大小

初始化参数说明:

```yaml
tag: ''
type: 'bufsize'
args:
  size: 512 # EDNS0 UDP 负载大小上限。默认 512。最大 4096。
```

### padding 填充 DNS 报文至固定长度 (实验性)

使用 EDNS0 的 Padding Option 将 DNS 报文用 0 填充至固定长度。据说能防止流量分析保护隐私。填充 DNS 报文这种操作是有规范的(RFC 7830, 8467)。Google，Cloudflare 等都已支持。"实验性"只表示这个插件的功能目前不全。

预定义插件:

- 填充请求:
  - `_pad_query`: 会填充请求至 128 bytes。建议紧挨在转发插件前面，中间不要有其他插件。因为如果请求前被其他插件修改，其长度会变。
- 填充应答:
  - `_enable_conditional_response_padding`: 启用有条件应答填充。如果客户端对请求进行了填充，则填充应答至 468 bytes。(比如 Google DNS 目前是有条件填充)
  - `_enable_response_padding`: 启用应答填充。只要请求包含 EDNS0，则填充应答至 468 bytes。(比如 Cloudflare DNS 目前是这个填充方式)
  - 因为填充应答属于收尾工作，这两个插件会在执行序列从后到前运行时填充应答，所以建议放在执行序列靠前位置(尽量最后生效)，避免其他插件在填充后修改了应答导致长度发送变化。

补充:

- 只有使用加密的 DNS 连接，填充才有意义。
- 长度 128, 468 bytes 是 RFC 8467 的建议值。
- “据说能防止流量分析保护隐私” 的来源: [Google DoH 的介绍页](https://developers.google.com/speed/public-dns/docs/doh#privacy_best_practices)

### sleep 延时执行

人为制造延时。调试时使用。

初始化参数说明:

```yaml
tag: ''
type: 'sleep'
args:
  duration: 100  # 等待时间。单位: 毫秒。
```

# 服务插件

## server 启动 DNS/DoT/DoH 服务器

初始化参数说明:

```yaml
tag: ''
type: 'server'
args:

  # 执行序列。收到的请求将会运行这个序列。运行结束后，送应答回客户端。
  entry:
    - 'cache'
    - 'sequence'
    - ...
  max_concurrent_queries: 0  # 插件最大并发处理请求数。默认 0 代表无限制。
  server:                    # 服务器设置。可配置多个。至少要配置一个。
    - protocol: 'doh'          # 必需。服务器协议。可以是 `udp`, `tcp`, `dot/tls`, `doh/https`, `http`。
      addr: ':443'             # 必需。服务器监听地址。省略 IP 会监听所有地址(包括 IPv6)。
      timeout: 5               # 请求处理超时时间。单位: 秒。默认: 5。
      idle_timeout: 10         # 连接复用空连接超时时间。单位: 秒。默认: 10。适用于除了 `udp` 以外的协议。
      cert: '/path/to/my/cert' # `dot`, `doh` 必需。PEM 格式的证书文件。
      key: '/path/to/my/key'   # `dot`, `doh` 必需。PEM 格式的密钥文件。
      url_path: '/dns-query'   # url 路径。适用于 `doh`, `http`。如果为空，则任意路径的请求都能被处理。
      get_user_ip_from_header: 'X-Forwarded-For'  # 适用于 `doh`, `http`。尝试从反向代理的 HTTP 头获取用户 IP。
```

- `tcp`, `dot` 协议支持 RFC 7766 连接复用。
- `doh` 协议为 RFC 8844 标准。支持 `GET` 和 `POST`，支持 HTTP/2。
- `http` 协议是没有 TLS 的 `doh`，需配合 HTTPS 反向代理使用。
- `timeout`: 这个值限定了收到的请求的最长处理时间。如果处理请求的执行序列用时超过这个时间，会被强制终止，并返回一个超时错误。
- `max_concurrent_queries`: 最大并发处理请求数。一个插件内启动的所有服务器共享这个限制。这是软限制，溢出的请求不会立即被丢弃，而是进入等待，如果直到 `timeout` 超时还没有被处理，才会被丢弃。但如果等待的请求数超过该值的三倍，则新请求会被立即丢弃。

# 匹配器插件

匹配器插件匹配请求和应答状态，返回 `true` or `false`。

## query_matcher 匹配请求的特征

以下预初始化的插件 `tag` 可直接使用:

- `_qtype_AAAA`: QTYPE 是 AAAA。
- `_qtype_A_AAAA`: QTYPE 是 A 或 AAAA。
- `_query_is_common`: 常见请求类型。(QTYPE 是 A 或 AAAA 并且 QCLASS 是 INET)

初始化参数说明:

```yaml
tag: ''
type: 'query_matcher'
args:
  qtype: [1, 2, 3]          # 匹配 QTYPE
  qclass: [1, 2, 3]         # 匹配 QCLASS
  domain:                   # 匹配请求域名。这是个`域名匹配器`。详见下文。
    - 'google.com'
    - 'ext:./geosite.dat:cn'
  client_ip:                # 匹配客户端 IP 。这是个 `IP 匹配器`。详见下文。
    - '192.168.1.1/24'
    - 'ext:./private_ip.list'
  logical_and: false        # 逻辑"与"模式。必须满足所有匹配条件才会返回 `true`。
```

## response_matcher 匹配应答的特征

以下预初始化的插件 `tag` 可直接使用:

- `_response_rcode_success`: 应答的 `RCODE` 是 0。

初始化参数说明:

```yaml
tag: ''
type: 'response_matcher'
args:
  rcode: [1, 2, 3]          # 匹配 RCODE。
  ip:                       # 匹配应答 A 和 AAAA 记录的 IP 。这是个 `IP 匹配器`。详见下文。
    - '192.168.1.1/24'
    - 'ext:./geoip.dat:cn'
  cname:                    # 匹配应答 CNAME 域名。这是个`域名匹配器`。详见下文。
    - 'google.com'
    - 'ext:./geosite.dat:cn'
  logical_and: false        # 逻辑"与"模式。必须满足所有匹配条件才会返回 `true`。
```

## 域名匹配器

配置示例:

```yaml
# 可以是文本数据。域名匹配规则详见下文。
- 'google.com'
- 'keyword:google'
- 'regexp:.+\.google\.com$'

# 可以是外部文件，用 `ext:` 作为前缀。
- 'ext:./dnsmasq-china-list'    # 可以是包含多条文本数据的纯文本文件。
- 'ext:./geosite.dat:cn'        # 可以是 v2ray 域名数据文件。需用 `:` 指明类别。
```

文本域名数据一条规则一行。如果域名匹配方式被省略，则默认是 `domain` 域匹配。

域名匹配规则说明详见: [这里](#域名匹配规则)

v2ray 域名数据文件还可以使用多个 `@` 过滤属性，只有同时满足所有 `@attr` 的域名规则才会被使用。e.g. `geosite.dat:us@attr1@attr2`

## IP 匹配器

配置示例:

```yaml
# 可以是文本数据。每行一个 CIDR 或 IP，支持 IPv6。
- '192.168.1.1/24'
- '2001:250::/31'
- '192.168.1.1'
# 可以是外部文件，用 `ext:` 作为前缀。
- 'ext:./private_ip.list'   # 可以是纯文本文件。包含多条文本数据。
- 'ext:./geoip.dat:cn'      # 可以是 v2ray geoip 文件。需用 `:` 指明类别。
```

性能:

- 二分搜索，$O(log_2(n))$
- 每载入 1w IP 约占用 256KB 内存。

# 补充

## 域名匹配规则

域名规则有多个匹配方式:

- 以 `domain:` 开头，域匹配。e.g: `domain:google.com` 会匹配自身 `google.com`，以及其子域名 `www.google.com`, `maps.l.google.com` 等。
- 以 `full:` 开头，完整匹配。e.g: `full:google.com` 只会匹配自身。
- 以 `keyword:` 开头，关键字匹配。e.g: `keyword:google.com` 会匹配包含这个字段的域名，如 `google.com.hk`, `www.google.com.hk`。
- 以 `regexp:` 开头，正则匹配([Golang 标准](https://github.com/google/re2/wiki/Syntax))。e.g: `regexp:.+\.google\.com$`。

性能:

- `domain` 和 `full` 匹配使用 HashMap，O(1)。载入再多的域名匹配也几乎不消耗 CPU。
- 即使是嵌入式设备，只要内存不是非常的小，也可以使用像 [oisd](https://oisd.nl/downloads) 里的 `domains full` 这种百万数量级的广告域名屏蔽表。
- `keyword` 和 `regexp` 是遍历匹配，O(n)。不建议导入太多。
- 每载入 1w 域名约占用 1m 内存。

---

到底了！没有找到想要的功能么？提交一个 [Feature request](https://github.com/IrineSistiana/mosdns/issues/new?assignees=&labels=&template=feature_request.md&title=%5BFeature+request%5D)。
