# 开源项目推荐｜ScrollCadence

## 📌 项目信息

- **项目名称**：ScrollCadence
- **项目地址**：https://github.com/coderpan/ScrollCadence
- **项目简介**：零依赖的 MIT 开源 Swift 6 工具库与命令行工具，用于定量排查 macOS AppKit 滚轮/触控板滚动事件节拍抖动与高刷掉帧原因。
- **项目图片**：https://finedot.app/og-card-zh.png

## ✍️ 推荐理由

在开发面向 Apple Silicon 双 Mac 的原生远程桌面应用 [FineDot](https://finedot.app/zh/) 时，我们遇到一个经典但容易被误判的性能问题：明明视频流帧率稳定在 120 FPS，在 120 Hz ProMotion 屏幕上用触控板滚动代码和网页却依然觉得发涩、偶发微卡顿。

直接用帧率计数器很难区分“到底是 AppKit/系统输入事件本身节拍不均，还是应用层渲染/合成调度落后”。**ScrollCadence** 将排查过程沉淀为纯 Swift 6、零外部依赖的开源测量库和 `cadence-demo` 命令行/实时窗口实验室：

- **精准拆解抖动来源**：同时对比原始事件到达间隔（event spacing）与回调处理间隔（handler spacing），快速定位微卡顿是出在输入采集层、合成调度层还是远端流控层。
- **内置合成回放与真实 AppKit 窗口**：无需搭复杂环境，一条命令即可在本地重放抖动样本或在 60/120 Hz 屏幕上直接采样分析。
- **纯 Swift 6 + MIT 协议**：已收录至 Swift Package Index，适合 macOS 桌面应用、编辑器、终端、远程桌面及图形渲染开发者直接集成或参考。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 在线文档 | https://github.com/coderpan/ScrollCadence#readme |
| 官方博客 | https://matters.icu/a/iqkqwk29lthr |
| 演示地址 | https://finedot.app/zh/ |
| 相关讨论 | https://dev.to/pin_pong/why-120-hz-scrolling-still-stuttered-and-text-blurred-when-building-a-mac-to-mac-remote-desktop-ig6 |

## 💡 使用心得

在排查 macOS 高刷新率滚动体验时，单看平均 FPS 往往会被掩盖掉单帧长尾抖动。用 `ScrollCadence` 直接输出 P95/P99 间隔分布和卡顿归因后，很快验证了微卡顿并非单纯编解码吞吐不足，帮助我们在 FineDot 中把双 Mac 局域网/Tailscale 远控滚屏调优到接近本机手感。

## 接入或使用示例

```bash
git clone https://github.com/coderpan/ScrollCadence.git
cd ScrollCadence
swift run cadence-demo
```
