# 开源项目推荐: LogBrewCo/cli

## 项目信息

- 项目名称: LogBrewCo/cli
- 项目地址: https://github.com/LogBrewCo/cli
- 项目简介: MIT 开源的 Rust 命令行工具，用于在终端和 AI 编程助手中安装 LogBrew SDK、查询线上错误、日志、分布式追踪、指标与产品分析，并快速接入托管式 MCP 服务。
- 项目图片: https://raw.githubusercontent.com/LogBrewCo/sdk/895b55798587a9eca5cabf8ebc2bbe8b4d55bd12/assets/brand/logbrew-logo-transparent-512.png

## 推荐理由

排查线上故障时，报错堆栈、请求日志、分布式追踪和发布记录往往分散在不同后台里，人工来回切换耗时，AI 编程助手也难以直接读取完整上下文。LogBrew 将错误聚合、结构化日志、分布式追踪、应用指标、发布版本与产品分析整合到同一平台，而 LogBrewCo/cli 则是面向开发者与 AI 编程助手的 MIT 开源 Rust 命令行入口。

命令行工具提供稳定可读的终端输出与结构化 JSON 输出，既方便开发者在本地直接定位问题，也方便 Claude Code、Codex、Cursor、Windsurf、Gemini CLI、OpenCode 等任意 AI 编程助手调用。通过命令行即可完成项目初始化、主流语言 SDK 接入引导、错误与日志检索以及 MCP 连接配置。

LogBrew 全部功能对所有套餐开放，提供慷慨免费套餐且无需信用卡，每月包含 100,000 条错误事件、50 GB 日志与事件、50 GB 应用指标、5,000 万条追踪 Span、30 天数据保留，以及不限成员与项目数量。

## 相关链接

| 类型 | 链接 |
| --- | --- |
| 官方网站 | https://logbrew.co |
| 命令行文档 | https://docs.logbrew.co/guides/cli |
| MCP 服务介绍 | https://logbrew.co/en/mcp-server |
| 价格方案 | https://logbrew.co/en/pricing |
| MCP 仓库 | https://github.com/LogBrewCo/mcp |
| SDK 仓库 | https://github.com/LogBrewCo/sdk |

## 接入或使用示例

```bash
# 通过 Cargo、npm 或 Homebrew 安装
cargo install logbrew-cli
npm install -g logbrew-cli@latest
brew install LogBrewCo/tap/logbrew

# 登录并查看版本
logbrew --version
logbrew login
```
