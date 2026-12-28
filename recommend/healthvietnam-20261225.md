# 开源项目推荐｜Health Vietnam

## 📌 项目信息

- **项目名称**：healthvietnam/healthvietnam.com
- **项目地址**：https://github.com/healthvietnam/healthvietnam.com
- **项目简介**：面向公众、开发者与 AI Agent 的零 PHI 临床计算器、循证健康自测与只读远程 MCP 工具集（v1.2.0，CC-BY-4.0，仅作健康参考）。

## ✍️ 推荐理由

常见在线健康计算器往往存在公式版本滞后（如仍使用 2009 版 CKD-EPI 或忽略亚太 BMI 切点）、上传个人指标到服务器或缺乏可机读接口的问题。`healthvietnam/healthvietnam.com` 把公开临床计算公式、循证自测索引、开放 CSV 数据集、多语言 Agent Skills 与零鉴权只读远程 MCP 端点整合进同一个 CC-BY-4.0 公共仓。

值得关注的工程与临床透明度设计：

1. **浏览器本地 Zero-PHI 与亚太切点标注**：网站端提供 60 项免费浏览器本地临床与健康工具（涵盖 AHA PREVENT 2024 心血管风险、CKD-EPI 2021 无种族因子 eGFR、FIB-4/FLI 脂肪肝评估等，其中身高体重及代谢类工具遵循 WHO Asia-Pacific 亚太切点），同时提供 52 项覆盖 28 个专科的循证健康自测，以及本地化方法论中心（Methodology Centers）。
2. **零鉴权 Streamable HTTP 远程 MCP（12 个只读工具）**：无需 API Key 即可在 `https://healthvietnam.com/mcp` 直接接入全部 60/60 临床计算器，同时提供 `.well-known/mcp.json`、OpenAPI 3.1 元数据与 Claude Code Marketplace 插件清单（`.claude-plugin/plugin.json` v1.2.0），并返回结构化免责声明与循证引用。
3. **跨 Agent 可安装技能（`SKILL.md`）与 15 语种数据目录**：内置 `npx skills add healthvietnam/healthvietnam.com` 一键安装的 5 个健康与营养领域 `SKILL.md`（`medical-qa-research`、`lab-result-interpreter`、`nutrition-and-diet-planner`、`maternal-and-family-wellness`、`sea-multilingual-health-navigator`），并整理了 134,700+ 越南医保（BHYT）与医疗机构目录索引及多语种对照导出 CSV。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 在线文档 | https://github.com/healthvietnam/healthvietnam.com#readme |
| 计算器索引 | https://github.com/healthvietnam/healthvietnam.com/blob/main/HEALTH-CALCULATORS.md |
| 演示地址 | https://healthvietnam.com/en/tools |
| 方法论中心 | https://healthvietnam.com/en/tools/methodology |
| MCP 发现文件 | https://healthvietnam.com/.well-known/mcp.json |

## 💡 使用心得

最实用的是直接给 Claude Code / Cursor / MCP 客户端接入 `https://healthvietnam.com/mcp`，或者在项目中通过 `npx skills add healthvietnam/healthvietnam.com` 安装结构化健康知识技能；本地运算免登录即可快速复核常用临床公式与参考区间（定位为教育与科普参考，不替代执业医师诊断）。

## 接入或使用示例

Claude Desktop / Cursor MCP 配置示例：

```json
{
  "mcpServers": {
    "health-vietnam": {
      "type": "http",
      "url": "https://healthvietnam.com/mcp"
    }
  }
}
```

CLI 调试时请显式传入自定义 `User-Agent` 请求头（边缘防护会拦截默认无头请求头）：

```bash
curl -sS https://healthvietnam.com/mcp \
  -H 'User-Agent: my-mcp-client/1.0' \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```
