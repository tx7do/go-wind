# 贡献指南

感谢关注 Go Wind！提交 PR 前请花两分钟读完本页。

## 行为准则

参与本项目即代表你同意遵守[行为准则](./.github/CODE_OF_CONDUCT.md)。请在讨论、Issue 与 PR 中保持友善与专业。

## 开发环境

本仓是单一 Go 模块（`github.com/tx7do/go-wind`），克隆后在根目录直接构建。Go 版本以 [go.mod](./go.mod) 为准。

```bash
go build ./...
go vet ./...
go test -count=1 ./...    # 与 CI 同口径（.github/workflows/ci.yml）
```

## 提交前自检

1. **架构红线**（完整表述见 README「设计原则」，违反会被拒）：
   - `go.mod` 只允许 `golang.org/x/sync` 一个依赖——核心不绑定任何具体基础设施，注册中心、配置中心、日志后端等能力一律放进 [go-wind-plugins](https://github.com/tx7do/go-wind-plugins)；
   - 接口最小化、零隐式依赖：不对使用者的技术选型做任何假设；
   - 所有接口的第一个参数都是 `context.Context`；
   - 全局状态（logger）与元数据传播必须并发安全，改动 `context.go` 后确认深拷贝语义没有被破坏。
2. **测试**：行为变更必须带测试；对外用法变了，同步更新 `example_test.go`。
3. **文档**：README 是三语（`README.md` / `README_en.md` / `README_ja.md`），改了功能请三份同步；对使用者可见的变更在 [CHANGELOG.md](./CHANGELOG.md) 的 Unreleased 下加一条。

## 提交规范

采用 [Conventional Commits](https://www.conventionalcommits.org/zh-hans/)：`<type>(<scope>): <subject>`，常用 type 有 `feat` / `fix` / `docs` / `refactor` / `perf` / `test` / `build` / `ci` / `chore`；`scope` 可选，对应受影响的模块。标题中英文均可，结尾不加句号。

## 提交 Pull Request

1. 基于最新的 `main` 创建特性分支，不要直接在 `main` 上开发
2. 标题遵循提交规范；破坏兼容性的改动在描述里写明影响与迁移方式
3. 一个 PR 只解决一个问题，便于评审与回退

## 报告问题

提 Issue 请附：Go 版本、使用的版本（tag 或 commit hash）、最小复现代码、期望与实际行为。**安全漏洞请按 [SECURITY.md](./SECURITY.md) 私下上报，勿开公开 Issue。**
