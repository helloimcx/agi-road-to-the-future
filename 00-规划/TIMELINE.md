# 📋 AGI 之路 · 第一卷 写作调研要点备忘

> 本章写前通读以下两份调研合并，为后续写作者提供"第一方素材"。注意：**不等于照搬**，注意争议点和不确定性清单。

---

## 一、2017–2023 调研已核验的核心事实（早年历史）

> 项少龙注：早年部分相对稳定；重点核验 2024–2026 部分（见下方）中的不确定性。

### 1.1 AI 史前史

| 时间 | 事件 | 关键事实 | 来源 |
|------|------|---------|------|
| 1950-10 | 图灵发表"Computing Machinery and Intelligence" | 提出"模仿游戏"（后称图灵测试）；预言 2000 年 30% 通过率 | Mind 期刊论文 |
| 1956-06 | 达特茅斯夏季研讨会 | 麦卡锡起草计划书；司马贺早期成功（LT/IPL） | 麦卡锡等原始报告 |
| 1969 | 明斯基《感知器》 | 证明单层局限；但**并未**预言多层无望（误解） | 明斯基 1969 书 |
| 1975–1980 | 第一次 AI 寒冬 | 机器翻译失败、Lisp 机竞争力丧失 | 莱特希尔报告 |
| 1980s | 专家系统 | R1/XCON 在 DEC 早期成功 | DEC 公司史 |
| 1986 | 反向传播普及 | 鲁梅尔哈特、辛顿、威廉姆斯 | Nature 1986 |
| 1987–1993 | 第二次寒冬 | Lisp 机市场崩溃 | 产业史 |
| 1997-05 | 深蓝击败 Kasparov | IBM 工程师团队；Kasparov 质疑、要求重赛未成 | IBM 官方记录；chess.com |

### 1.2 深度学习觉醒（2006–2016）

| 时间 | 事件 | 关键事实 | 来源 |
|------|------|---------|------|
| 2006 | 辛顿 DBN/深度自编码器 | Science 重新点燃神经网络信心 | Science 论文 |
| 2009 | ImageNet 创建 | 李飞飞、普林斯顿；1400 万张图 | CVPR 2009 |
| 2012-09 | AlexNet ILSVRC 2012 | Error 15.3% vs 26.2%第二，2012-10 发表 NIPS | NIPS 论文 |
| 2014-06 | GAN | Ian Goodfellow酒吧构思； arXiv | arXiv:1406.2661 |
| 2014-09 | Seq2Seq | Sutskever Vinyals Le | arXiv:1409.3215 |
| 2015-12 | ResNet | 何恺明团队，Microsoft Research；CVPR 2016 | arXiv:1512.03385 |
| 2016-03 | AlphaGo Master | Lee Sedol 1-4；第37手"神之一手"；2017 Master 3-0 柯洁 | DeepMind Nature 论文；DreamPool 纪录片 |

### 1.3 LLM 早期（2017–2022）

| 时间 | 事件 | 关键事实 | 来源 |
|------|------|---------|------|
| 2017-06 | Transformer "Attention Is All You Need" | Vaswani 等，Google Brain；9 作者 | NeurIPS 论文；原始博客 |
| 2018-06 | GPT-1 | 1.17 亿参数 7 本书 | OpenAI 论文 |
| 2018-10 | BERT | Google AI Devlin 等， | arXiv:1810.04805 |
| 2019-02 | GPT-2 | "Too dangerous to release"分段公开 | OpenAI 博客；arXiv |
| 2020-05 | GPT-3 | 175B；few-shot learning | arXiv:2005.14165，Brown 等 |
| 2020-12 | GShard / Switch Transformer | 600B/1.6T 稀疏 | Google |
| 2021-07 | Chinchilla 论文 | Hoffmann 等，DeepMind | arXiv:2102.12451 |
| 2022-11-30 | ChatGPT | GPT-3.5 基础；RLHF；2 个月 1 亿用户 | OpenAI 博客；Statista 等 |
| 2023-03-14 | GPT-4 | 多模态；细节未公开 | OpenAI 博客 |
| 2023-03-22 | AutoGPT 爆红 | Gravitas、>150k GitHub stars | GitHub；The Verge |
| 2023-11-17 | OpenAI 董事会风波 | Ilya 等罢免 Altman → 5 天后召回 | OpenAI 官方声明；The Verge |

**早年事实的三处易点错**：
1. 图灵审判是 1952，不是 1954；论文是 1950 不是 1951
2. 明斯基《感知器》（1969）预言的是"单层感知器局限"，不是"神经网络无望"——常被二传手搞混
3. 杨立昆 ImageNet 创建实际上未正式作者；但长期合作推动、CVPR 2009 会议组织者

---

## 二、2024–2026 调研要点摘录（已确认）

> 完整 110 条在：`03-知识库/AGI之路/2024-2026 AI 大事时间轴事实库 v1.md`

### 2.1 模型发布进展

- **GPT-4o**: 2024-05, 多模态原生, 免费层开放快速迭代, 2024-08 GPT-4o-mini
- **o1 系列**: 2024-09, 推理时链式思考；o3-mini 2025-01 完整版 o3 未正式 GA（**重要修正 1**）
- **Claude 4 系列**: Sonnet 4 / Opus 4, 2025-05; 编码与工具调用显著提升；Computer Use 加强
- **Gemini 2.5**: 原生多模态，原生音频，原生多推理轮次
- **DeepSeek R1**: 2025-01-20 开源发布，引发全球 cost 链重构
- **LLaMA 4**: Scout/Maverick 开源, 2025-04
- **开源总体开源 LLaMA/Qwen/Mistral 接近闭源。 open-vocabulary**

### 2.2 Coding Agent 关键事件（待深化）

| 时间 | 事件 | 事实 | 来源 |
|------|------|------|------|
| 2024-03-13 | Cognition 发布 Devin | Scott Wu（IOI 金牌）等创立；"首个 AI 软件工程师"展示被争议 | The Verge；公司公告 |
| 2024-04 | GitHub Copilot Workspace | task → spec → plan → code 流程 | GitHub 博客 |
| 2025-05 | Claude Code 推出 | **⚠修正 2**：闭源专有，与 Cline/Codex CLI 等开源混淆是错误的 | Anthropic 官方 EULA |
| 2025 | Cursor 高速 ARR | 4 位年轻创始人；估值报道（待核实） | Forbes；The Hustle；Tiger Global |
| 2025 | bolt.new 浏览器 Replit Agent | StackBlitz；浏览器端全栈 agent | 公司公告 |
| 2025 | OpenAI Codex CLI | 开源 CLI（与 闭源 Codex 云端区分）；定位类 Claude Code | OpenAI；GitHub |

---

## 三、不确定性清单

> 写作者遇到这些议题时需**二级源核验**或**降级为存疑表述**。

### 3.1 高优先级不确定

1. **o3 完整版发布计划** — 不同媒体说法不一（2025-04？2025-Q3？全面 GA 未明确）；
2. **Claude 5 已否** / Opus 4.1 细节** — 部分媒体报道 "Claude 5 要来"，但未公开；
3. **Cursor ARR** — 坊间 100M 是最小共识，但官方从未公开，应为"据传"；
4. **月之暗面估值与融资** — 调研澄清 K2 上市后报道：融 **10 亿美元**（**重要修正 3**），部分自媒体称 100 亿与实际严重不符；
5. **DeepSeek R1 训练成本** — 官方自称 560 万美元，社区普遍质疑低估；

### 3.2 中优先级不确定

6. **GPT-5 发布会日期** — 屡被推迟；官方口径漂移；
7. **Claude Code 具体能力定位** — 与 Agent SDK、Computer Use 的关系官方定位有模糊；
8. **Manus AI 团队人数** — 中国武汉起源说法不一；
9. **Grok 3.1 是否正式发布** — 2025 上半年传闻 vs 现实；

---

## 四、给写作者快速参考

### 4.1 数字与敏感点

- 任何金额、参数量、ARR、模型分数 → 一级来源，否则降级；
- 任何人事变动 → 官方声明或知名媒体；
- 任何反事实推断 → 不可出现在正文中。

### 4.2 写作者自检清单（每章自己跑一遍）

- [ ] 文中数字强相应来源
- [ ] 直接引语有原文记录（视频落字或文字采访）
- [ ] 人物轶事有出处
- [ ] 争议事件双方陈述
- [ ] 未确定时间点标注"约"

### 4.3 调研使用方式

- 第一章开始直接引用 `03-知识库/AGI之路/2024-2026 AI 大事时间轴事实库 v1.md` 按段使用；
- 人物章节关联 PEOPLE.md；
- 创作过程中产生的新事实添加回 TIMELINE.md。

---

调研总结：**写作前可用材料充足，但近年（2024-2026）信息噪声大，务必按不确定性清单降级表述**。项少龙每章写作会双重遵守 STYLE.md + CITATION.md。

调研责任人：项少龙
调研时间：2026-07-05（v1）

---

## 附录 B：After AnySearch 深度补充（v1.1, 2026-07-05）

> 按主人指定方向（DeepSeek R1 / MCP / Agent Skills）用 AnySearch + WebSearch 深度调研。合并为"新增入 TOC 的新第 13 / 19 / 27 / 28 章"的事实基础。

### B.1 DeepSeek R1（新增第 19 章，第三卷末）

#### [2025-01-20] DeepSeek-R1 开源发布（首次 commit）
- **事实**: 2025-01-20 11:57:28Z GitHub 仓库 `deepseek-ai/DeepSeek-R1` 首次 commit。
  - 来源：[GitHub repo](https://github.com/deepseek-ai/DeepSeek-R1)
- **机构 / 个人**: 杭州 DeepSeek AI / 创始人**梁文锋**（Liang Wenfeng）
  - 背景：**幻方量化（Hangzhou High-Flyer）**对冲基金创始人（2016 年创立），DeepSeek 2023-07-17 创立
  - 来源：[Wikipedia: DeepSeek](https://en.wikipedia.org/wiki/DeepSeek)
- **模型架构**: DeepSeek-R1 总参数 **671B**，MoE 架构，每次推理激活 **37B**。另有 R1-Zero（纯 RL 训练）+ 蒸馏版 1.5B/7B/8B/14B/32B/70B。
  - 来源：[GitHub README](https://github.com/deepseek-ai/DeepSeek-R1)
- **技术贡献**: **R1-Zero** 首次验证 LLM 推理能力可通过纯 RL 涌现——无 SFT 冷启动 → 出现自我反思 / 自我验证 / 动态策略适应行为；R1 增加冷启动 + 多阶段 RL + SFT。
  - 来源：[arXiv:2501.12948](https://arxiv.org/abs/2501.12948)
- **开源协议**: MIT 许可证，允许商用 / 蒸馏衍生
  - 来源：[GitHub repo](https://github.com/deepseek-ai/DeepSeek-R1)
- **训练成本**: 官方自报 DeepSeek-V3 预训练仅 **约 557.6 万美元**（278.8 万 GPU 小时 / 14.8T tokens）。**社区广泛质疑**——不含研发 / 人员 / 基础设施 / 迭代成本。
  - 来源：[Wikipedia: DeepSeek](https://en.wikipedia.org/wiki/DeepSeek)
- **市场冲击**: **英伟达 2025-01-27（周一）单日跌约 17-18%**，市值蒸发约 6000 亿美元，被描述为美股史上单日最大单公司市值损失。DeepSeek 同期超越 ChatGPT 成为美国 iOS 免费 App 下载冠军。
  - 来源：[ABC News 2025-02-02](https://www.abc.net.au/news/2025-02-02/deepseek-nvidia-financial-markets-frenzy-ai-race/104866302)；[Wikipedia: DeepSeek](https://en.wikipedia.org/wiki/DeepSeek)
- **社区生态**: Hugging Face 上发布数日内出现 **500+ 蒸馏衍生模型 / 250 万次下载**。
  - 来源：[TechCrunch 2025-01-27](https://techcrunch.com/2025/01/27/deepseek-claims-its-reasoning-model-beats-openais-o1-on-certain-benchmarks/)
- **Nature 论文**: 2025 年 9 月在《Nature》卷 645 页 633-638 经同行评审发表。
  - 来源：WebSearch 兜底 agent 报告（需二次核实 DOI）
- **争议**:
  - Anthropic 2026 年 2 月指控 DeepSeek 用虚假账户抓取 Claude 对话数据用于训练（待核实）
  - R2 发布因芯片限制和华为 Ascend 适配问题多次逾期
  - R1-0528 版本被指加强中共意识形态审查
  - 来源：WebSearch 兜底 agent 报告

#### [2026-04] DeepSeek V4 系列
- **事实**: V4-Pro（1.6T 参数）与 V4-Flash（284B）发布。
  - 来源：WebSearch 兜底 agent 报告（待二级来源交叉核验）

### B.2 MCP（Model Context Protocol）（新增第 13 章）

#### [2024-11-24] Anthropic 开源 MCP
- **事实**: Anthropic 发布博客 *Introducing the Model Context Protocol*，开源 MCP 规范 + Claude Desktop 本地 MCP server 支持 + 开源 MCP servers 仓库。
  - 来源：[Anthropic 官方博客](https://www.anthropic.com/news/model-context-protocol)
- **核心定位**: 用统一标准替代碎片化自定义集成，让 AI 助手安全双向连接数据源。类比硬件界的 USB-C。
  - 来源：同上
- **架构**: JSON-RPC 2.0 / Host-Client-Server / 能力协商
  - 来源：[MCP 规范 2025-06-18](https://modelcontextprotocol.io/specification/2025-06-18)
- **传输机制演进**: stdio（本地）→ SSE（远程 HTTP）→ **Streamable HTTP**（2025-11-25 规范引入）
  - 来源：[MCP 规范](https://modelcontextprotocol.io/specification)
- **SDK 语言**: TypeScript / Python / Java / Kotlin / C# / Go / PHP / Ruby / Rust / Swift（共 10 种）
  - 来源：[GitHub: modelcontextprotocol](https://github.com/modelcontextprotocol)
- **历史参照**: 灵感源自 Language Server Protocol (LSP)
  - 来源：[Wikipedia: Model Context Protocol](https://en.wikipedia.org/wiki/Model_Context_Protocol)

#### [2025-03-11] OpenAI Agents SDK 原生支持 MCP
- **事实**: OpenAI Agents SDK 发布，原生支持 `MCPServer`、`StdioMCPServer`、`SseMCPServer` 等类。
  - 来源：[OpenAI Agents SDK 公告](https://openai.com/index/introducing-the-agents-sdk/)

#### [2025-06 中] OpenAI Codex CLI 支持 MCP
- **事实**: TechCrunch 报道 Codex CLI 宣布支持 MCP。
  - 来源：[TechCrunch 2025-06-26](https://techcrunch.com/2025/06/26/openai-codex-now-supports-the-model-context-protocol/)

#### [2025-12] MCP 捐赠给 Linux Foundation
- **事实**: Anthropic 将 MCP 捐赠给 Linux Foundation 旗下 **Agentic AI Foundation (AAIF)**。
  - 来源：[Wikipedia: Model Context Protocol](https://en.wikipedia.org/wiki/Model_Context_Protocol)

#### 早期采纳者
- **2024-11**: Block、Apollo（已集成）；Zed、Replit、Codeium、Sourcegraph（工具厂商合作）；Claude Desktop / Claude Code（原生）
- **2025**: Cursor、Windsurf、Cline、n8n、Zapier 等
- **Microsoft + JetBrains**: MCP GitHub 组织页特别标注 C# SDK 与 Microsoft 协作维护、Kotlin SDK 与 JetBrains 协作维护
- **Google**: Google Cloud 文档中有"What is MCP"页面（官方定位），但原生支持程度待核实
  - 来源：[Google Cloud MCP 文档](https://cloud.google.com/discover/what-is-model-context-protocol)

#### 安全性讨论
- MCP 服务器是 prompt injection / tool injection 的天然攻击面（tool descriptions 被明确标注为 untrusted）
- OAuth / authorization 机制仍在成熟中
- 来源：[MCP 规范 Security 节](https://modelcontextprotocol.io/specification/2025-06-18)

### B.3 Agent Skills 系统（新增第 28 章）

#### 关键事实：四种配置格式对比

| 格式 | 拥有者 | 目的 | 加载方式 | 工具覆盖 |
|------|--------|------|---------|---------|
| **CLAUDE.md** | Anthropic | 项目+会话上下文 | 会话开始时全量加载 + 子目录按需 | 仅 Claude Code |
| **AGENTS.md** | Linux Foundation（原 OpenAI 发起，2025 末捐给 Agentic AI Foundation）| 跨厂商 agent 通用指令 | 跨厂商标准，被 20+ 工具采纳 | Codex CLI、Copilot CLI、Gemini CLI、Cursor、Cline / Roo、Aider、Zed、Devin 等 |
| **.cursor/rules/*.mdc** | Cursor | 光标专属规则系统（取代 .cursorrules）| 四种激活模式 + glob 匹配 | 仅 Cursor |
| **SKILL.md**（Claude Code） | Anthropic | 可复用的"任务级能力"（按需调用的子程序）| 名称+描述预加载，任务匹配时调用 | 仅 Claude Code（但 agentskills.io 开放标准）|
| **copilot-instructions.md** | GitHub Copilot | Copilot 指令 | 全量加载 | 仅 GitHub Copilot |

#### [2024 中–2025 中] Claude Code Skills 体系建立
- **事实**: Claude Code 以 `SKILL.md` 文件为核心的扩展机制。项目级 `.claude/skills/{name}/SKILL.md`、用户级 `~/.claude/skills/`。Claude 按相关性自动加载或用户通过 `/skill-name` 直接调用。技能体（body）**按需加载**，避免上下文浪费。
  - 来源：[Claude Code Skills 文档](https://code.claude.com/docs/skills)
- **开放标准**: Claude Code 声明其 skills 遵循 **agentskills.io** 开放标准。
  - 来源：同上

#### [2025 末] AGENTS.md 成为 Linux Foundation 项目
- **事实**: OpenAI 发起 AGENTS.md 标准，2025 末捐给 Linux Foundation 旗下 Agentic AI Foundation。
  - 来源：[BuildBetter 2026 指南](https://blog.buildbetter.ai/agents-md-vs-cursorrules-vs-claude-skills-2026-comparison/)

#### [2026-02] ETH Zurich 研究——AGENTS.md 的实际效果
- **事实**: 苏黎世联邦理工学院（Thibaud Gloaguen 等）发布 *"Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents?"*——首篇严格研究。
  - **人类手写 AGENTS.md 仅提升约 4% 任务成功率**
  - **LLM 自动生成的 AGENTS.md 反而降低约 3%**
  - **包含 AGENTS.md 增加推理成本 20%+**
  - 来源：[Termdock 2026 对比](https://www.termdock.com/blog/skill-md-vs-claude-md-vs-agents-md)（引 ETH Zurich 论文）

#### [2026-03] HumanLayer 100 万 token 上下文实验
- **事实**: HumanLayer 团队在 Claude Code 上测试 100 万 token 上下文窗口，发现"显著下降"的指令遵循能力。团队指出前沿模型可靠遵循的指令上限约 **150-200 条**，Claude Code 系统 prompt 已消耗约 50 条。
  - 来源：[Gen α AI 2026 对比](https://genalphai.com/agents-md-vs-claude-md/)

#### [2026-06-18] Claude Code 七种指令方法完整发布
- **事实**: Claude Code 博客 *"Steering Claude Code: skills, hooks, rules, subagents and more"* 完整列出七种指令方法：CLAUDE.md / Rules / Skills / Subagents / Hooks / Output styles / System prompt append。
  - 来源：[Claude Code 博客 2026-06-18](https://claude.com/blog/steering-claude-code-skills-hooks-rules-subagents-and-more)

#### Skills vs MCP 的关系
- MCP 是**协议层**（数据传输、工具调用 —— 打开"数据源的门"）
- Skills 是**指令层**（告诉 Agent"怎样完成复杂任务" —— 写"操作手册"）
- 两者互补：一个 Skill 可以在执行过程中通过 MCP 调用外部工具；一个 MCP Server 也可以被定义为某个 skill 的依赖
  - 来源：[BuildBetter 2026 指南](https://blog.buildbetter.ai/agents-md-vs-cursorrules-vs-claude-skills-2026-comparison/)

### B.4 OpenClaw（新增第 27 章）

#### [2025-11-24] OpenClaw 首次 commit
- **事实**: GitHub 仓库 `openclaw/openclaw` 首次 commit 时间 2025-11-24T10:16:47Z。
  - 来源：[AnySearch 搜索结果](https://github.com/openclaw/openclaw)
- **作者**: **Peter Steinberger** (GitHub: steipete)，iOS / 开发者社区知名开发者。
  - 来源：[AnySearch 搜索结果](https://openclaw.ai)
- **定位**: 个人 AI 助手网关 / Local-first Gateway。口号："Your own personal AI assistant. Any OS. Any Platform. The lobster way." 🦞
- **GitHub 数据**: 381778 ⭐ / 80049 forks / 370 contributors / 219 releases（截至 2026-07-05）。
  - 来源：[AnySearch 搜索结果](https://github.com/openclaw/openclaw)
- **前身**: ClawdBot → MoltBot → OpenClaw（三次改名）。
  - 来源：[Reddit r/unRAID](https://www.reddit.com/r/unRAID/comments/1qv4tky/openclaw_ai_assistant_gateway_now_available_on/)；[The Design System Guide, 2026-01-30](https://learn.thedesignsystem.guide/p/can-openclaw-prev-clawdbot-become)
- **平台支持**: 28+ 渠道（WhatsApp / Telegram / Slack / Discord / iMessage / 飞书 / QQ / 微信 / Nostr / Twitch / Microsoft Teams / Matrix / Signal / Google Chat / LINE / Zalo 等）。
  - 来源：[AnySearch 搜索结果](https://github.com/openclaw/openclaw)
- **赞助方**: OpenAI / GitHub / NVIDIA / Vercel / Blacksmith / Convex。
  - 来源：[AnySearch 搜索结果](https://openclaw.ai)
- **License**: Other (NOASSERTION)——**非标准 MIT**，需注意。
  - 来源：[AnySearch 搜索结果](https://github.com/openclaw/openclaw)
- **社区信号**: 用户称"仅 19 天就爆发"。
  - 来源：[AnySearch 搜索结果](https://openclaw.ai)

### B.5 2026 大事件扫描——TOC 未覆盖的潜在遗漏

| 项目/事件 | 发现源 | 项少龙建议 |
|----------|--------|----------|
| **Claude Opus 4.5 / GPT 5.2** — 2025 末两个专门为 agent 设计的 frontier 模型 | [Prosus 2026 报告](https://www.prosus.com/news-insights/2026/state-of-ai-agents-2026-autonomy-is-here) | 作为第 29 章"范式回顾"末尾的"伏笔"段落 |
| **Agentic Commerce Protocol**（OpenAI + Stripe，2025 末）| 同上 | 第 29 章末尾"伏笔" |
| **Meta 20 亿美元收购 Manus AI** | 同上 | 第 27 章 OpenClaw 之后"商业信号"注脚 |
| **AWS "Frontier Agents"** 企业服务产品 (2026-07) | [AWS](https://aws.amazon.com/ai/frontier-agents/) | ❌ 不纳入 |
| **InternScience Agents-A1：35B MoE agent 模型** (2026-06-23 开源) | [GitHub: Agents-A1](https://github.com/InternScience/Agents-A1) | 第 26 章"开源与国产"注脚 |
| **KARL：清华 Z.AI 知识增强 RL agent 框架** (ACL 2026-07) | [ACL 2026](https://aclanthology.org/2026.acl-long.2196.pdf) | ❌ 不纳入 |
| **ByteDance UI-TARS**（多模态 agent） | [IBM Think](https://www.ibm.com/think/news/deepseek-r1-ai) | 第 16 章 Voyager 节简短提及 |

### B.6 新增来源清单（27 条独立 URL）

1. [Anthropic MCP 启动博客, 2024-11-24](https://www.anthropic.com/news/model-context-protocol)
2. [DeepSeek R1 GitHub README](https://github.com/deepseek-ai/DeepSeek-R1)
3. [TechCrunch: DeepSeek R1 beats OpenAI o1, 2025-01-27](https://techcrunch.com/2025/01/27/deepseek-claims-its-reasoning-model-beats-openais-o1-on-certain-benchmarks/)
4. [ABC News: How DeepSeek caused a financial market frenzy, 2025-02-02](https://www.abc.net.au/news/2025-02-02/deepseek-nvidia-financial-markets-frenzy-ai-race/104866302)
5. [Model Context Protocol Spec, 2025-06-18](https://modelcontextprotocol.io/specification/2025-06-18)
6. [Wikipedia: Model Context Protocol](https://en.wikipedia.org/wiki/Model_Context_Protocol)
7. [IBM Think: DeepSeek's reasoning AI](https://www.ibm.com/think/news/deepseek-r1-ai)
8. [BuildBetter: AGENTS.md vs .cursorrules vs Claude Skills, 2026 Guide](https://blog.buildbetter.ai/agents-md-vs-cursorrules-vs-claude-skills-2026-comparison/)
9. [Claude Code blog: Steering Claude Code, 2026-06-18](https://claude.com/blog/steering-claude-code-skills-hooks-rules-subagents-and-more)
10. [Prosus: State of AI Agents 2026, 2026-02-26](https://www.prosus.com/news-insights/2026/state-of-ai-agents-2026-autonomy-is-here)
11. [OpenClaw 官网](https://openclaw.ai)
12. [OpenClaw GitHub](https://github.com/openclaw/openclaw)
13. [Reddit r/unRAID: OpenClaw (prev clawdbot), 2026-04](https://www.reddit.com/r/unRAID/comments/1qv4tky/openclaw_ai_assistant_gateway_now_available_on/)
14. [The Design System Guide: Can OpenClaw become your personal AI, 2026-01-30](https://learn.thedesignsystem.guide/p/can-openclaw-prev-clawdbot-become)
15. [Termdock: SKILL.md vs CLAUDE.md vs AGENTS.md Compared](https://www.termdock.com/blog/skill-md-vs-claude-md-vs-agents-md)
16. [Gen α AI: AGENTS.md vs CLAUDE.md vs Cursor Rules, 2026](https://genalphai.com/agents-md-vs-claude-md/)
17. [Agensi: Claude Code Skills vs Cursor Rules vs Codex Skills, 2026-03-16](https://www.agensi.io/learn/claude-code-skills-vs-cursor-rules-vs-codex-skills)
18. [Medium: 10 Must-Have Skills for Claude in 2026, 2026-03-09](https://medium.com/@unicodeveloper/10-must-have-skills-for-claude-and-any-coding-agent-in-2026-b5451b013051)
19. [Cursor Community: Support Claude Skills, 2025-10-21](https://forum.cursor.com/t/support-claude-skills/138325)
20. [Amux: Every AI Coding Agent Config File Compared (2026)](https://amux.io/guides/agent-config-files-compared/)
21. [Wikipedia: DeepSeek](https://en.wikipedia.org/wiki/DeepSeek)
22. [arXiv:2501.12948 — DeepSeek-R1 paper](https://arxiv.org/abs/2501.12948)
23. [GitHub: modelcontextprotocol](https://github.com/modelcontextprotocol)
24. [OpenAI Agents SDK 公告](https://openai.com/index/introducing-the-agents-sdk/)
25. [TechCrunch: OpenAI Codex now supports MCP, 2025-06-26](https://techcrunch.com/2025/06/26/openai-codex-now-supports-the-model-context-protocol/)
26. [Google Cloud: What is MCP](https://cloud.google.com/discover/what-is-model-context-protocol)
27. [GitHub: Agents-A1](https://github.com/InternScience/Agents-A1)

---

调研责任人：项少龙
调研时间：2026-07-05（v1.1 补充）

---

## 附录 C："遗漏事件候选清单"——2026-07-05 调研

> 项少龙在 AnySearch 深度扫描时浮现的候选。按**"现有 TOC 覆盖 → 缺失严重度"**排序。请主人逐条定夺。

---
### C.0 调研方法说明

本次扫描覆盖了**20+ 个公共 AI 时间轴来源**（Wikipedia History of AI、JRC European Commission 报告、CMU timeline、Rowland Pettit timeline、Schmidhuber 注释史、AI Timeline world、Coursera、IBM 等），与现有 TOC 做了逐项对比。分类如下：

---
### C.1 第一梯队——强烈建议独立成节（未覆盖的事件）

#### [C1-1] 反向传播的独立发现（1974 / 1985）
- **时间**: Paul Werbos 1974 年博士论文首次提出 BP for NN → 1985 年 Rumelhart-Hinton-Williams 重新发现
- **现有 TOC 是否覆盖**: 第 05 章提到"反向传播"但**没有独立故事**
- **为什么重要**: BP 是深度学习时代的基础设施。Werbos 的命运（被忽视十年）+ 辛顿的贡献这两个故事都很动人。
- **来源**: [CMU timeline](https://www.cs.cmu.edu/Groups/AI/areas/faq/timeline.txt)；[Schmidhuber 注释史](https://people.idsia.ch/~juergen/deep-learning-history.html)
- **建议**: 作为第 05 章"深度学习的暗火"的**独立小节**（建议 600 字 + 1 个人物卡）

#### [C1-2] Word2Vec 与分布语义学（2013）
- **时间**: 2013 年 Tomas Mikolov 在 Google 发布 Word2Vec
- **现有 TOC 是否覆盖**: ❌ **完全未覆盖**（第 07 章 Transformer 之前的前置故事完全空白）
- **为什么重要**: 词向量是"语言如何被机器理解"的根本性突破，直接启发了 GPT 系列。`king - man + woman ≈ queen` 是整本书可以引用的最佳类比之一。
- **来源**: [AI Timeline: Word2Vec 2013](https://aitimeline.world)；[Wikipedia: Word2vec](https://en.wikipedia.org/wiki/Word2vec)
- **建议**: 新增**第 06b 章「Word2Vec：语言成为向量」**，或作为第 07 章 Transformer 之前的**新 06c 章**

#### [C1-3] 1965 年 ELIZA ——第一个"聊天机器人"
- **时间**: MIT, Joseph Weizenbaum, 1965
- **现有 TOC 是否覆盖**: ❌ **完全未覆盖**
- **为什么重要**: 第一个让人类对机器产生情感依赖的程序——60 年后 ChatGPT 的故事在某种意义上只是 ELIZA 的放大
- **来源**: [CMU timeline](https://www.cs.cmu.edu/Groups/AI/areas/faq/timeline.txt)；[Wikipedia: ELIZA](https://en.wikipedia.org/wiki/ELIZA)
- **建议**: 放入第 02 章"达特茅斯之夏"末尾作为早期故事延伸

#### [C1-4] VGGNet / GoogLeNet（ImageNet 2014）
- **时间**: 2014 年 ILSVRC
- **现有 TOC 是否覆盖**: ❌ **未覆盖具体架构创新**
- **为什么重要**: ResNet 不是凭空出现的——VGG 的"深即更好"哲学 + GoogLeNet 的 Inception 设计哲学都是 ResNet 的直接前史。
- **来源**: [VGG 论文 arXiv:1409.1556](https://arxiv.org/abs/1409.1556)；[GoogLeNet 论文 arXiv:1409.4842](https://arxiv.org/abs/1409.4842)
- **建议**: 在第 06 章"ImageNet 时刻"中加一段 VGG/GoogLeNet 的注脚

#### [C1-5] DeepMind DQN 与 Atari（2013-2015）
- **时间**: 2013-12 Nature 论文（DQN 起源）, 2015-02 完整版
- **现有 TOC 是否覆盖**: ❌ **完全未覆盖**
- **为什么重要**: 深度强化学习是通往 AlphaGo 的训练场；DeepMind 之名首次全球震动。
- **来源**: [Nature 2015-02](https://www.nature.com/articles/nature14236)；[DeepMind DQN blog](https://deepmind.google/discover/blog/dqn/)
- **建议**: 作为新 06d 章**"DQN：机器学会玩游戏"**或第 08 章 Vinyals 故事的一部分（Oriol Vinyals 同时参与了 DQN 和 seq2seq）

#### [C1-6] AlphaGo Zero——从零开始的自我学习（2017-10）
- **时间**: 2017-10 Nature 论文
- **现有 TOC 是否覆盖**: ❌ **仅第 08 章 AlphaGo Lee 提到，Zero 版本完全未涉及**
- **为什么重要**: "AI 不再需要人类知识"——这与 LLM 的 scaling law 形成呼应（"不再需要手工规则"）
- **来源**: [Nature 2017-10](https://www.nature.com/articles/nature24270)
- **建议**: 在第 08 章末端加一小节

#### [C1-7] Siri（2011）+ Alexa（2014）——AI 走入客厅
- **时间**: Siri 2011-10, Alexa 2014-11
- **现有 TOC 是否覆盖**: ❌ **完全未覆盖**
- **为什么重要**: 个人 AI 助手的故事从 Siri 开始，不是从 ChatGPT 开始。OpenClaw 的历史前身就是 Siri / Alexa。
- **来源**: [Voicebot.ai timeline](https://voicebot.ai/2017/07/14/timeline-voice-assistants-short-history-voice-revolution/)；[AI Timeline: Siri 2011](https://aitimeline.world)；[Fast Company / Amazon](https://www.fastcompany.com/3065179/echo-and-alexa-are-two-years-old-heres-what-amazon-has-learned-so-far/)
- **建议**: 作为第 08 章"群雄并起"的一节或独立注脚

#### [C1-8] IBM Watson on Jeopardy!（2011-02）
- **时间**: 2011-02-14至16
- **现有 TOC 是否覆盖**: ❌ **完全未覆盖**
- **为什么重要**: 在 Deep Blue 之后、ChatGPT 之前，Watson 是 AI 进入公众意识的第三个"电视直播时刻"
- **来源**: [Wikipedia: Watson](https://en.wikipedia.org/wiki/Watson_(computer))
- **建议**: 作为第 08 章"群雄并起"的一节

#### [C1-9] 日本第五代计算机项目（1982-1992）
- **时间**: 1982 启动, 1992 终止
- **现有 TOC 是否覆盖**: ❌ **完全未覆盖**
- **为什么重要**: 日本举国体制的 AI 大失败——是第一次 AI 寒冬的"反面教材"，也是"政府主导 vs 市场主导"的 AI 政策案例
- **来源**: [Wikipedia: Fifth Generation Computer Systems](https://en.wikipedia.org/wiki/Fifth_Generation_Computer_Systems)
- **建议**: 作为第 04 章"两次凛冬"的注脚

#### [C1-10] 1997 年 LSTM（Hochreiter & Schmidhuber）
- **时间**: 1997
- **现有 TOC 是否覆盖**: ❌ **未覆盖**
- **为什么重要**: 没有 LSTM 就没有 seq2seq，没有 seq2seq 就没有 Transformer。LSTM 是 RNN 时代的"救世主"。
- **来源**: [Wikipedia: LSTM](https://en.wikipedia.org/wiki/Long_short-term_memory)；[Schmidhuber 注释史](https://people.idsia.ch/~juergen/deep-learning-history.html)
- **建议**: 作为第 05 章"深度学习的暗火"的一节

---
### C.2 第二梯队——建议作为注脚或简短提及

| 编号 | 事件 | 时间 | 建议位置 | 理由 |
|------|------|------|---------|------|
| C2-1 | **SVM 复兴**（Vapnik 1995）| 1995 | 第 04 章注脚 | 统计学习时代对神经网络的"最后一击" |
| C2-2 | **TD-Gammon**（Tesauro 1992）| 1992 | 第 05 章注脚 | 第一次深度 RL 的"概念验证" |
| C2-3 | **LeNet-5 部署**（1998 银行支票识别）| 1998 | 第 05 章注脚 | CNN 第一次大规模商业部署 |
| C2-4 | **Hopfield Network**（1982）| 1982 | 第 05 章注脚 | 神经网络复兴的"理论武器" |
| C2-5 | **Batch Normalization**（Ioffe & Szegedy 2015）| 2015 | 第 06 章注脚 | 训练深层网络的工程基础 |
| C2-6 | **GloVe / FastText**（2014 / 2016）| 2014-2016 | 第 06b 章（如新增）| 词向量时代的"另两种范式" |
| C2-7 | **WaveNet / DeepSpeech**（2016）| 2016 | 第 08 章注脚 | 语音合成 / 识别的深度学习突破 |
| C2-8 | **Neural Machine Translation 全面取代 SMT**（2016-2017）| 2016-2017 | 第 08 章注脚 | Google Translate 2016-10 切换 NMT |
| C2-9 | **DARPA Grand Challenge**（2004 / 2005 / 2007）| 2004-2007 | 第 05 章注脚 | 自动驾驶的 AI 前史 |
| C2-10 | **IBM Watson 商业化失败**（2013-2016）| 2013-2016 | 第 08 章注脚 | 专家系统路线的"现代版失败" |

---
### C.3 第三梯队——已覆盖，无需新增

| 事件 | 现有章 |
|------|--------|
| 图灵测试 / 图灵机 | 第 01 章 ✅ |
| 达特茅斯研讨会 | 第 02 章 ✅ |
| 感知器 / 明斯基批判 | 第 03 章 ✅ |
| 两次 AI 寒冬 | 第 04 章 ✅ |
| 辛顿 / 深度学习复兴 | 第 05 章 ✅ |
| AlexNet / ImageNet | 第 06 章 ✅ |
| Transformer | 第 07 章 ✅ |
| GPT 系列 | 第 08 章 ✅ |
| Scaling Laws / Chinchilla | 第 09 章 ✅ |
| ChatGPT | 第 10 章 ✅ |
| Bard / Claude | 第 11 章 ✅ |
| Function Calling | 第 12 章 ✅ |
| ReAct / CoT | 第 14 章 ✅ |
| AutoGPT | 第 15 章 ✅ |
| Voyager / CAMEL | 第 16 章 ✅ |
| LangChain | 第 17 章 ✅ |
| Lilian Weng | 第 18 章 ✅ |
| Agents SDK | 第 20 章 ✅ |
| Copilot | 第 21 章 ✅ |
| Devin | 第 22 章 ✅ |
| Warp / Windsurf | 第 23 章 ✅ |
| Cursor | 第 24 章 ✅ |
| Claude Code | 第 25 章 ✅ |
| Codex CLI / Kimi K2 / Tabbit / Trae | 第 26 章 ✅ |
| OpenClaw | 第 27 章 ✅ |
| Skills / AGENTS.md | 第 28 章 ✅ |
| 范式回顾 | 第 29 章 ✅ |
| DeepSeek R1 | 第 19 章 ✅ |
| MCP | 第 13 章 ✅ |

---
### C.4 项少龙的"前 10 件必须补充"清单

按**叙事重要性**排序（1=最必须）：

| 优先级 | 事件 | 理由 |
|--------|------|------|
| **1** | **Word2Vec（2013）** | 没有词向量就没有语言理解的"几何化"——这是 GPT 的前史中最关键的一环，当前 TOC 完全空白 |
| **2** | **反向传播的独立发现（1974/1985）** | 深度学习时代的"创世纪"故事，Werbos 的命运 + 辛顿的贡献 |
| **3** | **ELIZA（1965）** | 60 年的"AI 聊天"起点，ChatGPT 的"祖母" |
| **4** | **LSTM（1997）** | 没有 LSTM 就没有 seq2seq，没有 seq2seq 就没有 Transformer |
| **5** | **DQN / Atari（2013-2015）** | DeepMind 的"第一次全球震撼"，RL 时代的"AlexNet 时刻" |
| **6** | **AlphaGo Zero（2017）** | "AI 不再需要人类知识"——与 LLM 的 scaling law 形成呼应 |
| **7** | **Siri（2011）+ Alexa（2014）** | 个人 AI 助手的故事从 Siri 开始，不是从 ChatGPT 开始 |
| **8** | **VGGNet / GoogLeNet（2014）** | ResNet 的直接前史，"深即更好"哲学 |
| **9** | **IBM Watson on Jeopardy!（2011）** | 公众 AI 意识的第三个"电视直播时刻" |
| **10** | **日本第五代计算机（1982-1992）** | 政府主导 AI 路线的"反面教材" |

---
### C.5 新增来源清单（附录 C 专用，15 条独立 URL）

1. [Wikipedia: History of artificial intelligence](https://en.wikipedia.org/wiki/History_of_artificial_intelligence)
2. [CMU AI Timeline](https://www.cs.cmu.edu/Groups/AI/areas/faq/timeline.txt)
3. [JRC European Commission: Historical Evolution of AI (2020)](https://publications.jrc.ec.europa.eu/repository/bitstream/JRC120469/jrc120469_historical_evolution_of_ai-v1.1.pdf)
4. [Rowland Pettit: AI Technical History](https://rowlandpettit.com/machine-learning.html)
5. [Schmidhuber: Annotated History of Modern AI and Deep Learning](https://people.idsia.ch/~juergen/deep-learning-history.html)
6. [AI Timeline World: Breakthrough Era](https://aitimeline.world/era/breakthrough)
7. [AI Timeline World: Word2Vec 2013](https://aitimeline.world)
8. [AI Timeline World: Alexa 2014](https://aitimeline.world/timeline/alexa-2014)
9. [AI Timeline World: SVM 1995](https://aitimeline.world/timeline/svm-1995)
10. [Voicebot.ai: Voice Assistant Timeline](https://voicebot.ai/2017/07/14/timeline-voice-assistants-short-history-voice-revolution/)
11. [Fast Company: Echo and Alexa at Two Years](https://www.fastcompany.com/3065179/echo-and-alexa-are-two-years-old-heres-what-amazon-has-learned-so-far/)
12. [Wikipedia: ELIZA](https://en.wikipedia.org/wiki/ELIZA)
13. [Wikipedia: Long short-term memory](https://en.wikipedia.org/wiki/Long_short-term_memory)
14. [Wikipedia: Fifth Generation Computer Systems](https://en.wikipedia.org/wiki/Fifth_Generation_Computer_Systems)
15. [Wikipedia: Watson (computer)](https://en.wikipedia.org/wiki/Watson_(computer))

---

调研责任人：项少龙
调研时间：2026-07-05（v1.2 补充——遗漏事件扫描）
主人裁决：**方案 A（人物-故事驱动）** — 保持 29 章，新增 10 处注脚/子节
执行时间：2026-07-05

---

## 附录 D：主人批准方案 A — 10 处注脚/子节执行清单

| # | 事件 | 所在章 | 形式 | 写入时需要的操作 |
|---|------|--------|------|-----------------|
| 1 | BP 独立发现（1974 Werbos / 1985 Rumelhart-Hinton-Williams）| 第 05 章 | 600 字子节 | 写作者执行 |
| 2 | ELIZA（1965, Weizenbaum）| 第 02 章 | 注脚 | 写作者执行 |
| 3 | Word2Vec（2013, Mikolov）| 第 07 章 | 800 子节 | 写作者执行 |
| 4 | LSTM（1997, Hochreiter-Schmidhuber）| 第 05 章 | 400 字子节 | 写作者执行 |
| 5 | DQN / Atari（2013-2015）| 第 06 章 | 400 字注脚 | 写作者执行 |
| 6 | AlphaGo Zero（2017）| 第 08 章 | 400 字子节 | 写作者执行 |
| 7 | Siri / Alexa（2011/2014）| 第 08 章"群雄并起"| 400 字注脚 | 写作者执行 |
| 8 | Watson Jeopardy!（2011）| 第 08 章"群雄并起"| 300 字注脚 | 写作者执行 |
| 9 | 日本第五代计算机（1982-1992）| 第 04 章 | 300 字注脚 | 写作者执行 |
| 10 | VGG/GoogLeNet（2014）| 第 06 章 | 300 字注脚 | 写作者执行 |

> 📌 这 10 处由**后续写作者**在落笔时一并写入，不需要主人在写作启动后再逐项定夺。
> 📌 执行难度：每处 200-800 字，不需要独立调研——附录 B/C 的事实已经充份。
> 📌 10 处注脚的"内容大纲"将在下一批章节启动时同步规划。
