# 开源项目推荐｜Firecrawl

## 📌 项目信息

- **项目名称**：firecrawl/firecrawl
- **项目地址**：https://github.com/firecrawl/firecrawl
- **项目简介**：将网页搜索、抓取与站点爬取转化为适合 AI 应用和智能体使用的 Markdown、结构化数据等内容。
- **项目图片**：https://raw.githubusercontent.com/firecrawl/firecrawl/main/img/firecrawl_logo.png

## ✍️ 推荐理由

Firecrawl 面向需要使用实时网络信息的 AI 应用和智能体，提供统一的网页数据获取能力。它可以抓取单个页面、遍历整站、发现站点 URL，也支持网页搜索、结构化数据提取及与页面交互；输出可以是干净的 Markdown 或 JSON，便于后续检索、总结和进入 RAG 流程。

项目提供托管云服务，也开源了本地运行与自托管方案。Firecrawl Local 可在本机执行抓取、爬取和 URL 映射，并能通过 MCP 接入常见 AI 工具；需要规模化处理时，可使用 Firecrawl Cloud 或部署完整服务。仓库还提供多语言 SDK，适合从原型验证到应用集成的不同场景。对于正在构建 AI 搜索、研究助手、知识库或网页数据管道的开发者，这是一个值得了解的开源项目。使用网页抓取功能时，也应遵守目标网站的服务条款和相关政策。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 在线文档 | https://docs.firecrawl.dev |
| 官方博客 | https://www.firecrawl.dev/blog |
| 演示地址 | https://firecrawl.dev/playground |
| 视频介绍 | — |
| 相关讨论 | https://github.com/firecrawl/firecrawl/discussions |
| 其他仓库 | [Firecrawl MCP Server](https://github.com/firecrawl/firecrawl-mcp-server)、[Firecrawl Skills](https://github.com/firecrawl/skills) |

## 🖼️ 项目图片

![Firecrawl 项目 Logo](https://raw.githubusercontent.com/firecrawl/firecrawl/main/img/firecrawl_logo.png)

## 💡 使用心得

可先用 Playground 或 SDK 对少量页面验证抓取效果，再根据任务选择单页 Scrape、整站 Crawl 或 URL Map；如果需要将数据接入 AI 工作流，可评估 Markdown 与结构化 JSON 两种输出。项目同时提供云端和本地/自托管路径，选型时建议结合数据规模、部署维护成本、隐私要求以及网站访问规则综合考虑。
