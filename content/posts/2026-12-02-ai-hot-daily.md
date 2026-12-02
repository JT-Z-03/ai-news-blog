---
title: "AI 热点日报 | 2026年12月2日"
date: 2026-12-02T00:00:00+08:00
publishDate: 2026-12-02T08:10:10+08:00
lastmod: 2026-12-02T08:10:10+08:00
draft: false
tags: ["AI", "日报"]
categories: ["日报"]
slug: ai-hot-2026-12-02
description: 2026年12月2日 AI HOT 滚动精选，早间共 6 条。亚马逊开放 Ergo 权重，Antigravity 支持文献取数和核查引文，Character.AI 资产出售听证改期。
aihot_ids: ["rdf82dxfo1nj2xv8805sbia3f", "cgrb73k4azcri6c69f3iu066h", "mqbic4to3t36cs9yolhl86lsp", "sdzv6ui1axqbuec03uoki9k8x", "znhd2p3gkcwkj15qljf9115wx", "dty6g0cbqyqw94lwnyc6r6qg2", "dgbsz4t9tt6668g8lrvwonamh", "a8e8erzrbsjxk6kj5yqzccuk6"]
---

> 取材参考 [AI HOT](https://aihot.news/) 及各条原始来源。本期为截至本次更新时间的精选，含必要迟到补充，共 6 条。本次取材截止北京时间 12 月 2 日 08:02。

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

---

## 研究进展

### Google DeepMind 发布用于癌症研究的 CellGemma

Google DeepMind 的公告标注 12 月 1 日，北京时间 12 月 2 日凌晨收录。CellGemma 用于预测人体细胞对候选药物的反应，供研究团队筛选值得做实验的方向。团队在实验室测试中发现，模型选出的一些候选药物可让原先抵抗 CAR T 免疫疗法的肿瘤细胞对这类疗法更敏感。结果来自细胞实验，临床效果仍需研究。

🔗 [Google DeepMind 官方公告](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/)

---

## 行业动态

### 进展：OpenAI 与 AWS 扩大企业安全和部署合作

两家公司在 re:Invent 公布合作进展，官方公告标注美国当地 12 月 1 日。继[11 月推出 GPT‑6 Cyber](/posts/ai-hot-2026-11-06/)后，符合条件的 AWS 客户已可通过 Bedrock 使用相关安全模型。OpenAI 还将为符合条件的关键服务行业客户提供总计最多 2,500 万美元的 AWS 额度。双方将组建联合工程团队，在客户自己的 AWS 环境中协助上线 AI 应用。

🔗 [OpenAI 官方公告](https://openai.com/index/openai-aws-reinvent-2026/) · [亚马逊官方公告](https://www.aboutamazon.com/news/aws/aws-openai-partnership-enterprise-ai)

### 进展：Character.AI 资产出售听证改至 12 月 7 日和 8 日

继[美国多地总检察长反对随平台出售私密聊天记录](/posts/ai-hot-2026-11-26/)后，美国破产法院在当地时间 11 月 30 日批准 Smirks and Pangs Acquisition LLC 作为相关资产的基准竞标方。其报价含 1,000 万美元现金及承接约定负债。另据法院案卷，出售听证已改至美东时间 12 月 7 日和 8 日。原定 12 月 1 日的拍卖是否举行、由谁赢得，截至本次取材仍无公开确认。

🔗 [法院基准竞标命令](https://cases.stretto.com/public/x936/14939/PLEADINGS/1493911302680000000086.pdf) · [债务人报价文件](https://cases.stretto.com/public/x936/14939/PLEADINGS/1493911152680000000001.pdf) · [法院听证改期通知](https://cases.stretto.com/public/x936/14939/PLEADINGS/1493911302680000000138.pdf) · [TechCrunch 跟进报道](https://techcrunch.com/2026/12/01/once-worth-over-1b-bankrupt-character-ai-is-poised-to-sell-user-data-for-10m-to-an-anonymous-bidder/)

---

*AI 热点日报 · 作者 ZestJT*
