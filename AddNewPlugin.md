# 如何添加新插件

- [如何添加新插件](#如何添加新插件)
  - [1. 实现插件](#1-实现插件)
  - [2. 注册插件](#2-注册插件)
  - [3. 启用插件](#3-启用插件)
- [其他](#其他)
  - [动态插件](#动态插件)

## 1. 实现插件

**Note:** 插件框架由 `dispatcher/handler` 支持。项目内除该包以外，不保证稳定。

- 可执行插件: 实现 `ExecutablePlugin` 接口。
- 匹配器插件: 实现 `MatcherPlugin` 接口。
- 服务类插件(如服务器等需要在后台运行的插件): 实现 `ServicePlugin` 接口。

## 2. 注册插件

可参考实现了 `ExecutablePlugin` 接口的 `sleep` 插件。在 `dispatcher/plugin/executable/sleep/sleep.go`。内有详细注释。

## 3. 启用插件

- 在 `dispatcher/plugin/enabled_plugin.go` 启用插件。
- 或者编译成 [golang plugin](https://golang.org/pkg/plugin/)。(不建议)

---

# 其他

## 动态插件

`RegPlugin` `GetPlugin` `DelPlugin` 是并发安全的。即使在启动后，插件可以被安全的替换。
