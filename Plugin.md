- [可执行插件](#可执行插件)
  - [执行序列](#执行序列)
    - [插件顺序参考](#插件顺序参考)
    - [sequence 执行序列插件](#sequence-执行序列插件)
  - [blackhole 丢弃或屏蔽请求](#blackhole-丢弃或屏蔽请求)
  - [ecs 为请求附加 ECS](#ecs-为请求附加-ecs)
  - [_no_ecs 删除 ECS](#_no_ecs-删除-ecs)
  - [转发请求](#转发请求)
    - [fast_forward](#fast_forward)
    - [forward](#forward)
    - [我该用哪个转发插件](#我该用哪个转发插件)
  - [cache 缓存](#cache-缓存)
  - [ipset 写入应答 IP 到系统 IPset](#ipset-写入应答-ip-到系统-ipset)
  - [hosts](#hosts)
  - [ttl 改写应答的生存时间](#ttl-改写应答的生存时间)
  - [arbitrary 返回任意应答 (实验性)](#arbitrary-返回任意应答-实验性)
  - [sleep 延时执行](#sleep-延时执行)
- [服务插件](#服务插件)
  - [server 启动 DNS/DoT/DoH 服务器](#server-启动-dnsdotdoh-服务器)
- [匹配器插件](#匹配器插件)
  - [query_matcher 匹配请求的特征](#query_matcher-匹配请求的特征)
  - [response_matcher 匹配应答的特征](#response_matcher-匹配应答的特征)
  - [域名匹配器](#域名匹配器)
  - [IP 匹配器](#ip-匹配器)

---

# 可执行插件

插件就像是一个可以被调用的函数。

## 执行序列

执行序列是一个数组，定义了插件运行的顺序与逻辑。很多插件会用到"执行序列"，因此将这部分单独写在这里。本 wiki 中除非特别说明，否则所有需要填"执行序列"的参数都是指这种数组。

一个"执行序列"由若干"命令"构成。执行顺序: 从前到后。"命令"可以是:

- 一个可执行插件的 tag。
- `if`: 有条件执行。
- `parallel`: 并行执行。
- `fallback`: 回滚。

格式说明:

```yaml
# 命令可以是一个可执行插件的 tag。比如:
- 'hosts'
- 'cache'
- 'ecs'

# 可以是 if 条件。
# `if`，`if_and` 至少设置一个。也可同时设置。
# 执行方式: （`if` 或 `if_and`） 为真 -> 执行 `exec` 序列。
- if: # `或`条件。必须是匹配器插件的 tag。任意匹配器为真即为真。
    - 'query_matcher'
    - '!query_matcher'  # 加 `!` 前缀可实现取反。
  if_and: # `与`条件。全部匹配器为真即为真。
    - 'query_matcher_1'
    - 'query_matcher_2'
  exec:  # 条件为真后会执行的序列。
    - 'forward'
    - 'ttl'

# 可以是 parallel。
# 是执行序列数组的数组。(二维数组)
# 并行运行其内部的执行序列。取最先返回的结果。
- parallel:
    - - 'ecs_1'     # 执行序列 #1。
      - 'forward_1'
    - - 'ecs_2'     # 执行序列 #2。
      - 'forward_2'
    # ...
  timeout: 0  # 并行队列超时。单位: 秒。可省略。
              # 默认 0: 使用默认超时策略: 任意队列成功应答后，停止其他队列运行。
              # 如果仅需要获得应答，建议默认，这样可以节省资源。
              # 非零值: 该 parallel 每个分支的超时都是独立的。可确保即使请求已经完成
              # 后队列内的命令仍然会继续执行。

# 可以是 fallback。
# 运行方式详见下文。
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

`_end` 是一个预定义插件，可以中止执行序列运行。

两种 `fallback` 机制说明:

- 常规 fallback: 监控主序列最近 `stat_length` 次的请求状态，如果出现 `threshold` 次错误，则下次请求会一并运行次序列。
- 快速 fallback: 主序列出错了，或者在 `fast_fallback` 毫秒内无应答，则开始运行次序列。主序列的错误会被马上纠正，比常规 fallback 策略更激进。
  - secondary 始终待命: 不管主序列有没有问题，次序列都会和主序列一并执行，其结果将会在需要回滚时，直接被使用。进一步降低 fallback 的回滚用时。
- 快速和常规 fallback 可以同时启用。

<details><summary><code>fallback</code>，<code>parallel</code> 内部序列是独立的</summary><br>

`fallback`，`parallel` 里面的执行序列是继承了外层序列的状态，但相互独立的新的序列。在序列内对请求或应答的修改，不会影响其他序列。同样 `_end` `cache` 等能提前终止序列运行的插件，也只会终止自身序列生效，不会对外层序列产生影响。

以 `parallel` 为例:

```yaml
- 'ecs'   # 外层序列为请求添加了 ECS。
- parallel:
    - - 'forward_1'   # 内部序列继承了外层序列的状态，请求都会带有 ECS。
    - - 'forward_2'
```

```yaml
- parallel:
    - - 'ecs'         # 在内部某个序列上添加 ECS。只会在本序列生效。
      - 'forward_1'
      - '_end'        # _end 也只终止自身，不会影响其它序列。
    - - 'forward_2'
- 'forward_local'
```

</details>

### 插件顺序参考

```yaml
# 转发前处理请求
- 'hosts/arbitrary'
- 'ecs'
- 'cache'
- if:
    - 'query_matcher'
  exec:
    - 'blackhole/...'
    - '_end'

# 转发
- 'forward/fast_forward'

# 转发后处理应答
- if:
    - 'response_matcher'
  exec:
    - 'blackhole/...'
    - '_end'
- 'ttl/ipset/...'
```

### sequence 执行序列插件

`sequence` 将一条执行序列包装成可执行插件。方便重复使用。

参数说明:

```yaml
tag: ''
type: 'sequence'
args:
  exec: # 执行序列数组
    - 'hosts'
    - 'cache'
    - if:
      # ...
    - parallel:
      # ...
```

## blackhole 丢弃或屏蔽请求

以下预定义的插件 `tag` 可直接使用:

- `_drop_response`: 将应答设为空值(丢弃已存在的应答)。
- `_block_with_empty_response`: 生成 Rcode 为 0 的空应答。
- `_block_with_servfail`: 生成 Rcode 为 2 (SERVFAIL: 服务器失败)应答。
- `_block_with_nxdomain`: 生成 Rcode 为 3 (NXDOMAIN: 域名不存在)应答。

参数说明:

```yaml
tag: ''
type: 'blackhole'
args:
  ipv4: '127.0.0.1' # 如果请求类型是 A，则生成 IP 为该地址的应答。
  ipv6: '::1'     # 如果请求类型是 AAAA，则生成 IP 为该地址的应答。
  rcode: 0 # 生成`Rcode`为该值的应答。如果负数，则将应答设为空值(丢弃已存在的应答)。
```

- `ipv4` 和 `ipv6` 的优先级高于 `rcode`。也就是说如果都配置了， A AAAA 请求会用 IP 屏蔽，其余类型会返回对应的 RCODE。

用法: 和匹配器搭配即可屏蔽任何想要屏蔽的东西:

```yaml
- if:
    - 'query_matcher/response_matcher'  # 想要屏蔽的东西(匹配器)
  exec:
    - 'blackhole'         # blackhole 插件
    - '_end'              # 手动终止序列运行
- exec_something
- ...
```

## ecs 为请求附加 ECS

参数说明:

```yaml
tag: ''
type: 'ecs'
args:
  auto: false             # 是否自动将客户端请求的来源地址作为 ECS 附加到请求。如果为 true，则预设地址不会被使用。
                          # 仅适用于公网的服务器。本地运行不要启用这个功能。
  ipv4: '1.2.3.4'         # 预设的 IPv4 地址。会优先附加在 A 请求里。
  ipv6: '2001:dd8:1a::'   # 预设的 IPv6 地址。会优先附加在 AAAA 请求里。
  force_overwrite: false  # 如果请求已有 ECS，是否强制覆盖。
  mask4: 24               # 用于 ipv4 地址的掩码。默认: 24。
  mask6: 48               # 用于 ipv6 地址的掩码。默认: 48。
```

经常用于 `forward` 插件之前。让发送至上游的请求带有 ECS 信息。

```yaml
- 'ecs'
- 'forward'
```

## _no_ecs 删除 ECS

删除请求和应答(如果有)的 ECS。`_no_ecs` 是预定义插件的 tag，可直接使用。

## 转发请求

以下两个插件都可以转发请求至上游服务器获取应答。均支持 UDP，TCP，DoT，DoH，但略有不同。

- `forward` 功能更多，有 bootstrap，DoQ，最快 IP 等。
- `fast_forward` 消耗资源少，延时低，支持 TCP 连接复用等。

### fast_forward

mosdns 自带模块。

参数说明:

```yaml
tag: ''
type: 'fast_forward'
args:
  # 上游服务器。至少要配置一个。可配置多个，会并发请求全部服务器。
  upstream:
    - addr: 'https://dns.google/dns-query'  # 必需。服务器地址。
      dial_addr: '8.8.8.8:443'              # 为域名地址指定网络地址。格式 `host:port`。
      socks5: ''         # socks5 服务器地址。格式 `host:port`。暂不支持用户名密码认证。不支持 UDP 协议。
      trusted: true      # 是否是可信服务器。
      idle_timeout: 30   # 连接复用空连接超时时间。单位: 秒。不同协议的默认值不同。DoH: 30。TCP/DoT: 0 (默认禁用连接复用)。
      max_conns: 1       # 最大连接数。适用于 TCP，DoT，DoH 协议。默认: 1。一般不需要改。
      insecure_skip_verify: false    # 禁用 TLS 验证。适用于 DoT，DoH 协议。
    - addr: 'tcp://8.8.8.8'
      idle_timeout: 5
      trusted: true 

  timeout: 5          # 请求超时时间。单位: 秒。默认 5。
  deduplicate: false  # 是否请求去重。
  ca: [ ]             # 用于 TLS 验证的 CA 证书路径。是数组，可填入多个证书。为空默认使用系统证书池。
```

`addr` 服务器地址格式示例:

- UDP: `8.8.8.8`, `208.67.222.222:443`
- TCP: `tcp://8.8.8.8`
- DoT: `tls://dns.google`
- DoH: `https://dns.google/dns-query`

详细说明:

- `dial_addr`: 如果服务器地址是域名，这个参数可以手动指定实际地址。格式 `ip:port`。
- `idle_timeout` 连接复用空连接最长保持时间。单位: 秒。不同协议默认值不同。DoH: 30 (自动启用，自动协商)，TCP/DoT: 0 (无法自动协商，默认禁用，需手动启用连接复用)。
  - 不是什么黑科技，是 RFC 标准，没有兼容性问题。几乎所有知名公共服务器 (比如 Cloudflare，Google)都支持连接复用。
  - DoH 默认启用，会自动协商。如果服务器支持复用就会复用。
  - TCP/DoT 服务器无法自动协商。可以尝试先设置 `idle_timeout` 启用连接复用，然后用 `dig` 之类的测试工具观察第一次请求和后续请求的延时变化，判断服务器是否支持连接复用。
- `trusted` 可信服务器。
  - 该参数仅在配置了多个服务器时有效。如果只配置了一个服务器，那么它就是可信服务器。
  - 可信服务器的任何应答都会被接受。其余服务器只接受 RCODE 为 0 (SUCCESS) 的应答。这里的"可信" = "稳定"，指服务器不会频繁的返回 SERVFAIL，不会滥用 NXDOMAIN 之类的错误应答。和服务器有没有污染没有关系。
  - 可以指定多个。务必指定一个(非强制，但强烈建议)。
- `deduplicate` 请求去重。
  - `true`: 如果同时收到来自下游的多个相同的请求，则只会将第一个请求送至上游。其他的请求会等待并使用第一个请求的结果。(并不是把重复请求丢弃，对下游无影响)
  - `false`: 来自下游的每一个请求都会发送至上游服务器。
  - 如果上游连接可靠，下游存在大量双发或多发，开启后能减少不必要的转发，减少负载。(比如部署在服务器上)
  - 如果上游连接不可靠，开启后会使情况更糟。(比如本地宽带很糟)
  - 如果性能不存在问题，则没必要开启这个功能。这个功能主要用于路由或服务器。
- `max_conns` 最大连接数。
  - 个人用户一般不需要改。服务器建议根据流量大小稍微调高 `max_conns` 至 5~10 或更高。参考值: 最大并发数的十分之一。

<details><summary>旧版(v1.7.2)参数说明存档。不要使用，仅供兼容。</summary><br>

---

可能 `v2.0` 版本会移除支持。

```yaml
tag: ''
type: 'fast_forward'
args:
  deduplicate: false  # 是否请求去重。
  ca: [ ]             # 用于 TLS 验证的 CA 证书路径。是数组，可填入多个证书。为空默认使用系统证书池。
  upstream:           # 上游服务器。至少要配置一个。可配置多个，会并发请求全部服务器。
    - protocol: 'doh'       # 服务器协议。可以是 `udp`, `tcp`, `dot`, `doh`。
      addr: '8.8.8.8:443'   # 服务器地址。不可为空。格式 `host:port`。
      timeout: 5          # 服务器响应超时时间。单位: 秒。默认 5。
      idle_timeout: 30    # 空连接超时时间。单位: 秒。默认值: `doh`: 30 (默认启用)。
                          # `tcp`,`dot`: 0 (默认禁用)。
      trusted: true       # 是否是可信服务器。
      socks5: ''  # socks5 服务器地址。格式 `host:port`。暂不支持用户名密码认证。不支持 `udp` 协议。
      server_name: 'dns.google'           # 服务器(证书)名。适用于 `dot` 协议。不可为空。
      url: 'https://dns.google/dns-query' # 服务器 URL。适用于 `doh` 协议。不可为空。
      max_conns: 1                        # 最大连接数。适用于 `tcp`，`dot`，`doh` 协议。默认: 1。一般不需要改。
      insecure_skip_verify: false         # 禁用 TLS 验证。适用于 `dot`，`doh` 协议。
```

- 由于 `fast_forward` 暂时还**没有 bootstrap**。如果你不知道什么是 bootstrap，`addr` 和 `socks5` 务必填 IP 地址，如果服务器地址是域名，手动解析成 IP 然后填入。
- `idle_timeout` 控制连接复用空连接保持时间。
  - `tcp`，`dot` 协议: 经测试(2021/3/3)，知名的公共 DNS 提供商(大概测试了近20个)都支持连接复用。由于 RFC 7766 并没有要求服务器必须支持连接复用，这个选项默认禁用，需手动启用。
- `trusted` 可信服务器。
  - 该配置仅在有多个服务器时有效。如果只配置了一个服务器，那么它就是可信服务器。
  - 可信服务器的任何应答都会被接受。其余服务器只接受 `rcode == 0` (SUCCESS) 的应答。
  - 可以指定多个。务必指定一个(非强制，但强烈建议)。
- `deduplicate` 请求去重。
  - `true`: 如果同时收到来自下游的多个相同的请求，则只会将第一个请求送至上游。其他的请求会等待并使用第一个请求的结果。(并不是把重复请求丢弃，对下游无影响)
  - `false`: 来自下游的每一个请求都会发送至上游服务器。
  - 如果上游连接可靠，下游存在大量双发或多发，开启后能减少不必要的转发，减少负载。(比如部署在服务器上)
  - 如果上游连接不可靠，开启后会使情况更糟。(比如本地宽带很糟)
  - 如果性能不存在问题，则没必要开启这个功能。这个功能主要用于路由或服务器。
- `max_conns` 最大连接数。
  - 不是多个连接重复发包。只是随机分配流量到已建立的连接上。实际建立的连接数根据流量大小而定。
  - 个人用户一般不需要改。服务器建议根据流量大小稍微调高 `max_conns` 至 5~10 或更高。

---

</details>

### forward

使用了 AdguardHome 的请求模块 [AdguardTeam/dnsproxy/upstream](https://github.com/AdguardTeam/dnsproxy/tree/master/upstream)。可使用部分 AdguardHome 的功能: bootstrap 和 fastest_ip (IP 测速)。

参数说明:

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
                      # (注意: 启用这个功能会导致 DNS 响应时间变长。)
  deduplicate: false  # 是否请求去重。mosdns 的移植功能，说明详见 `fast_forward` 插件。
  insecure_skip_verify: false  # 禁用 TLS 身份验证。
```

`addr` 地址格式和 AdguardHome 一样。来自 AdguardHome 的示例:

- UDP: `8.8.8.8`, `208.67.222.222:443`
- TCP: `tcp://8.8.8.8`
- DoT: `tls://dns.google`
- DoH: `https://dns.google/dns-query`
- DoQ: `quic://dns.adguard.com`
- DNS stamp: `sdns://...` 详见 [dnscrypt.info](https://dnscrypt.info/stamps-specifications)

<details><summary>Linux 出现<code>failed to sufficiently increase receive buffer size</code>报错的解决办法</summary><br>

有sysctl的情况下，用 `sysctl -w net.core.rmem_max=2500000`。

没有sysctl，用 `echo 2500000 > /proc/sys/net/core/rmem_max` 来解决。

</details>

### 我该用哪个转发插件

- 普通个人用户: 建议 `forward` 插件。功能更多。
- 服务器: 建议 `fast_forward` 插件。大流量场景性能更好。

以下是一个不正经的性能测试:

环境:

- CPU: **单核** i7-7700HQ @ 2.80Ghz (有 AES 硬件加速)。
- 同机回环 io，没有延时。并发 32 个请求。
- 所有软件都是最简配置，仅转发至一个上游。没有启用其他功能。

|     | `forward` | `fast_forward` | dnsproxy | smartdns | overture | dnsmasq |
| --- | --------- | -------------- | -------- | -------- | -------- | ------- |
| UDP | 6300      | 24000          | 4900     | 60000+   | 7000     | 39000   |
| TCP | 8200      | 27000          | 3800     | 48000+   | 8600     | ?       |
| DoT | 21000     | 25000          | 11000    | 56000+   | ?        | /       |
| DoH | 14000     | 14000          | 6500     | 24000+   | ?        | /       |

- ` / ` 意思不支持这个协议。`?` 未测试。单位: 每秒处理数 `op/s`。
- smartdns 的性能爆表已超测试程序上限。

## cache 缓存

缓存 DNS 应答的插件。可以使用内存缓存。也可以使用 Redis 作为外部缓存。如果缓存命中，则生成应答并跳过后续插件。如果没有命中，则继续执行后续插件，然后在执行序列运行结束后缓存应答。不正常的应答(域名不存在，空记录，被截断等...)不会被缓存。

以下预定义的插件 `tag` 可直接使用:

- `_default_cache`: 默认配置的内存缓存。

参数说明:

```yaml
tag: ''
type: 'cache'
args:
  # 内存缓存。
  size: 1024    # 缓存大小。单位: 条。默认: 1024。1w 条缓存大约会占用 1M 内存。
  cleaner_interval: 120 # 回收器全局扫描间隔。单位: 秒。默认: 120。一般无需修改。

  # redis 外部缓存地址。
  # 如果非空，将使用 redis 作为缓存。上面的参数将不会有用。
  # 缓存大小，清除方式等，全部由 redis 控制。需在 redis 里设置。
  # TCP 连接: `redis://<user>:<password>@<host>:<port>/<db_number>`
  # Unix 连接: `unix://<user>:<password>@</path/to/redis.sock>?db=<db_number>`
  redis: 'redis://localhost:6379/0'
```

高级操作:

- 让服务器的缓存区分不同地区用户: 只需在 `cache` 前面运行 `ecs`。因为运行到 `cache` 时，不同地区的用户相同的域名请求的是不同的(带有不同的 ECS 地址)，缓存不会被相互覆盖。

## ipset 写入应答 IP 到系统 IPset

参数说明:

```yaml
tag: ''
type: 'ipset'
args:
  set_name4: ''   # 如果非空，存放 ipv4 地址到这个表。这个表属性 family 需为 `inet`。
  set_name6: ''   # 如果非空，存放 ipv6 地址到这个表。这个表属性 family 需为 `inet6`。
  mask4: 24       # 写入 ipv4 地址时使用的掩码。默认: 24。
  mask6: 32       # 写入 ipv6 地址时使用的掩码。默认: 32。

  # 限制应答的 TTL 不大于表的 timeout 属性。修改过大的 TTL。(已弃用。请用 `ttl` 插件。)
  max_ttl4: 86400 # 限制应答中 A 记录中的 TTL 不超过该值。单位: 秒。
  max_ttl6: 86400 # 限制应答中 AAAA 记录中的 TTL 不超过该值。单位: 秒。
```

- 仅支持 Linux 系统，其他平台使用该插件不报错，但也不会有作用。
- 插件向表 `set_name` 添加新 IP 时**相当于**执行了 `ipset add <set_name> <IP>/<mask>` 命令。
- 插件使用 netlink 直接与内核通信，并不会执行 `ipset` 命令，大流量时不会有性能问题。不需要安装 `ipset`。
- 表由用户提前创建。必须为 `hash:net` 类型。必须有默认的非零的 `timeout` 属性。

创建 ipset 表命令示例:

```bash
ipset create <set_name4> hash:net hashsize 4096 family inet timeout 86400 maxelem 130050
ipset create <set_name6> hash:net hashsize 4096 family inet6 timeout 86400 maxelem 130050
```

## hosts

手动设定域名的 IP。如果 hosts 中存在记录，则生成应答并跳过后续插件。如果没有，则继续执行后续插件。

参数说明:

```yaml
tag: ''
type: 'hosts'
args:
  hosts:
    - 'google.com 108.177.122.113' # 可以是一条记录
    - 'ext:./hosts'                # 可以 `ext:` 为前缀，从外部文件导入。
```

格式: 域名在前，IP 在后。支持一行多个 IP，支持 IPv6。支持多行合并。

- 以 `full:` 开头(默认，可省略)，完整匹配。
- 以 `domain:` 开头，域匹配。
- 以 `keyword:` 开头，关键字匹配。
- 以 `regexp:` 开头，正则匹配(Golang 标准)。

格式示例:

```txt
# 支持一行多个 IP
dns.google 8.8.8.8 2001:4860:4860::8888 
# 支持多行合并，会和上面的数据合并在一起，而不是覆盖。
dns.google 8.8.4.4   

# 其他的匹配方式
domain:dns.cloudflare.com 104.16.133.229
keyword:dns.google 8.8.8.8
regexp:^dns\.google$ 8.8.8.8
```

## ttl 改写应答的生存时间

参数说明:

```yaml
tag: ''
type: 'ttl'
args:
  minimal_ttl: 300  # 最小TTL。如果非零，小于这个数的应答的TTL会被修改成这个值。
  maximum_ttl: 3600 # 最大TTL。如果非零，大于这个数的应答的TTL会被修改成这个值。
```

经常用在 `forward` 插件后面改写上游应答的 TTL。

```yaml
- 'forward'
- 'ttl'
```

## arbitrary 返回任意应答 (实验性)

该插件可用于构建任意应答。

参数说明:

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

- `qName`: 请求的域名。可选多种匹配模式:
  - 以 `full:` 开头(默认，可省略)，完整匹配。
  - 以 `domain:` 开头，域匹配。
  - 以 `keyword:` 开头，关键字匹配。
  - 以 `regexp:` 开头，正则匹配(Golang 标准)。
- `qClass`, `qType`: 请求的类型。可以是字符，比如 `A`，`AAAA` 等，必须大写，支持几乎所有类型。如果遇到不支持，也可以换成对应数字。
- `section`: 该资源记录在应答的位置。可以是 `ANSWER`, `NS`, `EXTRA`。
- `RFC 1035 resource record`: RFC 1035 格式的资源记录 (resource record)。不支持换行，域名不支持缩写。具体格式可以参考 [Zone file](https://en.wikipedia.org/wiki/Zone_file) 或自行搜索。

运行方式: 如果 `qName`,  `qClass`, `qType` 成功匹配请求，则将所有对应的 `RFC 1035 resource record` 的记录放在应答 `section` 部分。然后终止插件执行，返回应答。

## sleep 延时执行

参数说明:

```yaml
tag: ''
type: 'sleep'
args:
  duration: 100  # 等待时间。单位: 毫秒。
```

</details>

# 服务插件

## server 启动 DNS/DoT/DoH 服务器

参数说明:

```yaml
tag: ''
type: 'server'
args:
  entry:                 # 执行序列。该插件收到的请求将会运行这个序列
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
      get_user_ip_from_header: 'X-Forwarded-For' # 适用于 `doh`, `http`。尝试从反向代理的 HTTP 头获取用户 IP。
```

- `tcp`, `dot` 支持 RFC 7766 连接复用。
- `doh` 为 RFC 8844 标准。支持 `GET` 和 `POST`，支持 HTTP/2。
- `http` 是没有 TLS 的 `doh`，需配合 HTTPS 反向代理使用。
- `timeout`: 这个值限定了收到的请求的最长处理时间。如果处理请求的执行序列用时超过这个时间，会被强制终止，并返回一个超时错误。
- `max_concurrent_queries`: 是软限制。溢出的请求不会立即被丢弃，而是进入等待。如果直到 `timeout` 超时还没有被处理，会被丢弃。一个插件内启动的所有服务器共享这个限制。

# 匹配器插件

- 匹配器插件匹配请求和应答状态，返回 `true` or `false`。
- 一个匹配器插件内有多个匹配条件。默认是逻辑"或"，满足任意条件即为 `true`。如果需要逻辑"与"，设置 `logical_and: true`。

## query_matcher 匹配请求的特征

以下预定义的插件 `tag` 可直接使用:

- `_qtype_AAAA`: QTYPE 是 AAAA。
- `_qtype_A_AAAA`: QTYPE 是 A 或 AAAA。
- `_query_is_common`: 常见请求类型。(QTYPE 是 A 或 AAAA 并且 QCLASS 是 INET)

参数说明:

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
  logical_and: false        # 逻辑"与"模式。必须满足所有匹配条件这个匹配器才会返回 `true`。
```

## response_matcher 匹配应答的特征

以下预定义的插件 `tag` 可直接使用:

- `_response_rcode_success`: 应答的 `RCODE` 是 0。

参数说明:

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
  logical_and: false        # 逻辑"与"模式。必须满足所有匹配条件这个匹配器才会返回 `true`。
```

Tips: CNAME 记录可能有助于识别该域名背后的关联域名，比如 CDN。

## 域名匹配器

配置示例:

```yaml
# 可以是文本数据。格式详见下文。
- 'google.com'

# 可以是外部文件，用 `ext:` 作为前缀。
- 'ext:./dnsmasq-china-list'    # 可以是包含多条文本数据的纯文本文件。
- 'ext:./geosite.dat:cn'        # 可以是 v2ray 域名数据文件。需用 `:` 指明类别。
```

v2ray 域名数据文件还可以使用多个 `@` 过滤属性，只有同时满足所有 `@attr` 的域名规则才会被使用。e.g. `geosite.dat:us@attr1@attr2`

文本域名数据一条规则一行。有多种匹配模式可用:

- 以 `domain:` 开头(默认，可省略)，域匹配。
- 以 `keyword:` 开头，关键字匹配。
- 以 `regexp:` 开头，正则匹配(Golang 标准)。
- 以 `full:` 开头，完整匹配。

```txt
google.com

# 其他匹配方式
keyword:google
regexp:www\.google\.com$
full:www.google.com
```

兼容性:

- 和常见域名表都兼容。比如: [dnsmasq-china-list](https://github.com/felixonmars/dnsmasq-china-list)。(因为 `domain:` 可以省略)
- 和展开后的(去掉 `include:` 的) [v2fly/domain-list-community](https://github.com/v2fly/domain-list-community#structure-of-data) 的数据兼容。

性能:

- `domain` 和 `full` 匹配使用 HashMap，O(1) 复杂度，因此载入再多的域名匹配也几乎不会消耗 CPU。性能远远(几个数量级)高于 dnsmasq 的 `server` 遍历匹配。有关 dnsmasq 的性能问题详见 dnsmasq-china-list 的讨论 [dnsmasq不支持配置大量server记录](https://github.com/felixonmars/dnsmasq-china-list/issues/227)
- 每载入 1w 域名约占用 1m 内存。
- 即使是嵌入式设备只要内存不是非常的小，也可以放心使用像 [oisd full domains](https://oisd.nl/downloads) 这种百万数量级的域名表。

## IP 匹配器

配置示例:

```yaml
# 可以是文本数据。每行一个 CIDR 或 IP，支持 IPv6。
- '192.168.1.1/24'
- '2001:250::/31'
- '192.168.1.1'
# 可以是外部文件，用 `ext:` 作为前缀。
- 'ext:./private_ip.list'   # 可以是文本文件。包含多条文本数据。
- 'ext:./geoip.dat:cn'      # 可以是 v2ray geoip 文件。需用 `:` 指明类别。
```

性能:

- 二分搜索。非线性复杂度。载入再多的 IP 也几乎没有任何性能消耗。
- 每载入 1w IP 约占用 256KB 内存。

---

到底了！没有找到想要的功能么？提交一个 [Feature request](https://github.com/IrineSistiana/mosdns/issues/new?assignees=&labels=&template=feature_request.md&title=%5BFeature+request%5D)。
