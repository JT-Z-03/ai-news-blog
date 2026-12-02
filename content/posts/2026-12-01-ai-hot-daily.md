---
title: "AI 热点日报 | 2026年12月1日"
date: 2026-12-01T00:00:00+08:00
publishDate: 2026-12-01T08:04:28+08:00
lastmod: 2026-12-02T08:10:10+08:00
draft: false
tags: ["AI", "日报"]
categories: ["日报"]
slug: ai-hot-2026-12-01
description: 2026年12月1日 AI HOT 滚动精选，共 11 条。12月2日早间补入 Ai2 的 DR Tulu 2 和 OpenAI 融资进展，另有 DeepInfer 昇腾推理更新、Step 5 正式版和三维 Hadwiger 猜想预印本。
aihot_ids: ["m8c24apq027wraj5ahmyt15v7", "plfyu8038vg1p0ghs9zbakkdu", "juzhhwdu7zm960v01gtvy9hrd", "a2cu897elot1wbp3w267u0hgz", "onefohprc1sh702nivqdhtywq", "e8bxffb0wu0rlxllo1g0army2", "v3h3v8b98rs158cldei2dgxf4", "z4eqhh1qy74gpxp4ipt3pk2yo", "ad7vg3afd3adoivb1d5xzzqcz", "iecwhia75qmpmniw0x32d4rst", "sjeh2vj0mhhup2ktj4echfxxp"]
---

> 取材参考 [AI HOT](https://aihot.news/) 及各条原始来源。本期为截至本次更新时间的精选，含必要迟到补充，共 11 条。本次取材截止北京时间 12 月 2 日 08:02。

---

## 模型与产品

### Cursor 桌面端更名为 Grok Build

Grok Build 的官方公告标注 11 月 30 日，Cursor 官方论坛于北京时间 12 月 1 日凌晨同步确认。Cursor 桌面端改称 Grok Build，终端版 Grok Build TUI 改用 Cursor 的智能体运行框架并支持第三方模型。原有编辑器和智能体会话可继续使用，重新设计的 Agents Window 已进入公开测试。

团队还宣布，Slack、GitHub 等集成里的 `@Cursor` 从 12 月 7 日起改用 `@Build`，现有命令行和 API 的 `agent` 调用可继续使用。

🔗 [Grok Build 官方公告](https://grok.com/news/cursor-is-now-grok-build) · [Cursor 官方论坛公告](https://forum.cursor.com/t/cursor-is-now-grok-build/179623)

### 补充：Claude 新版项目向 Team 和 Enterprise 开放测试

**12月01日 08:04 补充，原文标注 11 月 30 日。** Anthropic 开始向 Team 和 Enterprise 推送新版 Claude Projects。每个项目有一个主会话来拆分任务和汇总进度，多个线程可并行运行，云端线程能使用项目记忆并在电脑关闭后继续处理。

原有项目仍可使用，符合条件的项目可由创建者选择升级。符合条件的 Team 组织将从 12 月 9 日起陆续默认启用，Enterprise 组织需由管理员开启。

🔗 [Anthropic 官方公告](https://claude.com/resources/articles/claude-projects-beta-on-team-and-enterprise)

### 补充：Ai2 发布五款 Olmicro 小模型，开放训练材料

**12月01日 08:04 补充，原文标注 11 月 30 日。** Ai2 发布 Olmicro，五款基座语言模型的参数量从 2.75 亿到 27 亿，均支持最长 64K token 上下文。各尺寸沿用同一训练方法和混合架构，每五层中有四层使用 Gated DeltaNet 循环结构，一层使用全注意力，以降低长上下文的内存开销。

Ai2 同时公布了中间检查点、训练数据与代码，便于研究者对比模型在不同尺寸和训练阶段的表现。

🔗 [Ai2 官方公告](https://allenai.org/blog/olmicro) · [Ai2 模型与训练代码](https://github.com/allenai/olmicro)

### GitHub 披露 Copilot 代码审查三档的运行方式和取舍

GitHub 于北京时间 12 月 1 日发布技术文章，介绍 Copilot 代码审查如何让多位智能体独立复核同一个拉取请求。Lite 用投票过滤重复或置信度低的发现，Balanced 和 10 月已开始公开测试的 Max 用智能体归并意见。Max 同时组合三种模型的审查结果。

GitHub 公布的在线实验中，Lite、Balanced、Max 的估计召回率分别为 57%、61%、67%，审查时间中位数分别约为 4、4、12 分钟。

🔗 [GitHub 技术文章](https://github.blog/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/) · [Max 首次公开测试公告](https://github.blog/changelog/2026-10-28-copilot-code-review-merge-with-confidence-with-max-and-approvals/)

### 进展：阶跃星辰开放 Step 5 正式版 API

**12月01日 14:06 补充。** 继[10 月开放 Step 5 Preview 权重](/posts/ai-hot-2026-10-15/)后，阶跃星辰于北京时间 12 月 1 日宣布 Step 5 正式版可用。开发者可用模型 ID `step-5` 调用 API。模型总参数 6000 亿，每个 token 激活 270 亿，支持文本、图片和视频输入，上下文窗口为 100 万 token。新版把推理强度从三档增至五档。

在 Artificial Analysis 的综合评测中，正式版得 40 分，预览版为 29 分。阶跃星辰表示将开放正式版权重，暂未给出日期。

🔗 [阶跃星辰官方发布帖](https://x.com/StepFun_ai/status/2127593712020799889) · [官方模型文档](https://platform.stepfun.ai/docs/en/guides/models/step-5) · [Artificial Analysis 独立评测](https://artificialanalysis.ai/providers/stepfun/)

### 进展：DeepInfer 更新昇腾推理实现，新增性能基准

**12月01日 22:06 补充，官方变更记录标注 11 月 28 日。** 继[10 月首次开源 DeepInfer](/posts/ai-hot-2026-10-20/)后，DeepSeek 在北京时间 12 月 1 日更新了公开仓库。新版为昇腾 950DT 加入融合注意力和确定性采样，还优化了专家权重的跨卡搬运和 KV 缓存内存分配。代码也更新了英伟达 SM100 的推理路径。

DeepSeek 首次在仓库列出昇腾 950 的预填充与解码基准，分别用 8 张和 64 张 NPU 测量。开源版本仍提供离线推理所需的核心功能。完整在线服务还需外接 KV 缓存系统、分离式服务和跨副本负载均衡。

🔗 [DeepSeek 官方代码提交](https://github.com/deepseek-ai/DeepInfer/commit/700814822b63fd04b73146b7deb346380cd90351) · [官方变更记录与测试条件](https://github.com/deepseek-ai/DeepInfer/blob/700814822b63fd04b73146b7deb346380cd90351/README.md#news)

---

## 研究进展

### 补充：METR 试点测量 AI 在固定任务中的研发提效

**12月01日 08:04 补充，原文标注 11 月 30 日。** METR 招募 17 名开发者，随机分配 Fable 5 或 Opus 4.6，让他们在 8 小时内优化同一个微调脚本。最终纳入分析的两组各有 7 人。

METR 估计，Fable 5 组约用 4.4 小时达到 Opus 4.6 组用 8 小时取得的成绩。在各做满 8 小时的比较中，前者优化出的脚本运行时间约为后者的一半。两项估计均未达统计显著，结果仅来自一个偏软件工程的任务。

🔗 [METR 原始研究记录](https://metr.org/notes/2026-11-30-measuring-ai-uplift-on-a-fixed-research-task/)

### 补充：研究者公布 Gemini 4 Carbon 参与的三维 Hadwiger 猜想证明

**12月01日 14:06 补充，预印本于 11 月 24 日首次提交，11 月 27 日更新。** Google Research 于北京时间 12 月 1 日分享了与伊利诺伊大学研究者合作的结果。预印本给出了三维 Hadwiger 覆盖猜想的证明：任意三维凸体都能用自身按同一比例缩小、再平移得到的至多八个副本覆盖。

作者披露，基于 Gemini 4 Carbon 的实验系统在研究人员少量引导下找到证明，另一套基于同一模型的系统完成了 Lean 4 形式化验证。三位作者复核了数学内容并整理成文。

🔗 [Google Research 官方发布帖](https://x.com/GoogleResearch/status/2127502796509651115) · [arXiv 预印本及 Lean 4 附件](https://arxiv.org/abs/2611.32334) · [论文正文与 AI 使用说明](https://arxiv.org/html/2611.32334v3)

### Ai2 发布深度研究智能体 DR Tulu 2

**12月02日 08:10 补充。** Ai2 于 12 月 1 日发布 DR-Tulu2-4B，并公开模型权重、训练代码和用于生成模拟检索环境的 DR-Anything。团队从 Qwen3.5-4B 出发，在本地检索环境中训练智能体，覆盖通用网页、科学和金融三个领域。

在 Ai2 公布的对比中，该模型在 10 项深度研究基准中的 9 项超过其他参评开放智能体。评测中的 9 项使用实时网页搜索，另 1 项使用固定文档集。

🔗 [Ai2 发布原文](https://huggingface.co/blog/allenai/dr-tulu2) · [Ai2 代码仓库](https://github.com/allenai/dr-tulu2)

---

## 行业动态

### 进展：OpenAI 提议为超级智能设可调整的能力上限

OpenAI 官方文章标注 11 月 30 日，Greg Brockman 于北京时间 12 月 1 日凌晨分享原文。继[此前的前沿 AI 研发节奏讨论](/posts/ai-hot-2026-09-13/)，Sam Altman、Greg Brockman 和 OpenAI 联名提出两项行业标准建议。超级智能相对于人类的能力上限可随安全与对齐技术的可靠性、人类能力的发展而调整。研发跨越各级能力门槛前，应证明已有充分的保障措施。

文章建议第一道门槛重点考察模型是否仍可有效监测。这是 OpenAI 单独发布的倡议。同一议题下，[Dario Amodei 的立法建议](/posts/ai-hot-2026-11-30/#进展dario-amodei-提出前沿-ai-立法原则)见 11 月 30 日日报。

🔗 [OpenAI 官方原文](https://openai.com/index/people-must-remain-in-control-of-the-future/)

### 进展：媒体称 OpenAI 的 200 亿美元融资仍在推进

**12月02日 08:10 补充。** 继[11 月披露完成约 110 亿美元首批融资](/posts/ai-hot-2026-11-07/)后，《金融时报》于 12 月 1 日援引知情人士报道称，OpenAI 仍在争取完成这一轮融资。彭博同日也报道该轮目标为 200 亿美元、目标估值为 1.25 万亿美元。截至本轮取材，整轮完成尚无公司公告。

🔗 [《金融时报》原始报道](https://www.ft.com/content/8426bab7-6a3a-474b-a900-e9cfc3a79b26) · [路透转述](https://www.investing.com/news/stock-market-news/openai-struggles-to-close-20-billion-fundraise-as-investor-doubts-grow-ft-reports-5057454) · [彭博报道](https://uk.finance.yahoo.com/news/openai-cash-burn-hit-45-185708883.html)

---
*AI 热点日报 · 作者 ZestJT · 数据来源 AI HOT（aihot.news）*
