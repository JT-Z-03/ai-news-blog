---
title: "AI 热点日报 | 2026年12月2日"
date: 2026-12-02T00:00:00+08:00
publishDate: 2026-12-02T08:10:10+08:00
lastmod: 2026-12-03T14:11:27+08:00
draft: false
tags: ["AI", "日报"]
categories: ["日报"]
slug: ai-hot-2026-12-02
description: 2026年12月2日 AI HOT 滚动精选，共 15 条。包括亚马逊 Ergo、Ai2 MolmoWeb 2、OpenAI Dots 扩区和 Browser Use 的多智能体工程复盘。
aihot_ids: ["rdf82dxfo1nj2xv8805sbia3f", "cgrb73k4azcri6c69f3iu066h", "mqbic4to3t36cs9yolhl86lsp", "sdzv6ui1axqbuec03uoki9k8x", "znhd2p3gkcwkj15qljf9115wx", "dty6g0cbqyqw94lwnyc6r6qg2", "dgbsz4t9tt6668g8lrvwonamh", "a8e8erzrbsjxk6kj5yqzccuk6", "qukgpm8p1le9wuzorux9w795t", "w2f5x9l7dqcfh5p2kov0st39p", "rv7lgjzaibjjivjb70xxjmgju", "jtih1iv07snrgl6ff8pn31jwk", "anylwn82d8d8m9dmmt9gvrjt9", "aluxkmd4dbekjysemas39mie5", "ealhuizdzcr8zma4n3sb315qg", "lk1pi512d2ghitztfsmmmzd4g", "kgvvkphh87ei8sz8ucd2dfiap", "ckfffpriitxvqxsrq2xnyy7nz"]
---

> 取材参考 [AI HOT](https://aihot.news/) 及各条原始来源。本期为截至本次更新时间的精选，含必要迟到补充，共 15 条。本次取材截止北京时间 12 月 3 日 14:01。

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

**12月02日 22:12 补充，Requesty 原文标注 12 月 1 日。** Requesty 分析了 10 月 24 日至 11 月 22 日经其网关转发的编程智能体请求。按该团队的估算，会话暂停 5 至 30 分钟后重建缓存的额外费用，占样本中 Claude 账单的 15.2%、GPT 账单的 0.8%。两个比例取决于这批会话的间隔、模型和调用渠道。

🔗 [Requesty 账单统计与方法](https://www.requesty.ai/blog/claude-5-minute-prompt-cache)

### 补充：Claude 支持在 Apple Watch 上语音对话

**12月02日 14:14 补充，原文标注 12 月 1 日。** Claude 的 Apple Watch 应用可以开启语音对话，也能继续最近的会话。使用时需要 watchOS 26 或以上版本，以及一部已配对、安装了最新版 Claude 的 iPhone。功能覆盖各套餐，Enterprise 默认关闭。

在此前已开放的[月度回顾](/posts/ai-hot-2026-11-25/)中，Claude 也开始显示估算的使用时长，统计从 11 月 22 日起算。

🔗 [Claude 官方更新日志](https://support.claude.com/en/articles/12138966-release-notes#h_9e1d18f3fa) · [Apple Watch 使用说明](https://support.claude.com/en/articles/18637277-use-claude-for-apple-watch)

### 进展：ChatGPT Dots 向全球 Plus 用户开放

**12月03日 08:09 补充。** OpenAI 在 12 月 2 日宣布，[9 月推出的 Dots](/posts/ai-hot-2026-09-30/)扩大到全球 Plus 用户，也在欧洲经济区、英国和瑞士开放。公告列出的适用套餐还包括 Pro、Business Standard 和 Business Premium，Enterprise 默认启用。

经用户批准，Dots 可以用保存在用户密码管理器里的凭据登录网站。美国的 Plus 和 Pro 用户还可通过 ChatGPT Wallet 结账，每笔购买都需要用户确认。

🔗 [OpenAI 官方公告](https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/)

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

### 补充：伯克利团队详解 FrontierCS 2 怎样评估 AI 研发能力

**12月02日 22:12 补充。** 伯克利人工智能研究团队（BAIR）12 月 2 日刊文介绍 FrontierCS 2。基准已于 10 月公开，包含 13 个计算机科学领域的 48 项任务。研究者从论文配套代码中移除关键实现，给智能体 5 小时重新编写。最终提交须在所有隐藏测试负载的各项指标上超过论文作者的原始实现，才算通过。

首版预印本评估了 12 个智能体。Claude Opus 5.5 搭配 Claude Code 通过 28 项，另有 16 项任务在这批试验中没有任何智能体通过。评测结果同时取决于模型和运行它的工具。

🔗 [伯克利研究团队原文](https://bair.berkeley.edu/blog/2026/12/02/fcs2/) · [评测预印本](https://arxiv.org/abs/2610.29932)

### 补充：英国 AISI 公布 Zero Energy 网络安全评测

**12月02日 22:12 补充，官方原文标注 12 月 1 日。** 英国 AI 安全研究所（AISI）在模拟企业网络的 Zero Energy 靶场测试了三款模型。GPT‑6.2 Astra 的 12 次测试均通过。GPT‑6 Astra 通过了 11 次，另一次因基础设施问题中止。GPT‑5.6 Sol 的尝试均未通过。

测试在离线环境中进行，模型的部署安全防护已关闭，靶场也没有安全团队实时响应。AISI 披露，一处配置错误使模型在起点能访问的内部系统多于预期，下一版将分别测试从外部起步和已经取得初始访问的情况。

🔗 [AISI 官方评测说明](https://www.aisi.gov.uk/blog/gpt-6-astra-and-gpt-6-2-astra-solve-zero-energy-our-hardest-cyber-range-to-date) · [英国国家网络安全中心解读](https://www.ncsc.gov.uk/blogs/major-step-change-in-ais-offensive-cyber-capability-demands-response)

### Ai2 发布开放权重网页智能体 MolmoWeb 2

**12月03日 08:09 补充。** 美国艾伦人工智能研究所（Ai2）在 12 月 2 日发布 MolmoWeb 2，提供三种尺寸的权重，以及训练数据、代码和评测工具。模型通过查看网页画面操作浏览器，训练覆盖需要在多个网站之间收集和核对信息的任务。

据 Ai2 的评测，27B 版本加入强化学习后，在 Online-Mind2Web 的任务成功率从 64.8% 升至 75.3%，在长流程基准 Odysseys 上完整通过的任务比例从 37.8% 升至 46.0%。这些数字受测试网站和评分方式影响。

🔗 [Ai2 发布原文](https://huggingface.co/blog/allenai/molmoweb2) · [Ai2 技术报告](https://allenai.org/papers/molmoweb2)

---

## 行业动态

### 进展：OpenAI 与 AWS 扩大企业安全和部署合作

两家公司在 re:Invent 公布合作进展，官方公告标注美国当地 12 月 1 日。继[11 月推出 GPT‑6 Cyber](/posts/ai-hot-2026-11-06/)后，符合条件的 AWS 客户已可通过 Bedrock 使用相关安全模型。OpenAI 还将为符合条件的关键服务行业客户提供总计最多 2,500 万美元的 AWS 额度。双方将组建联合工程团队，在客户自己的 AWS 环境中协助上线 AI 应用。

🔗 [OpenAI 官方公告](https://openai.com/index/openai-aws-reinvent-2026/) · [亚马逊官方公告](https://www.aboutamazon.com/news/aws/aws-openai-partnership-enterprise-ai)

### 进展：Character.AI 资产出售听证改至 12 月 7 日和 8 日

继[美国多地总检察长反对随平台出售私密聊天记录](/posts/ai-hot-2026-11-26/)后，美国破产法院在当地时间 11 月 30 日批准 Smirks and Pangs Acquisition LLC 作为相关资产的基准竞标方。其报价含 1,000 万美元现金及承接约定负债。另据法院案卷，出售听证已改至美东时间 12 月 7 日和 8 日。原定 12 月 1 日的拍卖是否举行、由谁赢得，截至本次取材仍无公开确认。

🔗 [法院基准竞标命令](https://cases.stretto.com/public/x936/14939/PLEADINGS/1493911302680000000086.pdf) · [债务人报价文件](https://cases.stretto.com/public/x936/14939/PLEADINGS/1493911152680000000001.pdf) · [法院听证改期通知](https://cases.stretto.com/public/x936/14939/PLEADINGS/1493911302680000000138.pdf) · [TechCrunch 跟进报道](https://techcrunch.com/2026/12/01/once-worth-over-1b-bankrupt-character-ai-is-poised-to-sell-user-data-for-10m-to-an-anonymous-bidder/)

### 补充：Browser Use 公开多智能体协作的生产实践

**12月03日 14:11 补充，原文发表于 11 月 27 日。** Browser Use 工程师 Sarath Suresh 介绍，团队通过一个聊天线程协调约 30 个智能体。据他统计，文章发布前 30 天，团队合并的 1,250 项变更中，有 1,014 项（约 81%）由智能体完成。

按该团队描述，每项变更都会经过代码复核和预发布测试。协调者负责正式发布，监控智能体可以回滚，高风险变更仍需人工批准。

🔗 [Browser Use 工程复盘原文](https://browser-use.com/posts/software-factory-part-1)

### OpenRouter 公布付费文本模型的挂牌价分布

**12月02日 14:14 补充。** OpenRouter 统计了截至 11 月 16 日平台目录中的 354 款付费文本模型。每百万输入、输出 token 的挂牌价中位数分别为 0.41 美元和 1.93 美元。按 11 月 9 日至 15 日每天用量前 50 款模型的 token 量加权后，两个中位数分别为 0.09 美元和 0.50 美元。统计采用 OpenRouter 的挂牌价，实际账单还取决于供应商、服务档位、缓存和推理用量。

🔗 [OpenRouter 价格统计与测试方法](https://openrouter.ai/blog/insights/how-much-does-an-ai-token-cost/)

---

*AI 热点日报 · 作者 ZestJT*
