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
| 视频介绍 | https://www.youtube.com/@Firecrawl_dev |
| 相关讨论 | https://github.com/firecrawl/firecrawl/discussions |
| 其他仓库 | [Firecrawl MCP Server](https://github.com/firecrawl/firecrawl-mcp-server)、[Firecrawl Skills](https://github.com/firecrawl/skills) |

## 🖼️ 项目图片

<img width="1009" height="639" alt="image" src="https://github.com/user-attachments/assets/6a9fdd0c-96a8-4bc1-a4a6-a406a0256ea0" />


## 💡 使用心得

可先用 Playground 或 SDK 对少量页面验证抓取效果，再根据任务选择单页 Scrape、整站 Crawl 或 URL Map；如果需要将数据接入 AI 工作流，可评估 Markdown 与结构化 JSON 两种输出。项目同时提供云端和本地/自托管路径，选型时建议结合数据规模、部署维护成本、隐私要求以及网站访问规则综合考虑。

## Firecrawl Local

[Firecrawl Local](apps/local) scrapes, crawls and maps from your own machine without a database, queue or container, and it reaches Firecrawl Cloud when your AI agents need search or Alexandria. It installs from crates.io. You need Rust and a C compiler, which on macOS means `xcode-select --install` and on Debian or Ubuntu means `build-essential`.

```bash
cargo install firecrawl-local
```

If you don't have Rust, [Firecrawl Cloud](#firecrawl-cloud) runs the same scrape with nothing to build and no signup.

```bash
npx -y firecrawl-cli@latest scrape https://firecrawl.dev
```

Scrape a page and print its markdown.

```bash
firecrawl-local scrape https://firecrawl.dev --markdown
```

Crawl a site and save one markdown file per page.

```bash
firecrawl-local crawl https://docs.firecrawl.dev --limit 50 --out ./pages
```

List every URL on a site.

```bash
firecrawl-local map https://firecrawl.dev
```

Pages that need JavaScript render in the Chrome or Chromium already on your machine, and PDFs and Office documents are parsed locally too. Without a browser, static pages still work and a page that needed one comes back with a warning.

### Add it to your AI agent

`init` finds Claude Code, Claude Desktop, Cursor, Windsurf, Gemini CLI and Codex on your machine and adds Firecrawl Local to each one as an MCP server. It backs up every config file first, and the MCP server itself needs Node.js 22 or newer.

```bash
firecrawl-local init
```

Restart your AI tool afterwards. Its scrape, crawl, map and batch scrape tools run on your machine, and the other Firecrawl tools go to Firecrawl Cloud.

### Run the Firecrawl API on localhost

`serve` answers the Firecrawl v2 API on port 3002, so code written for Firecrawl runs against it unchanged and local routes need no API key.

```bash
firecrawl-local serve
```

Point any Firecrawl SDK at it by setting the API URL.

```python
from firecrawl import Firecrawl

app = Firecrawl(api_url="http://localhost:3002")
print(app.scrape("https://firecrawl.dev").markdown)
```

The [Firecrawl Local README](apps/local) covers every command and option, the security defaults for `serve` and running it in Docker. Move to [Firecrawl Cloud](#firecrawl-cloud) when you need structured JSON, Interact, the Agent or scale beyond one machine.

---
