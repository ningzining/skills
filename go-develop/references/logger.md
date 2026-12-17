# Logger 模块规范
## 技术约定
+ 统一使用 Go 标准库 `log/slog`。
+ 默认使用 JSON 格式输出，开启源码位置记录（`AddSource`）。
+ 使用 `lumberjack` 实现日志文件滚动。
+ 统一封装 Logger 初始化、配置校验和日志输出。
+ 业务模块不得自行创建 Handler、配置日志文件或实现日志滚动。

## 开发规范
### 配置管理
Logger 配置统一使用 `Config` 结构体管理，支持：

| 配置 | 说明 |
| --- | --- |
| `Level` | 日志级别：debug、info、warn、error |
| `Filename` | 日志文件路径 |
| `MaxSize` | 单个日志文件最大容量（MB） |
| `MaxBackups` | 保留旧日志文件数量 |
| `MaxAge` | 旧日志文件保留天数 |
| `Compress` | 是否压缩归档日志 |


必须校验配置合法性，包括日志级别、文件路径和滚动参数。配置默认值应统一管理。

### 初始化
提供统一初始化入口：

```plain
func Setup(c Config) error
```

初始化负责配置校验、级别解析、目录创建、Handler 构建和默认 Logger 注册。

+ Logger 必须在应用启动阶段初始化。
+ 初始化失败必须返回错误，由应用入口处理。
+ `slog.SetDefault()` 只能在 Logger 模块中调用。
+ 不允许在业务运行过程中重复初始化。

### 输出规范
+ 默认使用 JSON 结构化日志。
+ 使用键值对记录上下文，禁止通过字符串拼接组织日志。
+ 错误日志必须包含必要的操作上下文。
+ 日志字段命名保持统一，例如 `request_id`、`trace_id`、`module`、`user_id`、`error`、`duration`。
+ 不要在多层重复记录同一个错误。

推荐：

```plain
slog.Error("Failed to create user",
    "user_id", userID,
    "error", err,
)
```

### 日志级别
| 级别 | 使用场景 |
| --- | --- |
| Debug | 调试信息、详细执行过程 |
| Info | 正常业务流程、关键状态变化 |
| Warn | 可恢复异常、非预期但不影响主流程的情况 |
| Error | 操作失败、业务执行异常 |


不得将正常业务流程记录为 Error，也不得用 Error 代替所有异常级别。

### 文件管理
+ 日志目录不存在时自动创建。
+ 日志文件路径和滚动策略由配置控制。
+ 文件滚动统一交给 `lumberjack`。
+ 根据部署环境设置合理的文件权限和保留策略。
+ 需要同时输出控制台和文件时，由 Logger 模块统一组合 Writer。

### 安全要求
禁止记录密码、Token、API Key、数据库凭据等敏感信息。涉及个人信息或认证信息时，必须脱敏。

## 使用规范
+ 业务代码统一使用 `slog` 默认 Logger，或通过依赖注入获取 `*slog.Logger`。
+ 使用 `With()` 添加模块、请求等固定上下文。
+ 请求和异步任务应尽可能保留 `request_id`、`trace_id`。
+ 禁止业务模块修改全局 Logger 配置。
+ 禁止在高频循环中输出大量无意义日志。
+ 禁止记录完整的大对象、二进制数据和敏感请求内容。

使用示例：

```plain
logger := slog.Default().With(
    "module", "user",
    "request_id", requestID,
)

logger.Info("Create user",
    "user_id", userID,
)

logger.Error("Failed to create user",
    "user_id", userID,
    "error", err,
)
```

## 测试要求
重点测试：

+ 配置校验和日志级别解析。
+ 日志格式、字段和级别过滤。
+ 日志目录自动创建。
+ 文件滚动配置。
+ 并发写入安全性。

测试使用临时目录和独立 Writer，避免污染真实日志文件及全局 Logger。

