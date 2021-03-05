# 如何添加新插件

- [如何添加新插件](#如何添加新插件)
  - [1. 实现插件](#1-实现插件)
  - [2. 注册插件](#2-注册插件)
    - [如果插件需要通过配置文件配置](#如果插件需要通过配置文件配置)
    - [如果插件功能很简单无需进行设置](#如果插件功能很简单无需进行设置)
  - [3. 启用插件](#3-启用插件)
- [其他](#其他)
  - [执行序列中 defer](#执行序列中-defer)
  - [动态插件](#动态插件)

## 1. 实现插件

**Note:** 插件框架由 `dispatcher/handler` 支持。项目内除该包以外，不保证稳定。

- 可执行插件: 实现 `ExecutablePlugin` 接口。
  - 或者如果插件需要有条件终止序列执行(比如 cache / hosts 在命中时会终止后续插件的运行)，实现 `ESExecutablePlugin` 接口。
- 匹配器插件: 实现 `MatcherPlugin` 接口。
- 服务类插件(如服务器等需要在后台运行的插件): 实现 `ServicePlugin` 接口。
- 上下文插件: 实现 `ConxtextPlugin` 接口。(近似于 coredns 的插件连接模式，一般用不到。)

插件可同时实现多个接口。

## 2. 注册插件

### 如果插件需要通过配置文件配置

可参考实现了 `ExecutablePlugin` 接口的 `sleep` 插件。`dispatcher/plugin/executable/sleep/sleep.go`:

1. 实现初始化插件的函数

```go
func Init(bp *handler.BP, args interface{}) (p handler.Plugin, err error) {
  d := args.(*Args).Duration
  return &sleep{
    BP: bp,
    d:  time.Duration(d) * time.Millisecond,
  }, nil
}
```

2. 在 `init()` 注册插件类型，它的初始化函数 `Init`，和参数。

```go
func init() {
    handler.RegInitFunc(PluginType, Init, func() interface{} { return new(Args) })
}
```

### 如果插件功能很简单无需进行设置

直接在 `init()` 注册插件实例。

```go
func init() {
    handler.MustRegPlugin(&sleep{
      BP: handler.NewBP("sleep_100ms", PluginType),
      d:  100 * time.Millisecond,
    }, true)
}
```

## 3. 启用插件

- 在 `dispatcher/plugin/enabled_plugin.go` 启用插件。
- 或者编译成 [golang plugin](https://golang.org/pkg/plugin/)。(不建议)

---

# 其他

## 执行序列中 defer

插件可以用 `qCtx.DeferExec(Executable)` 注册一个"延后运行的 `Executable`"。它将会在这个序列执行完后被调用。

举个例子: mosdns 的 `cache` 插件使用这个机制来缓存应答。可参考: `dispatcher/plugin/cache/plugin.go`。

## 动态插件

`RegPlugin` `GetPlugin` `DelPlugin` 是并发安全的。即使在启动后，插件可以被安全的替换。
