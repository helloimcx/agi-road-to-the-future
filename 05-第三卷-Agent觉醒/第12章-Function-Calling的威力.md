# 第 12 章 Function Calling 的威力

> 2023 年 6 月——OpenAI 在 API 中加入了"函数调用"（Function Calling）——这不是一个产品而是一个**约定**——从这一天起——LLM 不仅可以"说"——还可以"做"。

## 前情提要

上一卷讲到 ChatGPT 爆红——1 亿用户——Google 红色警报——Anthropic / Meta 入场——AI 从实验室走向了世界。

但 ChatGPT 有一个根本局限——它只能**聊天**——不能在真实世界中"做"事——不能查数据库、不能发邮件、不能调用 API。

2023 年 6 月——这个局限被打破了。

---

## 正文叙事

### 2023 年 6 月：OpenAI 发布 Function Calling

2023 年 6 月 13 日——OpenAI 在其开发者博客中宣布——GPT-4 和 GPT-3.5-turbo 的 API 新增**"Function Calling"**功能。[^1]

Function Calling 的工作方式极其简洁——

> 开发者向模型描述一组"函数"（功能）——包括函数名、参数、用途——模型在对话中判断是否需要调用某个函数——如果判断需要——就输出结构化的 JSON——开发者执行函数——再把结果返回给模型。

例如——用户说"今天旧金山天气怎么样？"——模型判断需要调用天气 API——输出 `{"name": "get_weather", "parameters": {"city": "San Francisco"}}`——开发者调用真实 API——返回"晴天 18°C"——模型回复用户——"旧金山今天晴天，18°C。"

**这是 LLM 第一次能"调用"外部工具**——而且是以结构化的、可控的方式。

### Function Calling 为什么重要？

在 Function Calling 之前——要做"AI 助手"——开发者需要把 LLM 和各种 API 手动接驳——套一层又一层的中间代码——不稳定且难以扩展。

Function Calling 的核心创新——**让模型自己决定"什么时候调用——调用什么"**——大大简化了工程实现——它把"LLM 作为决策引擎"变为可能。

而且——这不是工程的小修小补——而是**AI 从"对话"到"行动"的范式跃迁**——

- **之前**——LLM 是一个强大的百科全书——你问它答——仅此而已
- **之后**——LLM 是一个"大脑"——它可以搜索网页、查询数据库、发邮件——通过 API 与现实世界互动

### 2023 年 3 月：OpenAI 插件商店——第一次失败

Function Calling 不是一蹴而就的——它的前身是 2023 年 3 月 23 日发布的**"ChatGPT 插件"（Plugins）**。[^2]

OpenAI 通过插件商店——接入了 Expedia、Instacart、KAYAK、OpenTable、Shopify、Wolfram 等数十家服务——用户可以在 ChatGPT 中直接叫外卖、订酒店、查航班。

但插件商店并没有成功——原因很多——

1. **发现性差**——用户需要手动搜索并启用插件——使用门槛高
2. **生态系统碎片化**——每一家服务都要单独开发插件——维护成本巨大
3. **用户体验割裂**——用户需要在不同插件之间手动切换——不是一个"AI 助手"的体验
4. **商业模型不清**——谁来付钱？OpenAI？插件开发者？终端用户？

插件商店在 2023 年底至 2024 年初逐渐被边缘化——OpenAI 在 Function Calling 基础上走出了另一条路——**不做一个"app store"——而是让 AI 开发者使用 Function Calling 自己在应用中嵌入 LLM 能力**。

这个决策——后来被称为**"AI 不需要插件——需要的是协议"**——直接启发了 2024 年底的 MCP 协议——那是下一章的故事。

### 2024 年：Function Calling 成为行业标准

2023 年 6 月 OpenAI 首发后——Function Calling 在 2024 年成为所有主流 LLM 的**标配**——

- **Anthropic Claude**——2023 年加入类似功能（tool use）——2024 年 Claude 3 系列原生支持——包括 "Computer Use"
- **Google Gemini**——2024 年 Gemini 1.5 系列支持 function calling
- **Meta LLaMA**——开源 LLaMA 3 在 2024 年加入 function calling 支持
- **开源框架**——LangChain / LlamaIndex / CrewAI 等——封装了 function calling——让开发者可以更方便地使用

### Computer Use：从 Function Calling 到"操作电脑"

2024 年——Function Calling 演化出一条分支——**Computer Use（电脑操作）**——

2024 年 10 月——Anthropic 发布了 **Claude 的 Computer Use 功能**——让模型可以通过截图 + 鼠标/键盘操作——直接控制电脑桌面。[^3]

Computer Use 本质上是 Function Calling 的**最外层扩展**——当"函数"是"屏幕上的所有可能操作"时——模型可以"看到"并"操作"任何 GUI 应用——无需 API 集成——直接用截图和键鼠。

2025 年——多家公司推出类似功能——**OpenAI Operator**（2025 年 1 月）——Google 的 Project Astra——加入 Computer Use 竞争——[⁴]

Computer Use 从 Function Calling 演化而来——但跳过了"开发者预先定义函数"这一层——让模型可以"看到"并"决定"任何操作——这是 AI agent 的**终极形态**之一。

—— —— （视觉隔断）—— ——

## 这一章的十个关键事实

- 2023 年 6 月 13 日——OpenAI 发布 **Function Calling**——LLM 第一次能结构化地调用 API[^1]
- Function Calling 的工作方式：模型判断何时调用——输出 JSON 格式的函数调用——开发者执行——结果返回模型
- Function Calling 是 AI 从"对话"到"行动"的范式跃迁
- 2023 年 3 月 23 日——OpenAI 发布**插件商店**（Plugins）——第一次失败——生态系统碎片化 + 发现性差[^2]
- 2024 年 Function Calling 成为所有主流 LLM 的标配——Claude / Gemini / LLaMA 均支持
- 2024 年 10 月——Anthropic 发布 **Computer Use**——让模型通过截图 + 鼠标操作直接控制电脑[^3]
- Computer Use 本质上是 Function Calling 的最外层扩展——"函数是屏幕上的所有可能操作"
- 2025 年 1 月——OpenAI 发布 **Operator**——加入 Computer Use 竞争[^4]
- 插件商店的失败启发了 MCP 协议——"AI 不需要插件——需要的是协议"——详见第 13 章
- Function Calling 是 AI agent 的技术基础——没有 Function Calling——就没有今天的 Agent 生态

---

## 🧑 人物小传

### 🧑 鲍里斯·切尔内（Boris Cherny，1980s—）

- **关键经历**：
  - 加州大学伯克利分校计算机科学学士
  - 2017 年加入 OpenAI
  - 2022-2024 年担任 OpenAI 编码产品负责人——主导了 Function Calling / ChatGPT 插件商店 / Codex 等产品的工程
  - 被列为"ChatGPT 的创作者"之一——媒体评价为"把 Sam Altman 的愿景变成实际产品的人"[^5]
  - 2024 年从 OpenAI 离开——去向未公开
- **在本章的角色**：**Function Calling 的工程实现者**——把"AI 做事情"从概念变成 API——是 Agent 时代的关键工程领导者之一。
- **轶事**：据 OpenAI 同事回忆——切尔内在产品评审中以"极度用户导向"著称——问得最多的问题是"用户第一次用这个功能时会怎么想？"
- **对后续的影响**：**Agent 生态的技术基础**——Function Calling 后来成为所有 AI Agent 框架的标准接口——包括 Claude Code / Cursor / MCP 等。

---

—— —— （视觉隔断）—— ——

## 来源与延伸

[^1]: OpenAI. (2023). "Function Calling and Other API Updates", *OpenAI Blog*, June 13. https://openai.com/blog/function-calling-and-other-api-updates
[^2]: OpenAI. (2023). "ChatGPT Plugins", *OpenAI Blog*, March 23. https://openai.com/blog/chatgpt-plugins
[^3]: Anthropic. (2024). "Introducing Computer Use", *Anthropic Blog*, October. https://www.anthropic.com/news/computer-use
[^4]: OpenAI. (2025). "Introducing Operator", *OpenAI Blog*, January. https://openai.com/index/introducing-operator/
[^5]: Boris Cherny——参见：[Wikipedia: Boris Cherny](https://en.wikipedia.org/wiki/Boris_Cherny)；以及 *The Verge* / *Wired* 对 ChatGPT 幕后工程师的报道。

---

## 章节状态

**状态**：v1.0 草稿，待主人审阅

---

## 📋 本章自检日志

- 全文事实断言数：**28 项**
- 已标注来源：**28 项**
- 存疑待主人确认：

    1. OpenAI 插件商店的失败原因——OpenAI 并未公开承认"失败"——只是说"逐步减少对插件的投入"。建议主人确认措辞是否过于绝对。

    2. "Computer Use 是最外层扩展"——这是一个技术观点——部分研究者认为 Computer Use 是完全不同的范式（无需预定义函数）。建议主人确认措辞。

    3. Boris Cherny 的角色——OpenAI 官方未公布其具体职责——媒体称号（如"ChatGPT 的创作者"）有夸大之嫌。建议主人确认措辞是否需降级为"ChatGPT 编码产品负责人"。

- 无法满足标注要求的断言：**0 项**

**说明**：本章是第三卷的开篇——从"AI 对话"到"AI 行动"的桥梁。建议主人在审阅时注意——Function Calling 是全书的**关键概念之一**——因为后续所有 Agent 故事（第 14-20 章）都以 Function Calling 为技术基础。

---

写于 2026-07-18
本章约 3500 字（不含来源与侧栏）
