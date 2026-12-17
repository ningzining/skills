# Gin 中间件规范

使用 Gin 开发 HTTP 服务时，应根据项目需求统一注册和管理中间件。

## 1. 标准中间件

项目应根据实际需求提供以下中间件：

| 中间件 | 职责 |
|---|---|
| `RequestID` | 为每个请求生成唯一 ID，并注入上下文和响应头 |
| `NoCache` | 禁止客户端缓存 HTTP 响应 |
| `Cors` | 处理浏览器跨域请求及 OPTIONS 预检请求 |
| `Secure` | 设置 HTTP 安全响应头 |

## 2. 实现规范

### 2.1 RequestID

- 请求头统一使用 `X-Request-ID`。
- 优先复用请求携带的 Request ID；不存在时使用 UUID 生成。
- 必须将 Request ID 写入 `gin.Context` 和 HTTP 响应头。
- 后续日志记录、错误响应应能够获取 Request ID。
- 如果请求来自不可信客户端，应校验传入 ID 的格式和长度，避免直接信任任意请求头内容。

### 2.2 NoCache

- 用于禁止浏览器及中间代理缓存响应。
- 设置 `Cache-Control`、`Expires` 等响应头。
- 仅对需要禁止缓存的接口启用，不应默认作用于所有静态资源。

### 2.3 Cors

- 用于处理浏览器跨域请求。
- 必须支持 OPTIONS 预检请求。
- 预检请求应设置跨域响应头，并通过 `AbortWithStatus` 终止后续处理。
- 允许的 Origin、Methods、Headers 应根据项目实际需求配置。
- 跨域配置应集中管理，避免不同路由重复设置。

### 2.4 Secure

- 统一设置 HTTP 安全响应头。
- 至少包括：
  - `X-Frame-Options`
  - `X-Content-Type-Options`
  - `Strict-Transport-Security`（仅 HTTPS）
- 不应将 `X-XSS-Protection` 视为现代浏览器的主要 XSS 防护措施。
- 生产环境应结合实际部署配置 CSP 等安全策略。
- 如果由反向代理终止 TLS，应结合可信代理配置判断 HTTPS 状态。

## 3. 注册规范

- 全局中间件应在路由注册前统一注册。
- 中间件注册顺序应明确，避免请求上下文和响应处理出现依赖问题。
- 路由级中间件应按业务需要单独注册。
- 不得在 Handler 中重复实现全局中间件已有的功能。

推荐注册顺序：

```go
router := gin.New()

router.Use(
    middleware.RequestID(),
    middleware.NoCache,
    middleware.Cors,
    middleware.Secure,
)
```

生产环境应根据实际需求补充 Recovery、Logger、认证授权等中间件。

## 4. 使用约束

- 中间件统一放在 `internal/middleware/` 目录。
- 一个中间件只负责一个明确职责。
- 统一使用 `gin.HandlerFunc`。
- 需要配置的中间件应使用构造函数返回 `gin.HandlerFunc`，避免硬编码配置。
- 中间件不得直接依赖具体业务 Handler。
- 不得吞掉请求处理错误或意外终止中间件链。
- 对外暴露的跨域配置、安全策略应通过配置管理，不得随意放宽权限。