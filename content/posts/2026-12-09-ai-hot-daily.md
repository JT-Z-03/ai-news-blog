---
title: "AI 热点日报 | 2026年12月9日"
date: 2026-12-09T00:00:00+08:00
publishDate: 2026-12-09T08:17:29+08:00
lastmod: 2026-12-09T08:17:29+08:00
draft: false
tags: ["AI", "日报"]
categories: ["日报"]
slug: ai-hot-2026-12-09
description: 2026年12月9日 AI HOT 滚动精选，共 12 条。Google 发布 Nano Banana 3，Claude Tag 在 Slack 正式开放，MiniMax 公布 Code 技术报告，加州提出两项 AI 安全法案。
aihot_ids: ["ird94foverpioc7i9ypcc8lop", "xcef4p7sb7sqy4xqf3hxuxyxz", "x2c9la3olv9mfjsshp8ikmy3u", "becob3repcs3oy2fbu4a1caay", "rvj7o9ggi6eqn1cbxxlncus8c", "t4ph7ttikklrnxeku0mdrsh6q", "jr4ype7v6x3qg57wzeire3x1l", "cwf72hyplnzxg3b1dkxjnt95m", "a1kcx3a3tk5qpwhhggqxzm6tq", "s8gkkfb024qfp3chqtkcgly37", "za17kiaftocbs0wl194xy35pd", "lnyv9zrzkr45ruc04y4c8043i", "na6pfpf0ggs7mvbuoe3x0hv4i", "mubutyih473hx06juaj7ii87n", "cthj7e8tq1iptqw0imktxrv1x", "exxx79ket9f3us35yfxxv8k6v"]
---

> 取材参考 [AI HOT](https://aihot.news/) 及原始来源。本期为截至本次更新时间的精选，含必要迟到补充，共 12 条。本次取材截止北京时间 12 月 9 日 08:05。

---

## 模型与工具

### 补充｜Google 发布 Nano Banana 3，加入分层与局部编辑

Google DeepMind 于 12 月 8 日发布 Nano Banana 3。模型支持针对图中特定物体或区域编辑，也能生成带透明背景的图像，并把可编辑元素分到不同图层。Google 随后开始向 Gemini 应用、搜索和 Flow 推送，Gemini API 的付费层已正式开放。AI HOT 于北京时间 12 月 9 日陆续收录。

🔗 [Google DeepMind 模型页](https://deepmind.google/models/nano-banana/nano-banana-3/) · [Gemini API 更新日志](https://aistudio.google.com/docs/changelog#12-08-2026) · [Google Flow 更新](https://blog.google/innovation-and-ai/models-and-research/google-labs/google-flow-nano-banana-3/) · [Google 搜索更新](https://blog.google/products-and-platforms/products/search/nano-banana-3-search/)

### 进展补充｜Meta 发布轻量模型 Muse Ember 1.1

继[11 月推出 Muse Ember](/posts/ai-hot-2026-11-10/)，Meta 于 12 月 8 日公布 1.1 版，通过 Muse Code 和 Meta Model API 提供。Meta 报告，在自家的智能体基准上，相比 1.0，每项任务的平均成本约减半。API 定价为每百万输入 token 0.07 美元、每百万输出 token 0.35 美元。AI HOT 于北京时间 12 月 9 日收录。

🔗 [Meta 研究公告](https://research.meta.ai/blog/muse-ember-1-1) · [Vercel AI Gateway 接入说明](https://vercel.com/changelog/muse-ember-1-1-now-available-on-ai-gateway-for-free)

### 进展补充｜Claude Tag 在 Slack 正式开放

继[6 月开放测试](/posts/ai-hot-2026-06-24/)，Anthropic 于 12 月 8 日宣布 Claude Tag 在 Slack 正式可用。Team 和 Enterprise 组织的所有者可以连接 Slack 工作区并设置预算。频道和群聊中的使用按量计费，频道可以设为仅在有人明确 @ Claude 时让其参与。AI HOT 于北京时间 12 月 9 日收录。

🔗 [Anthropic 发布公告](https://claude.com/resources/articles/claude-tag-generally-available-in-slack)

### 进展补充｜MiniMax 公开 Code 技术报告和横向评测

继[10 月为 MiniMax Code 桌面端加入 Mini App](/posts/ai-hot-2026-10-22/)，MiniMax 于 12 月 8 日公开 Code 技术报告。公司让八款智能体框架使用同一个 M4 模型检查点，完成涵盖软件工程、终端、浏览器和检索的 230 项任务。在这组厂商测试中，MiniMax Code 与 Claude Code 质量评分接近，前者每项任务用掉的 token 平均少约 57%。AI HOT 于北京时间 12 月 9 日收录官方公众号的介绍。

🔗 [MiniMax 技术报告](https://github.com/MiniMax-AI/minimax-code/blob/40d3c79bb192d0d87f79e0b8a05eac6c2dc69b64/docs/MiniMax_Code_Technical_Report.pdf) · [官方仓库发布记录](https://github.com/MiniMax-AI/minimax-code/pull/657)

### 补充｜Anthropic 开始测试基于 OAuth 的智能体授权草案

Anthropic 于 12 月 8 日介绍 Workload Authorization Grant（WAG）。这份由 Anthropic、Defakto、Okta、OpenAI 和 Ping Identity 工程师共同起草并提交至 IETF 的个人草案，拟让智能体使用独立且短时有效的凭证，只获得完成任务需要的权限，管理员可单独撤销。Claude Tag 的相关能力进入公测，Claude Managed Agents 仍在私测。AI HOT 于北京时间 12 月 9 日收录。

🔗 [Anthropic 公告](https://claude.com/resources/articles/workload-authorization-grant) · [IETF 草案](https://datatracker.ietf.org/doc/draft-carleton-workload-authz-grant/)

### 补充｜Anthropic 发布智能体框架与提示词审计命令

Anthropic 工程团队于 12 月 8 日发布两项审计命令，用于检查智能体框架及提示词。文章举例说明如何为最终产出设置明确的验收条件，限制无效重试，并减少重复审查。在作者注入八类流程问题的客服基准测试中，审计后的单个工单平均成本低约 23%，准确率提高约 0.8 个百分点。AI HOT 于北京时间 12 月 9 日收录。

🔗 [Anthropic 工程说明](https://claude.dev/blog/unhobbling-agent-harnesses/)

---

## 研究进展

### 进展补充｜World Labs 公开 Atlas 三维生成技术报告

继[11 月开放 Atlas](/posts/ai-hot-2026-11-13/)，World Labs 于 12 月 8 日公开技术报告。Atlas 使用一个 140 亿参数的自回归扩散模型，依据已有视角预测下一视角，用同一架构支持三维重建和新视角生成。报告称，模型训练时可处理 128 个 1280×720 视角的上下文，团队计划于 2027 年初开放代码和权重。AI HOT 于北京时间 12 月 9 日收录。

🔗 [World Labs 公告](https://worldlabs.ai/blog/atlas-paper) · [Atlas 技术报告](https://worldlabs.ai/papers/atlas.pdf)

### 补充｜研究者协同 Claude 在望远镜档案中找到矮行星候选体

Anthropic 于 12 月 8 日公布 11 月的一次搜索经过。多伦多大学博士生 Nolan Koblischke 借助 Claude Fable 5.2 编写搜索软件，在 TESS 望远镜的公开图像中筛出一个矮行星候选体。一个 MIT 团队也在 11 月独立找到同一目标。研究给出的直径估计为 700 至 900 公里，现阶段仍是候选发现。AI HOT 于北京时间 12 月 9 日收录。

🔗 [Anthropic 研究说明](https://www.anthropic.com/research/new-dwarf-planet-hidden-in-public-data) · [研究预印本](https://arxiv.org/abs/2611.18452)

### 进展补充｜英伟达公布 Amazon Ergo 的多卡推理测试

继[此前公布 Amazon Ergo](/posts/ai-hot-2026-12-02/)，英伟达于 12 月 8 日公布这款编码模型在 Vera Rubin 与 Blackwell 上的部署测试。使用 SGLang 运行编码工作负载时，Vera Rubin NVL72 在偏高的单用户生成速度设定下，单卡总吞吐最高达到 GB300 NVL72 的 10 倍。该吞吐口径同时计入新输入、缓存输入和输出 token。AI HOT 于北京时间 12 月 9 日收录。

🔗 [英伟达测试说明](https://developer.nvidia.com/blog/scale-coding-agents-with-amazon-ergo-on-nvidia-vera-rubin-and-nvidia-blackwell/)

### 进展补充｜Anthropic 公布代码审查规模扩大后的回退数据

在本站[此前报道的风险分级代码审查](/posts/ai-hot-2026-10-15/)基础上，Anthropic 于 12 月 8 日公布内部工程数据。6 月到 10 月，合并的 PR 数量增至原来的七倍以上，每千次合并的回退数由 4.9 降至 1.6。团队按变更风险分级，敏感路径继续保留人工审批，并跟踪事故、回退和回归。AI HOT 于北京时间 12 月 9 日收录。

🔗 [Anthropic 工程复盘](https://claude.dev/blog/our-prs-doubled-every-45-days/)

---

## 行业动态

### 进展补充｜加州提出两项前沿 AI 安全法案

加州司法部当地时间 12 月 7 日宣布支持 AB 1 和 SB 27。AB 1 拟在既有 SB 53 基础上增加独立评估与安全事故披露要求。SB 27 拟授权州紧急事务办公室在模型能力超出风险管理水平时调节新研发节奏。继[此前提出前沿 AI 立法原则](/posts/ai-hot-2026-11-30/)，Anthropic 首席执行官 Dario Amodei 于当地时间 12 月 8 日公开欢迎立法尝试，表示仍在评估两案。AI HOT 于北京时间 12 月 9 日收录其回应。

🔗 [加州司法部公告](https://oag.ca.gov/news/press-releases/attorney-general-bonta-sponsors-ai-bills-urgently-needed-respond-evolving-risks) · [SB 27 提案公告](https://sd13.senate.ca.gov/news/press-release/december-7-2026/senator-becker-introduces-first-its-kind-legislation-to-ensure) · [Amodei 回应报道](https://news.sulat.com/2026/12/09/amodei-california-ai-bills/)

### 补充｜OpenAI 公开协同披露案例，微软已发布 .NET Framework 更新

OpenAI 于当地时间 12 月 8 日介绍，Searchlight Cyber 的研究员借助 Codex 发现 Windows .NET Framework 安全问题，双方随后核查影响范围并向微软报告。微软已发布 CVE-2026-142748 的安全更新，适用版本见官方公告。AI HOT 于北京时间 12 月 9 日收录。

🔗 [OpenAI 披露说明](https://openai.com/index/vulnerability-response-with-ai/) · [微软安全更新公告](https://msrc.microsoft.com/update-guide/en-US/advisory/CVE-2026-142748)

---

*AI 热点日报 · 作者 ZestJT*
