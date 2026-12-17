# Go项目目录与架构规范
## 目录结构
```shell
<repo>/
├── api/                    # Swagger / OpenAPI 文档
├── cmd/
│   └── <app>/
│       └── main.go        # 程序入口
├── internal/
│   ├── <app>/             # 应用内部实现
│   │   ├── <app>.go       # 应用初始化与生命周期管理
│   │   ├── config/        # 配置定义、加载与校验
│   │   ├── router/        # 路由注册与中间件挂载
│   │   ├── handler/       # 请求处理
│   │   ├── service/       # 业务逻辑
│   │   └── store/         # 数据访问
│   └── pkg/               # 项目内部共享基础设施
│       ├── request/
│       ├── response/
│       ├── xerr/
│       ├── middleware/
│       └── model/
├── pkg/                   # 可供外部项目使用的公共组件
│   ├── api/
│   ├── db/
│   ├── token/
│   ├── logger/
│   └── auth/
├── config/                # 配置文件模板
├── scripts/               # 构建与生成脚本
├── docs/                  # 项目文档
├── third_party/           # 需要维护的第三方代码
├── Makefile
├── README.md
├── go.mod
└── go.sum
```

## 目录职责
| 目录 | 规范 |
| --- | --- |
| `cmd/` | 仅保留程序入口，不编写业务逻辑。 |
| `internal/<app>/` | 存放应用自身实现，按职责划分模块。 |
| `internal/pkg/` | 存放项目内部多个模块共用的基础设施，不承载具体应用业务。 |
| `pkg/` | 存放允许外部项目导入的通用组件，保持 API 稳定。 |
| `api/` | 存放 Swagger、OpenAPI 等接口定义文档。 |
| `config/` | 存放配置模板和默认配置文件，不存放配置读取逻辑。 |
| `scripts/` | 存放构建、代码生成及辅助脚本。 |
| `docs/` | 存放架构设计、开发说明和项目文档。 |
| `third_party/` | 存放确实需要维护的第三方辅助代码。 |


## 应用内部模块职责
`internal/<app>/` 按照职责划分模块：

| 模块 | 职责 | 约束 |
| --- | --- | --- |
| `config/` | 配置定义、读取、解析和校验。 | Viper、环境变量等配置读取操作集中在此处。 |
| `router/` | 注册路由、绑定 Handler、挂载中间件。 | 不负责依赖初始化和业务处理。 |
| `handler/` | 处理 HTTP/gRPC 请求、参数校验、调用 Service、返回响应。 | 不直接访问 Store，不承载业务逻辑。 |
| `service/` | 实现业务规则和业务流程。 | 不依赖具体传输协议，不处理 HTTP 请求。 |
| `store/` | 封装数据库、缓存等数据访问操作。 | 不承载业务流程，不依赖 Service。 |


## 依赖关系
遵循以下依赖方向：

```plain
cmd
 └── internal/<app>
       ├── config
       ├── router
       ├── handler
       │     └── service
       │           └── store
       └── internal/pkg
             
pkg（公共组件）
```

具体约束：

+ `cmd` 只负责启动应用，不实现业务逻辑。
+ `handler` 调用 `service`，不直接访问 `store`。
+ `service` 通过 `store` 或定义的接口访问数据。
+ `store` 只负责数据访问，不反向依赖 `service`。
+ `internal/pkg` 可以被项目内部多个应用模块复用，不得依赖具体应用业务。
+ `pkg` 不得依赖 `internal` 中的代码。
+ 避免循环依赖，模块之间通过明确的接口进行解耦。

## 代码组织约定
+ 一个目录原则上对应一个 Go Package。
+ 同一业务资源的代码按职责拆分文件，例如 `user.go`、`user_service.go`。
+ 公共能力只有在多个模块确实需要时才抽取。
+ 不为简单代码创建过多目录或抽象层。
+ 新增模块优先遵循项目现有组织方式。

## 特殊约束
+ `internal/` 利用 Go 语言的访问限制机制保护内部代码。
+ `pkg/` 视为公共 API，避免随意修改或删除已有接口。
+ `internal/pkg/model/` 只存放确实需要共享的数据库模型，避免混入请求、响应和业务对象。
+ `pkg/api/` 只定义 API 契约，不直接暴露 GORM Model。
+ 不需要对外复用的组件优先放在 `internal/`，不要为了目录完整而滥用 `pkg/`。

## 规范执行
新增目录或模块前，先确认现有目录是否能够承载其职责；新增依赖时检查依赖方向；调整项目结构时保持现有模块边界，避免无关重构。

