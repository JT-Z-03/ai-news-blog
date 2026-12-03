---
title: "AI 热点日报 | 2026年12月3日"
date: 2026-12-03T00:00:00+08:00
publishDate: 2026-12-03T08:09:20+08:00
lastmod: 2026-12-03T08:09:20+08:00
draft: false
tags: ["AI", "日报"]
categories: ["日报"]
slug: ai-hot-2026-12-03
description: 2026年12月3日 AI HOT 滚动精选，共 9 条。Google 推出 Gemini 4 实时语音与同传模型，Gemini 免费代办扩大覆盖，Anthropic 公布 Claude 用户幸福感研究。
aihot_ids: ["ubu8f35tq1clz0ejtx6su14jv", "rwk3pz40azp5tgk42sevckodh", "tld1hlnwle6eandegfrjdz0t3", "chrgc1dl45ystu00s2tfrddnj", "v1m0m6kqoatp2d26k1lba56kr", "uiz35dw3p5guvqfxg3ns5cppj", "qic7e801g4tes4ut069vhgixi", "kzwio2uuw40ylholgjqs6a2fx", "z74xxdlb3xi6iw7jylpqb5613"]
---

> 取材参考 [AI HOT](https://aihot.news/) 及各条原始来源。本期为截至本次更新时间的精选，含必要迟到补充，共 9 条。本次取材截止北京时间 12 月 3 日 08:03。

---

## 模型与产品

### Google 推出 Gemini 4 Live 与 Live Translate

Google 的公告标注美国当地 12 月 2 日。Gemini 4 Live 是面向实时语音对话的模型，可选择更高的推理档位。Google 称，在默认的最低推理档位，相比 Gemini 3.8 Live，新模型输出第一段音频的速度超过原来的三倍。

Gemini 4 Live Translate 面向语音同传，覆盖 70 多种语言。两款模型开始向 Google AI Studio 和 Live API 推出，翻译模型也开始进入 Google 翻译和 Google Meet。

🔗 [Google 官方公告](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/) · [Google DeepMind 模型卡](https://deepmind.google/models/model-cards/gemini-4-audio/)

### 进展：Gemini 免费代办扩至 184 个国家和地区

继 [11 月推出免费 Tasks 代办](/posts/ai-hot-2026-11-18/)后，Google Labs 负责人 Josh Woodward 于北京时间 12 月 3 日宣布，这项功能在 15 天内从 6 个国家和地区扩展至 184 个。

🔗 [Josh Woodward 公布扩区](https://x.com/joshwoodward/status/2128229982975689048) · [Google Tasks 帮助](https://support.google.com/gemini/answer/17094507?hl=en)

### 进展补充：智谱 GLM-5.4 上线 Mistral Cloud 欧洲节点

**12月03日 08:09 补充，Mistral 原文标注 12 月 2 日。** 继[智谱发布 GLM-5.4](/posts/ai-hot-2026-11-23/)后，Mistral 宣布已在欧洲区域节点提供该模型。通过其 API 可用图像输入、函数调用、上下文缓存和结构化输出，上下文窗口最长为 100 万 token。

🔗 [Mistral 官方上线公告](https://mistral.ai/news/glm-5-4/)

### 补充：SGLang 详解 MoE 专家分页的显存取舍

**12月03日 08:09 补充，原文发表于 12 月 2 日。** SGLang 团队公布 Paged Experts 的实现和单卡测试。这项功能已随 11 月初的 0.5.23 版提供。它把部分专家权重留在显存，其余放在主机内存，等推理实际选中时再加载到 GPU。计算仍在 GPU 完成。这样可以用同一张卡加载更大模型，也可以腾出显存给更长的上下文或更多并发请求。

代价是占用主机内存，并在缺少所需权重时经 PCIe 搬运数据。官方测试显示，在同一台 16 GB 显卡机器上，更长的上下文会挤占留给专家权重的显存，解码速度也随之下降。

🔗 [SGLang 官方技术说明](https://www.lmsys.org/blog/2026-12-02-paged-experts) · [SGLang 0.5.23 发布记录](https://github.com/sgl-project/sglang/releases/tag/v0.5.23)

### 补充：Mistral 为生成内容添加水印和来源签名

**12月03日 08:09 补充，原文发表于 12 月 2 日。** Mistral 在产品中加入两类来源标记。水印嵌入生成内容本身，支持的文件还会附上遵循 C2PA 标准的带签名元数据。Vibe 内置标记，API 和 Studio 用户可选择开启。Mistral 同时提供检测 API 和公开验证页。

官方说明，部分输出不适用标记，统计水印检测也有误判和漏判。一次检测只能说明是否找到了相应的来源信号。

🔗 [Mistral 官方公告](https://mistral.ai/news/content-authenticity/) · [Mistral 公开验证页](https://mistral.ai/verify/)

---

## 研究进展

### 补充：Anthropic 调查 Claude 用户的使用习惯和幸福感

**12月03日 08:09 补充，原文标注 12 月 2 日。** Anthropic 在 3 月调查 2,192 名 Claude 用户，并在 9 月回访其中 624 人。更有意识地选择何时、为何使用 AI 的受访者，在自我认知、人际关系、能力感和生活满意度上得分更高。Claude.ai 的使用时长和频次与这些指标关联较弱。

这是一项针对 Claude 用户的观察研究，没有纳入非用户对照组。研究结果描述样本中的相关性，因果方向有待进一步研究。

🔗 [Anthropic 研究原文](https://www.anthropic.com/research/wellbeing-ai-use)

### 卡内基梅隆团队详解聊天机器人风险提示扩展

卡内基梅隆大学研究团队于美东时间 12 月 2 日刊文介绍 Safety Nudges。扩展可在 ChatGPT 和 Claude 的对话页面标出疑似幻觉、过度自信、迎合用户等 14 类风险提示，并指向触发提示的句子。预印本已于 9 月公开。

在一项为期两周、共 45 人参加的现场研究中，44 人报告自己更能留意风险。启用提示一周后的调查没有发现参与者普遍增加核实行为。

🔗 [卡内基梅隆大学研究组原文](https://blog.ml.cmu.edu/2026/12/02/safety-nudges-supporting-user-judgment-in-the-age-of-ai-chatbots/) · [研究预印本](https://arxiv.org/abs/2609.26865)

### 补充：英国 AISI 评估可见推理文本的监控局限

**12月03日 08:09 补充，原文标注 12 月 2 日。** 英国 AI 安全研究所（AISI）汇总部署前评测，发现较新的模型无需输出推理文本，也能完成更难的部分任务。在其中一组数学试题中，GPT‑6 Astra 不写解题过程也能解决研究人员估计竞赛水平学生约需 40 分钟的题目，此前受测模型对应的估计最多约 6 分钟。

报告认为，单靠阅读推理文本能覆盖的行为范围可能缩小。数学任务难度来自粗略估计，不同模型的测试提示也有差异，结果适用于报告描述的实验条件。

🔗 [AISI 官方报告说明](https://www.aisi.gov.uk/blog/how-ai-systems-are-becoming-harder-to-monitor)

---

## 行业动态

### 补充：Perplexity 公布未遂云凭据窃取事件的防守复盘

**12月03日 08:09 补充，原文标注 12 月 2 日。** Perplexity 披露，一起发生在 10 月下旬至 11 月上旬的攻击试图取得云和 AI 服务凭据。公司称，应用日志监控发现异常并通知安全团队，出站访问校验和授权检查拦下了针对其平台的探测。

据 Perplexity 自述，攻击者未能访问其内部服务、私有客户数据或平台凭据。事后，公司进一步收紧了网络访问限制。

🔗 [Perplexity 官方复盘](https://www.perplexity.ai/en-GB/hub/blog/how-perplexity-defended-against-an-autonomous-ai-attacker)

---

*AI 热点日报 · 作者 ZestJT*
