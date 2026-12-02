---
title: "AI 热点日报 | 2026年12月2日"
date: 2026-12-02T00:00:00+08:00
publishDate: 2026-12-02T08:10:10+08:00
lastmod: 2026-12-02T14:14:42+08:00
draft: false
tags: ["AI", "日报"]
categories: ["日报"]
slug: ai-hot-2026-12-02
description: 2026年12月2日 AI HOT 滚动精选，共 10 条。午间补入 Claude 的 Apple Watch 语音对话、OpenRouter 的两项实测和 Anthropic 的格密码理论研究。
aihot_ids: ["rdf82dxfo1nj2xv8805sbia3f", "cgrb73k4azcri6c69f3iu066h", "mqbic4to3t36cs9yolhl86lsp", "sdzv6ui1axqbuec03uoki9k8x", "znhd2p3gkcwkj15qljf9115wx", "dty6g0cbqyqw94lwnyc6r6qg2", "dgbsz4t9tt6668g8lrvwonamh", "a8e8erzrbsjxk6kj5yqzccuk6", "qukgpm8p1le9wuzorux9w795t", "w2f5x9l7dqcfh5p2kov0st39p", "rv7lgjzaibjjivjb70xxjmgju", "jtih1iv07snrgl6ff8pn31jwk"]
---

> 取材参考 [AI HOT](https://aihot.news/) 及各条原始来源。本期为截至本次更新时间的精选，含必要迟到补充，共 10 条。本次取材截止北京时间 12 月 2 日 14:07。

---

## 模型与产品

### 亚马逊开放 Ergo 权重，vLLM 与 SGLang 同步支持

亚马逊在 AWS re:Invent 发布面向软件工程与智能体工作流的 Ergo。官方公告标注美国当地 12 月 1 日，发布时为北京时间 12 月 2 日凌晨。模型采用混合专家架构，总参数 1.1 万亿，每个 token 激活 550 亿，最长上下文为 100 万 token。

开发者可通过 Amazon Bedrock 调用，也可下载权重自行部署。vLLM 和 SGLang 在发布当天宣布推理支持，Miles 同步支持强化学习后训练。Artificial Analysis 的综合智能评测给出 38 分。

🔗 [亚马逊发布公告](https://www.aboutamazon.com/amazon-ergo) · [vLLM 发布说明](https://vllm.ai/blog/2026-12-01-amazon-ergo) · [SGLang 和 Miles 发布说明](https://www.lmsys.org/blog/2026-12-01-amazon-ergo) · [Artificial Analysis 独立评测](https://artificialanalysis.ai/models/amazon-ergo)

### Google Antigravity 加入文献取数和引文核查工具

Google DeepMind 的公告标注 12 月 1 日，北京时间 12 月 2 日凌晨收录。Antigravity 的 Scientific Literature 插件新增 Dataset Curator，可从论文、图表和补充材料中提取数据，并保留各条数据出处。Citation Checker 除了检查参考文献能否查到，还会对可取得的原文核查它是否支持稿件中的说法。

研究者可在内置查看器里对照论文和证据。两项功能已在 Antigravity 的科学文献插件中提供。

🔗 [Google DeepMind 官方公告](https://deepmind.google/blog/scientific-data-curation-citation-verification-with-google-antigravity/)

### 补充：OpenRouter 实测，少用输入 token 也可能增加费用

**12月02日 08:10 补充，原文发表于 12 月 1 日。** OpenRouter 用 GPT‑6 Luna 回放合成的编码智能体会话。在该实验中，保持提示词前缀稳定时，单会话成本约 0.084 美元。每轮重新裁剪历史工具输出虽然减少了约六成输入 token，却破坏了缓存复用，成本升至约 0.263 美元。只在工具结果首次写入历史时截断一次，成本约为 0.054 美元。

这组数字取自特定模型与会话。对这类多轮任务，比较输入长度时也需要看缓存命中和实际账单。

🔗 [OpenRouter 实测原文](https://openrouter.ai/blog/tutorials/reduce-token-usage-ai-agents/)

### 补充：Claude 支持在 Apple Watch 上语音对话

**12月02日 14:14 补充，原文标注 12 月 1 日。** Claude 的 Apple Watch 应用可以开启语音对话，也能继续最近的会话。使用时需要 watchOS 26 或以上版本，以及一部已配对、安装了最新版 Claude 的 iPhone。功能覆盖各套餐，Enterprise 默认关闭。

在此前已开放的[月度回顾](/posts/ai-hot-2026-11-25/)中，Claude 也开始显示估算的使用时长，统计从 11 月 22 日起算。

🔗 [Claude 官方更新日志](https://support.claude.com/en/articles/12138966-release-notes#h_9e1d18f3fa) · [Apple Watch 使用说明](https://support.claude.com/en/articles/18637277-use-claude-for-apple-watch)

---

## 研究进展

### Google DeepMind 发布用于癌症研究的 CellGemma

Google DeepMind 的公告标注 12 月 1 日，北京时间 12 月 2 日凌晨收录。CellGemma 用于预测人体细胞对候选药物的反应，供研究团队筛选值得做实验的方向。团队在实验室测试中发现，模型选出的一些候选药物可让原先抵抗 CAR T 免疫疗法的肿瘤细胞对这类疗法更敏感。结果来自细胞实验，临床效果仍需研究。

🔗 [Google DeepMind 官方公告](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/)

### 补充：Anthropic 公开四篇格密码理论研究

**12月02日 14:14 补充，官方公告发于北京时间 12 月 1 日。** Anthropic 公布四篇基于内部 Claude 研究模型发现的论文，并附上 Lean 4 形式化材料。其中一项研究提出新的量子算法，在远大于实际部署所用的参数规模下，比以往方法更快。

英国国家网络安全中心（NCSC）与外部密码学专家组评估认为，已部署的 ML-KEM 和 ML-DSA 面临的现实风险未因这项研究上升。NCSC 建议组织继续按原计划迁移到后量子密码。

🔗 [Anthropic 官方公告](https://x.com/AnthropicAI/status/2127538548119339339) · [NCSC 评估](https://www.ncsc.gov.uk/news/ncsc-statement-on-recent-post-quantum-cryptography-research) · [外部密码学专家组评估](https://cirg.org/statements/1/)

### OpenRouter 实测文档问答的检索与全文缓存

**12月02日 14:14 补充。** OpenRouter 用两款模型和同样的 40 道题测试三种规模的合成商品目录。在最大的约 33 万 token 目录上，GPT‑6 Luna 读入全文并复用提示缓存（CAG）答对 31 题，每千问约 8.70 美元；用结合关键词和向量检索的混合 RAG 答对 17 题，每千问约 0.14 美元，另有一次性的索引成本。

全文缓存的优势主要出现在需要关联两页信息的问题上。在同一大目录的全库计数题里，给模型直接查询目录的工具比只提供文档更准确。

🔗 [OpenRouter 实验与结果](https://openrouter.ai/blog/insights/rag-vs-cag/)

---

## 行业动态

### 进展：OpenAI 与 AWS 扩大企业安全和部署合作

两家公司在 re:Invent 公布合作进展，官方公告标注美国当地 12 月 1 日。继[11 月推出 GPT‑6 Cyber](/posts/ai-hot-2026-11-06/)后，符合条件的 AWS 客户已可通过 Bedrock 使用相关安全模型。OpenAI 还将为符合条件的关键服务行业客户提供总计最多 2,500 万美元的 AWS 额度。双方将组建联合工程团队，在客户自己的 AWS 环境中协助上线 AI 应用。

🔗 [OpenAI 官方公告](https://openai.com/index/openai-aws-reinvent-2026/) · [亚马逊官方公告](https://www.aboutamazon.com/news/aws/aws-openai-partnership-enterprise-ai)

### 进展：Character.AI 资产出售听证改至 12 月 7 日和 8 日

继[美国多地总检察长反对随平台出售私密聊天记录](/posts/ai-hot-2026-11-26/)后，美国破产法院在当地时间 11 月 30 日批准 Smirks and Pangs Acquisition LLC 作为相关资产的基准竞标方。其报价含 1,000 万美元现金及承接约定负债。另据法院案卷，出售听证已改至美东时间 12 月 7 日和 8 日。原定 12 月 1 日的拍卖是否举行、由谁赢得，截至本次取材仍无公开确认。

🔗 [法院基准竞标命令](https://cases.stretto.com/public/x936/14939/PLEADINGS/1493911302680000000086.pdf) · [债务人报价文件](https://cases.stretto.com/public/x936/14939/PLEADINGS/1493911152680000000001.pdf) · [法院听证改期通知](https://cases.stretto.com/public/x936/14939/PLEADINGS/1493911302680000000138.pdf) · [TechCrunch 跟进报道](https://techcrunch.com/2026/12/01/once-worth-over-1b-bankrupt-character-ai-is-poised-to-sell-user-data-for-10m-to-an-anonymous-bidder/)

### OpenRouter 公布付费文本模型的挂牌价分布

**12月02日 14:14 补充。** OpenRouter 统计了截至 11 月 16 日平台目录中的 354 款付费文本模型。每百万输入、输出 token 的挂牌价中位数分别为 0.41 美元和 1.93 美元。按 11 月 9 日至 15 日每天用量前 50 款模型的 token 量加权后，两个中位数分别为 0.09 美元和 0.50 美元。统计采用 OpenRouter 的挂牌价，实际账单还取决于供应商、服务档位、缓存和推理用量。

🔗 [OpenRouter 价格统计与测试方法](https://openrouter.ai/blog/insights/how-much-does-an-ai-token-cost/)

---

*AI 热点日报 · 作者 ZestJT*
