# 错误处理规范

## 统一错误定义

项目统一使用 `internal/pkg/xerr` 包管理业务错误，禁止各业务模块自行定义重复的错误类型。

错误结构统一使用 `XErr`：

```go
type XErr struct {
    HTTP    int
    Code    string
    Message string
}

func (err *XErr) Error() string {
    return err.Message
}
```

字段约定：

- `HTTP`：对应 HTTP 状态码。
- `Code`：业务错误码，用于前端识别和业务判断。
- `Message`：错误描述，用于对外返回。

统一定义常用错误，例如：

```go
var (
    OK                  = &XErr{HTTP: 200, Code: "", Message: ""}
    InternalServerError = &XErr{HTTP: 500, Code: "InternalError", Message: "Internal server error."}
    ErrPageNotFound     = &XErr{HTTP: 404, Code: "ResourceNotFound.PageNotFound", Message: "Page not found."}
    ErrBind             = &XErr{HTTP: 400, Code: "InvalidParameter.BindError", Message: "Invalid request body."}
    ErrInvalidParameter = &XErr{HTTP: 400, Code: "InvalidParameter", Message: "Parameter verification failed."}
    ErrUnauthorized     = &XErr{HTTP: 401, Code: "AuthFailure.Unauthorized", Message: "Unauthorized."}
)
```

业务错误码应保持唯一、稳定，避免随意修改已有错误码。

## 错误定义规范

- 通用错误集中定义在 `xerr` 包。
- 业务模块可以根据需要定义领域错误，但应复用 `XErr` 类型。
- 错误码按业务领域分类，例如 `AuthFailure`、`InvalidParameter`、`ResourceNotFound`。
- 对外错误信息不得暴露 SQL、内部路径、堆栈和敏感信息。
- 不允许直接修改全局错误变量的 `Message` 等字段。

需要动态描述时，应创建错误副本，避免修改全局共享对象。

## 错误传递规范

使用 `%w` 包装错误，保留原始错误链：

```go
user, err := store.UserRepo().GetUser(ctx, userID)
if err != nil {
    return fmt.Errorf("get user failed: %w", err)
}
```

约束：

- 错误应逐层向上传递，不要无意义地吞掉错误。
- 包装错误时补充必要的操作上下文。
- 不要重复包装相同的错误描述。
- 不要在底层记录日志后，又在上层重复记录同一个错误。

## 错误判断与解析

统一通过 `errors.Is`、`errors.As` 判断错误，不直接使用类型断言处理包装后的错误。

`xerr` 提供统一解析入口：

```go
func Decode(err error) (int, string, string)
```

返回 HTTP 状态码、业务错误码和错误信息。

解析规则：

- `nil`：返回 `OK`。
- `*XErr`：返回对应的 HTTP、Code、Message。
- 未知错误：统一返回 `InternalServerError`，对外不暴露原始错误信息。

## 分层处理规范

| 层级 | 错误处理职责 |
|---|---|
| Store | 返回数据库、缓存等底层错误，不转换 HTTP 状态码。 |
| Service | 处理业务规则，返回对应业务错误或包装底层错误。 |
| Handler | 处理请求错误，将错误交给统一响应模块。 |
| Response | 通过 `xerr.Decode()` 解析错误，统一构建 HTTP 响应。 |

业务逻辑不得直接决定 HTTP 响应格式。

## 使用约束

- 参数错误使用 `ErrInvalidParameter`。
- 请求绑定错误使用 `ErrBind`。
- 身份认证失败使用对应认证错误。
- 资源不存在使用对应资源错误。
- 未知内部异常统一映射为 `InternalServerError`。
- 禁止直接将底层数据库错误、系统错误返回给客户端。
- 不允许使用字符串匹配判断业务错误类型。

新增错误时优先复用已有错误码；确实需要新增时，统一在 `xerr` 中定义。