---
title: "AI 热点日报 | 2026年12月5日"
date: 2026-12-05T00:00:00+08:00
publishDate: 2026-12-05T08:09:42+08:00
lastmod: 2026-12-05T14:07:46+08:00
draft: false
tags: ["AI", "日报"]
categories: ["日报"]
slug: ai-hot-2026-12-05
description: 2026年12月5日 AI HOT 滚动精选，共 11 条。午间补充 Replit 托管应用支持后量子混合密钥交换、英伟达延迟提交季度报告，另有亚马逊时序预测模型 Chronos-3 和 Comfy Agent 桌面版。
aihot_ids: ["arkg6payphdrjnlot6nq4h5bp", "xt73x4j0koi73h7h0za1i4rah", "oc3bmsuf0nogeb0ov3mvxmhha", "chy1pqqfkaza4gi6mqhzrbuaj", "gy26m1p5q53urk3m8f1sef2oy", "l4dyurt3s2ni3h3vszs01mw78", "irucqeu1dgjaxbuaz8s7hfq9c", "o8y09hlmr0s8g7j8bce9lnqhg", "ykpqhx2alv7ss0vxgwg92i9ez", "gg2sz2b9b034enbcgwnhtjry2", "sqbb92hcs1b2frvp8i677ffej"]
---

> 取材参考 [AI HOT](https://aihot.news/) 及各条原始来源。本期为截至本次更新时间的精选，含必要迟到补充，共 11 条。本次取材截止北京时间 12 月 5 日 14:03。

---

## 模型与产品

### 亚马逊发布可用文字引导预测的 Chronos-3

亚马逊在北京时间 12 月 5 日凌晨发布 Chronos-3。该模型有五种模型尺寸，权重采用 Apache 2.0 许可。除了历史数值，它还能纳入节假日、门店开业等文字背景，并直接预测未来一段时间的总量或最大值。

亚马逊团队报告，在其包含真实和模拟场景的 fev-text 评测里，加入文字背景后，预测误差平均下降约 30%。

🔗 [Amazon Science 原文](https://www.amazon.science/blog/introducing-chronos-3-steering-forecasts-with-natural-language) · [Chronos-3 官方版本记录](https://github.com/amazon-science/chronos-forecasting/releases/tag/v3.0.0)

### Comfy Agent 登陆 ComfyUI Desktop

Comfy 团队在北京时间 12 月 5 日凌晨公布桌面版接入。用户可以用自然语言让智能体在本地画布上搭建和运行工作流。经授权后，智能体可读取 GPU、显存和已安装的模型、节点信息，还能为本地工作流编写和安装自定义节点。

图像工作流在本机运行。智能体使用的语言模型仍通过 Comfy 的 API 调用，并消耗 Comfy Credits。

🔗 [Comfy 官方发布](https://blog.comfy.org/p/comfy-agent-is-now-available-in-desktop) · [桌面智能体文档](https://docs.comfy.org/agent-tools/in-app-agent)

### 进展补充：Recraft Studio 接入 FLUX 3.1 Image

**12月05日 08:09 补充，Recraft 公告标注 12 月 4 日。** 继 [Black Forest Labs 发布 FLUX 3.1 Image](/posts/ai-hot-2026-12-04/) 后，Recraft 在其 Studio 中接入了这款模型。含外部模型的套餐可使用 Fast 和 Quality 两种模式，选择 1K、2K 或 4K 输出，并提供最多 10 张参考图。

🔗 [Recraft 接入说明](https://www.recraft.ai/blog/flux-3-1-image)

### 补充：Replit 托管应用已支持后量子混合密钥交换

**12月05日 14:07 补充，Replit 官网原文标注 12 月 4 日。** Replit 首席技术官 Luis Héctor Chávez 表示，平台已在上一个周末为所有已发布的托管应用加入后量子混合密钥交换支持，并保留现有方案。升级由 Replit 在托管平台统一完成，应用开发者无需逐个修改。

Replit 计划逐步升级其余平台组件和内部系统，并在未来几周让安全扫描器支持自动检测和修复应用中的弱加密。

🔗 [Replit 官方说明](https://replit.com/blog/encryption-y2k-moment) · [Replit CTO 原帖](https://x.com/lhchavez/status/2128704589675524363)

---

## 研究进展

### 补充：伯克利团队为 AI 科研智能体设计 48 项评测任务

**12月05日 08:09 补充，预印本于 12 月 2 日提交。** 由加州大学伯克利分校研究人员牵头的团队公开 FantasticML，任务涉及语言模型预训练、机器人等方向。每项任务至少有两名领域专家参与，团队在统一环境中复现已有方法，再用独立环境中的留出数据检验新方法。

在这组任务中，得分最高的智能体平均为 34.7 分，作为对照的最佳已发表方法平均为 28.9 分，满分为 100。作者指出，多数改进仍来自对现有技术的运用。

🔗 [Berkeley RDI 研究说明](https://rdi.berkeley.edu/blog/fantasticml/) · [预印本](https://arxiv.org/abs/2612.03329)

### 进展补充：Anthropic 公开预训练损失曲线，回应研发节奏提案

**12月05日 08:09 补充，Anthropic 原文标注 12 月 4 日。** 继 [OpenAI 首席科学家建议用困惑度衡量预训练进展](/posts/ai-hot-2026-11-23/) 后，Anthropic 首席科学家 Jared Kaplan 公开了本公司的预训练损失曲线。两家公司使用各自的代码评测集，曲线的绝对数值无法直接比较。

Kaplan 指出，预训练损失难以体现强化学习带来的能力变化，测量也会受数据和训练方式影响。若只限制这一指标，实验室可能将更多投入转向强化学习。他建议同时引入直接的能力测试与独立评估。

🔗 [Anthropic 原文](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier) · [OpenAI 原提案](https://openai.com/index/perplexity-and-intelligence/)

### 进展：Artificial Analysis 公布 MiniMax M4 评测

继 [MiniMax 公布 M4](/posts/ai-hot-2026-12-03/) 后，Artificial Analysis 公布了第三方测试。在最高推理档位下，M4 与 Kimi K3.1 Pro 的综合指数均为 47 分。按该机构的测试流程，M4 平均每项任务的推理成本为 1.74 美元，Kimi 为 3.68 美元。

两款模型的单项表现各有差异。M4 在仓库编码评测 FrontierCode-AA 2.0 得分更高，Kimi 则在 Terminal-Bench 4.1 领先。

🔗 [Artificial Analysis 原始评测公告](https://x.com/ArtificialAnlys/status/2128949346867843393) · [Kimi K3.1 Pro 评测页](https://artificialanalysis.ai/models/kimi-k3-1-pro)

### 进展：Copilot Fusion 在 Artificial Analysis 编码智能体评测中得 60 分

继 [GitHub 发布 Copilot Fusion](/posts/ai-hot-2026-10-29/) 后，Artificial Analysis 公布了它在 GitHub Copilot CLI 最高档位下的测试结果。在由三项测试组成的 Coding Agent Index v2.1 中，它以 60 分位列该次对比第一，比通过 Antigravity CLI 测试的 Gemini 4 Neon 高 1 分。

该机构测得 Copilot Fusion 平均每题推理成本为 4.13 美元，同一对比中 Claude Code 搭配 Claude Opus 5.5 的成本为 12.61 美元。两笔金额均按该次评测的任务和配置计算。

🔗 [Artificial Analysis 原始评测公告](https://x.com/ArtificialAnlys/status/2128897423720202341) · [编码智能体评测方法](https://artificialanalysis.ai/methodology/coding-agents-benchmarking) · [纳德拉转引](https://x.com/satyanadella/status/2128913324612219128)

---

## 行业动态

### 加州州级和地方机构可按州级协议采购 ChatGPT Enterprise

OpenAI 在北京时间 12 月 5 日零时公布新协议。根据协议，符合资格的加州州级与地方政府机构可选择采购 ChatGPT Enterprise。协议免收按用户计的月平台费，用量价格打五折，没有最低席位或支出要求。

🔗 [OpenAI 官方公告](https://openai.com/index/expanding-ai-access-california-government/) · [加州州级采购目录](https://ostp.cdt.ca.gov/ostp?id=sites_statewide)

### 彭博与 CNBC 报道 OpenAI 将营收列为优先指标

彭博和 CNBC 在美国当地 12 月 4 日分别报道称，两家媒体均看到了 OpenAI 总裁 Greg Brockman 于 12 月 3 日发给员工的备忘录。备忘录要求团队更重视按时间折算的预期营收，把它列在周活跃用户数之前。CNBC 报道称，公司仍计划保留免费和低价服务，并通过广告和提升订阅转化增加收入。

🔗 [彭博原始报道](https://news.bloomberglaw.com/tech-and-telecom-law/openai-tells-staff-to-target-revenue-as-north-star-before-ipo) · [CNBC 原始报道](https://www.cnbc.com/2026/12/04/openai-tells-employees-it-must-lean-into-the-pressures-of-being-public-company.html) · [CNBC 报道转载](https://longbridge.com/news/307791820)

### 进展补充：英伟达延迟提交季报，披露财务内控重大缺陷

**12月05日 14:07 补充，申报通知于美国东部时间 12 月 4 日提交。** 据英伟达递交给美国证券交易委员会的通知，公司无法按期提交截至 10 月 25 日的季度报告（Form 10-Q），计划在五个自然日的宽限期内补交。

英伟达称，管理层利益冲突申报和内部举报上报流程存在问题，构成财务报告内部控制的重大缺陷。公司表示，这些缺陷未导致此前发布的合并财务报表出现错报。继[黄仁勋出席美国参议院听证会](/posts/ai-hot-2026-12-04/)后，英伟达正在复核此前的披露，并重新评估部分受控产品出货是否符合美国监管规定。

🔗 [英伟达提交给 SEC 的申报通知](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000095/q3fy27nt10-q.htm) · [TechCrunch 原始报道](https://techcrunch.com/2026/12/04/in-new-sec-filing-nvidia-faults-its-own-bosses-as-huang-probe-continues/)

---

*AI 热点日报 · 作者 ZestJT*
