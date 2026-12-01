---
title: "AI 热点日报 | 2026年11月30日"
date: 2026-11-30T00:00:00+08:00
publishDate: 2026-11-30T22:11:23+08:00
lastmod: 2026-12-01T08:04:28+08:00
draft: false
tags: ["AI", "日报"]
categories: ["日报"]
slug: ai-hot-2026-11-30
description: 2026年11月30日 AI HOT 滚动精选，关注 Seed Audio 1.5、Recraft 的 ChatGPT 插件、Mistral 多模态检索、Siri AI 新闻合作和前沿 AI 立法建议。
aihot_ids: ["iofe1mxlvbgk8liiwyrcs5ew3", "ux2sidx0opsjrf2ww3hzr4xsj", "t3z2660xynyi9i8muqb28juns", "udpvvb1vrmslfa84tgx93t2ku", "v8ll2kxqcobo35vsfut7bu42i"]
---

> 取材参考 [AI HOT](https://aihot.news/) 及各条原始来源。本期为截至本次更新时间的精选，含必要迟到补充，共 5 条。本次取材截止北京时间 12 月 1 日 07:58，补齐 11 月 30 日晚间收录。

---

## 模型与产品

### 字节发布 Seed Audio 1.5，新增视频参考和分轨输出

字节跳动 Seed 团队于 11 月 30 日发布音频生成模型 Seed Audio 1.5。模型可结合文本、音频和视频参考，为画面生成对白、音效和配乐，也能将人声、音效和环境声拆成独立轨道，并按角色或声音类别细分。

单次音频生成上限由约 2 分钟增至 6 分钟。原先用于对白的时间戳控制扩展到了配乐、音效和环境声。团队称新版已在即梦网页版和剪映 PC 专业版上线，火山引擎 API 计划本周上线。

🔗 [字节 Seed 发布公告](https://seed.bytedance.com/zh/blog/introducing-seed-audio-1-5-audio-creation-for-professional-production) · [Seed Audio 1.5 官方项目页](https://seed.bytedance.com/zh/seedaudio1_5)

### Recraft 公布 ChatGPT 插件实测，可生成可下载的 SVG

Recraft 于 11 月 30 日发布使用指南，称团队当天用免费 ChatGPT 账号测试了六项请求，均返回了文件。连接 Recraft 账号后，可在对话里通过 `@Recraft` 调用插件。选用矢量模型时可以下载 SVG，也可以把已有位图转成矢量文件。调用消耗 Recraft 账户的额度。

指南也记录了去背景测试遇到的限制。团队直接上传图片时，插件未能读取附件，改用公开图片链接后完成了处理。

🔗 [Recraft 官方实测指南](https://www.recraft.ai/blog/how-to-use-recraft-in-chatgpt) · [Recraft 官方接入说明](https://www.recraft.ai/mcp)

### 补充：Mistral 开放多模态检索模型 Clipstral 权重

**12月01日 08:04 补充。** Mistral 于 11 月 30 日发布 12.4 亿参数的 Mistral Multimodal Embed（Clipstral）。它把图像、视频和多语种文本映射到同一个 1024 维向量空间，可用文字检索图像或视频。模型权重和推理代码采用 Apache 2.0 许可。

🔗 [Mistral 官方公告](https://mistral.ai/news/mistral-multimodal-embed/) · [官方模型卡](https://huggingface.co/mistralai/Mistral-Multimodal-Embed-1B)

### 补充：Apple 与多家新闻机构合作，为 Siri AI 扩充新闻来源

**12月01日 08:04 补充。** Apple 于 11 月 30 日宣布与美联社、BBC 等新闻机构建立商业合作，将部分历史和实时报道用于 Siri AI 的通用知识回答，并在回答中附上所引用来源的链接。Siri AI 仍处于测试阶段，设备和语言支持范围以 Apple 公告为准。

🔗 [Apple Newsroom 公告](https://www.apple.com/newsroom/2026/11/apple-partnerships-expand-access-to-news-content-in-siri-ai-responses/)

---

## 行业动态

### 进展：Dario Amodei 提出前沿 AI 立法原则

**12月01日 08:04 补充。** Anthropic 首席执行官 Dario Amodei 在 11 月 30 日公开的续篇中，继[此前提出给前沿 AI 发展设定节奏](/posts/ai-hot-2026-09-13/)后，列出了风险评估、政府测试和审计、引入具备内部访问权限的评估员、限制递归自我改进速度，以及按能力水平约束研发节奏五项立法原则。

Amodei 称，Anthropic 自愿将下一代模型的预训练从 11 月推迟到次年 1 月，至少延后六周，以加强模型权重安全和对齐。部分规模较小的研发工作仍在进行。

🔗 [Dario Amodei 原文](https://darioamodei.com/post/we-must-pace-the-frontier-part-2)

---
*AI 热点日报 · 作者 ZestJT · 数据来源 AI HOT（aihot.news）*
