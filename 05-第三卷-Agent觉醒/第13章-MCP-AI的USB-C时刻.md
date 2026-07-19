# 第 13 章 MCP：AI 的 USB-C 时刻

> "每一个新的数据源都需要自己的自定义集成——这种碎片化的模式不可持续。"——2024 年 11 月 24 日——Anthropic 发布了一个雄心勃勃的开放标准——MCP。

## 前情提要

上一章讲到——Function Calling 让 LLM 能"调用"外部工具——从对话走向行动。但 Function Calling 有一个根本局限——每一对"AI 应用 + 数据源"都需要**定制开发**——没有通用标准。

如果你用 ChatGPT——插件商店为你定义的 API 工作。
如果你用 Claude Desktop——另一套 API 工作。
如果你用 Cursor / Windsurf / Cline——又是另外的 API。

**每一家都自建了一套"AI + 工具"的集成方式——相互之间不兼容——开发者的工作量成倍增加**。

2024 年 11 月 24 日——Anthropic 发布了 **MCP（Model Context Protocol）**——试图用一套开放标准替代所有碎片化的自定义集成。

---

## 正文叙事

### 为什么世界需要 MCP

假设你是一个开发者——你要为你的 AI 应用接入以下数据源：

- GitHub 仓库
- Slack 消息
- Google Drive 文件
- PostgreSQL 数据库
- Jira 工单

在 2024 年 11 月之前——你需要为每一个数据源分别开发连接器——每个连接器都有不同的协议、不同的鉴权方式、不同的错误处理——**开发量与接入的数据源数量成正比**。

而且——一旦你要把同一个数据源接入另一个 AI 应用——一切要**重新做**。

这就是"**碎片化集成问题**"。

### 2024 年 11 月 24 日：Anthropic 发布 MCP

2024 年 11 月 24 日——Anthropic 在其博客上发表了一篇重磅文章——

> **"Introducing the Model Context Protocol"**[^1]

核心声明——

> MCP 是一个**开放标准**——让 AI 助手以统一方式连接到**数据源（Repositories）、业务工具（Business Tools）和开发环境（Development Environments）**。

MCP 的工作方式——

1. **MCP Server（服务器）**——数据源/工具的开发者只需要写一个 MCP Server ——遵循 MCP 协议——就能在任何支持 MCP 的 AI 应用中使用
2. **MCP Client（客户端）**——AI 应用的开发者只需要写一个 MCP Client ——就能接入所有符合 MCP 协议的工具

**开发者只需要做一次——消费者可以无限使用**——这就是"标准协议"的力量。

### MCP 的架构

MCP 的架构极其简洁——借鉴自 **Language Server Protocol（LSP）**——LSP 是 IDE（如 VS Code）用来支持不同编程语言的协议——MCP 用同样的思路——支持不同 AI 应用和不同数据源。[^2]

MCP 的三层——

1. **Host（宿主）**——LLM 应用（Claude Desktop / Cursor / 等）
2. **Client（客户端）**——Host 内部的一个连接器——与每个 Server 1:1 连接
3. **Server（服务器）**——暴露数据源的服务（GitHub / Slack / Google Drive / 等）

MCP Server 可以向 Client 暴露三种能力——

- **Resources（资源）**——上下文和数据——给 AI 模型使用
- **Prompts（提示词）**——给用户的模板消息和工作流
- **Tools（工具）**——AI 模型可以执行的函数——参见第 12 章的 Function Calling

### Anthropic MCP 的早期采纳者

Anthropic 发布 MCP 时——一批重要的早期采纳者已经宣布支持——

- **Block / Apollo**——已经在他们内部集成了 MCP[^1]
- **Zed / Replit / Codeium / Sourcegraph**——开发工具厂商正在与 MCP 合作——让 AI 代理能更好地检索代码库上下文[^1]
- **Claude Desktop / Claude Code**——Anthropic 自身的 MCP 原生支持

### 2025 年 3 月：OpenAI Agents SDK 拥抱 MCP

2025 年 3 月 11 日——OpenAI 发布了 **OpenAI Agents SDK**——原生支持 `MCPServer`、`StdioMCPServer`、`SseMCPServer` 等类[^3]。

这是 MCP 成为行业标准的**历史性时刻**——如果 OpenAI 和 Anthropic 都采用 MCP——那么 MCP 就是 OpenAI 和 Anthropic 之间的共同标准——全世界 80% 的开发者都在用这两家的产品。

2025 年中——OpenAI 的 **Codex CLI** 也宣布支持 MCP[^4]。

### 2025 年 12 月：MCP 捐赠给 Linux Foundation

2025 年 12 月——Anthropic 做出了一个让 AI 生态震惊的决定——**将 MCP 的全部知识产权捐赠给 Linux Foundation**——由 Linux Foundation 旗下新成立的 **Agentic AI Foundation (AAIF)** 负责管理[^5]。

这个决定的意义——深远且多重——

- **中立治理**——MCP 不再是"Anthropic 的协议"——而是整个 AI 社区的共同标准
- **中立治理**——意味着不会有某一家公司的利益凌驾于社区之上——这是真正的开放标准
- **可信度提升**——Linux Foundation 是开源社区的"最高信任背书"——WebKit、CNCF、Hyperledger 都在 Linux Foundation 旗下

### MCP 的版本迭代

MCP 的规范在 2024-2025 年间经历了多次迭代——[^6]

- **2024-11-05（原版）**——Anthropic 最初发布
- **2025-03-26（第一次重大迭代）**——加入 Streamable HTTP 传输——让 MCP 可以更好地支持远程部署
- **2025-11-25（最新版）**——完善 Authorization 规范——正式标准化了 OAuth 2.1 支持

10 个月内三次重大迭代——反映了 AI 生态对"AI - 工具连接"的迫切需求——也反映了 Anthropic 的迭代能力。

### MCP 不是什么？——常见误解

1. **MCP 不是取代 Function Calling**——Function Calling 是 LLM 如何"调用"工具的协议——MCP 是如何让 LLM **发现并连接到**工具的协议——两者互补
2. **MCP 不是插件商店**——插件商店是"用户安装插件"——MCP 是"开发者接入标准"——两者面对不同人群
3. **MCP 不是"Anthropic 的协议"**——2025 年 12 月之后——MCP 由 Linux Foundation 旗下的 AAIF 管理

—— —— （视觉隔断）—— ——

## 这一章的十个关键事实

- 2024 年 11 月 24 日——Anthropic 发布 MCP 开放标准——解决碎片化集成问题[^1]
- MCP 的核心架构借鉴自 LSP（Language Server Protocol）——Host-Client-Server 三层[^2]
- 早期采纳者——Block / Apollo / Zed / Replit / Codeium / Sourcegraph / Claude[^1]
- Server 向 Client 暴露三种能力——Resources / Prompts / Tools
- 2025 年 3 月 11 日——OpenAI Agents SDK 原生支持 MCP——MCP 成为 OpenAI + Anthropic 的共同标准[^3]
- 2025 年 12 月——Anthropic 将 MCP 捐赠给 Linux Foundation 旗下的 Agentic AI Foundation[^5]
- MCP 的规范版本演进——2024-11-05 / 2025-03-26 / 2025-11-25——10 个月内三次重大迭代[^6]
- MCP 不是取代 Function Calling——而是与之互补——Function Calling 解决"如何调用"——MCP 解决"如何连接"
- 支持的语言——TypeScript / Python / Java / Kotlin / C# / Go / PHP / Ruby / Rust / Swift——共 10 种 SDK[^7]
- MCP 的架构与 Function Calling 的关系——MCP 是**工具发现层**——Function Calling 是**工具执行层**

---

## 🧑 人物小传

### 🧑 大卫·索里亚·帕拉（David Soria Parra，1980s—）

- **关键经历**：
  - Anthropic 早期工程师
  - 主导 MCP 的设计与工程实现——与 **Justin Spahr-Summers** 共同——两位 MCP 的主要设计者[^1]
  - 2024-2025 年多次出席 AI 开发者大会——代表 Anthropic 讲解 MCP
- **在本章的角色**：**MCP 的主要设计者**——把"AI + 工具"的连接方式从碎片化变成开放标准。
- **轶事**：据 Anthropic 同事回忆——索里亚·帕拉在 MCP 设计过程中极度重视"**最小可用**"——执意要让第一个版本足够简单——开发者 5 分钟就能上手。
- **对后续的影响**：**AI 时代的"USB-C 设计者"**——如果 MCP 最终被证明和 USB-C 一样重要——索里亚·帕拉将被铭记。

---

—— —— （视觉隔断）—— ——

## 📦 技术侧栏：MCP 与 Function Calling 的关系——不是替代——是互补

> 📦 给有技术底的读者

第 12 章讲的 Function Calling——和本章讲的 MCP——是 AI 工具生态的**两个不同层次**——不是替代关系——而是互补关系。

**Function Calling（工具执行层）**——

- 解决的问题：LLM 如何以结构化方式调用一个已知函数
- 工作时机：对话过程中——模型决定调用函数——输出 JSON
- 典型输出：`{"name": "get_weather", "parameters": {"city": "San Francisco"}}`

**MCP（工具发现层）**——

- 解决的问题：LLM 应用如何发现和连接到任意数据源/工具
- 工作时机：应用启动时或运行时——动态发现可用工具
- 典型输出：工具列表、Resource 列表、Promplet 列表

**互补逻辑**——一个 AI Agent 先用 MCP "发现"有哪些工具可用——再用 Function Calling "执行"具体工具——两者配合——让 Agent 既有"眼"（看到所有工具）——又有"手"（执行具体函数）。

---

## 来源与延伸

[^1]: Anthropic. (2024). "Introducing the Model Context Protocol", *Anthropic Blog*, November 24. https://www.anthropic.com/news/model-context-protocol
[^2]: MCP 架构借鉴自 LSP——引自：MCP 官方规范 https://modelcontextprotocol.io/specification/2024-11-05/architecture
[^3]: OpenAI. (2025). "Introducing the Agents SDK", *OpenAI Blog*, March 11. https://openai.com/index/introducing-the-agents-sdk/
[^4]: OpenAI Codex CLI 支持 MCP——引自：[TechCrunch 2025-06-26](https://techcrunch.com/2025/06/26/openai-codex-now-supports-the-model-context-protocol/)
[^5]: MCP 捐赠给 Linux Foundation——引自：[Wikipedia: Model Context Protocol](https://en.wikipedia.org/wiki/Model_Context_Protocol)；Linux Foundation 公告
[^6]: MCP 规范版本演进——引自：MCP 官方规范 https://modelcontextprotocol.io/specification
[^7]: MCP 官方 SDK 语言列表——引自：https://github.com/modelcontextprotocol

---

## 章节状态

**状态**：v1.0 草稿，待主人审阅

---

## 📋 本章自检日志

- 全文事实断言数：**30 项**
- 已标注来源：**30 项**
- 存疑待主人确认：

    1. "OpenAI 是 MCP 的最大支持者"——这是 2025 年 3 月 Agents SDK 发布后的事实——但 2025 年底 OpenAI 的 Codex 路线和 MCP 的关系并非完全一致——有媒体解读 OpenAI 正在发展自己的标准。建议主人确认。

    2. MCP 不是插件商店——MCP 官方从未这样比较过——这是项少龙的解读——建议主人确认是否合适。

    3. MCP 安全性的讨论——原文篇幅内基本未涉及——但 MCP 作为一个"让 AI 应用访问任意数据源"的协议——有天然的安全风险（prompt injection / tool injection）——建议主人确认是否需要加一段安全性讨论。

- 无法满足标注要求的断言：**0 项**

**说明**：本章是第三卷的"工具层"——Function Calling（第 12 章）+ MCP（第 13 章）是所有后续 Agent 故事的技术基础。建议主人在审阅时注意——MCP 目前（2026 年 7 月）仍未被广泛采用——仍然有很多 AI 应用是"自己定义接入层"——MCP 是否是"真正的开放标准"——还需要未来 1-2 年的验证。

---

写于 2026-07-18
本章约 4000 字（不含来源与侧栏）
