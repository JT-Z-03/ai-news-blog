---
title: "AI 热点日报 | 2026年12月4日"
date: 2026-12-04T00:00:00+08:00
publishDate: 2026-12-04T08:08:06+08:00
lastmod: 2026-12-05T14:07:46+08:00
draft: false
tags: ["AI", "日报"]
categories: ["日报"]
slug: ai-hot-2026-12-04
description: 2026年12月4日 AI HOT 滚动精选，共 16 条。补充 Qwen4-35B-A3B 的第三方评测、单卡部署与 GGUF 量化，另有混元数学实验、OpenRouter 智能体研究及美国芯片出口管制听证会。
aihot_ids: ["tjd9bbn0m2du6kv0uu4lx4hcs", "naglf45177cbsywvvtc98aeq8", "p9wcv8c5kykn1w3ua1xu01ij0", "umsqqc2wuh2pgsuzsb9xurilm", "sa7x3ajy0luf53t3idq928zru", "iz0m4664piqiidm3oegom9cct", "se5rte1whdam0v3yy699kskjz", "xvlhbknjgzhvl3zpfxr3qsa0t", "rqewu49razhy8anz26keaq4s8", "bqy7fgy3szg6ibqtwh6df2eap", "qstci8ya2akqdfr6xtc3nynqa", "m9d6jt4ft6bvmh6x21eopef12", "o9epz1qd7r5pnyofxefkmab9f", "g7wvhko57mnad1e9ywaio0he8", "k484dos1zae0nszd44tmmxtjy", "dc1hnvve5qwfme72tu6bjuwdh", "ih2qaor2jm39ytx1whcloy0cc", "kpfau9nz82dhl4016wab9t01u", "r5lkdmfkd21ij28hz1grhotyu", "nd9c2jktrnbqzcybrwsp9wqhz"]
---

> 取材参考 [AI HOT](https://aihot.news/) 及各条原始来源。本期为截至本次更新时间的精选，含必要迟到补充，共 16 条。本次查漏截止北京时间 12 月 5 日 14:03。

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

### 千问开放 Qwen4-35B-A3B，vLLM 提供首日支持

**12月04日 14:04 补充。** 千问开放 Qwen4-35B-A3B 权重，采用 Apache 2.0 许可。模型使用多模态混合专家架构，支持文字、图像和视频输入，输出文字，原生上下文窗口为 100 万 token。模型主干约 350 亿参数，另有独立的 n-gram 嵌入表。

vLLM 在发布当天提供部署支持，列出的硬件包括 NVIDIA Blackwell 和 Hopper、AMD MI350X 和 MI355X，以及阿里平头哥真武 PPU。

**12月04日 22:03 补充。** SGLang 给出单张 32 GB RTX 5090 的部署方案，使用 NVFP4 量化，并将 n-gram 嵌入表放到主机内存。适配代码仍在独立的 PR 中。Unsloth 发布动态 GGUF 量化版，其指南建议总内存约 18 GB 的设备尝试 3-bit 版本和较短上下文。桌面工具在内存紧张时可将嵌入表放到 SSD。

**12月05日 14:07 补充，评测于北京时间 12 月 4 日发布。** Artificial Analysis 测得该模型在最高推理档位（Xhigh）的综合指数为 25 分。按该机构的测试与计价方法，加权平均每项任务的推理成本为 0.55 美元。整套评测生成了约 1.75 亿个输出 token，高于该机构列出的同组中位数 9590 万。

🔗 [千问官方模型卡](https://huggingface.co/Qwen/Qwen4-35B-A3B) · [Hugging Face 发布说明](https://huggingface.co/blog/qwen4?view=1) · [vLLM 首日支持说明](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b) · [SGLang 部署指南](https://github.com/sgl-project/sglang/blob/main/docs/cookbook/autoregressive/Qwen/Qwen4-35B-A3B.mdx) · [Unsloth 本地运行指南](https://unsloth.ai/docs/models/qwen4#qwen4-35b-a3b-requirements) · [Artificial Analysis 原始评测](https://artificialanalysis.ai/models/qwen4-35b-a3b)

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

### 进展补充：腾讯混元公开 Hy4 解答开放数学问题的运行记录

**12月04日 14:04 补充，数学评测结果索引标注 12 月 1 日，运行记录于北京时间 12 月 3 日发布。** 继[腾讯开放 Hy4 正式版权重](/posts/ai-hot-2026-11-20/)后，腾讯混元介绍了 HYM140 数学评测和多智能体证明流程 HyProver。团队公开了 Hy4 解出的 52 道开放问题的解答和经脱敏的运行记录。每题保留 8 次运行，共 416 次，含未解出的尝试。

🔗 [腾讯混元数学评测结果](https://github.com/Tencent-Hunyuan/Hyra-results#news) · [HYM140 运行记录](https://github.com/Tencent-Hunyuan/Hyra-results/releases/tag/hym140-hy4-trajectories)

### 补充：Anthropic 上调白盒监控和问题行为溯源的研究优先级

**12月04日 14:04 补充，原文标注 12 月 3 日。** Anthropic 可解释性团队将更多研究投入近期和中期的安全问题，包括通过模型内部激活发现异常、追查问题行为的成因，以及定位与这些行为相关的模型组件。

团队称，已在训练和内部部署中使用白盒工具，以补充现有监控。团队认为，目前这类工具的可靠性还不足以承担主要监控职责。

🔗 [Anthropic 可解释性团队原文](https://transformer-circuits.pub/2026/priorities-update/index.html)

### OpenRouter 对比四种智能体跨会话记忆方案

**12月04日 14:04 补充。** OpenRouter 让三款模型在同一组 12 次合成开发会话中使用不同记忆方案。摘要笔记、检索及两者组合各在 48 次回答中答对 47 次，回放全量历史答对 46 次。摘要笔记的输入中位数为 639 token，全量历史为 97,341 token。

跨会话统计事件次数是这组实验中最容易出错的任务。正确率差距仅有一题，结果主要反映这组合成任务的输入开销和各方案的遗漏。

🔗 [OpenRouter 实验与方法](https://openrouter.ai/blog/tutorials/agent-memory/)

### 补充：Meta 用 AI 评估 AEGIS-128L 密码的安全边际

**12月04日 14:04 补充，Meta 页面标注原文发表于 12 月 2 日。** Meta 在 AEGIS-128L 的减轮测试版本上改进了此前公开的安全边际测量，并让独立审查者复核结果。Meta 表示，完整的 10 轮算法通过了这轮测试。

🔗 [Meta Engineering 研究原文](https://engineering.fb.com/2026/12/02/security/using-ai-to-expand-the-cryptanalytic-frontiers-of-aegis-128l/)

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

### 进展补充：黄仁勋出席美国参议院芯片出口管制听证会

**12月04日 14:04 补充，听证会于美国东部时间 12 月 3 日举行。** 继[参议院银行委员会公布听证安排](/posts/ai-hot-2026-11-25/)后，英伟达首席执行官黄仁勋到场作证。两党议员追问先进 AI 芯片的去向、英伟达何时得知相关情况，以及如何核查下游客户。

委员会主席 Tim Scott 致函要求英伟达保存与出口许可、客户尽职调查及终端用途核查有关的记录，并在 12 月 10 日前书面确认公司已发出记录保全指令。

🔗 [美国参议院官方听证记录](https://www.banking.senate.gov/hearings/protecting-americas-ai-advantage-oversight-of-us-export-controls) · [委员会主席函件](https://www.scott.senate.gov/wp-content/uploads/12.3.2026-Document-Preservation-Letter-NVIDIA.pdf) · [TechCrunch 现场报道](https://techcrunch.com/2026/12/03/nvidia-ceo-jensen-huangs-credibility-takes-a-beating-in-the-senate/)

### OpenRouter 公布编码智能体的用量与会话成本

**12月04日 14:04 补充。** OpenRouter 统计了 10 月 4 日至 11 月 2 日经其平台产生的命令行智能体用量。Claude Code 在专用编码智能体中 token 用量最高，占样本中所有命令行智能体用量的 22.3%。通用智能体 Hermes Agent 的总用量更高。

在 Claude Code 的 10 至 49 轮会话样本中，使用 Claude Opus 5.5 和 GPT-6 Luna 的推理成本中位数分别为 1.331 美元和 0.024 美元。报告的成本只涵盖模型推理，用量榜依据 OpenRouter 的流量。

🔗 [OpenRouter 排名与统计口径](https://openrouter.ai/blog/insights/ai-coding-agents/)

---

*AI 热点日报 · 作者 ZestJT*
