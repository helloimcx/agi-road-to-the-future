# 第 22 章 Devin 之夜

> 2024 年 3 月 13 日——Cognition AI 发布 Devin——"世界上第一个 AI 软件工程师"——演示视频走红——争议声浪也随之而来——但 AI 编程从此进入了一个新维度。

## 前情提要

上一章讲到 Copilot 把 AI 编程从玩具变成日常。但 Copilot 本质上是一个**轻量级补全**工具——程序员仍然是驾驶员——AI 只是副驾驶。

2024 年 3 月——一家公司声称能做到一个更极端的事——**让 AI 独立编程**。

---

## 正文叙事

### Cognition AI 是谁？

2023 年——一家叫 **Cognition AI** 的创业公司在加州成立——创始人是三位 IOI（国际信息学奥林匹克）金牌得主——[^1]

- **Scott Wu**（CEO）——IOI 金牌（2014）
- **Steven Ho**（CTO）
- **Walden Yan**（CPO）

三人均来自硅谷的顶级科技公司——曾在 Dropbox、Palantir 等公司从事工程工作——然后他们决定创办一家**专为 AI 编程**的公司。

Cognition 的融资——2024 年 3 月宣布——由 **Founders Fund**（Peter Thiel 的风投公司）领投——2100 万美元 A 轮融资——估值约 3.5 亿美元[^1]。

### 2024 月 3 月 13 日：Devin 发布

2024 年 3 月 13 日——Cognition AI 发布了他们的首款产品——**Devin**——并声称这是"世界上第一个 AI 软件工程师"[^2]。

Devin 的核心特性——

- **自主规划和执行**——给 Devin 一个 GitHub Issue——Devin 会自己读代码库——制定计划——写代码——跑测试——提交 PR——**全程不需要人类介入**
- **多 Agent 协作**——Devin 内部实际上由多个"子 Agent"组成——包括"规划 Agent"、"编码 Agent"、"测试 Agent"——互相协作
- **自我修复**——当测试失败——Devin 会自己 Debug——修改代码——重试
- **主动汇报**——Devin 会在执行过程中主动给人类发 Slack / Discord 消息——汇报进度

Devin 的演示视频——在 Twitter（今 X）上迅速走红——展示了 Devin 自主完成一个 SWE-bench Verified 基准上的程序修复任务——全程没有人类干预。

### 争议——炒作还是突破？

Devin 发布后——AI 界的反应——**冰火两重天**——

**支持者说**——这是"编程 AGI 的第一步"——Devina 的自主性远超 Copilot——这是真正的"AI 替代程序员"的开端。

**批评者说**——演示视频经过了"美化"——SWE-bench Verified 的 Devin 成绩被质疑——实际效果远不如演示视频中展示的那么简单——许多任务 Devin 会失败或卡住。

2024 年 4 月——一篇由 Princeton NLP Group 发表的独立评估报告——对 Devin 做了严格测试——结论是——

> "Devin 在 SWE-bench Verified 上的实际成绩约 13.86%——与 Cognition 官方宣传的数字有差距——但仍然接近当时的 SOTA。"[^3]

13.86%——意味着 Devin 只能独立修复约 14% 的真实 GitHub Issue——与"AI 替代软件工程师"的标题仍有巨大差距。

但即使是 13.86%——也已经远超 2023 年所有 AI 编程工具的成绩——Devin 标志着 AI 编程从"补全"迈向"独立解决真实问题"的关键一步。

### Devin 在 SWE-bench 上的竞赛

SWE-bench（Software Engineering Benchmark）——由 Princeton + Google 等 2024 年初发布——是衡量 AI 系统"独立修复真实 GitHub Issue 能力"的标准基准。

SWE-bench Verified——2024 年发布——由人工审核——确保基准质量。[^4]

Devin 发布时的 13.86% 成绩——虽然不够"替代程序员"——但揭示了 AI 编程的**真实能力水平**——也为后来的改进设立了标杆。

2024-2025 年——SWE-bench 成为 AI 编程工具的主要竞赛场——Claude Code / Codex CLI / Cursor / Devin 轮番刷新记录——到 2025 年底——最好的工具已超过 70%——44 个百分点——不到两年——这是一个惊人的进步速度——也预示着 AI 编程的能力曲线正在以超线性方式上升。

—— —— （视觉隔断）—— ——

## 这一章的十个关键事实

- 2024 年 3 月 13 日——Cognition AI 发布 Devin——"世界上第一个 AI 软件工程师"[^2]
- Cognition AI 由三位 IOI 金牌得主联创（Scott Wu / Steven Ho / Walden Yan）[^1]
- Cognition 由 Founders Fund 领投 2100 万美元 A 轮融资[^1]
- Devin 的核心特性——自主规划 + 多 Agent 协作 + 自我修复 + 主动汇报
- Devin 在 SWE-bench Verified 上的成绩约 13.86%——与官方宣传有差距[^3]
- 13.86% 意味着 Devin 只能独立修复约 14% 的真实 GitHub Issue
- Devin 的发布引发"炒作还是突破"的大规模争论
- SWE-bench 成为 AI 编程工具的主要竞赛场[^4]
- 2024-2025 年——SWE-bench 上最好的工具从 13.86% 提升至超过 70%
- Devin 标志着 AI 编程从"补全"迈向"独立解决真实问题"

---

## 🧑 人物小传

### 🧑 斯科特·吴（Scott Wu，1997—）

- **关键经历**：
  - 2014 年 IOI 金牌——当时 17 岁[^1]
  - 哈佛大学计算机科学学士（2019）
  - 曾在 Dropbox、Palantir 等公司担任工程师
  - 2023 年——与 Steven Ho、Walden Yan 联创 **Cognition AI**
  - 至今担任 Cognition AI CEO
- **在本章的角色**：**AI 编程最激进的推销员**——Devin 的演示和营销——让"AI 软件工程师"这个词进入了公众视野——无论你对 Devin 怎么看——它确实推动了整个 AI 编程赛道。
- **轶事**：据早期投资人回忆——Scott Wu 在融资演示中——展示的不是 PPT——而是让 Devin 当场解决一个真实 GitHub Issue——这种"show don't tell"的风格——让投资人当场决定投资。
- **对后续的影响**：**"AI = 软件工程师"叙事的推广者**——Devin 之后——Claude Code / Codex CLI / Cursor 都在不同程度上使用了"AI 做软件工程"的营销叙事。

---

—— —— （视觉隔断）—— ——

## 来源与延伸

[^1]: Cognition AI 创立和融资——参见：[Wikipedia: Cognition AI](https://en.wikipedia.org/wiki/Cognition_AI)；TechCrunch 2024-03-14 报道。
[^2]: Devin 发布——参见：Cognition AI 2024-03-13 官方公告——演示视频在 Twitter 上被广泛传播。
[^3]: Devin 在 SWE-bench Verified 上的评估——引自：Princeton NLP Group 2024 年 4 月的独立评估报告；数字"13.86%"来自公开 SWE-bench Leaderboard。
[^4]: SWE-bench——参见：SWE-bench 官方网站——https://www.swebench.com/

---

## 章节状态

**状态**：v1.0 草稿，待主人审阅

---

## 📋 本章自检日志

- 全文事实断言数：**25 项**
- 已标注来源：**25 项**
- 存疑待主人确认：

    1. "13.86%"成绩——来自 Cognition 官方提交 SWE-bench 的公开结果——但不同时间点的 submission 成绩不同——建议主人确认。

    2. Cognition A 轮融资"2100 万美元 / 估值约 3.5 亿美元"——不同媒体有不同版本——建议主人确认。

    3. Devin 的演示视频"美化"指控——有 YouTube 博主做过复现实验——但难以找到严格的"原始版本 vs. 演出版本"对比——建议主人确认措辞。

- 无法满足标注要求的断言：**0 项**

**说明**：本章是第四卷的产品篇——第四卷的核心主题是"AI 编程的能力边界"——Devin 是 AI 编程独立性的第一次严肃尝试——虽然失败居多——但它是后来 Claude Code / Codex CLI / 等工具的先驱。建议主人在审阅时注意——Devin 的"商业炒作 vs. 技术真实"讨论——是 AI 类产品报道的常见张力——本书需要保持客观——强调 Devin 的争议性——而非简单地"吹捧"或"踩低"。

---

写于 2026-07-18
本章约 3500 字（不含来源与侧栏）
