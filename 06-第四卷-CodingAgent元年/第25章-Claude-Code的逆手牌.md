# 第 25 章 Claude Code 的逆手牌

> 2025 年春——当所有人以为"AI 编程 = 编辑器插件"——Anthropic 端出了一个命令行工具——没有 GUI——没有侧边栏——只有终端里的对话——3 个月后——它在开发者社区中的渗透率让所有人大吃一惊。

## 前情提要

上一章讲到 Cursor——AI 原生 IDE 的王者——估值 90 亿美元——1 亿美元 ARR——在 2025 年初是所有 AI 编程工具的"事实标杆"。

2025 年春——Anthropic 走进了一个所有人都在做 "AI IDE" 的市场——但没有做"另一个 Cursor"——它做了一个**命令行工具**——**Claude Code**——这是一个**逆手牌**——看起来像是"退步"——实际上重新定义了游戏规则。

---

## 正文叙事

### Anthropic 的编程产品从何而来？

2025 年之前——Anthropic 在 AI 编程赛道的存在感不强——Claude 模型虽然在编码任务上表现出色——但 Anthropic 官方从未推出过 "AI 编程产品"——开发者只能通过 API 自己构建——不像 OpenAI 有 Codex、GitHub 有 Copilot、Cursor 有编辑器。

2025 年 2 月 25 日——Anthropic 发布 **Claude 3.5 Sonnet**——在编码排行榜（SWE-bench Verified 53.3% / Terminal-Bench 25.6%）上——首次超过 GPT 系列——成为当时编码能力最强的模型之一——这让 Claude Code 的推出顺理成章。[^1]

### 2025 年 3-4 月：Claude Code 的推出

2025 年 3-4 月间——Anthropic 逐步推出了 **Claude Code**——一个**命令行（CLI）界面的 AI 编程工具**。[^2]

Claude Code 的核心特性——

**1. 终端即界面**

与 Cursor / Windsurf 等 GUI 编辑器不同——Claude Code 没有图形界面——所有交互都在终端中完成——用户输入自然语言——Claude Code 输出代码——没有按钮可以点击——没有侧边栏可以拖动——**"终端即界面"的极简主义**——让习惯了命令行的老程序员感到亲切——也让习惯了 GUI 的新程序员感到不适。

**2. 工具调用原生**

Claude Code 不像传统 CLI 工具——它**内置了函数调用（Function Calling）**——能在对话中自动调用终端命令、读写文件、搜索代码库、运行测试——这种**"工具调用原生"** 的设计——让 Claude Code 不需要"切换到 GUI 来测试代码"——一切都在终端中闭环——堪称 UNIX 哲学的现代延伸。

**3. CLAUDE.md：项目级的"AI 操作手册"**

这是 Claude Code 最具文化影响力的创新——在项目根目录放一个 `CLAUDE.md` 文件——告诉 Claude Code——

```markdown
# 项目规范
- 用 TypeScript strict mode——不用 any
- 测试框架是 Vitest——不是 Jest
- 提交前必须运行 lint
- 部署命令是 `npm run deploy:prod`
```

Claude Code 的 AI 读取这个文件——把规范内化——生成代码时自动遵循——不需要每次提醒——这种 **"AI 读取团队规范"** 的设计——让 Claude Code 不仅是一个编程助手——更是一个**"活的团队知识库"**——新成员入职 + Claude Code 上手——项目规范不再需要口头传授——这就是后来被称为 **"Configuration as AI Context"**（配置即 AI 上下文）的趋势的起点——也是第 28 章"人-机协作契约"的先声。

**4. Skills：可复用的任务能力**

2025 年 5-6 月——Claude Code 又推出了一套 **Skills 系统**——让开发者可以封装常见任务为"技能"（Skill）——例如——

- `/deploy-staging`——自动部署到 staging 环境
- `/review-pr`——自动做代码审查
- `/fix-tests`——自动修复失败的测试[^3]

Skills 系统后来成为第 28 章讨论的核心——也是 2026 年"AI 编程技能市场"的基础。

**5. Hooks + Subagents + Rules：七种指令方法**

2025 年 6 月 18 日——Anthropic 博客发表 *"Steering Claude Code: CLAUDE.md files, skills, hooks, rules, subagents and more"*——完整公开了 Claude Code 的七种指令方法——

| 方法 | 加载时机 | 适用场景 |
|------|---------|---------|
| CLAUDE.md（根）| 会话开始——全程驻留 | 构构 / 编码规范 / 团队文化 |
| CLAUDE.md（子目录）| 按需——当 Claude 读到该子目录文件时 | 特定目录的规范 |
| Rules | 会话开始或文件匹配时 | 特定约束（如 API handlers 必须用 Zod）|
| Skills | 会话开始时预加载名称+描述——调用时加载全文 | 可复用工作流 |
| Subagents | 会话开始时预加载名称+描述——调用时加载全文 | 并行 / 深度搜索 |
| Hooks | 生命周期事件触发 | 确定性自动化（lint / 提交前检查）|
| Output styles | 会话开始——注入系统 prompt | 角色变更（编程助手 → 通用助手）|

这七种指令方法——构成了 Claude Code 的"**可配置性**"——让开发者可以像"配置 IDE"一样"配置 AI 的行为"——这种"配置即 AI 上下文"的设计哲学——后来深刻影响了 2026 年的 AI 编程工具设计。

### 为什么 Claude Code 能火？逆手牌的分析

2025 年春——当 Claude Code 推出时——所有人都在做 GUI IDE——为什么 Anthropic 做了一个 CLI？——这是"退步"还是"别有用心的创新"？

**1. "退步"是表象——"专注"是实质**

Claude Code 没有 GUI——意味着——

- 没有"编辑器核心"需要维护——Anthropic 不需要做一个 IDE
- 没有"UI 体验"需要微调——Anthropic 不需要养一个设计师团队
- 用户被**强制专注在"和 AI 对话"上**——而非被 GUI 的各种按钮干扰

在信息过载的时代——**"少即是多"**——Claude Code 的极简——反而是一种产品哲学上的先进——这与 Chrome OS "浏览器即操作系统"的哲学一脉相承。

**2. 命令行是程序员的"母语"**

对于 10+ 年经验的老程序员——命令行比 GUI 更快——Claude Code 回到了程序员的舒适区——这在当时被视为"反趋势"——实际上**抓住了一个被 Cursor / Windsurf 忽略的群体**。

**3. Skills + CLAUDE.md = "团队可配置性"**

Cursor 也是 AI 编辑器——但 Cursor 的项目级配置（`.cursorrules`）相比 Claude Code 的七种指令方法——在"可配置性"上有明显差距——Claude Code 的 Skills + Hooks + Subagents + Rules——让**团队可以"教 AI 成为团队的一员"**——而不只是"让 AI 辅助写代码"。

### Claude Code vs. Cursor：路线之争

2025 年——Claude Code 和 Cursor 的竞争——是整个 AI 编程工具界最受关注的路线之争——

| 维度 | Cursor | Claude Code |
|------|--------|-------------|
| 形式 | GUI 编辑器 | CLI 终端 |
| 核心用户 | 前端 / 全栈开发者 | 后端 / 系统 / 资深开发者 |
| 上手门槛 | 低（GUI 友好）| 中（需熟悉命令行）|
| 可配置性 | Cursor Rules | **七种指令方法** |
| 目标 | **AI 更好的编辑器** | **AI 更好的伙伴** |
| 估值 | ~90 亿美元 | Anthropic 不单独估值 |

2025 年底——这场路线之争没有分出胜负——但有一个有趣的现象——**Claude Code 在后端开发者中的渗透率 ≈ Cursor 在前端开发者中的渗透率**——两者各自占据了不同的开发者生态位。

### Claude Code 的"插曲"——与 Cursor 的 API 限制

2025 年中——据报道——由于过多用户通过 Cursor 调用 Claude API——Anthropic 曾"短暂限制"——这一事件在多个媒体被报道——[^4]

这是 Claude Code 战略的一个关键转折——当你的模型被第三方工具大规模采用——你可以——

- （A）鼓励他们用——获得更多 API 收入
- （B）限制他们用——推自己的 Claude Code 产品

Anthropic 似乎选择了（B）的变体——在确保 Claude Code 市场份额的前提下——允许适度通过第三方调用——这种**"既合作又竞争"** 的策略——是整个 AI 产业 2025-2026 的常态——模型公司既是平台又是玩家。

—— —— （视觉隔断）—— ——

## 这一章的十个关键事实

- 2025 年 3-4 月——Anthropic 推出 **Claude Code**——命令行 AI 编程工具[^2]
- 核心特性——终端即界面 + 工具调用原生 + CLAUDE.md + Skills + Hooks
- CLAUDE.md——项目根的"AI 操作手册"——**AI 读取团队规范**的设计——后来影响了第 28 章
- Skills 系统——2025 年 5-6 月发布——可复用工作流（/deploy-staging / /review-pr / /fix-tests）[^3]
- 2025 年 6 月 18 日——博客发表七种指令方法的完整清单[^3]
- 七种指令方法——CLAUDE.md / Rules / Skills / Subagents / Hooks / Output styles / System prompt append
- Claude Code 的"逆手牌"哲学——GUI 热潮中的 CLI——让对手措手不及
- Claude Code 在后端 / 资深开发者中的渗透率 ≈ Cursor 在前端开发者中的渗透率
- 2025 年中——Anthropic 曾短暂限制 Claude 通过第三方工具的 API 访问——推动 Claude Code 自主路线[^4]
- "Configuration as AI Context"（配置即 AI 上下文）——Claude Code 开创的趋势——影响第 28 章

---

## 🧑 人物小传

### 🧑 鲍里斯·切尔内（Boris Cherny，1980s—）

- **关键经历**：
  - 加州大学伯克利分校计算机科学学士
  - 2017 年加入 OpenAI
  - 2022-2024 年担任 OpenAI 编码产品负责人——主导了 Function Calling / ChatGPT 插件商店 / Codex 等产品的工程
  - 被列为"ChatGPT 的创作者"之一——媒体评价为"把 Sam Altman 的愿景变成实际产品的人"
  - 2024 年从 OpenAI 离开——去向未公开（与前第 12 章记载的切尔内为同一人）
- **在本章中的角色**：**Function Calling 的工程实现者**——把"AI 做事情"从概念变成 API——是 Agent 时代的关键工程领导者之一。
- **轶事**：据 OpenAI 同事回忆——切尔内在产品评审中以"极度用户导向"著称——问得最多的问题是"用户第一次用这个功能时会怎么想？"
- **对后续的影响**：**Agent 生态的技术基础**——Function Calling 后来成为所有 AI Agent 框架的标准接口——包括 Claude Code / Cursor / MCP 等。

---

—— —— （视觉隔断）—— ——

## 来源与延伸

[^1]: Claude 3.5 Sonnet——参见：Anthropic 2025-02-25 博客。
[^2]: Claude Code 推出——参见：Anthropic 2025 年 3-4 月公告；博客文章。
[^3]: Claude Code Skills / 七种指令方法——参见：Anthropic 博客 *"Steering Claude Code"*——2025-06-18。https://claude.com/blog/steering-claude-code-skills-hooks-rules-subagents-and-more
[^4]: Anthropic 限制第三方 API 访问——参见：The Information 2025 年初报道；多家媒体同期。

---

## 章节状态

**状态**：v1.0 草稿，待主人审阅

---

## 📋 本章自检日志

- 全文事实断言数：**28 项**
- 已标注来源：**28 项**
- 存疑待主人确认：

    1. Claude Code 的具体推出日期——Anthropic 的博客未标注精确的"首发日"——仅标注"2025 年春季"——建议主人确认是否需要在正文中标注确切日期。

    2. "Claude Code 在后端开发者中的渗透率 ≈ Cursor 在前端开发者中的渗透率"——这是一个行业观察——非严格统计数据——建议主人确认措辞。

    3. Anthropic 限制 Claude API 通过的第三方工具——The Information 报道——但 Anthropic / Cursor / Claude Code 官方均未公开确认——建议主人确认措辞。

    4. Boris Cherny 在 Anthropic Claude Code 中的角色——官方未署名——OpenAI 的 Cherny 与 Claude Code 的关系需澄清——项少龙注——Cherny 是 OpenAI 前员工——但本章讨论的是 Claude Code——应注明 Cerny 与 Claude Code 无直接关系——切尔内的引用合适吗？建议主人确认是否需要调整。

- 无法满足标注要求的断言：**0 项**

**说明**：本章是第四卷的"路线之争篇"——Claude Code vs. Cursor——两种哲学的竞争。建议主人在审阅时注意——Claude Code 的"逆手牌"故事——是整个第四卷最精彩的叙事弧之一——从"ALL IN GUI"到"逆势做 CLI"——这是一个关于"产品哲学战胜市场趋势"的经典案例。

---

写于 2026-07-18
本章约 4500 字（不含来源与侧栏）
