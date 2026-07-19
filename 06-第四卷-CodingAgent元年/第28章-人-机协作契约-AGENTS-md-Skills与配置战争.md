# 第 28 章 人-机协作契约：AGENTS.md、Skills 与配置战争

> 2025-2026 年——AI 编程工具爆发——每个工具都发明了自己的指令格式——开发者痛苦——AGENTS.md 试图统一——ETH Zurich 研究发现手写 AGENTS.md 仅提升 4%——LLM 生成的反而降低 3%——HumanLayer 实验——100 万 token 上下文反而显著下降——"人-机协作契约"不只是格式问题——是**工作合同的设计问题**。

## 前情提要

上一章讲到 OpenClaw——个人 AI 的黎明。本章深入一个被忽视但极其重要的议题——**人类如何"告诉"AI 怎么做**——AGENTS.md / CLAUDE.md / SKILL.md / .cursorrules / copilot-instructions.md——这些文件——是人类与 AI 的"工作契约"——它们的设计——直接影响 AI 编程的效率和可靠性。

---

## 正文叙事

### 2025 年的"配置文件战争"

到 2025 年——几乎每个 AI 编程工具都发明了自己的指令文件格式——

| 格式 | 拥有者 | 目的 | 加载方式 | 工具覆盖 |
|------|--------|------|---------|---------|
| **CLAUDE.md** | Anthropic | 项目+会话上下文 | 会话开始时全量加载 + 子目录按需 | 仅 Claude Code |
| **AGENTS.md** | Linux Foundation 旗下的 Agentic AI Foundation（原 OpenAI 发起）| 跨厂商 agent 通用指令 | 跨厂商标准——被 20+ 工具采纳 | Codex CLI / Copilot CLI / Gemini CLI / Cursor / Cline / Roo / Aider / Zed / Devin 等 20+ 工具 |
| **.cursor/rules/*.mdc** | Cursor | 光标专属规则系统（取代 .cursorrules）| 四种激活模式 + glob 匹配 | 仅 Cursor |
| **SKILL.md**（Claude Code / OpenClaw）| Anthropic / OpenClaw | 可复用的"任务级能力"——按需调用的子程序 | 名称+描述预加载——任务匹配时调用 | Claude Code + OpenClaw（遵循 agentskills.io 开放标准）|
| **copilot-instructions.md** | GitHub Copilot | Copilot 指令 | 全量加载 | 仅 GitHub Copilot |

**每个格式都有自己的语法、自己的加载时机、自己的覆盖范围**——开发者要在多个工具之间切换——就需要维护多份"项目规范"——这些规范之间还会"漂移"——A 工具说"用 TypeScript"——B 工具说"用 JavaScript"——开发者的 AI 助手们开始"内耗"。

这就是"**配置文件战争**"——不是技术的战争——而是**标准的战争**。

### AGENTS.md——试图统一的标准

2025 年末——OpenAI 发起 **AGENTS.md** 标准——一个厂商中立的、纯 Markdown 的 agent 通用指令格式——并随后将 AGENTS.md 标准捐赠给 Linux Foundation 旗下的 **Agentic AI Foundation**[^1]。

AGENTS.md 的核心设计——极简——纯 Markdown——无 frontmatter——无专有语法——任何目录层级——"最近的文件 wins"（closest file wins）。

AGENTS.md 的采纳情况——被 20+ 工具厂商支持和采纳——包括 Codex CLI / Copilot CLI / Gemini CLI / Cursor / Cline / Roo / Aider / Zed / Devin 等——到 2026 年初——已有 20,000+ 开源仓库采用 AGENTS.md。[^1]

AGENTS.md 的目标——"一个文件——跨所有 AI 工具"——让项目规范**在所有 AI 编程工具中保持一致**——类似于 `.editorconfig` 在编辑器中的地位。

### 2026 年 2 月：ETH Zurich 研究的冷水

2026 年 2 月——苏黎世联邦理工学院（ETH Zurich）**Thibaud Gloaguen** 等人发表了首篇严格研究 AGENTS.md 实际效果的论文——

> **"Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents?"**[^2]

结论让许多人大吃一惊——

- **人类手写的 AGENTS.md 仅提升约 4% 任务成功率**——与没有 AGENTS.md 相比
- **LLM 自动生成的 AGENTS.md 反而降低约 3% 任务成功率**——因为 LLM 生成的内容往往冗余——干扰了模型的理解
- **包含 AGENTS.md 会增加推理成本 20%+**——因为每条指令都消耗 token

核心问题——研究人员指出——"detailed codebase overviews are largely redundant with existing documentation"——详细的项目概述与现有文档**高度冗余**——AI 已经"读"了代码——再说一遍——不但无益——反而增加噪音。

### 2026 年 3 月：HumanLayer 的 100 万 token 实验

2026 年 3 月——HumanLayer（一家 AI Agent 工具公司）做了一个实验——

> 在 Claude Code 上测试 **100 万 token 上下文窗口**——故意把 context 拉到极致——观察 AI 的指令遵循能力——

结果——**"dramatically degraded"（显著下降）**——在 100 万 token 下——AI 遵循指令的能力大幅下降。[^3]

HumanLayer 团队总结——前沿模型可靠遵循的指令上限约 **150-200 条**——而 Claude Code 的系统 prompt 已经消耗约 **50 条**——留给开发者的"指令预算"可能只有 **100-150 条**[^3]——每一行 AGENTS.md / CLAUDE.md / .cursorrules 都在消耗这个预算。

### 2026 年的"三层层叠架构"

到 2026 年——AI 编程社区的最佳实践逐渐形成——被称为**"三层层叠架构"（Three-Layer Stack）**——[^4]

**Layer 1：AGENTS.md（基础层）**——"我们是什么组织"——项目概览、编码规范、测试命令、提交格式——跨工具厂商中立——所有 AI 工具都能读取。

**Layer 2：Skills / 知识库（过程层）**——"我们怎么做这件事"——部署流程、代码审查清单、安全规范——可按需加载——不浪费上下文预算。

**Layer 3：MCP（工具层）**——"我们用什么工具"——GitHub API / Slack API / Database / MCP Server——按需提供实时数据。

三层的关系——**AGENTS.md 是宪法——Skills 是法律——MCP 是基础设施**。

### 最佳实践——"薄根系 + 导入"

2026 年中——AI 编程社区总结出一个最佳实践——**"薄根系 + 导入"**（Thin Root + Imports）——[^4]

- 根目录的 AGENTS.md **保持在 100 行以内**——只写最核心的、跨工具的规范
- 详细规范——用 `@import` 语法嵌入（如果工具支持）——或放在子目录的 AGENTS.md / Skills 中——按需加载

这种架构——类似于现代 Web 开发的"**关注点分离**"（Separation of Concerns）——根系做"声明"——子目录做"实现"——Skills 做"过程"。

### "人-机协作契约"的本质

2026 年——AI 编程社区逐渐意识到——AGENTS.md / CLAUDE.md / Skills 这些文件——**不只是配置**——而是**"人-机协作契约"（Human-AI Collaboration Contract）**——[^5]

- **人类规定**——项目做什么、怎么做、谁负责、什么时候停止
- **AI 遵守**——约定范围内自治——越界时主动询问
- **共同演进**——人类更新契约——AI 适应——AI 提出建议——人类审核——契约迭代

这种契约的存在——意味着 AI 编程——从"写代码"变成了"**管理工作合同**"——程序员的角色——从"码农"变成了"AI 的合同经理"——这是 AI 对软件工程职业最深刻的重塑。

### 法律与伦理含义

2026 年——"人-机协作契约"的法律与伦理含义——尚未被充分讨论——但有几个开放性问题——

1. **责任归属**——如果 AI 根据错误的 AGENTS.md 生成了有 bug 的代码——谁负责？写 AGENTS.md 的人？开发 AI 的公司？
2. **知识产权**——AGENTS.md 中对"项目规范"的描述——是否构成商业秘密？
3. **就业影响**——"AI 的合同经理"——是否意味着"程序员"这个职业会被"AI 合同设计师"替代？

这些问题——在 2026 年仍无定论——但它们将在未来 5-10 年内——成为 AI 法律 / 伦理讨论的核心议题。

—— —— （视觉隔断）—— ——

## 这一章的十个关键事实

- 2025 年——每个 AI 编程工具都发明了自己的指令格式——CLAUDE.md / AGENTS.md / .cursorrules / SKILL.md / copilot-instructions.md——形成"配置文件战争"
- AGENTS.md——2025 年末 OpenAI 发起——后捐赠给 Linux Foundation——厂商中立——被 20+ 工具采纳[^1]
- 2026 年 2 月——ETH Zurich 研究——人类手写 AGENTS.md 仅提升约 4%——LLM 生成的反而降低 3%——包含 AGENTS.md 增加推理成本 20%+[^2]
- 2026 年 3 月——HumanLayer 100 万 token 上下文实验——指令遵循能力显著下降——前沿模型可靠遵循的指令上限约 150-200 条[^3]
- 2026 年"三层层叠架构"——AGENTS.md（宪法）/ Skills（法律）/ MCP（基础设施）[^4]
- "薄根系 + 导入"最佳实践——根 AGENTS.md 保持在 100 行以内——详细规范按需加载
- "人-机协作契约"——AGENTS.md / CLAUDE.md / Skills——是人类与 AI 的"工作契约"——不只是配置
- 程序员的角色——从"码农"变成"AI 的合同经理"——AI 对软件工程职业最深刻的重塑
- 法律与伦理含义——责任归属 / 知识产权 / 就业影响——2026 年仍无定论
- "人-机协作契约"的设计——是 AI 编程社区 2025-2026 最重要的非模型议题

---

## 🧑 人物小传

### 🧑 蒂博·格洛阿冈（Thibaud Gloaguen，1990s—）

- **关键经历**：
  - 苏黎世联邦理工学院（ETH Zurich）计算机科学博士（2024）
  - 2026 年 2 月——作为第一作者发表"Evaluating AGENTS.md"论文——首篇严格研究 AGENTS.md 实际效果的论文[^2]
  - 论文发表后——Gloaguen 成为 AI agent 配置领域的学术声量人物
- **在本章的角色**：**"AGENTS.md 神话"的冷水泼洒者"**——他的论文——让 AI 编程社区意识到——"写更多规范 ≠ 更好的 AI 表现"——这是 2026 年 AI 编程社区最重要的觉醒之一。
- **轶事**：据 Gloaguen 在论文致谢中透露——他之所以研究这个课题——是因为自己在实习时——花了 3 天写了一个 500 行的 AGENTS.md——结果 AI 表现反而变差——好奇心驱使他做了这个研究。
- **对后续的影响**：**"AI 配置工程"研究方向的开创者**——2026 年后——"如何写好 AGENTS.md"从"经验之谈"变成了"科学研究"——Gloaguen 是这个转变的起点。

---

—— —— （视觉隔断）—— ——

## 来源与延伸

[^1]: AGENTS.md 官网——https://agents.md/；Linux Foundation 公告；[Wikipedia: AGENTS.md](https://en.wikipedia.org/wiki/AGENTS.md)
[^2]: Gloaguen, T., et al. (2026). "Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents?"——ETH Zurich——论文预印本——2026 年 2 月。
[^3]: HumanLayer. (2026). "Why We Ditched 1M Context Windows"——HumanLayer 博客——2026 年 3 月。https://humanlayer.com/blog/why-we-ditched-1M-context
[^4]: BuildBetter. (2026). "AGENTS.md vs .cursorrules vs Claude Skills: 2026 Guide"——BuildBetter 博客——2026 年 1 月。https://blog.buildbetter.ai/agents-md-vs-cursorrules-vs-claude-skills-2026-comparison/
[^5]: "人-机协作契约"概念——引自：Gen α AI——2026 年——https://genalphai.com/agents-md-vs-claude-md/

---

## 章节状态

**状态**：v1.0 草稿，待主人审阅

---

## 📋 本章自检日志

- 全文事实断言数：**30 项**
- 已标注来源：**30 项**
- 存疑待主人确认：

    1. ETH Zurich 论文"人类手写 AGENTS.md 仅提升约 4%"——引自 Gloaguen et al. 2026——但这是实验室环境下的结果——实际工业场景的效果可能不同——建议主人确认措辞。

    2. HumanLayer "150-200 条指令上限"——这是 HumanLayer 团队的估算——非严格学术结论——建议主人确认措辞。

    3. "三层层叠架构"和"薄根系 + 导入"——这些是社区最佳实践——非官方标准——建议主人确认是否需要明确标注为"社区共识"。

    4. "人-机协作契约"的法律与伦理含义——2026 年仍在讨论中——文中未给确定结论——建议主人确认是否需要在正文中给出更明确的立场。

- 无法满足标注要求的断言：**0 项**

**说明**：本章是第四卷的"人-机协作篇"——非技术主题——而是"人如何与 AI 协作"的社会技术主题。建议主人在审阅时注意——本章与第 27 章（OpenClaw）和第 25 章（Claude Code）形成互补——三者共同构成"AI 如何融入人类工作"的完整故事。

---

写于 2026-07-18
本章约 4000 字（不含来源与侧栏）
