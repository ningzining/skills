# Makefile 规范

项目根目录必须提供 `Makefile`，统一管理代码检查、测试、构建和清理操作。

## 1. 标准目标

必须提供以下目标：

| 目标 | 说明 |
|---|---|
| `make` / `make all` | 执行完整检查流程，依次执行 `lint`、`build` |
| `make build` | 编译 Go 应用，输出至 `bin/` 目录 |
| `make lint` | 使用 `golangci-lint` 执行代码检查 |
| `make help` | 显示所有可用目标及其说明 |
| `make clean` | 清理构建产物、测试覆盖率文件及临时报告 |

## 2. 编写规范

- 默认目标必须设置为 `all`。
- 所有目标必须声明为 `.PHONY`。
- 每个目标必须通过 `##` 提供简短说明，供 `make help` 自动提取。
- `all` 必须按 `lint → test → build` 顺序执行，前置步骤失败时立即终止。
- `build` 必须使用 `-trimpath`，并通过 `-ldflags` 注入版本号和 Commit 信息。
- 构建时默认设置 `CGO_ENABLED=0`，生成独立二进制文件。
- `lint` 统一使用 `golangci-lint`，并设置合理的超时时间。
- `clean` 只能清理项目生成的构建产物和临时文件，不得删除源代码或配置文件。
- 所有可配置参数应提供合理默认值，并允许通过命令行覆盖。

## 3. 标准实现

项目应以以下 Makefile 作为基础模板，根据实际项目调整构建入口和输出名称。

```makefile
VERSION ?= $(shell git describe --tags --always --dirty 2>/dev/null || echo "dev")
COMMIT ?= $(shell git rev-parse --short HEAD 2>/dev/null || echo "unknown")

LDFLAGS := -s -w -X 'main.version=$(VERSION)' -X 'main.commit=$(COMMIT)'
BUILDFLAGS := -ldflags="$(LDFLAGS)" -trimpath

.DEFAULT_GOAL := all

.PHONY: all
all: lint test build ## Run all checks and build

.PHONY: build
build: ## Build the application binary
	@CGO_ENABLED=0 go build $(BUILDFLAGS) -o bin/app ./cmd/app

.PHONY: lint
lint: ## Run golangci-lint
	@golangci-lint run --timeout 5m

.PHONY: help
help: ## Show this help
	@grep -E '^[a-zA-Z_-]+:.*?## .*$$' $(MAKEFILE_LIST) | sort | \
		awk 'BEGIN {FS = ":.*?## "}; {printf "  \033[36m%-15s\033[0m %s\n", $$1, $$2}'

.PHONY: clean
clean: ## Remove build artifacts
	@rm -rf bin/
```

## 4. 使用约定

```bash
make          # 执行完整流程
make all      # 执行完整流程
make build    # 编译项目
make lint     # 代码检查
make test     # 执行测试
make help     # 查看帮助
make clean    # 清理产物
```

新增 Makefile 目标时，必须提供 `.PHONY` 声明和 `##` 说明，并保持目标职责单一。