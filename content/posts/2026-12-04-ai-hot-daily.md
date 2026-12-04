---
title: "AI 热点日报 | 2026年12月4日"
date: 2026-12-04T00:00:00+08:00
publishDate: 2026-12-04T08:08:06+08:00
lastmod: 2026-12-04T08:08:06+08:00
draft: false
tags: ["AI", "日报"]
categories: ["日报"]
slug: ai-hot-2026-12-04
description: 2026年12月4日 AI HOT 滚动精选，共 9 条。Black Forest Labs 发布 FLUX 3.1 Image，Google 和微软更新医疗与语音模型，Cognition 完成逾 30 亿美元融资。
aihot_ids: ["tjd9bbn0m2du6kv0uu4lh4hcs", "naglf45177cbsywvvtc98aeq8", "p9wcv8c5kykn1w3ua1xu01ij0", "umsqqc2wuh2pgsuzsb9xurilm", "sa7x3ajy0luf53t3idq928zru", "iz0m4664piqiidm3oegom9cct", "se5rte1whdam0v3yy699kskjz", "xvlhbknjgzhvl3zpfxr3qsa0t", "rqewu49razhy8anz26keaq4s8"]
---

> 取材参考 [AI HOT](https://aihot.news/) 及各条原始来源。本期为截至本次更新时间的精选，含必要迟到补充，共 9 条。本次取材截止北京时间 12 月 4 日 08:01。

---

## 模型与产品

### 补充：Black Forest Labs 推出 FLUX 3.1 Image

**12月04日 08:08 补充，原文发表于 12 月 3 日。** FLUX 3.1 Image 支持生成、按遮罩局部编辑和多张参考图输入。API 提供 Fast 和 Quality 两种模式，后者面向文字排版、细节及多图一致性要求较高的任务。

按 Black Forest Labs 公布的指标，生成 100 万像素图片约需 3 秒，生成 1,600 万像素图片不到 15 秒。100 万像素输出的 API 定价分别为每张 0.015 和 0.030 美元，两种价格均包含输入图片。

🔗 [Black Forest Labs 官方发布](https://bfl.ai/blog/flux-3-1)

### 补充：Google 公布医疗 AI 开发模型 MedGemma 2

**12月04日 08:08 补充，原文标注 12 月 3 日。** Google Research 发布基于 Gemma 4 的 MedGemma 2，按 HAI-DEF 条款提供权重。4B 多模态版本支持最长 128K token 上下文和医疗音频转写。26B 混合专家版本每个 token 激活约 4B 参数，上下文最长 256K token。

两款模型都支持原生工具调用，可供开发者构建电子病历查询等功能。Google 的模型卡要求开发者针对具体应用适配和验证，并保留专业监督。

🔗 [Google Research 官方发布](https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/) · [MedGemma 模型卡](https://developers.google.com/health-ai-developer-foundations/medgemma/model-card)

### 微软推出语音识别模型 MAI Transcribe 2.5

微软在北京时间 12 月 4 日凌晨发布新版语音转写模型，覆盖 65 种语言，支持区分说话人，并允许在同一次请求中提供最多 10,000 个词汇来提高专有名词识别率。官方公布的价格为每小时音频 0.10 美元，模型已通过 Microsoft Foundry 等渠道提供。

微软报告，在上一代已支持的 60 种语言上，新模型的词错误率相对下降 23%。微软也报告，一小时音频在测试中可在 6 秒内处理。

🔗 [Microsoft AI 官方发布](https://microsoft.ai/news/mai-transcribe-2-5/)

### Linear 扩展 Documents，支持团队知识库和 MCP 编辑

北京时间 12 月 4 日凌晨，Linear 宣布将原有项目文档扩展到个人、团队和公司层级。个人草稿默认私有，可按需分享。产品规格和决策可留在对应项目下，团队流程和公司资料也有独立入口。

文档基于 Markdown，保留版本历史。通过 MCP，智能体可查找、读取、新建和更新同一批文档，也可通过自动化按计划或事件更新内容。

🔗 [Linear 官方发布](https://linear.app/now/documents)

### 进展补充：MiniMax M4 可通过 OpenRouter 接入视频

**12月04日 08:08 补充，OpenRouter 的模型记录创建于北京时间 12 月 3 日晚。** 继 [MiniMax 公布 M4](/posts/ai-hot-2026-12-03/) 后，OpenRouter 的模型页和端点目录已列出 M4。平台支持输入文字、图像和视频，输出为文字，给需要从视频提取信息的应用增加了一条 API 接入渠道。

🔗 [OpenRouter 官方模型页](https://openrouter.ai/minimax/minimax-m4) · [官方端点目录](https://openrouter.ai/api/v1/models/minimax/minimax-m4/endpoints)

---

## 研究进展

### 补充：Anthropic 公布美国中期选举期间的 Claude 使用统计

**12月04日 08:08 补充，原文标注 12 月 3 日。** Anthropic 分析了 2026 年美国中期选举前后的美国 Claude.ai 消费者对话。公司报告，选举日样本中约 9.6% 的对话涉及广义政治，约 5.3% 涉及选举。选举当周，约七成选举相关对话出于查找信息的目的。

这些百分比以该平台的对话为统计单位，研究未测量 Claude 对投票行为的影响。

🔗 [Anthropic 研究原文](https://www.anthropic.com/research/2026-midterms)

### 补充：Fireworks AI 将实际工作评测扩至 134 项

**12月04日 08:08 补充，原文标注 12 月 3 日。** Fireworks AI 更新 Specialized Intelligence Index，新增 45 家伙伴贡献的 68 项评测，累计覆盖 87 家伙伴、20 个领域和 134 项评测。读者可查看按场景组织的模型对比和趋势。

评测来自合作方的具体工作流程。比较分数时需要同时看任务是否接入知识库、使用了哪些工具，以及结果经过怎样的人工复核。

🔗 [Fireworks AI 官方说明](https://fireworks.ai/blog/practitioners-show-where-open-models-are-closing-the-performance-gap-on-real-work) · [Specialized Intelligence Index](https://fireworks.ai/specialized-intelligence-index/)

---

## 行业动态

### 进展补充：Cognition 融资逾 30 亿美元，估值达 780 亿美元

**12月04日 08:08 补充，原文发表于 12 月 3 日。** 继[今年 5 月完成估值 260 亿美元的一轮融资](/posts/ai-hot-2026-05-28/)后，Devin 开发商 Cognition 宣布以 780 亿美元估值融资超过 30 亿美元。Founders Fund、General Catalyst、Lightspeed、Khosla Ventures 和 Avenir 领投。

Cognition 称，其按当前经营表现折算的年化收入已超过 14 亿美元。公司计划继续投入 Devin Bots 等智能体产品和软件安全服务。

🔗 [Cognition 官方公告](https://cognition.com/blog/cognition-at-78b)

### 进展补充：Factory 开源后量子密码迁移辅助技能

**12月04日 08:08 补充，原文标注 12 月 3 日。** 在[美国机构敦促加快后量子密码迁移](/posts/ai-hot-2026-12-03/)后，Factory 发布了开源技能 `migrate-post-quantum`。它辅助工程团队盘点现有公钥密码用法、估计迁移优先级，并为选定的改动开出由工程师审核的 PR。

Factory 报告，在留作测试的 Zulip 代码库中，使用技能的智能体平均找出基准清单中的 90.0% 项，未使用时为 74.6%。这是 Factory 在单个留出项目上各运行五次的结果，报告也指出优先级排序没有稳定改善。

🔗 [Factory 官方技术说明](https://factory.com/news/migrate-post-quantum)

---

*AI 热点日报 · 作者 ZestJT*
