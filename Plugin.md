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
  - [动态路由](#动态路由)
    - [ipset 写入应答 IP 到系统 ipset](#ipset-写入应答-ip-到系统-ipset)
    - [nftset 写入应答 IP 到系统 nftables](#nftset-写入应答-ip-到系统-nftables)
  - [其他](#其他)
    - [arbitrary 返回任意应答 (实验性)](#arbitrary-返回任意应答-实验性)
    - [bufsize 限制请求的 EDNS0 的 UDP 负载大小](#bufsize-限制请求的-edns0-的-udp-负载大小)
    - [padding 填充 DNS 报文至固定长度 (实验性)](#padding-填充-dns-报文至固定长度-实验性)
    - [redirect 替换请求的域名 (实验性)](#redirect-替换请求的域名-实验性)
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

mosdns 会按照配置文件中的设置将插件初始化。 **每个初始化的插件都是独立的，互不影响。** 比如不同的 `cache` 插件是完全独立的不共享缓存。所以同 `type` 的插件可以初始化任意多个，只要插件的 `tag` 不重复就行。

一些常用的插件配置已经被 mosdns 预先初始化好了，`tag` 以 `_` 开头以便区分。可以直接调用。

mosdns 加载配置文件时**不会检查插件内引用的 `tag` 是否正确**(比如执行序列里的某个 `tag` 是否存在，是否可以用在 `if` 匹配等等)。不正确的插件 `tag`，只有被运行时才会报错。所以程序成功加载不代表配置文件逻辑没有问题。

## 什么是执行序列

"执行序列"数组用来定义插件运行的顺序。不止一个插件可以定义"执行序列"，因此将这部分单独写在这里。本 wiki 中除非特别说明，否则所有需要填"执行序列"的参数都是指这种数组。

`_return` 是一个特殊的预初始化插件，当运行到 `_return` 时，将不再执行**当前**执行序列的后续的插件。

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
  exec:  # 条件为真后，使用的分支执行序列。
    - 'forward'
    - 'ttl'
  else_exec: # 否则
    - 'forward'
    - 'ttl'

# 可以是 load_balance。
# 轮换使用其内部的分支序列。
- load_balance:
    - - 'ecs_1'     # 分支执行序列 #1。
      - 'forward_1'
    - - 'ecs_2'     # 分支执行序列 #2。
      - 'forward_2'
    # ...           # 不限数量，可继续添加。
```

<details><summary>高级操作: 并发，失败自动回滚(故障转移)</summary><br>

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

`fallback`，`parallel` 内的序列是**独立的**，在序列内对请求或应答的修改，不会影响其他并行的序列。同样 `_return`，`cache` 等能提前终止序列运行的插件，也只会终止自身序列，不会对其他序列产生影响。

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

如果缓存命中，则返回应答并跳过后续插件。如果没有命中，则继续执行后续插件，然后缓存应答。

以下预初始化的插件 `tag` 可直接使用:

- `_default_cache`: 默认配置的内存缓存。

建议使用位置: 执行序列最前、转发插件前。

初始化参数说明:

```yaml
tag: ''
type: 'cache'
args:
  size: 1024  # 内存缓存大小。单位: 条。默认: 1024。每个 cache 插件的缓存是独立的。

  # redis 外部缓存地址。
  # 如果非空，将使用外部 redis 作为缓存。size 参数将不会有用。缓存大小由 redis 控制。
  # cache 不会删除 redis 中的数据，但会为数据设定 TTL。
  # redis 需要 v2 及以上版本。如果多个 cache 插件连接到同一个 redis 数据库，数据是共享的。
  # TCP 连接: `redis://<user>:<password>@<host>:<port>/<db_number>`
  # Unix 连接: `unix://<user>:<password>@</path/to/redis.sock>?db=<db_number>`
  redis: 'redis://localhost:6379/0'

  # redis 超时。单位: 毫秒。默认: 50。
  # 如果 redis 在该时间内无响应，cache 会认为 redis 出现了问题。cache 会临时停用 redis 并
  # 跳过所有请求。同时间歇性(1~30s 逐次递增)尝试 ping redis，直至再次成功连接。
  # 注: 用户需保证 redis 足够的快，连接稳定。一个慢 redis 会严重影响 cache 的性能。
  redis_timeout: 50

  # lazy cache 设定。lazy_cache_ttl > 0 会启用 lazy cache。
  # 所有应答都会在缓存中存留 lazy_cache_ttl 秒。
  # 如果命中过期的应答，则会立即返回 TTL 为 lazy_cache_reply_ttl 的应答，然后后台去更新该应答。
  lazy_cache_ttl: 0        # lazy cache 生存时间。单位: 秒。默认: 0 (禁用 lazy cache)。
                           # RFC 8767 的建议值 86400（1天）~ 259200（3天）
  lazy_cache_reply_ttl: 30 # 返回过期应答的 TTL。默认 30 (RFC 8767 的建议值)。

  cache_everything: false  # cache 默认只缓存有且只有一个 Question 的请求(简单请求)的应答。启用后可强制缓存
                           # 所有请求的应答。请求的状态以运行到 cache 时为准。比如一个简单请求在 cache 后被
                           # 插入格外信息，不会影响 cache 缓存这个请求，也不会影响 cache 后续查找这个简单请求。
                           # 注: 基本上所有客户端(各种系统，软件)都只会发送简单请求。一般情况没必要启用
                           # 这个选项。除非下游有大量 DNS 转发器请求里附加了 DNS 扩展协议 EDNS0 等格外记录导
                           # 致缓存命中率过低。这个选项会简单粗暴的将完整的请求作为 key，不管请求里包含什么记
                           # 录。某些记录，比如大量的 EDNS0 COOKIE 和 PADDING，可能会大幅降低缓存命中率。
                           # mosdns 没有能力单独处理各种 DNS 记录。如果需要功能更精细完整的 cache，请用专业软件，
                           # 比如 unbound。
```

<details><summary>使用 dig 等工具测试发现缓存没有生效</summary><br>

dig 等工具默认设置发出的请求带有很多 DNS 扩展协议的东西(请求并不只有 Question 域名，还有很多东西比如随机的 cookie 什么的)。`cache` 默认不会缓存这些请求。dig 测试需加 `+noedns` 参数。 e.g. `dig +noedns www.google.com` 。

</details>

### hosts 域名映射 IP

如果域名在 hosts 内，则生成应答并跳过后续插件。如果不在，则继续执行后续插件。

建议使用位置: 执行序列最前。

初始化参数说明:

```yaml
tag: ''
type: 'hosts'
args:
  hosts:
    - 'google.com 108.177.122.113' # 可以是一条记录
    - 'ext:./hosts'                # 可以 `ext:` 为前缀，从外部文件导入。
```

注: 虽然都叫 hosts，但本插件所用的格式和平常 Win，Linux 系统内的那个 hosts 文件不一样。

格式:

- 域名规则在前，IP 在后。支持一行多个 IP，支持 IPv6。支持多行合并。
- 如果域名匹配规则的方式被省略，则默认是 `full` 完整匹配。域名匹配规则详见 [这里](#域名匹配规则)。

格式示例:

```txt
# 支持一行多个 IP
dns.google 8.8.8.8 2001:4860:4860::8888 ...
# 支持多行合并，下面这行会和上面的数据合并在一起，而不是覆盖。
dns.google 8.8.4.4
```

### _single_flight 去除重复请求

`_single_flight` 是预初始化插件，可直接使用。如果同时有多个相同的请求经过 `_single_flight` 插件，则只有第一个请求会继续执行后续序列。其他的请求会原地等待然后使用第一个请求的结果。可以减少转发量。

`_single_flight` 会抑制向上游发送重复请求，但并不是把下游的重复请求丢弃，下游的重复请求依旧会得到重复的应答，因此对下游无任何影响。如果上游连接可靠(比如部署在服务器上)下游存在大量多发，使用该插件能减少不必要的转发。如果上游连接不可靠(比如本地宽带糟)，因为该插件会抑制所有重试连接，会使情况变得更糟。

建议使用位置: 执行序列最前、转发插件前。

### _prefer_ipv4/6 优先使用 ipv4/6

`_prefer_ipv4` 和 `_prefer_ipv6` 是预初始化插件，可直接使用。

下面为了表述方便，仅以 `_prefer_ipv4` 为例。`_prefer_ipv6` 同理。

`_prefer_ipv4` 处理 AAAA 请求时会格外产生一个 A 请求(该请求也会和原请求一并继续执行后续序列)。如果成功获得域名的 A 记录，则原 AAAA 请求会被用空应答屏蔽。所以 `_prefer_ipv4` 只会在域名存在 A 地址的前提下屏蔽 AAAA 请求。和强行屏蔽所有 AAAA 请求相比，`_prefer_ipv4` 不会影响纯 IPv6 域名的解析。

使用位置: 必需放在转发插件前。建议放在执行序列最前。

## 修改请求或应答

### ecs 为请求附加 ECS

建议使用位置: 执行序列最前，转发插件前。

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

`_no_ecs` 是预初始化插件的 tag，可直接使用。会删除请求和应答中的 ECS。

建议使用位置: 执行序列最前。

### ttl 修改应答的生存时间

初始化参数说明:

```yaml
tag: ''
type: 'ttl'
args:
  minimal_ttl: 300  # 最小TTL。如果非零，小于这个数的应答的TTL会被修改成这个值。
  maximum_ttl: 3600 # 最大TTL。如果非零，大于这个数的应答的TTL会被修改成这个值。
```

建议使用位置: 转发插件后。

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

- `ipv4` 和 `ipv6` 的优先级高于 `rcode`。如果都配置了， A/AAAA 会请求生成 IP 应答，其余类型会生成状态为 RCODE 的应答。

## 转发请求

### fast_forward

mosdns 自带模块。比较适合大流量场景和专业用户。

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
      enable_pipeline: false
      enable_http3: false
      max_conns: 1
      insecure_skip_verify: false
    - addr: 'tcp://8.8.8.8'
      idle_timeout: 10
      trusted: true

  timeout: 5
  ca: [ ]
```

- `addr` 必需。服务器地址。省略 scheme 默认为 UDP 协议。省略端口号会使用协议的默认值。格式示例:
  - UDP: `8.8.8.8`, `208.67.222.222:443`
  - UDPME(v3.5.1+)(实验性): `udpme://8.8.8.8`
  - TCP: `tcp://8.8.8.8`
  - DoT (RFC7858): `tls://dns.google`，`tls://8.8.8.8:853`
  - DoH (RFC8484 GET): `https://dns.google/dns-query`， `https://8.8.8.8/dns-query`
  - 地址包含域名时请注意: 当本机运行 mosdns 并且将系统 DNS 服务器指向自己时，必须为域名地址指定 `dial_addr` IP 地址，否则会出现解析死循环。因为 `fast_forward` 没有 bootstrap，会让系统去解析域名地址。
  - 用 IP 地址会比用域名地址快一点，因为不用解析那个域名。DNS 服务器 IP 地址基本上永远不会换。
- `dial_addr`: 手动指定服务器的实际网络地址。省略端口号会使用协议的默认值。使用此地址建立连接而不是从 `addr` 中得到的地址。
  - 如果服务器必需要域名地址(必需要 SNI 或 Host 头)，该参数仍可手动指定服务器的 IP 地址。
- `socks5`: socks5 服务器地址。格式 `host:port`。数据将会通过该代理中转。暂不支持用户名密码认证。不支持 UDP 和启用了 HTTP3 的 DoH 协议。
- `trusted`: 是否是可信服务器。
  - 可信服务器的任何应答都会被接受。其余服务器只接受 RCODE 为 0 (SUCCESS) 的应答。这里的"可信" = "稳定"，指服务器不会频繁的返回 SERVFAIL，不会滥用 NXDOMAIN 之类的错误应答。和服务器有没有污染没有关系。
  - 第一个服务器默认是可信服务器且不可修改。其余默认不可信。
- `idle_timeout` TCP/DoT/DoH 连接复用空连接最长保持时间。单位: 秒。默认 DoH: 30 ，TCP/DoT: 10。负值可以强行禁用 TCP/DoT 连接复用。
  - DoH 的连接复用有 HTTP。TCP/DoT 的连接复用是 RFC 标准。
- `enable_pipeline`: TCP/DoT 使用 RFC 7766 的 pipeline 连接复用模式。要服务器支持。
- `enable_http3`: (v3.4.0+)(实验性) DoH 使用 HTTP/3(HTTP + QUIC)。要服务器支持。
  - 注意: 这个协议仍然是标准的 DoH，不是那个草案 DNS over QUIC。只需 DoH 服务器 HTTP 端支持 HTTP/3 即可。
- `max_conns`： 默认: 1。
  - UDP 协议时该参数控制收发数据包使用的套接字数。一般没必要改。
  - TCP/DoT 协议时该参数控制 pipeline 连接复用最大连接数。如果新请求没有空闲连接可用但能建立新连接(未到最大连接数上限)，本插件就会去建立新连接，否则随机将请求分发至已有连接。小流量场景调大 `max_conns` 可能会影响连接复用的效率。大流量服务器可能需要调高该值将流量分散，避免达到服务端的单条连接并发请求上限。
  - DoH 协议时该参数控制 HTTP/1 和 HTTP/2 的最大连接数。大流量服务器可能需要调高该值将流量分散，避免连接达到服务端的上限。如果所有连接都达到了上限，并且连接数达到了 `max_conns` 上限，后续请求会在本地被阻塞。
- `insecure_skip_verify`: 禁用 TLS 服务器证书验证。
- `ca`: 用于 TLS 验证的 CA 证书路径。是数组，可填入多个证书。默认使用系统证书池。

**UDP 协议一些补充:**

UDP 协议支持 TCP fallback。如果插件收到了被截断的的 UDP 应答(因为 UDP 数据包有大小限制)，会用 TCP 重试，然后打印一条警告 `truncated udp msg received, retrying tcp`。看见太多该警告请考虑换其他协议。

Tips: 因为本插件的其他协议都有连接复用的能力，延时可以和 UDP 一样低，没有 UDP 的包大小限制，还有快速重传机制(出现丢包会根据线路延时进行快速重传，而 UDP 协议需要客户端等待超时然后再次请求)。因此不一定非要用 UDP 协议。

**关于 UDPME 协议:**

UDPME 能借助 EDNS0 过滤掉有问题的 UDP 报文。实验性功能，使用条件特殊，不保证稳定性和可用性。

UDPME = UDP must have EDNS0。其实还是 UDP 协议。但是要求服务器必需支持 EDNS0。

原理: UDPME 会发送带 EDNS0 的请求报文，然后过滤掉没有 EDNS0 的应答报文。如果服务器支持 EDNS0，则会回应 EDNS0。因此过滤掉没有 EDNS0 报文可以过滤掉某些有问题的回应。

UDPME 上游默认是不可信的，即使是作为第一个上游。如有需要，需手动设定 `trusted: true`。

<details><summary>使用 dig 测试服务器是否支持 EDNS0</summary><br>

```txt
> dig +edns cloudflare.com @8.8.8.8

; <<>> DiG 9.16.1-Ubuntu <<>> +edns cloudflare.com @8.8.8.8
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 2173
;; flags: qr rd ra ad; QUERY: 1, ANSWER: 2, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 512   <-- 支持 EDNS0 的服务器应答中会包含这行
;; QUESTION SECTION:
;cloudflare.com.			IN	A

;; ANSWER SECTION:
cloudflare.com.		300	IN	A	104.16.132.229
cloudflare.com.		300	IN	A	104.16.133.229

;; Query time: 7 msec
;; SERVER: 8.8.8.8#53(8.8.8.8)
;; WHEN: Tue Mar 15 01:42:53 UTC 2022
;; MSG SIZE  rcvd: 75

```

</details>

**TCP/DoT 连接复用一些补充:**

`fast_forward` 的两种连接复用模式。

- 非 pipeline 模式(兼容模式)。满足早期的 RFC 1023 标准。所有服务器都支持。连接会重复使用。一条连接一次只能处理一个请求。如果有多个请求并发就会建立多个连接。
- pipeline 模式。满足新标准 RFC 7766。可以用一个连接承载所有请求。性能更好延时更低效率更高。现在大多数知名公共 DNS 服务器(比如 Google, Cloudflare)都已支持这种新的 pipeline 模式。如果服务器支持则应优先使用这个模式。

mosdns 自带一个小工具命令能测试 TCP/DoT 服务器的空连接保持时间和是否支持 pipeline 模式。可作为参数 `idle_timeout`，`enable_pipeline` 的参考。

<details><summary>测试 DoH 是否支持 HTTP3</summary><br>

本地测试: curl 7.66.0 版本以上可以

```bash
curl --http3 https://cloudflare-dns.com
```

或者 Google 搜 `http3 test`，有可以在线 HTTP3 测试的网站。不一定能反应本地的真实情况。

已知 Cloudflare `https://cloudflare-dns.com/dns-query` 和 Google `https://dns.google/dns-query` 现已支持 HTTP3。可做参考。

</details>

### forward

这个插件直接调用了 AdguardHome 的请求模块 [dnsproxy](https://github.com/AdguardTeam/dnsproxy/tree/master/upstream)。

初始化参数说明:

```yaml
tag: ''
type: 'forward'
args:
  # 上游服务器。可配置多个。至少要配置一个。会并发请求全部服务器。
  upstream:
    - addr: 'https://dns.google/dns-query' # 必需。服务器地址。
      ip_addr:  # 当服务器地址为域名时，手动指定服务器的 IP 地址。可以配置多个。
                # 如果配置了，则不会使用 bootstrap 服务器。会按顺序尝试连接配置的 IP。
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
                      # (注意: 测试需要等待所有上游返回并且探测 IP 也需要时间，启用这个功能
                      # 会导致 DNS 响应时间变长。这个功能仅适用于特定网络环境。建议启用前进
                      # 行实测避免负优化。)
  insecure_skip_verify: false  # 禁用 TLS 身份验证。
```

`addr` 地址格式和 AdguardHome 一样。来自 AdguardHome 的示例:

- UDP: `8.8.8.8`, `208.67.222.222:443`
- TCP: `tcp://8.8.8.8`
- DoT: `tls://dns.google`
- DoH: `https://dns.google/dns-query`
- DoQ: `quic://dns.adguard.com`
- DNS stamp: `sdns://...` 详见 [dnscrypt.info](https://dnscrypt.info/stamps-specifications)

更多说明详见 [dnsproxy 的 README](https://github.com/AdguardTeam/dnsproxy)。

<details><summary>Linux 上使用 DoQ 出现<code>failed to sufficiently increase receive buffer size</code> 报错的解决办法</summary><br>

有sysctl的情况下，用 `sysctl -w net.core.rmem_max=2500000`。

没有sysctl，用 `echo 2500000 > /proc/sys/net/core/rmem_max` 来解决。

</details>

## 动态路由

### ipset 写入应答 IP 到系统 ipset

建议使用位置: 转发插件后。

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

建议使用位置: 转发插件后。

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

`arbitrary` 可以构建任意应答。如果请求成功匹配规则，则生成应答并跳过后续插件。否则继续执行后续插件。

建议使用位置: 执行序列最前。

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
# [域名匹配规则]   [qClass]  [qType] [section] [RFC 1035 resource record ...]
dns.google        IN        A       ANSWER    dns.google. IN A 8.8.8.8
dns.google        IN        A       ANSWER    dns.google. IN A 8.8.4.4
dns.google        IN        AAAA    ANSWER    dns.google. IN AAAA 2001:4860:4860::8888
example.com       IN        A       NA        example.com.  IN  SOA   ns.example.com. username.example.com. ( 2020091025 7200 3600 1209600 3600 )
```

- `域名匹配规则`: 如果匹配方式被省略，则默认是 `full` 完整匹配。域名匹配方式详见 [域名匹配规则](#域名匹配规则)。
- `qClass`, `qType`: 请求的类型。可以是字符，比如 `A`，`AAAA` 等，必须大写，理论上支持所有类型。如果遇到不支持，也可以换成对应数字。
- `section`: 该资源记录在应答的位置。可以是 `ANSWER`, `NS`, `EXTRA`。
- `RFC 1035 resource record`: RFC 1035 格式的资源记录 (resource record)。不支持换行，域名不支持缩写。具体格式可以参考 [Zone file](https://en.wikipedia.org/wiki/Zone_file) 或自行搜索。

运行方式: 如果 `域名匹配规则`,  `qClass`, `qType` 成功匹配请求，则将所有对应的 `RFC 1035 resource record` 的记录放在应答 `section` 部分。然后终止插件执行，返回应答。

### bufsize 限制请求的 EDNS0 的 UDP 负载大小

建议使用位置: 执行序列最前(全局)。

初始化参数说明:

```yaml
tag: ''
type: 'bufsize'
args:
  size: 512 # EDNS0 UDP 负载大小上限。默认 512。最大 4096。
```

### padding 填充 DNS 报文至固定长度 (实验性)

使用 EDNS0 的 Padding Option 将 DNS 报文用 0 填充至固定长度。能防止流量分析保护隐私(来源: [Google DNS 开发者文档 - 最佳隐私实践](https://developers.google.com/speed/public-dns/docs/doh#privacy_best_practices))。填充 DNS 报文这种操作是有规范的(RFC 7830, 8467)，没有兼容性问题。所有服务器都能接受被填充的请求。Google，Cloudflare 等服务器现在还会主动填充应答。

预定义插件:

- 填充请求:
  - `_pad_query`: 作为客户端填充请求至 RFC 8467 建议的 128 bytes。
  - 使用位置要求: 必需在转发插件前面才有用。`_pad_query` 和转发插件之间不应该有其他会修改请求的插件。因为如果请求被其他插件修改，其长度可能会变。
- 填充应答:
  - `_enable_conditional_response_padding`: 作为服务器启用有条件应答填充。如果客户端对请求进行了填充，则填充应答至 RFC 8467 建议的 468 bytes。(比如 Google DNS 服务器目前是有条件填充)
  - `_enable_response_padding`: 作为服务器启用应答填充。只要请求包含 EDNS0，则填充应答至 468 bytes。(比如 Cloudflare DNS 服务器目前是这个填充方式)
  - 使用位置要求: 任何位置。但在填充应答插件前面不应该有会修改应答的插件。因为如果应答被其他插件修改，其长度可能会变。建议直接放在执行序列最靠前位置。

补充:

- 只有使用加密的 DNS 连接，填充才有意义。

### redirect 替换请求的域名 (实验性)

替换(重定向)请求的域名。请求域名 A，但返回域名 B 的记录。

A/AAAA 等常见的 DNS 记录应该没问题。不保证所有类型的记录都能兼容。

初始化参数说明:

```yaml
tag: ''
type: 'redirect'
args:
  rule:
  # 格式 [域名匹配规则] [重定向至域名] 
    - www.google.com dns.google
    - ext:./file.txt # 以 `ext:` 开头，从外部文件导入。
```

- `域名匹配规则`: 如果匹配方式被省略，则默认是 `full` 完整匹配。域名匹配方式详见 [域名匹配规则](#域名匹配规则)。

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
  timeout: 5                 # 请求处理超时时间。单位: 秒。默认: 5。
  server:                    # 服务器设置。可配置多个。至少要配置一个。
    - protocol: 'doh'          # 必需。服务器协议。可以是 `udp`, `tcp`, `dot/tls`, `doh/https`, `http`。
      addr: ':443'             # 必需。服务器监听地址。省略 IP 会监听所有地址(包括 IPv6)。
      idle_timeout: 10         # 连接复用空连接超时时间。单位: 秒。默认: 10。适用于除了 `udp` 以外的协议。
      cert: '/path/to/my/cert' # `dot`, `doh` 必需。PEM 格式的证书文件。
      key: '/path/to/my/key'   # `dot`, `doh` 必需。PEM 格式的密钥文件。
      url_path: '/dns-query'   # url 路径。适用于 `doh`, `http`。如果为空，则任意路径的请求都能被处理。
      get_user_ip_from_header: 'X-Forwarded-For'  # 适用于 `doh`, `http`。尝试从反向代理的 HTTP 头获取用户 IP。
```

- `tcp`, `dot` 协议支持最新的 RFC 7766 的 pipeline 连接复用模式(乱序应答)。
- `doh` 协议为 RFC 8844 标准。支持 `GET` 和 `POST`，支持 HTTP/2。
- `http` 协议是没有 TLS 的 `doh`，需配合 HTTPS 反向代理使用。
- `timeout`: 这个值限定了收到的请求的最长处理时间。如果处理请求的执行序列用时超过这个时间，会被强制终止，并返回一个超时错误。
- `max_concurrent_queries`: 最大并发处理请求数。一个插件内启动的所有服务器共享这个限制。这是软限制，溢出的请求不会立即被丢弃，而是进入等待，如果直到 `timeout` 超时还没有被处理，才会被丢弃。但如果等待的请求数超过该值的八倍，则新请求会被立即丢弃。

# 匹配器插件

匹配器插件匹配请求和应答状态，返回 `true` or `false`。

## query_matcher 匹配请求的特征

以下预初始化的插件 `tag` 可直接使用:

- `_qtype_AAAA`: QTYPE 是 AAAA。
- `_qtype_A_AAAA`: QTYPE 是 A 或 AAAA。
- `_query_is_common`: 常见请求类型。(QTYPE 是 A 或 AAAA 并且 QCLASS 是 INET)
- `_query_edns0`: 请求包含 EDNS0。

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
  ecs:                      # 匹配 ECS 的 IP 。这是个 `IP 匹配器`。详见下文。
    - '192.168.1.1/24'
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

- 二分搜索，$O(log_2(n))$。极快的匹配速度。载入再多的 IP 也不影响性能。
- 每载入 1w IP 约占用 256KB 内存。

# 补充

## 域名匹配规则

域名规则有多个匹配方式 (和 v2ray 一致):

- 以 `domain:` 开头，域匹配。e.g: `domain:google.com` 会匹配自身 `google.com`，以及其子域名 `www.google.com`, `maps.l.google.com` 等。
- 以 `full:` 开头，完整匹配。e.g: `full:google.com` 只会匹配自身。
- 以 `keyword:` 开头，关键字匹配。e.g: `keyword:google.com` 会匹配包含这个字段的域名，如 `google.com.hk`, `www.google.com.hk`。
- 以 `regexp:` 开头，正则匹配([Golang 标准](https://github.com/google/re2/wiki/Syntax))。e.g: `regexp:.+\.google\.com$`。

匹配顺序(也和 v2ray 一致): `full` > `domain` > `regexp` > `keyword`。

性能:

- `domain` 和 `full` 匹配使用 HashMap，O(1)。载入再多的域名也不影响性能。每载入 1w 域名约占用 1M 内存。
- `keyword` 和 `regexp` 是遍历匹配，O(n)。

---

到底了！没有找到想要的功能么？提交一个 [Feature request](https://github.com/IrineSistiana/mosdns/issues/new?assignees=&labels=&template=feature_request.md&title=%5BFeature+request%5D)。
