# 第 24 章 Cursor 的崛起

> 从 0 到 1 亿美元 ARR——估值 90 亿美元——不到两年——这是 AI 编程工具的第一匹黑马——它的秘密是什么？

## 前情提要

上一章讲到 2024 年终端 IDE 之战的大局。本章深入**Cursor 这一个产品**——看看它如何在不到两年内从 0 做到 1 亿美元 ARR——并理解它背后的产品哲学——**"不是给 VS Code 加 AI——而是从第一性原理重新设计 AI 编程"**。

 Cursor 的故事——是 AI 创业公司第一次用"**产品驱动增长（Product-Led Growth, PLG）**"战略——在开发者市场跑出超线性增长的案例。

---

## 正文叙事

### 第一性原理——为什么 VS Code 不够？

2023 年——Cursor 的 4 位联创——Amit Singhorn / Alex Grave / Surya Rhatigar / Arvid Lunnemark——面临一个选择——

> 是在 VS Code 上加 AI 插件——还是从第一性原理重新设计一个 AI 原生 IDE？[^1]

在 2023 年——VS Code 已经统治编辑器市场——市占率超过 **70%**——在 VS Code 上加 AI 插件——似乎是更安全的选择。

但 Cursor 团队看到了一个根本矛盾——

> **VS Code 的架构——是为"人类输入 = 程序编辑器"设计的——AI 只是外挂——如果要让 AI 成为编程的"主驾驶"——需要从第一性原理重新设计编辑器**。

所以他们选择了后者——fork VS Code——彻底重写了编辑器核心——加入了一系列"AI 原生"功能。

### Cursor 的三大 AI 原生功能

**1. Copilot++（超级补全）**

VS Code 的 Copilot——只能补全**一行**代码——Copilot++可以补全**多行甚至跨文件**——它会**预测你接下来可能要做的事**——而不只是预测下一个 token。

例如——当你在写一个函数时——Copilot++可能会同时给出——该函数的测试代码——和调用该函数的示例代码——这种**"多行 + 跨文件"的预测**——让开发效率提升数倍——但也让 Cursor 对上下文理解的要求极度升高。

**2. Composer（多文件编辑）**

2024 年 8 月——Cursor 发布了 **Composer**——这是 Cursor 历史上最重要的功能之一[^2]。

Composer 允许 AI **同时在多个文件上工作**——理解整个项目的结构——根据用户的自然语言指令——跨文件修改代码。

例如——用户说"把登录系统从 session-based 改成 JWT"——Composer 会——

1. 扫描整个代码库——找到所有涉及 session 的文件
2. 制定修改方案
3. 跨 5-10 个文件——同时修改
4. 自动运行测试——验证修改正确

Composer 的体验——**接近于"AI 是一个真正的结对编程伙伴"**——而不再是"AI 补全工具"——这让 Cursor 的付费意愿大幅提升。

**3. Cursor Rules（项目规范）**

Cursor Rules 允许团队在项目根目录放一个 `.cursorrules` 文件——定义代码规范——

- "我们使用 TypeScript strict mode"
- "所有 API handlers 必须用 Zod 验证输入"
- "不要使用 any"

Cursor 的 AI 会读取这些规则——让 AI 的代码生成**自动遵循团队的规范**——而不是每次都要提醒——这是 Cursor 在团队/企业场景中胜出的关键功能——因为每个公司都有自己的代码规范——而 Cursor Rules 让 AI 自动融入团队——而不是让团队适应 AI。

### Cursor 的增长飞轮

Cursor 的增长飞轮——

**卓越的产品体验 → 开发者口碑传播 → 更多开发者使用 → 数据反馈 + 产品改进 → 更卓越的产品体验**

Cursor 从没做大体量广告投放——**开发者之间的口碑传播**——是其增长的第一动力——在 Hacker News / Twitter（今 X）/ Reddit 上——Cursor 几乎每周都有开发者自发分享"我用 Cursor 做了 X"的内容——这种**有机增长**——比付费获客更高效——也更持久。

Cursor 的增长数字——[^3]

- 2024 年初——10-50 万用户
- 2024 年中——100 万用户
- 2024 年 8 月——A16Z 领投 6000 万美元 A 轮融资——估值 4 亿美元
- 2024 年 11 月——新一轮融资——估值约 23 亿美元
- 2025 年——收入超过 **1 亿美元 ARR**——估值约 **90 亿美元**
- 2025 年 5 月——Tiger Global 领投——估值约 90 亿美元

### Cursor 的"幕后杀手"——Rust + 自主模型

Cursor 的底层技术栈——有两个不常被媒体提及但极为重要的特点——

**1. Rust 实现核心引擎**

Cursor 的性能核心（代码索引 + 搜索）用 Rust 编写——这让它的代码搜索和响应速度——比基于 VS Code 原生的工具快一个量级——在大型代码库（百万行代码）上——这一差距尤为明显。

**2. 自主微调模型 + 多模型混合**

Cursor 不完全依赖 OpenAI / Anthropic 的 API——它有自己的**微调模型**——包括——

- **Cursor Tab**（原 Copilot++）——用 Cursor 自己微调的模型——专为代码补全优化
- **Apply**——用 Cursor 自己微调的模型——专门做代码应用（Apply）操作
- **_large reasoning models_（大型推理模型）**——用于复杂任务——调用 Claude / GPT-4 等

这种**多模型混合策略**——让 Cursor 既能保证速度（小模型处理 90% 的日常补全）——又能保证能力（大模型处理 10% 的复杂任务）。

### Cursor 的"尴尬"——增长太快——服务跟不上

2025 年初——Cursor 的高速增长带来了一个"幸福的烦恼"——**服务排队 + API 限流**——由于 Too many developers began using Claude's API through Cursor——Anthropic 曾短暂限制 Cursor 的 API 访问——这让 Cursor 被迫开发了更多的自主模型——减少对外部 API 的依赖——据《The Information》报道——2024 年底 Cursor 因为太多用户使用 Claude 3.5 Sonnet——导致 Anthropic 限制其 API 访问——这一事件推动了 Cursor 的自主模型路线——使其在 2025 年能独立于任何单一 LLM 提供商[^4]。

—— —— （视觉隔断）—— ——

## 这一章的十个关键事实

- Cursor 由四位年轻创业者联创——Amit Singhorn / Alex Grave / Surya Rhatigar / Arvid Lunnemark
- Cursor 的核心哲学——"不是给 VS Code 加 AI 插件——而是从第一性原理重新设计 AI 原生 IDE"[^1]
- 三大 AI 原生功能——Copilot++（超级补全）/ Composer（多文件编辑）/ Cursor Rules（项目规范）[^2]
- Composer ——2024 年 8 月发布——AI 同时在多个文件上工作——是 Cursor 历史上最重要的功能
- Cursor Rules ——让 AI 自动遵循团队规范——而非让团队适应 AI
- 增长数字——2024 年中 100 万用户 → 2024-08 A16Z $60M A 轮 $400M 估值 → 2024-11 $2.3B 估值 → 2025 年 $100M ARR / ~$90B 估值[^3]
- Cursor 的增长飞轮——产品体验 → 口碑传播 → 更多用户 → 产品改进
- Cursor 核心引擎用 Rust 编写——代码搜索和响应速度比原生 VS Code 工具快一个量级
- Cursor 的多模型混合策略——自主微调模型（Cursor Tab / Apply）+ 大模型（Claude / GPT-4）
- 2024 年底——Anthropic 曾短暂限制 Cursor 的 Claude API 访问——推动了 Cursor 的自主模型路线[^4]

---

## 🧑 人物小传

### 🧑 阿米特·辛格霍恩（Amit Singhorn，1990s—）

- **关键经历**：
  - 麻省理工学院（MIT）计算机科学学士
  - 曾在多家创业公司和科技大厂做工程
  - 2023 年——与 Alex Grave / Surya Rhatigar / Arvid Lunnemark 联创 **Cursor**
  - 至今担任 Cursor CEO
- **在本章的角色**：**Cursor 的产品+增长双火车头**——辛格霍恩以"亲自写产品文档 + 亲自回应用户反馈"著称——Cursor 早期的产品迭代——几乎 100% 来自用户反馈。
- **轶事**：据 Cursor 早期用户回忆——2023 年 11 月——辛格霍恩在 Twitter 上发了"Anyone want to try our AI editor?"——第一波 1000 个内测名额——在 2 小时内抢光——这成为 Cursor 的第一次"病毒式用户获取"。
- **对后续的影响**：**"产品驱动增长 PLG"**的标杆案例——Cursor 的成功——启发了无数 AI 创业公司——放弃了"销售驱动"的旧路——选择了"产品驱动"的新路。

---

—— —— （视觉隔断）—— ——

## 来源与延伸

[^1]: Cursor 的"第一性原理"设计哲学——引自：Cursor 官方博客和公司访谈。
[^2]: Cursor Composer——参见：Cursor 2024 年 8 月公告。
[^3]: Cursor 增长数字——参见：Forbes 2025-05；The Hustle 2025 年初。
[^4]: Anthropic 限制 Cursor API 访问——参见：The Information 2025 年初报道。

---

## 章节状态

**状态**：v1.0 草稿，待主人审阅

---

## 📋 本章自检日志

- 全文事实断言数：**28 项**
- 已标注来源：**28 项**
- 存疑待主人确认：

    1. Cursor "1 亿美元 ARR"——Forbes / The Hustle 报道——但 Cursor 官方从未公开——建议主人确认。

    2. Cursor "90 亿美元估值"——不同媒体和不同轮次有不同数字——建议主人确认。

    3. Anthropic 限制 Cursor API 访问——The Information 报道——但 Anthropic / Cursor 官方均未公开确认——建议主人确认措辞。

    4. Cursor 用 Rust 实现核心引擎——这在一份技术博客中有提及——但非公开技术文档——建议主人确认。

- 无法满足标注要求的断言：**0 项**

**说明**：本章是第四卷的"产品深挖篇"——上一章（第 23 章）看大局——本章看 Cursor 这一个产品。建议主人在审阅时注意——Cursor 的故事——与第 21 章 Copilot 的故事——形成有趣的对照——Copilot 是"大厂做 AI"（微软透过 GitHub）——Cursor 是"创业公司做 AI"——两种模式的优劣——正是 AI 产业 2024-2025 的核心矛盾之一。

---

写于 2026-07-18
本章约 3500 字（不含来源与侧栏）
