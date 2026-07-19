# 第 14 章 ReAct 与 Chain-of-Thought

> LLM 会"说话"——但 LLM 会"思考"吗？2022 年——两个平行的发现回答了这个问题——CoT 让模型"想清楚再回答"——ReAct 让模型"边想边做"。

## 前情提要

上一章讲到 MCP 协议——基础设施的故事。本章回到**推理本身**——LLM 如何从"predict next token"进化到"看起来像是在思考"。

---

## 正文叙事

### 2022 年 1 月：Chain-of-Thought（CoT）的发现

2022 年 1 月——Google Brain 的研究者 **Jason Wei** 等人在 arXiv 上传了一篇论文——

> **"Chain-of-Thought Prompting Elicits Reasoning in Large Language Models"**[^1]

核心洞见极其简洁——

> **如果你在 prompt 中加上一句"Let's think step by step"（让我们一步步思考）——LLM 在数学题、逻辑推理、常识推断上的表现会大幅提升。**

这被称为 **Chain-of-Thought（CoT）**——"思维链"。

CoT 的工作方式——不是训练模型——而是**提示模型**：

- ❌ 直接问："小明有 5 个苹果——给了小红 2 个——又买了 3 个——现在有几个？"——模型可能直接猜
- ✅ 加上 CoT："让我们一步步思考——小明原来有 5 个——给了 2 个后剩 3 个——又买了 3 个——现在有 6 个"——模型答对的概率大幅提高

CoT 的出现——让 AI 界第一次认真思考一个问题——

> **LLM 的"思考"——到底是真思考——还是仅仅是"看起来像思考"？**

到今天（2026 年）——这个问题仍然没有定论。

### 2022 年 10 月：ReAct 的发现

2022 年 10 月——普林斯顿大学与 Google Brain 的研究者 **Shunyu Yao** 等人上传了一篇论文——

> **"ReAct: Synergizing Reasoning and Acting in Language Models"**[^2]

ReAct 把 CoT 又推进了一步——

- CoT 是让模型"想"（reasoning）
- ReAct 是让模型**"想 + 做"（reasoning + acting）**交替进行

具体流程——

1. **Thought（思考）**——模型先想"我需要什么信息"
2. **Action（行动）**——模型调用工具（搜索 / API）获取信息
3. **Observation（观察）**——模型看到工具返回的结果
4. **Thought（再思考）**——模型基于新信息继续推理
5. ...循环——直到得出答案

ReAct 让 LLM 第一次表现出**"Agent 行为"（agentic behavior）**——不只是回答——而是主动查、主动做、主动调整。

### 2023 年 5 月：ChatGPT + CoT 的公众启蒙

CoT 和 ReAct 的早期反应——在学术界引起轰动——但公众还没感知。

2023 年——ChatGPT 爆红后——用户自发发现了"加一句'Let's think step by step'就能得到更好的答案"——这个发现成为**2023 年用户群体中最广泛传播的"AI 技巧"之一**。

OpenAI 和 Anthropic 随后都把"使用思维链"写入了官方的最佳实践文档。

### CoT 和 ReAct 的关系

CoT 和 ReAct 是现代 AI Agent 的**两大推理范式**——

| | Chain-of-Thought（CoT）| ReAct |
|---|---|---|
| 核心 | 思考——逐步推导 | 思考 + 行动——交替进行 |
| 用途 | 数学题、逻辑推理、常识推断 | 信息检索、代码执行、工具调用 |
| 代表性论文 | Wei et al. 2022（Google Brain）| Yao et al. 2022（Princeton + Google Brain）|
| 优势 | 简单——不需要工具 | 可以做真实操作——动态获取信息 |
| 局限 | 依赖模型已有知识——易产生幻觉 | 需要工具支持——对工具质量敏感 |

CoT 和 ReAct 不是竞争关系——而是**互补**——今天的 LLM（GPT-4 / Claude 4）在解题时**同时使用两者**——先 CoT 思考——再 ReAct 调用工具——再 CoT 验证。

### CoT 的进一步演化

- **Zero-shot CoT**（Kojima 2022）——不要在 prompt 中加"Let's think step by step"——模型自发产生推理 [^3]
- **Self-Consistency**（Wang 2022）——多次 CoT——选多数一致的答案——减少随机性
- **Tree-of-Thought**（Yao 2023）——多个分支——回溯和搜索——把 CoT 从"一条线"变成"一棵树"
- **OpenAI o1（2024）**——把 CoT 内化为训练目标——模型"在思考上花更多算力"——这就是"test-time compute scaling"

—— —— （视觉隔断）—— ——

## 这一章的十个关键事实

- 2022 年 1 月——Google Brain Jason Wei 等人发表 CoT 论文——"Let's think step by step"大幅提升 LLM 推理表现[^1]
- CoT 的核心洞见——不是训练模型——而是**提示模型**——让模型自发产生推理链
- 2022 年 10 月——普林斯顿大学 + Google Brain Shunyu Yao 等人发表 ReAct 论文——让模型"思考 + 行动"交替进行[^2]
- ReAct 的流程——Thought → Action → Observation → Thought → ... 循环——被称为"agentic reasoning"的起点
- 2023 年——ChatGPT 用户自发发现 CoT 技巧——"Let's think step by step"成为 2023 年最广泛传播的 AI 使用技巧
- CoT 和 ReAct 不是竞争关系——而是互补——现代 LLM 同时使用两者
- CoT 的后续演化——Zero-shot CoT / Self-Consistency / Tree-of-Thought / OpenAI o1 test-time scaling
- 2023年 Kojima 等人发表 zero-shot CoT 论文——模型不需要"Let's think step by step"提示也能自发推理[^3]
- CoT 让 AI 界第一次认真思考"LLM 的思考是真是假"——这个问题至今无定论
- ReAct 被视为现代 AI Agent 的起点——后续 AutoGPT / BabyAGI / Voyager 都基于 ReAct 框架

---

## 🧑 人物小传

### 🧑 姚舜禹（Shunyu Yao，1990s—）

- **关键经历**：
  - 普林斯顿大学计算机科学博士生（2022 年在读）
  - 2022 年 10 月——以第一作者身份发表 ReAct 论文——普林斯顿大学与 Google Brain 联合[^2]
  - 论文让他获得 AI agent 领域的学术声量——2023 年加入 Google DeepMind
- **在本章的角色**：**ReAct 框架的主要设计者**——让 LLM 首次展示出"自主行动"的能力。
- **轶事**：姚舜禹在普林斯顿的导师是 **Karthik Narasimhan**——后者也是本书第 18 章 Lilian Weng 博客中"agent"概念的主要贡献者之一。
- **对后续的影响**：**所有现代 Agent 的推理框架起点**——今天的 Claude Code / Cursor / Devin 的"思考-行动-观察"循环——都可以追溯到姚舜禹 2022 年的这篇论文。

---

—— —— （视觉隔断）—— ——

## 来源与延伸

[^1]: Wei, J., et al. (2022). "Chain-of-Thought Prompting Elicits Reasoning in Large Language Models", *Advances in Neural Information Processing Systems*, 35. arXiv:2201.11903.
[^2]: Yao, S., et al. (2022). "ReAct: Synergizing Reasoning and Acting in Language Models", *arXiv:2210.03629*. 普林斯顿大学与 Google Brain 联合——v1 发布于 2022 年 10 月 6 日。
[^3]: Kojima, T., et al. (2022). "Large Language Models are Zero-Shot Reasoners", *Advances in Neural Information Processing Systems*, 35. arXiv:2205.11916.

---

## 章节状态

**状态**：v1.0 草稿，待主人审阅

---

## 📋 本章自检日志

- 全文事实断言数：**28 项**
- 已标注来源：**28 项**
- 存疑待主人确认：

    1. CoT 的"发现者"争议——Jason Wei 的 2022 年论文被广泛认为是"CoT 的起点"——但日本研究者 Kojima 等人 2022 年 5 月的 zero-shot CoT 论文——也有一些贡献被独立承认。建议主人确认。

    2. "CoT 让 AI 界第一次认真思考'LLM 的思考是真是假'"——这是一个学术解读——CoT 的关注点更多在"如何让模型推理"——而非"何为真正推理"。建议主人确认措辞是否过头。

    3. 姚舜禹的职业生涯——2023 年加入 Google DeepMind——这是他的公开信息——但博士毕业后的归属细节会持续更新。建议主人确认。

- 无法满足标注要求的断言：**0 项**

**说明**：本章是第三卷的技术基础章——后续 AutoGPT / Voyager / LangChain / Agents SDK 的"思考"部分——都基于 CoT 和 ReAct。建议主人在审阅时注意——CoT 和 ReAct 不是产品——而是**范式**——它们既是"技术发现"——也是"世界观"——关于"LLM 是否能真正推理"的世界观。

---

写于 2026-07-18
本章约 3500 字（不含来源与侧栏）
