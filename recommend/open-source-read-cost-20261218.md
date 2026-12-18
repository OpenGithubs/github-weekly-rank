# 开源项目推荐｜open-source-read-cost

## 📌 项目信息

- **项目名称**：leongaooo/open-source-read-cost
- **项目地址**：https://github.com/leongaooo/open-source-read-cost
- **项目简介**：78 个主流开源仓库的「接手成本」数据集：一个人读通核心代码要多久。附 CSV / JSON、逐仓判定卡和一个免费在线体检工具。
- **项目图片**：https://codedigger.leongao.me/embed_dist.svg

## ✍️ 推荐理由

选型、接手外包、换团队，第一句话都是「这个我能不能接、要看多久」。GitHub 给出 star、commit、LOC，唯独没给这个数，所有人都在拍脑袋。

这个项目把它变成了一个可复算的数：剔掉测试、文档、构建产物和 `*.d.ts`，剩下的核心行数 ÷ 每分钟 40 行。78 个仓库的结果是中位 93 分钟、p90 322 分钟，最便宜的 `lukeed/clsx` 1 分钟，最贵的 `biomejs/biome` 7.5 小时。

真正有价值的是它顺手推翻了一个默认假设：star 数和读通时长基本无关（Spearman 0.40，n=77）。`lodash` 六万星要读 7.2 小时，`nanoid` 两万七千星只要 6.6 分钟——star 衡量的是被依赖程度，不是代码复杂度。

值得关注的三点工程做法：

1. **数据可反驳**：每条都写了口径（怎么算核心行数、怎么折算、哪些会被接口截断），附 CSV 和 JSON，任何人都能复算，也能指出哪条错。
2. **边界写死**：只量体量、维护活跃度、测试体量三项能算的事，明确不评价代码好坏、不做安全审计，避免被当成质量排名误用。
3. **零后端**：在线工具在浏览器里直接调 GitHub 的 `git/trees` 接口，输入仓库名 10 秒出结论，不克隆、不上传代码。

## 🔗 相关链接

| 类型 | 链接 |
|------|------|
| 在线文档 | https://codedigger.leongao.me/dataset/ |
| 演示地址 | https://codedigger.leongao.me/appraise/ |
| 可嵌入图表 | https://codedigger.leongao.me/embed/ |
| 相关讨论 | https://github.com/ruanyf/weekly/issues/15334 |
| 其他仓库 | https://github.com/leongaooo/codedigger |

## 🖼️ 项目图片

![78 个开源仓库的接手成本分布](https://codedigger.leongao.me/embed_dist.svg)

![最好读的 15 个与最难啃的 8 个](https://codedigger.leongao.me/embed_rank.svg)

## 💡 使用心得

我最常用的场景是选型：两个库功能差不多时，先看接手成本差多少，再决定谁进来。其次是接手别人的项目之前，先看「核心代码几行、先读哪三个文件」，能少走不少弯路。

要注意口径：行数由文件字节折算，压缩产物和超大仓库会偏；「核心」是按一组人工规则划的，逐仓可以核对。所以它适合做量级判断（1 分钟还是 7 小时），不适合精确到分钟。

## 接入或使用示例

```html
<!-- 直接把分布图嵌进自己的文章，静态 SVG，不引脚本、不带追踪 -->
<img src="https://codedigger.leongao.me/embed_dist.svg" alt="78 个开源仓库接手成本分布" width="1000" height="420">
```

```bash
# 数据集直接下载
curl -O https://raw.githubusercontent.com/leongaooo/open-source-read-cost/main/data/read-cost.csv
```