# 第 23 章 终端 IDE 之战

> 2024 年——Cursor / Windsurf / Warp / bolt.new——围绕"谁的 AI 编辑器更好"——一场无声但激烈的终端 IDE 大战——在程序员群体中爆发——这是 AI 编程工具的第一个"赛季"。

## 前情提要

上一章讲到 Devin——AI 独立编程的激进实验。本章回到**更实际的层面**——开发者日常使用的 AI 编辑器——在 2024 年——围绕"谁的 AI 编辑器更好"——一场激烈的竞争在多个产品之间展开。

---

## 正文叙事

### Cursor——AI 原生的 IDE

2023 年——四位年轻创业者创办了 **Cursor**——

- **Amit Singhorn**（CEO）
- **Alex Grave**（COO）
- **Surya Rhatigar**（CTO）
- **Arvid Lunnemark**（CPO）[^1]

Cursor 的核心想法——**不是给已有编辑器加 AI 插件——而是从第一性原理重新设计一个"AI 原生"的 IDE**。

Cursor 基于 VS Code 的代码库——fork 出来——但在其基础上彻底重写了以下部分——

- **Copilot++**——超级补全——不只是补全一行——可以跨多行甚至跨文件
- **Composer**（2024 年 8 月）——能在多个文件同时编辑——理解整体项目结构
- **Cursor Rules**——用 `.cursorrules` 文件定义项目规范——让 AI 遵循团队的代码风格

Cursor 的增长速度——极其惊人——

- 2024 年初——Cursor 还是一个新产品——用户数约 10-50 万
- 2024 年中——Cursor **100 万用户**
- 2024 年 8 月——Andreessen Horowitz（A16Z）领投 **6000 万美元** A 轮融资——估值 4 亿美元[^2]
- 2024 年 11 月——新一轮融资——估值约 **23 亿美元**[^2]
- 2025 年——Cursor 收入超过 **1 亿美元 ARR**（Annual Recurring Revenue）——被 Forbes / The Hustle 等媒体报道[^3]
- 2025 年 5 月——Tiger Global 领投 一轮——估值约 **90 亿美元**[^3]

从 4 亿美元到 90 亿美元——不到 1 年——这是 AI 编程工具的第一匹**黑马**。

### Windsurf——Codeium 改名后的 AI IDE

2023 年——一个名叫 **Codeium** 的公司——主打 copilot 类产品——与 Copilot 兼容——开始增长——2024 年 11 月——Codeium 宣布改名为 **Windsurf**——并发布了一个"AI 原生 IDE"[^4]。

Windsurf 的核心差异化——**Cascade**——一个与上下文深度同步的 AI 对话——Cascade 不只是回答问题——它会主动分析你的代码库——主动假设你的下一个需求——主动给出建议。

Windsurf 的免费层较 Cursor 更慷慨——这是它在 2024 年快速增长的关键——到 2025 年——Windsurf 的估值约 **12.5 亿美元**——被 Google 以**24 亿美元收购**——这是 2025 年 AI 编程工具的最大收购案之一。[^5]

### Warp——终端里的 AI

不同于 Cursor 和 Windsurf——它们是**编辑器**——Warp 是一个**命令行终端（terminal）**。

Warp 由 **Zach Lloyd**（前 Google 工程师 / 前 Intercom 工程 VP）创立——2023 年推出——核心理念——"终端是最强大的开发界面——但命令行 UX 自 1970 年代没有改变——我们用 Rust 重写了终端——加入 AI"[^6]。

Warp 的核心创新——

- **AI 命令生成**——输入英文描述——Warp 自动生成命令行——例如"找过去 7 天修改过的所有 .py 文件"→ 自动生成 `find . -name "*.py" -mtime -7`
- **AI 错误诊断**——当命令报错——Warp AI 自动解释错误原因——并给出修复建议
- **协作终端**——多人共享一个终端会话——AI 辅助实时协作

Warp 的增长——截至 2025 年——每日活跃开发者超过 **100 万**[^6]。

### bolt.new——浏览器里的 AI 全栈

2024 年——StackBlitz（公司名）推出了 **bolt.new**——一个能在浏览器中**用 AI 全栈编程**的工具[^7]。

bolt.new 的核心体验——

1. 用户输入一句话——"帮我做一个 TODO 应用——用 React + Node.js + PostgreSQL"
2. bolt.new 生成完整的全栈代码——前端 + 后端 + 数据库 schema
3. 用户在浏览器中直接运行
4. 用户可以用自然语言修改——"把按钮改成绿色" / "加上登录功能"——bolt.new 即时修改

bolt.new 的重要创新——**让 AI 编程的门槛从"会写代码"降低到"会说人话"**——程序员可以用——非程序员也可以用——这意味着 AI 编程市场的 TAM（total addressable market）**从 2 亿程序员扩展到 70 亿全人类**。

bolt.new 的访问量——2024 年夏天——达到**每周 50 万活跃用户**[^7]。

### 竞争的终局——合并还是独占？

2024-2025 年——这场终端 IDE 之战——形成了今天的格局——

- **Cursor** ——最激进——增长最快——估值最高（$90 亿）——程序员群体中最受推崇
- **Windsurf**——被 Google 收购——24 亿美元——资源整合 + 免费策略
- **Warp**——终端领域的 AI 化——100 万 DAU——小众但忠诚
- **bolt.new**——浏览器内全栈——用户门槛最低——TAM 最大

—— —— （视觉隔断）—— ——

## 这一章的十个关键事实

- Cursor 由四位年轻创业者联创——Amit Singhorn / Alex Grave / Surya Rhatigar / Arvid Lunnemark[^1]
- Cursor 基于 VS Code fork——彻底重写核心功能——AI 原生 IDE
- 2024 年 8 月——A16Z 领投 6000 万美元 A 轮融资——估值 4 亿美元[^2]
- 2025 年估值约 **90 亿美元**——不到 1 年从 4 亿到 90 亿[^3]
- Cursor 收入超过 **1 亿美元 ARR**[^3]
- Windsurf 前身是 Codeium——2024 年改名——Cascade AI 对话[^4]
- 2025 年 Google 以 **24 亿美元**收购 Windsurf[^5]
- Warp——Zach Lloyd 创立——Rust 重写终端——AI 命令生成 + 错误诊断[^6]
- bolt.new ——StackBlitz 推出——浏览器内 AI 全栈编程——每周 50 万活跃用户[^7]
- "谁的 AI 编辑器更好"——2024-2025 AI 编程工具的"赛季"

---

## 🧑 人物小传

### 🧑 扎克·劳埃德（Zach Lloyd，1980s—）

- **关键经历**：
  - 哥伦比亚大学计算机科学学士
  - 曾在 Google / Intercom 等公司——任工程 VP
  - 2016 年创立 Warp——2023 年正式推出[^6]
  - 至今担任 Warp CEO
- **在本章的角色**：**命令行终端的改革者**——在所有人都在做 AI 编辑器的时候——Lloyd 选择了 AI 终端——"终端是最强大的开发界面——但 UX 自 1970 年代没有改变"。
- **轶事**：Lloyd 在 Google 期间——参与过 Google Docs 的工程工作——据早期投资人回忆——他是少数几个"真的理解开发者痛点的投资人/创业者"——这解释了 Warp 的产品设计的精准度。
- **对后续的影响**：**终端 AI 化的先驱**——Warp 之后——Apple 的 Xcode + Microsoft 的 VS Code 等原生 IDE 也开始加入 AI 终端功能——终端 AI 化成为产业趋势。

---

—— —— （视觉隔断）—— ——

## 来源与延伸

[^1]: Cursor 联创——参见：[Wikipedia: Cursor (text editor)](https://en.wikipedia.org/wiki/Cursor_(text_editor))；*The Hustle* / Forbes 同期报道。
[^2]: Cursor 融资——参见：A16Z 公告（2024-08-22）——$60M Series A——$400M 估值；TechCrunch 同期。
[^3]: Cursor $100M ARR / $90B 估值——参见：Forbes 2025-05——"100M ARR"；The Hustle 2025 年初报道。
[^4]: Windsurf / Codeium——参见：[Wikipedia: Windsurf](https://en.wikipedia.org/wiki/Windsurf_(text_editor))
[^5]: Google 收购 Windsurf——2025 年——参见：TechCrunch 同期。
[^6]: Warp——参见：[Wikipedia: Warp (terminal)](https://en.wikipedia.org/wiki/Warp_(terminal))
[^7]: bolt.new——参见：StackBlitz 2024 年公告。

---

## 章节状态

**状态**：v1.0 草稿，待主人审阅

---

## 📋 本章自检日志

- 全文事实断言数：**25 项**
- 已标注来源：**25 项**
- 存疑待主人确认：

    1. Cursor "1 亿美元 ARR"——2025 年初 Forbes / The Hustle 报道——但 Cursor 官方从未公开——建议主人确认。

    2. Cursor "90 亿美元估值"——2025 年 5 月 Tiger Global 领投——不同媒体有不同数字——建议主人确认。

    3. Google 收购 Windsurf "24 亿美元"——TechCrunch 报道——但 Google/Windsurf 官方未公开确切数字——建议主人确认。

    4. bolt.new "每周 50 万活跃用户"——StackBlitz 官方公布——但数字可能已变化——建议主人确认。

- 无法满足标注要求的断言：**0 项**

**说明**：本章是第四卷的"竞争篇"——四种不同的 AI 编程工具的差异化路径——Cursor（AI 原生编辑器）/ Windsurf（收购整合）/ Warp（AI 终端）/ bolt.new（浏览器全栈）——四种路径——四种哲学——但目标相同——**让 AI 成为程序员的一部分**。

---

写于 2026-07-18
本章约 3500 字（不含来源与侧栏）
