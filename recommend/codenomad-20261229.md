# 开源项目推荐｜CodeNomad

## 📌 项目信息

- **项目名称**：NeuralNomadsAI/CodeNomad（MIT 开源）
- **项目地址**：https://github.com/NeuralNomadsAI/CodeNomad
- **项目简介**：面向 OpenCode V2 的开源跨平台原生工作区（v2.1.2），基于 Rust/Rune 构建（零 Electron），支持多项目并行会话、递归多代理 Missions、Git worktrees 隔离与 Android/iOS HTTPS 加密远程控制。
- **项目图片**：https://raw.githubusercontent.com/NeuralNomadsAI/CodeNomad/main/docs/screenshots/codenomad-2.0-tour.gif

## ✍️ 推荐理由

同时管理多个 AI 编程代理会话时，传统 Electron 桌面端往往内存占用高，且离开电脑后很难继续审批命令或查看进度。我参与维护的 CodeNomad 直接基于 Rust 与 Rune 原生界面引擎构建，不依赖 Electron，也不用安装任何第三方 OpenCode 插件。

核心工程亮点有三点：
1. **零 Electron、零插件架构**：直接对接 OpenCode V2 原生接口，启动快、常驻内存更低，支持 Windows、macOS（Apple Silicon 与 Intel x64）、Linux、Android、iOS 和 Web。
2. **多项目并行与递归 Missions**：通过 Git worktrees 在同一界面并行运行多个代码代理任务，并内置每标签页实时 Web 预览。
3. **端到端 HTTPS 手机配对**：无需额外 VPN 或中继服务，通过自动续期证书从 Android/iOS 安全接管本机会话，内置简体中文等 11 种语言。

## 🔗 相关链接

| 类型 | 链接 |
| --- | --- |
| 官网与文档 | https://neuralnomadsai.org/ |
| 2.1 架构与基准测试 | https://neuralnomadsai.org/blog/codenomad-2-1-zero-plugin-architecture-and-benchmarks/ |
| GitHub Releases | https://github.com/NeuralNomadsAI/CodeNomad/releases |

## 🖼️ 项目图片

![CodeNomad 2.0 导览](https://raw.githubusercontent.com/NeuralNomadsAI/CodeNomad/main/docs/screenshots/codenomad-2.0-tour.gif)
