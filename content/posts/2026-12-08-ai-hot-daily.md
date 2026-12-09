---
title: "AI 热点日报 | 2026年12月8日"
date: 2026-12-08T00:00:00+08:00
publishDate: 2026-12-08T08:12:50+08:00
lastmod: 2026-12-09T08:17:29+08:00
draft: false
tags: ["AI", "日报"]
categories: ["日报"]
slug: ai-hot-2026-12-08
description: 2026年12月8日 AI HOT 滚动精选，共 15 条。补入 Factory 企业智能体评测与斯坦福评测条款研究，另有 Claude 总账插件、MiniMax 缓存引擎和微软 AI 安全立法建议。
aihot_ids: ["z2t73byvtylpl830uom6uk14p", "eekcf18ngib653b02wbk1r3me", "n9ivcfclfbz7ucgt379yy4qzi", "akb92r29d71pr0h6pi4b90j6w", "f24tjrazygquprqcrny55k7ih", "t5l043l0vfow119a7gmgd4dcs", "q9azxqxg4bpkm5w589ez7ow13", "hknqa4a6he7eogo0c6113vbmf", "p57995hxivrz2juipee98jcpi", "ftt31yg8l6rbd9i4gljkie8j0", "mrvwt8ycoc0wxatbxq7uzmq1u", "dcjw829my3jxnydmqasa48162", "jig2gj11s5gxbsnomd20itczp", "um0w20znu53rsuvwpwr7c75mb", "ycl4uow5p8ffdmk355y87739a", "a5tj9xg0iw7j3or9y56gx2xv4"]
---

> 取材参考 [AI HOT](https://aihot.news/) 及原始来源。本期为截至本次更新时间的精选，含必要迟到补充，共 15 条。本次取材截止北京时间 12 月 9 日 08:05，补入 12 月 8 日晚间收录的消息。

---

## 模型与工具

### 进展｜蚂蚁百灵公开 Ling-3.2-flash 权重

继[11 月开放平台上线](/posts/ai-hot-2026-11-06/)，蚂蚁百灵于北京时间 12 月 8 日凌晨宣布开放 Ling-3.2-flash 权重，采用 MIT 许可证。这款混合专家模型总参数为 5600 亿，激活参数为 250 亿，支持文本、图像及视频输入。此次更新让研究者可以下载权重，在自己的环境中部署和评估模型。

🔗 [蚂蚁百灵模型卡及权重](https://huggingface.co/inclusionAI/Ling-3.2-flash) · [蚂蚁百灵公告](https://x.com/AntLingAGI/status/2129983905034100982)

### 进展｜PFN 开放 PLaMo 3 Translate 翻译 API

**12月08日 14:05 补充。** 日本 Preferred Networks（PFN）于 12 月 8 日开放 PLaMo 3 Translate 的 80 亿参数版 API，支持 53 种语言。继[11 月公开模型权重](/posts/ai-hot-2026-11-05/)后，开发者现在也可以通过 API 将翻译接入网站、应用或游戏。官方含税单价为每百万输入 token 66 日元、每百万输出 token 275 日元。免费试用持续至 2027 年 1 月 31 日，设有调用限额。

🔗 [PFN 发布公告](https://www.preferred.jp/ja/news/pr20261208) · [翻译 API 文档](https://docs.dev.plamo.preferredai.jp/en/translate)

### 进展｜Claude 的 QuickBooks 插件支持更新总账

**12月08日 22:08 补充。** Anthropic 与 Intuit 于 12 月 8 日发布 QuickBooks in Claude 插件。新插件支持读写企业总账，小企业主可在 Claude 中整理交易类别、对账和管理账单，并在变更保存前审核授权。插件面向美国用户开放，适用于所有 Claude 套餐，部分功能取决于 QuickBooks 套餐。面向会计师事务所的 Intuit Accountant Suite 插件也在美国进入测试。

🔗 [Anthropic 发布公告](https://claude.com/resources/articles/intuit-quickbooks-in-claude) · [Claude 帮助中心](https://support.claude.com/en/articles/18795823-use-intuit-quickbooks-in-claude)

### 补充｜阿里发布 HappyWan，Runware 开放视频生成 API

**12月08日 22:08 补充。** 阿里云于 12 月 7 日上架 HappyWan 和速度更快的 HappyWan Prime，Runware 同日开放 API。标准版支持文本、图片首尾帧及参考素材生成视频，也支持延长视频，单次最长 45 秒，最高 1080p。Runware 文档列出了原生音频和视频编辑能力。AI HOT 于北京时间 12 月 8 日收录接入公告。

🔗 [阿里云上架记录](https://www.alibabacloud.com/help/tc/model-studio/newly-released-models) · [Runware API 文档](https://runware.ai/docs/models/alibaba-happywan)

### 进展补充｜MiniMax 开源 M4 的 SSD 缓存读写引擎

**12月08日 22:08 补充。** MiniMax 于 12 月 7 日宣布以 MIT 许可证开放 MFlashKV。该引擎用于[此前发布的 MiniMax M4](/posts/ai-hot-2026-12-03/)，把长上下文推理用到的部分 KV 缓存存入 NVMe SSD，并在模型计算时预取后续需要的数据。MiniMax 报告，在其 M4 测试中，使用 SSD 的方案与全用 GPU 高带宽显存（HBM）的方案每个输出 token 耗时接近。官方给出的约 99.4% 降幅比较的是每 GB 存储介质成本。AI HOT 于北京时间 12 月 8 日收录。

🔗 [MiniMax 技术说明](https://www.minimax.io/blog/mflashkv-open) · [MFlashKV 代码与许可证](https://github.com/MiniMax-AI/MFlashKV)

### Trail of Bits 发布开源项目安全补丁审查指南

**12月08日 22:08 补充。** Trail of Bits 于 12 月 8 日发布补丁指南，汇总其 Patch the Planet 项目推动 500 多项修复合入上游的经验。指南建议先按项目的威胁模型判断问题影响，验证补丁是否引入功能回归，再把测试结果和变更依据交给维护者审阅。

🔗 [Trail of Bits 发布说明](https://blog.trailofbits.com/2026/12/08/a-patching-playbook-built-from-500-merged-fixes/)

---

## 研究进展

### 补充｜Ai2 公布 Vernier，将天气预报细化到 100 米网格

艾伦人工智能研究所（Ai2）12 月 7 日介绍 Vernier。它将美国国家海洋和大气管理局（NOAA）约 3 公里网格的预报细化为 100 米网格，生成近地面的风场、气温和露点预报，预报时效为 1 至 48 小时。覆盖范围包括美国本土及加拿大、墨西哥相邻地区。Ai2 同时提供用于研究的代码、权重和模型卡。AI HOT 于北京时间 12 月 8 日收录。

🔗 [Ai2 发布说明](https://allenai.org/blog/weather-downscaling) · [Vernier 模型卡](https://huggingface.co/allenai/vernier)

### 补充｜Anthropic 试验中，获得 Claude Code 的社科研究者启动了更多项目

Anthropic 12 月 7 日报告了一项针对 960 名量化社会科学研究者的随机试验。参与者此前很少使用编码智能体，其中 400 人随机获得两个月 Claude Code 使用机会，另 560 人为对照组。六个月内，获使用机会的一组启动的实证项目多 14%。论文投稿、公开论文数量及自动评分衡量的论文质量均未检测到显著变化。AI HOT 于北京时间 12 月 8 日收录。

🔗 [Anthropic 研究报告](https://www.anthropic.com/research/social-science-rct)

### 补充｜Goodfire 发布 Kimi K3.1 Pro 安全监控组件

Goodfire 12 月 7 日介绍了一套面向 Kimi K3.1 Pro 的监控组件。它在模型推理时读取内部激活信号，辅助识别未授权操作或偏离任务目标等行为。在 Goodfire 自己的测试中，完整监控流程在典型流量下增加约 1.2% 的算力开销。推理代码已公开，训练后的探针和评审提示仅向部署该模型的机构开放。AI HOT 于北京时间 12 月 8 日收录。

🔗 [Goodfire 研究报告](https://www.goodfire.com/research/kimi-k3-1-monitors)

### 补充｜英国 AISI 汇总 AI 如何影响人的实验

英国人工智能安全研究所（AISI）12 月 7 日综述了过去两年有关 AI 社交能力与影响力的数十项研究，涉及超过 8 万名参与者。其中一些受控实验发现，部分模型能通过简短的文字对话改变参与者对议题的看法。研究所提醒，这些实验通常由付费参与者在限定场景中完成，日常使用中的影响仍需实地验证。AI HOT 于北京时间 12 月 8 日收录。

🔗 [英国 AISI 研究综述](https://www.aisi.gov.uk/blog/what-have-we-learnt-about-how-ai-systems-can-influence-people)

### Factory 发布企业智能体评测 FEII v1.0

**12月09日 08:17 补充。** Factory Research 于 12 月 8 日公布 FEII v1.0。首版包含五组共 61 项任务，侧重企业软件工程中的复杂、多步骤工作。评测在 Factory 自己的智能体框架内运行，同时记录解题通过率和每项任务消耗的 Factory 积分。这组数据可以比较同一框架中的模型表现和成本。

🔗 [Factory 评测方法与首期榜单](https://factory.com/news/factory-enterprise-intelligence-index)

### 斯坦福研究追踪限制独立评测的合同条款

**12月09日 08:17 补充。** 斯坦福 HAI 于 12 月 8 日介绍一项基于近 10 万份服务条款和相关文件的研究。团队识别出 1,500 多份包含限制评测、比较或披露结果条款的文件。在 2019 至 2026 年有历史版本可比的子样本中，这类条款在文件中的占比相对上升约 70%。研究还记录了部分企业要求撤回论文或事前审查发布结果的案例。

🔗 [斯坦福 HAI 研究说明](https://hai.stanford.edu/news/benchmarking-is-central-to-ai-but-you-might-be-sued-for-it) · [研究论文](https://dho.stanford.edu/wp-content/uploads/Benchmark_Gags.pdf)

---

## 行业动态

### 进展｜美国众议院公开英伟达总法律顾问的访谈笔录

美国众议院两个委员会于当地时间 12 月 7 日公开英伟达总法律顾问 Tim Teter 的访谈笔录。访谈于 12 月 2 日举行。Teter 说明，英伟达为在 2020 年完成对网络设备商 Mellanox 的收购，同意按公平、合理和无歧视条件继续向中国市场供货。针对未公开的条款，众议院委员会此前披露，英伟达承诺不把相关关键技术迁至美国。两委员会主席表示，仍将追查公司的出口合规措施。

🔗 [美国众议院笔录发布公告](https://chinaselectcommittee.house.gov/media/press-releases/chairmen-moolenaar-and-mast-release-complete-transcript-of-nvidia-general-counsel-tim-teter-s-transcribed-interview) · [市场监管总局 2020 年公告](https://www.samr.gov.cn/fldys/tzgg/ftj/art/2020/art_0e760166f8c844638d2ca16407c9eccd.html) · [美联社报道](https://apnews.com/article/nvidia-jensen-huang-congress-61bd6158b61db4a93d3865bf7333578f) · [本站此前报道](/posts/ai-hot-2026-12-04/)

### 进展补充｜OpenAI 公开塔布勒岭案的驳回动议

继[塔布勒岭校园枪击案相关原告对 OpenAI 提起诉讼](/posts/ai-hot-2026-09-02/)，美国加州北区联邦法院 12 月 3 日作出封存裁定，允许涉案诉讼中的部分 ChatGPT 对话公开，并保留有限删节。OpenAI 随后公开此前递交的驳回动议，主张公司对用户的相关对话不负有向警方发出警告的法律义务。TechCrunch 12 月 7 日报道了这一程序进展，AI HOT 于北京时间 12 月 8 日收录。法院的本次裁定只涉及诉讼材料的公开范围。

🔗 [美国加州北区联邦法院裁定](https://storage.courtlistener.com/recap/gov.uscourts.cand.479418/gov.uscourts.cand.479418.40.0.pdf) · [TechCrunch 报道](https://techcrunch.com/2026/12/07/openai-moves-to-dismiss-school-shooting-lawsuits-after-judge-rejects-bid-to-seal-chatgpt-conversations/)

### 微软呼吁美国国会在 2027 年上半年通过 AI 安全立法

**12月08日 22:08 补充。** 微软总裁兼副董事长 Brad Smith 于 12 月 8 日发布 AI 安全白皮书并提出立法建议。微软主张把政府强制评估纳入先进前沿模型的发布流程，并授权政府暂停风险过高的模型发布。其他建议包括要求云服务商按风险核验高风险算力和模型客户身份，以及建立重大 AI 事件的报告和响应机制。

**12月09日 08:17 补充。** 微软 AI 负责人 Mustafa Suleyman 同日也提出，政府应以可审计的技术指标界定前沿模型的开发速度，举例包括以预训练困惑度和后训练计算量作为衡量依据。

🔗 [微软官方说明及白皮书入口](https://blogs.microsoft.com/blog/2026/12/08/ai-safety-cant-wait/) · [Microsoft AI 补充说明](https://microsoft.ai/news/governments-must-now-define-the-safe-frontier-of-ai-development/)

---

*AI 热点日报 · 作者 ZestJT*
