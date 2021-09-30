# 一些实现 ChinaDNS 等 IP 分流方案示例

## 按顺序分流

先转发至本地服务器，然后判断应答 IP 再决定是否转发至远程服务器。该方案两个服务器之间没有竞争，不会受到网络延时的影响。分流不易出错。

执行序列片段:

```yaml
- forward_local               # 先请求转发至本地服务器
- if:
    - response_has_local_ip   # 如果本地应答包含本地 IP
    exec:
    - _end                    # 就直接采用结果
- forward_remote              # 否则去请求远程服务器的结果
```

## 利用 fallback 实现并发分流示例

并发请求 local 和 remote。相比上文顺序分流的方案延时更低。相比其他并发分流方案 (如原版 ChinaDNS 等)可有效避免本地上游因网络延时波动被远程上游抢答。

分流原理请参考 fallback 的工作流程。

执行序列片段:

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

## 原版 ChinaDNS 的分流

利用 parallel 实现。

```yaml
- parallel:
    - - forward_local
      - if:
          - '!response_has_local_ip'
        exec:
          - _drop_response
    - - forward_remote
```
