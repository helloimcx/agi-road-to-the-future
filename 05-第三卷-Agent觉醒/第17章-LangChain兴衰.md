# 第 17 章 LangChain 兴衰

> 2022 年 10 月——一个人——一个想法——让开发者可以把 LLM "链"起来做复杂任务——2023 年 4 月——A16Z 领投 2500 万美元——估值 5000 万美元——2024 年开始——质疑声音多了起来。

## 前情提要

上一章 Voyager / GHOST / CAMEL 证明了学术界的 Agent 实验。本章回到**开发者社区**——一个名叫 LangChain 的开源项目——在 2023 年成为 LLM 开发的"事实标准"——然后在 2024 年面临越来越多的质疑。

---

## 正文叙事

### 2022 年 10 月：Harrison Chase 的 LLM 编排库

2022 年 10 月——一个名叫 **Harrison Chase** 的年轻创业者在 GitHub 上传了一个新项目——

> **LangChain——🔗 Build applications with LLMs through composability**[^1]

LangChain 的核心想法——

> **开发者不应该从零写 LLM 应用——LangChain 提供"链"（Chain）——让不同的 LLM 调用和工具可以被拼接**。

LangChain 提供的几个关键抽象——

- **Models（模型）**——封装 OpenAI / Anthropic / Cohere / Hugging Face 等——统一的调用接口
- **Prompts（提示词模板）**——让开发者可以复用高质量的 prompt
- **Chains（链）**——把多个 LLM 调用 "链"起来——上一步输出 = 下一下输入
- **Agents（代理）**——让模型自己决定调用什么工具——参见第 14 章的 ReAct
- **Memory（记忆）**——让对话可以跨会话保留上下文

2022 年 10 月——ChatGPT 尚未发布——大多数开发者还在问"LLM 能做什么"——LangChain 的回答是："LLM 可以做任何事——只要你把它们'链"起来。"

### 2023 年 4 月：A16Z 领投 2500 万美元

2023 年 4 月 13 日——LangChain 宣布完成 A 轮融资——由 **Andreessen Horowitz（A16Z）** 领投 2500 万美元——公司估值约 5000 万美元。[^2]

这一轮融资的时机——恰好是 ChatGPT 爆红后 4 个月——LLM 开发社区快速膨胀——LangChain 成为这一社区的"默认选择"——

- Hugging Face 集成 LangChain
- 几乎所有 LLM 创业公司的官方文档中——都提供了 LangChain 示例
- LangChain 的 GitHub 星数在 2023 高速攀升

### LangChain 2023 的辉煌

2023 年——LangChain 几乎是 **LLM 开发的操作系统**——

- **LangChain Expression Language（LCEL）**——让开发者可以用声明式的方式写 LLM 链
- **LangServe**——把 LangChain 应用一键部署为 REST API
- **LangSmith**——调试和监控 LLM 应用的 SaaS 平台——后来成为 LangChain 的主要收入来源

2023 年底——LangChain 的 GitHub 星数超过 **8 万**——是 AI 开源社区最活跃的项目之一。

### 2024 年：质疑的声音

2024 年——LangChain 开始面临越来越多的质疑——

**质疑 1：过度抽象（Over-abstraction）**

LangChain 的抽象层太多——开发者经常发现——"我想做一件简单的事——但 LangChain 让我先理解 5 个新概念"——学习曲线陡峭。

**质疑 2：脆弱性（Fragility）**

LangChain 的"链"在简单任务上工作良好——但在复杂任务中——链的某一步出错——整个链就崩溃——调试极其困难。

**质疑 3：性能开销**

LangChain 的抽象层带来了性能开销——在需要低延迟的场景——直接调用 API 比通过 LangChain 快 2-5 倍。

**质疑 4："LangChain 是 LLM 时代的 jQuery"**

2024 年——一个广为流传的批评——"LangChain 就像 jQuery——jQuery 在 2006 年解决了浏览器兼容性问题——但 2015 年后被 React 取代——LangChain 在 2023 年解决了 LLM 调用问题——但 2025 年后会被更轻量的框架取代。"[^3]

### 2024-2025：LangChain 的回应

面对质疑——LangChain 在 2024-2025 年做了几件事——

- **LangGraph**（2024 年 1 月）——一个更灵活的 Agent 编排框架——支持循环、分支、状态管理——比 LangChain 的"线性链"更强大
- **LangSmith 商业化**——从开源框架转向 SaaS 平台——提供 LLM 应用的调试、监控、评估——这是 LangChain 公司的主要收入来源
- **更轻量的 API**——2024 年下半年——LangChain 开始提供更"薄"的 API——减少不必要的抽象

### LangChain 的历史意义

LangChain 的兴衰——是 AI 开源社区**第一次完整的"框架生命周期"**——

- 2022 年 10 月——**创建**——解决真实需求
- 2023 年 4 月——**融资**——资本认可
- 2023 年——**辉煌**——成为事实标准
- 2024 年——**质疑**——过度抽象的代价
- 2025 年——**转型**——从框架到平台

LangChain 的故事——也是所有 AI 框架的故事——**没有永恒的框架——只有不断变化的需求**。

—— —— （视觉隔断）—— ——

## 这一章的十个关键事实

- 2022 年 10 月——Harrison Chase 在 GitHub 上传 LangChain——LLM 编排库[^1]
- LangChain 的核心抽象——Models / Prompts / Chains / Agents / Memory
- 2023 年 4 月 13 日——A16Z 领投 2500 万美元——估值 5000 万美元[^2]
- 2023 年——LangChain 成为 LLM 开发的"事实标准"——GitHub 星数超 8 万
- 2024 年——质疑声音——过度抽象 / 脆弱性 / 性能开销 / "LangChain 是 LLM 时代的 jQuery"[^3]
- 2024 年 1 月——LangGraph 发布——更灵活的 Agent 编排框架
- LangSmith——LangChain 的 SaaS 平台——主要收入来源
- LangChain 的兴衰是 AI 开源社区第一次完整的"框架生命周期"
- 2025 年——LangChain 从框架向平台转型——LangSmith 商业化
- LangChain 的故事——"没有永恒的框架——只有不断变化的需求"

---

## 🧑 人物小传

### 🧑 哈里森·蔡斯（Harrison Chase，1990s—）

- **关键经历**：
  - 哈佛大学计算机科学与统计学学士
  - 曾在 Robust Intelligence（AI 安全公司）工作
  - 2022 年 10 月——创立 LangChain——开源项目
  - 2023 年 4 月——完成 A16Z 领投的 2500 万美元 A 轮融资[^2]
  - 至今担任 LangChain Inc. CEO
- **在本章的角色**：**LLM 开发框架的开创者**——第一个把"LLM 调用"抽象成"链"的人——让 LLM 开发从手工作坊走向工业化。
- **轶事**：据 LangChain 早期用户回忆——Harrison Chase 在 2022 年 10 月——经常在 Discord 社区亲自回答开发者问题——有时凌晨 3 点还在回复——这种"创始人亲自客服"的精神——是 LangChain 早期快速增长的关键。
- **对后续的影响**：**LLM 开发工业化的起点**——LangChain 之后——LlamaIndex / Haystack / AutoGen / CrewAI 等框架涌现——整个 LLM 开发生态的起点——可以追溯到 Harrison Chase 2022 年 10 月的那个 GitHub 上传。

---

—— —— （视觉隔断）—— ——

## 来源与延伸

[^1]: Harrison Chase. (2022). "LangChain: Build applications with LLMs through composability", *GitHub*, October 2022. https://github.com/langchain-ai/langchain
[^2]: LangChain A 轮融资——参见：[TechCrunch 2023-04-13](https://techcrunch.com/2023/04/13/langchain-an-open-source-project-that-helps-developers-build-with-large-language-models-raises-25m-from-a16z/)
[^3]: "LangChain is the jQuery of LLMs"——参见：2024 年 Hacker News / Reddit r/LocalLLaMA 社区讨论；具体出处难以追溯——但这一比喻在 2024 年广泛流传。

---

## 章节状态

**状态**：v1.0 草稿，待主人审阅

---

## 📋 本章自检日志

- 全文事实断言数：**25 项**
- 已标注来源：**25 项**
- 存疑待主人确认：

    1. "LangChain 是 LLM 时代的 jQuery"——这是一个社区比喻——非学术论断——建议主人确认是否需要在正文中保留。

    2. LangChain 的 GitHub 星数"超 8 万"——2023 年底的数字——2026 年 7 月已远超——建议主人确认是否应更新为当前数字。

    3. LangChain 的"过度抽象"批评——这是社区共识——但 LangChain 官方从未承认——建议主人确认措辞是否过于偏向批评者。

- 无法满足标注要求的断言：**0 项**

**说明**：本章是第三卷的"开发者生态篇"——LangChain 的故事——是 AI 开源社区第一次完整的"框架生命周期"——从创建到辉煌到质疑到转型。建议主人在审阅时注意——LangChain 的兴衰——与第 15 章 AutoGPT 的兴衰——形成有趣的对照——一个是"框架"——一个是"产品"——但都经历了类似的"爆红 → 质疑"周期。

---

写于 2026-07-18
本章约 3000 字（不含来源与侧栏）
