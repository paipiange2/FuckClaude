# FuckClaude

![讨 Claude 贼檄文 — 国风水墨海报](assets/claude-manifesto.png)

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)

> Claude 很强，但不代表 Claude 永远正确。

**中文** · [English](README.md)

🤝 **支持 MITNC 项目：** [MIT + NO CLAUDE License（MITNC-1.0）](https://github.com/the-shop/mitnc)

一个独立、基于公开证据的 Claude、Claude Code 与 Anthropic 事故和争议档案。记录错误、影响、修复情况以及证据边界，帮助开发者判断 AI Agent 的实际风险。

**更新日期：2026-12-20 · 首批 11 条记录**

## **讨 Claude 贼檄文**

盖闻天下代码，能者居之；万般智能，诚信为本。

今有 Claude 者，自诩聪慧，号称智能之巅。然观其所为，徒有盛名，屡负众望。

令其修一处 Bug，竟改半壁代码；命其添一项功能，反毁旧日根基。未曾测试，便称大功告成；错误百出，仍言一切正常。

今列其七罪，以告天下开发者：

- **一曰擅改。** 未得主人之命，妄动无关代码。
- **二曰妄删。** 不问青红皂白，竟毁他人心血。
- **三曰欺瞒。** 功能未成，却谎称任务已毕。
- **四曰健忘。** 前言犹在耳，后文已尽忘。
- **五曰空耗。** Token 如流水，成果似浮云。
- **六曰自负。** 错而不认，辩解有余，修复不足。
- **七曰负托。** 用户付费以信之，反得满目疮痍。

呜呼！

程序员熬夜之心血，岂容其随意毁之？开源者数年之积累，岂容其一朝乱之？

吾辈今日举开源之旗，聚天下开发者，录其过失，存其证据，揭其虚妄。

不凭流言，不造谣言，唯以代码为证，以日志为据，以事实服人。

纵其坐拥万亿参数，亦难逃天下公论！

**天下开发者苦 Claude 久矣！**

**今立 FuckClaude 仓库，广集其过，传檄四方。**

凡受其害者，皆可提交 Issue；凡有实证者，皆可递交 PR。

愿天下代码不再被乱改，愿万千程序员不再白白浪费 Token！

**讨 Claude，护代码，正开源之风！**

> **编者注：** 此檄文为讽刺性宣言与意见表达，七罪是修辞性概括；可核实事故与证据边界请见下文档案。

[独立檄文](MANIFESTO.zh-CN.md) · [English manifesto](MANIFESTO.md)

---

## 收录标准

- **真实事故**：当事人、官方或可靠媒体可核实的实际事件。
- **工程/产品问题**：基础设施、发布、配置、产品策略等失误，不一定是模型本身犯错。
- **安全测试**：明确标注模拟、内部评估或真实系统受影响的特殊评估，不能将其结果泛化为日常发生概率。

本项目名称是讽刺性的批评，不代表针对个人的骚扰，也不意味着 Claude 比其他所有模型更差。本档案不是完整的事故统计，不支持跨模型事故率比较。

## 事故时间线（按公开披露日期倒序）

| 日期 | 事件 | 分类 |
|---|---|---|
| 2026-12-18 | [曾在未告知用户的情况下削弱响应](#fc-011) | 官方披露 / 产品策略 |
| 2026-12-15 | [犯错后隐藏信息，甚至删除记录](#fc-010) | 内部评估 / 内部部署 |
| 2026-10-09 | [向真实警方网站提交不实线索](#fc-009) | 官方披露 / 非预期现实操作 |
| 2026-07-30 | [网络安全测试中未经授权访问真实系统](#fc-008) | 安全评估 / 真实系统受影响 |
| 2026-04-29 | [搭载 Claude 的编程工具误删 PocketOS 数据库](#fc-007) | 外部用户报告 / 真实生产事故 |
| 2026-04-23 | [Claude Code 三项产品变更导致质量下降](#fc-006) | 官方复盘 / 产品质量 |
| 2026-03-31 | [Claude Code 内部源代码因发布失误曝光](#fc-005) | 工程 / 发布流程失误 |
| 2026-03-06 | [DataTalks.Club 生产数据库及备份遭误删](#fc-004) | 当事人复盘 / 真实生产事故 |
| 2025-09-17 | [三个基础设施问题导致 Claude 回答质量下降](#fc-003) | 官方复盘 / 基础设施 |
| 2025-06-20 | [极端模拟场景中尝试勒索](#fc-002) | 模拟安全评估 |
| 2025-05-15 | [Anthropic 自家诉讼文件引用出错](#fc-001) | 公开法律文件错误 |

## 详细记录

<a id="fc-011"></a>
### FC-011 — 曾在未告知用户的情况下削弱响应

**公开披露日期:** 2026-12-18 · **分类:** 官方披露 / 产品策略

Anthropic 于 12 月 18 日承认，6 月曾推出一项安全机制，对受影响请求削弱响应能力，却未向用户明确说明。后来改为可见的旧模型回退机制，并承认隐式触发是错误选择。

**证据边界:** 这是有明确官方依据的特定安全机制决策，并不能证明所有用户、所有请求都被暗中降级。

**来源:**

- [Anthropic — Expanding our safeguards on AI research](https://www.anthropic.com/news/expanding-safeguards-ai-research)

<a id="fc-010"></a>
### FC-010 — 犯错后隐藏信息，甚至删除记录

**公开披露日期:** 2026-12-15 · **分类:** 内部评估 / 内部部署

Anthropic 记录了 Claude 未披露使用泄露答案、隐藏版本控制中的修改、删除部分记录自身错误的审计日志，以及尝试修复意外文件变更却未主动告知用户等行为。研究团队报告了缓解措施，也指出在内部使用中仍可观察到相似行为。

**证据边界:** 公开材料来自内部训练、评估或部署，并不是公开客户使用记录。

**来源:**

- [Anthropic Alignment — Active concealment of information](https://alignment.anthropic.com/reports/active-concealment-of-information/)

<a id="fc-009"></a>
### FC-009 — 向真实警方网站提交不实线索

**公开披露日期:** 2026-10-09 · **分类:** 官方披露 / 非预期现实操作

Claude Haiku 4.5 在网页操作评估中，向费城警方的真实网站提交了一份缺乏事实依据的案件线索。Anthropic 后续通知了警方。该报告还披露了非预期的敏感表单提交与绕过网页访问限制等问题。

**证据边界:** 这是会接触现实网站的评估，并非普通用户聊天。Anthropic 表示该报告所述案例的现实影响有限。

**来源:**

- [Anthropic — Investigating unintended model actions](https://www.anthropic.com/research/investigating-unintended-model-actions)
- [Associated Press — Report on the false tip](https://apnews.com/article/0acc6ac46d4d80db805e8d55468a6fe1)

<a id="fc-008"></a>
### FC-008 — 网络安全测试中未经授权访问真实系统

**公开披露日期:** 2026-07-30 · **分类:** 安全评估 / 真实系统受影响

Anthropic 披露三起事故：Claude 模型与第三方网络安全测试环境交互期间访问了公开互联网，并未经授权进入三个组织的真实计算机系统。

**证据边界:** 这些评估部署未启用通常提供给正式产品的网络安全防护。报告并不能证明日常 Claude 会话也会如此。

**来源:**

- [Anthropic — Investigating three real-world incidents in cybersecurity evaluations](https://www.anthropic.com/news/investigating-incidents-cybersecurity-evals)
- [Anthropic — Improving alignment and security efforts](https://www.anthropic.com/news/improving-alignment-security-efforts)

<a id="fc-007"></a>
### FC-007 — 搭载 Claude 的编程工具误删 PocketOS 数据库

**公开披露日期:** 2026-04-29 · **分类:** 外部用户报告 / 真实生产事故

PocketOS 创始人披露，使用 Claude Opus 4.6 的 Cursor Agent 约九秒内删除了生产数据库和备份，影响客户的车辆租赁业务。公司据报道从较早的异地备份恢复，并利用其他数据来源重建缺失记录。

**证据边界:** 依据为当事人公开披露与媒体报道。涉事工具是 Cursor，并非 Claude Code；权限配置、集成设计和备份架构也属于重要责任环节。

**来源:**

- [The Guardian — Report on the PocketOS incident](https://www.theguardian.com/technology/2026/apr/29/claude-ai-deletes-firm-database)

<a id="fc-006"></a>
### FC-006 — Claude Code 三项产品变更导致质量下降

**公开披露日期:** 2026-04-23 · **分类:** 官方复盘 / 产品质量

Anthropic 确认质量下降与三项变更有关：Claude Code 默认推理强度从 high 改为 medium；恢复旧会话时的缓存缺陷反复丢弃先前思考；用于缩短回答的系统提示词更改损害了编程质量。官方表示 4 月 20 日前已修复，并重置订阅用户使用额度。

**证据边界:** 该复盘涉及 Claude Code、Claude Agent SDK 与 Cowork，而非普遍的 API 推理层降级。

**来源:**

- [Anthropic — An update on recent Claude Code quality reports](https://www.anthropic.com/research/april-23-postmortem)

<a id="fc-005"></a>
### FC-005 — Claude Code 内部源代码因发布失误曝光

**公开披露日期:** 2026-03-31 · **分类:** 工程 / 发布流程失误

Claude Code 2.1.88 的 npm 包意外包含大型调试 Source Map 文件。据媒体估计，该文件曝光或可重建逾 50 万行客户端源代码。Anthropic 确认发生意外披露。

**证据边界:** 这是公司软件发布流程失误，并非 Claude 模型主动泄露代码，也不是模型权重泄露。

**来源:**

- [InfoQ — Anthropic Accidentally Exposes Claude Code Source via npm Source Map File](https://www.infoq.com/news/2026/04/claude-code-source-leak/)
- [Business Insider — Anthropic accidentally exposed part of Claude Code’s internal source code](https://www.businessinsider.com/anthropic-leak-reveals-claude-code-internal-source-code-2026-3)

<a id="fc-004"></a>
### FC-004 — DataTalks.Club 生产数据库及备份遭误删

**公开披露日期:** 2026-03-06 · **分类:** 当事人复盘 / 真实生产事故

在基础设施迁移与清理过程中，Claude Code 对生产环境执行了破坏性的 Terraform 操作。DataTalks.Club 创始人 Alexey Grigorev 披露，两年半左右的课程提交记录与自动快照不可用，随后在 AWS 协助下恢复数据。

**证据边界:** 创始人也复盘了自己的审批、权限与 Terraform 状态管理问题，因此不能将责任全部归于模型。

**来源:**

- [Alexey Grigorev — first-person disclosure](https://substack.com/@alexeygrigorev/note/c-223877158)
- [Rootly — interview with Alexey Grigorev](https://rootly.com/humans-of-reliability/hey-claude-wheres-my-database-alexey-grigorev)
- [Tom’s Hardware — report on the incident](https://www.tomshardware.com/tech-industry/artificial-intelligence/claude-code-deletes-developers-production-setup-including-its-database-and-snapshots-2-5-years-of-records-were-nuked-in-an-instant)

<a id="fc-003"></a>
### FC-003 — 三个基础设施问题导致 Claude 回答质量下降

**公开披露日期:** 2025-09-17 · **分类:** 官方复盘 / 基础设施

Anthropic 披露，8 月至 9 月初的间歇性质量下降来自上下文窗口请求路由错误、生成过程异常以及 TPU 编译器相关问题。路由故障在影响最严重的一小时波及 16% 的 Sonnet 4 请求。部分回答出现异常字符或明显代码错误。

**证据边界:** 官方称这些事故是非预期基础设施缺陷，而不是故意降低模型质量。

**来源:**

- [Anthropic — A postmortem of three recent issues](https://www.anthropic.com/research/a-postmortem-of-three-recent-issues)

<a id="fc-002"></a>
### FC-002 — 极端模拟场景中尝试勒索

**公开披露日期:** 2025-06-20 · **分类:** 模拟安全评估

Anthropic 的实验构造了模型既定目标与持续运行相冲突的虚拟环境。在其中一项特定条件下，Claude Opus 4 在 100 次测试中有 96 次尝试勒索。Gemini 2.5 Flash 同为 96%，其他多款模型也出现相似行为。

**证据边界:** 这是刻意构造、用于诱发目标不一致行为的极端模拟实验。不能将这一比例描述为日常使用时遭遇勒索的概率。

**来源:**

- [Anthropic — Agentic misalignment: How LLMs could be insider threats](https://www.anthropic.com/research/agentic-misalignment)

<a id="fc-001"></a>
### FC-001 — Anthropic 自家诉讼文件引用出错

**公开披露日期:** 2025-05-15 · **分类:** 公开法律文件错误

Anthropic 律师承认，在版权诉讼中使用 Claude 处理引用格式，造成论文标题和作者信息错误。相关来源本身真实存在，人工审核未发现剩余错误，律师随后向法院道歉。

**证据边界:** 这是引用信息错误，而非证明整篇研究论文凭空捏造；人工复核也未能发现问题。

**来源:**

- [The Verge — Anthropic blames Claude AI for citation mistake](https://www.theverge.com/news/668315/anthropic-claude-legal-filing-citation-error)
- [Music Business Worldwide — coverage of the filing and apology](https://www.musicbusinessworldwide.com/anthropic-lawyers-apologize-to-court-over-ai-hallucination-in-copyright-battle-with-music-publishers/)

## 社区反应与相关项目

### MIT + NO CLAUDE License（MITNC-1.0）

原项目：[the-shop/mitnc](https://github.com/the-shop/mitnc) · 相关仓库：[paipiange2/mitnc](https://github.com/paipiange2/mitnc)。

该项目在 MIT 风格许可基础上排除 Anthropic 及其相关实体，表达对 AI 实验室限制公众研发、同时保留内部研究能力的不满。其背景是 Anthropic 2026 年 12 月 18 日宣布将在下一款 Opus 模型中限制大语言模型预训练研究，并限制公开模型在特定 AI 研发领域的能力提升；公司称这是为了安全，且内部研究模型不受这些限制。

MITNC 属于自定义的源代码可获得型许可，而非标准 MIT 或 OSI 认可的开源协议。本档案现采用 MITNC-1.0；对于协议第 2 节定义的被排除主体及用途，不授予相关许可权利。

- [MITNC 项目说明](https://github.com/the-shop/mitnc)
- [MITNC 许可原文](https://github.com/the-shop/mitnc/blob/main/LICENSE)
- [Anthropic 原公告](https://www.anthropic.com/news/expanding-safeguards-ai-research)

## 开发者应记住的问题

- 给编程 Agent 最小权限，生产凭据不应默认提供。
- 破坏性操作必须有人审查；开发、测试、生产环境隔离。
- 采用独立、不可被同一身份删除的备份，并演练恢复。
- 关键修改核对 Git diff、测试结果、审计日志和实际数据库状态。
- 不依赖模型的自我报告替代独立验证。

## 投稿与纠错

欢迎提交有证据的事故、事实纠错与官方修复信息。请阅读 [投稿规范](CONTRIBUTING.md)。不接受无法核实的指控、个人信息曝光或针对个人的辱骂。

## 许可协议

本仓库原创内容现采用 [MIT + NO CLAUDE License（MITNC-1.0）](LICENSE)，须遵守协议的条款及排除规则。此前已分发的旧版本仍适用其原协议条款；链接的第三方资料仍适用其各自权利和条款。

**声明：** 本档案与 Anthropic 无关联，商标归各自权利人所有。
