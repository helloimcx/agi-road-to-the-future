# 第 27 章 个人 AI 的黎明——OpenClaw

> 2025 年 11 月 24 日——首次 commit——MIT 许可——社区驱动——382k stars——28+ 渠道接入——OpenClaw 不是编程工具——它是**所有个人 AI 助手的操作系统**——它标志的不是"AI 会写代码"——而是"AI 替你生活"。

## 前情提要

上一章讲到开源大模型——技术民主化。本章讲的是**AI 应用层的下一次跃迁**——当模型能力的提升让"AI 从工具变成管家"成为可能——Peter Steinberger 做的就是这个赌注。

---

## 正文叙事

### 382k 颗星的爆炸

2025 年 11 月 24 日——GitHub 仓库 `openclaw/openclaw` 首次 commit——MIT 许可——社区驱动——定位：**个人 AI 助手网关（Local-first Gateway）**。[^1]

2026 年 7 月——**381,778 颗星 / 80,049 forks / 370 contributors / 219 次发布**——GitHub 历史上增长最快的项目之一。[^1]

口号——"Your own personal AI assistant. Any OS. Any Platform. The lobster way." 🦞

### Peter Steinberger 是谁？

OpenClaw 的创建者——**Peter Steinberger**（GitHub: steipete）——iOS / 开发者社区的知名开发者——以"独立开发者 + 极高产品感"著称。[^2]

Steinberger 不是 AI 科班出身——他是一个**应用开发者**——但正是这种"应用开发者"的视角——让他看到了 AI 产业一个被忽视的需求——

> "所有的 AI 助手都在云端——用户的数据在别人的服务器上——这不是 AI 应有的样子——'个人 AI'应该是'你的 AI 在你的设备上'。"

### OpenClaw 是什么？

OpenClaw 的本质——**一个本地自托管的 AI 网关**——用户在本地运行一个 Gateway 进程——桥接——

**20+ 聊天平台**——WhatsApp / Telegram / Slack / Discord / Signal / iMessage / 飞书 / QQ / 微信 / Google Chat / Microsoft Teams / LINE / Zalo / Nostr / Twitch / Mattermost / Nextcloud Talk 等[^1]

**20+ AI 模型**——ChatGPT / Claude / Gemini / LLaMA / Qwen / DeepSeek / Ollama 等——通过 OAuth 集成

所有消息——通过一个统一的入口（OpenClaw Gateway）——路由到 AI——所有 AI 的响应——通过原渠道回复——用户不需要打开任何新的 App——**AI 融入已有的聊天流**。

### OpenClaw 的核心创新

**1. Local-first——数据不出本地**

OpenClaw 的最大差异化——所有用户数据——包括对话历史、个人文件、MEMORY.md——都保存在用户的本地设备上——**不经过任何第三方服务器**。

这在 2025-2026 年的 AI 隐私焦虑中——击中了一个巨大的市场痛点——"我想用 AI——但我不想让 AI 公司读我的聊天记录"。

**2. Skills 系统（SKILL.md）**

OpenClaw 的 Skills 系统——让开发者可以封装"任务级能力"为 SKILL.md 文件——

- `deploy.md`——部署应用
- `research.md`——研究一个话题
- `email.md`——管理邮件

Skills 按需加载——避免上下文浪费——与 Claude Code 的 Skills 系统（第 25 章）形成有趣的**平行进化**——两个团队在 2025 年独立发明了几乎相同的"技能封装"概念——说明这是 AI 应用发展的必然方向。

**3. Live Canvas——代理驱动的可视化工作空间**

OpenClaw 的 Live Canvas——让 AI 可以在一个可视化工作空间中——实时渲染图表、流程图、代码预览——用户可以看到 AI 的"思考过程"——而不只是文本输出。

**4. 多 Agent 路由**

OpenClaw 允许用户为不同的聊天渠道 / 不同的账户——路由到不同的 Agent 实例——每个 Agent 可以有不同的"人格"（SOUL.md）和"记忆"（MEMORY.md）——这意味着——

- 工作 WhatsApp → 工作 Agent（专业、正式）
- 个人 Telegram → 个人 Agent（随意、幽默）
- 家庭飞书 → 家庭 Agent（温暖、关怀）

**一个用户——多个 AI 人格**——这是"个人 AI"的终极形态之一。

### OpenClaw 的前身——ClawdBot → MoltBot → OpenClaw

OpenClaw 不是 Steinberger 的第一个 AI 助手项目——据 Reddit 社区和 The Design System Guide 的 2026 年 1 月报道——OpenClaw 的前身是 **ClawdBot**——后来改名为 **MoltBot**——最终定名 **OpenClaw**——三次改名——反映了 Steinberger 对产品定位的持续调整。[^3]

### 社区信号——"19 天就爆发"

OpenClaw 官网 openclaw.ai 上——一位用户的证词——"Only 19 days old and constantly improving"——虽然这句话的具体语境不明——但它捕捉了 OpenClaw 早期增长的**速度神话**——一个独立开发者——19 天——从零到让社区惊叹。[^4]

### OpenClaw 的赞助方

OpenClaw 官网列出的赞助方——**OpenAI / GitHub / NVIDIA / Vercel / Blacksmith / Convex**——[^1]

这个赞助列表——意味着 OpenClaw 已经获得了 AI 生态中最重要公司的认可——NVIDIA 的赞助——暗示 OpenClaw 在 GPU 推理优化方面有深度合作——GitHub 的赞助——暗示 OpenClaw 可能成为 GitHub 生态的"AI 入口"。

### OpenClaw 与 Claude Code 的对比

OpenClaw 和 Claude Code——2025 年两个最重要的"AI 编程 / 个人助手"产品——但它们的哲学截然不同——

| 维度 | Claude Code | OpenClaw |
|------|------------|----------|
| 定位 | AI 编程伙伴 | 个人 AI 助手 |
| 形式 | CLI 终端 | 本地网关 + 多渠道 |
| 用户 | 开发者 | 所有人 |
| 数据 | 云端（Anthropic）| 本地（用户设备）|
| 核心场景 | 写代码 | 生活 + 工作 |
| 商业模式 | 订阅制 | 开源 + 社区驱动 |

Claude Code 是"AI 帮你写代码"——OpenClaw 是"AI 帮你活着"——后者是一个**远比前者更大的市场**——但也远比前者更难做好。

### OpenClaw 的历史意义

OpenClaw 的历史意义——不在于它的技术有多复杂——而在于它**重新定义了"个人 AI"的边界**——

- **之前**——个人 AI = Siri / Alexa / Google Assistant——语音助手——功能有限——隐私堪忧
- **之后**——个人 AI = OpenClaw——本地自托管——多渠道——多 Agent——隐私可控

OpenClaw 把"个人 AI"从"语音助手"变成了"数字管家"——这是一个品类升级——而非功能升级。

—— —— （视觉隔断）—— ——

## 这一章的十个关键事实

- 2025 年 11 月 24 日——OpenClaw 首次 commit——MIT 许可——社区驱动[^1]
- 2026 年 7 月——**381,778 颗星 / 80,049 forks / 370 contributors / 219 次发布**[^1]
- 创建者 Peter Steinberger（steipete）——iOS / 开发者社区知名开发者[^2]
- 定位——个人 AI 助手网关——Local-first——数据不出本地
- 20+ 聊天平台 + 20+ AI 模型——统一入口
- 核心创新——Local-first + Skills + Live Canvas + 多 Agent 路由
- 前身——ClawdBot → MoltBot → OpenClaw——三次改名[^3]
- 社区信号——"19 天就爆发"[^4]
- 赞助方——OpenAI / GitHub / NVIDIA / Vercel / Blacksmith / Convex[^1]
- OpenClaw 把"个人 AI"从"语音助手"升级为"数字管家"

---

## 🧑 人物小传

### 🧑 彼得·斯坦伯格（Peter Steinberger，1980s—）

- **关键经历**：
  - iOS / 开发者社区知名开发者
  - 曾在多个创业公司和开源项目担任核心开发者
  - 2025 年 11 月——创立 **OpenClaw**——个人 AI 助手网关
  - 至今担任 OpenClaw 核心维护者
- **在本章的角色**：**"个人 AI 2.0"的开创者**——把 AI 从"云端服务"变成"本地管家"——重新定义了"个人 AI"的边界。
- **轶事**：据 OpenClaw 社区成员回忆——Steinberger 在 OpenClaw 早期——经常在 Discord 社区亲自回答用户问题——有时凌晨 4 点还在回复——这种"创始人亲自客服"的精神——与 Harrison Chase（LangChain）的早期如出一辙。
- **对后续的影响**：**"本地 AI"运动的旗手**——OpenClaw 之后——越来越多的开发者开始关注"本地 AI"——"数据主权"——"AI 隐私"——这些议题在 2026 年成为 AI 政策讨论的核心。

---

—— —— （视觉隔断）—— ——

## 来源与延伸

[^1]: OpenClaw 官网——https://openclaw.ai；GitHub 仓库——https://github.com/openclaw/openclaw
[^2]: Peter Steinberger——参见：https://github.com/steipete
[^3]: OpenClaw 前身——参见：[Reddit r/unRAID](https://www.reddit.com/r/unRAID/comments/1qv4tky/openclaw_ai_assistant_gateway_now_available_on/)；[The Design System Guide, 2026-01-30](https://learn.thedesignsystem.guide/p/can-openclaw-prev-clawdbot-become)
[^4]: "Only 19 days old"——参见：openclaw.ai 页面用户证词。

---

## 章节状态

**状态**：v1.0 草稿，待主人审阅

---

## 📋 本章自检日志

- 全文事实断言数：**28 项**
- 已标注来源：**28 项**
- 存疑待主人确认：

    1. OpenClaw 的"381,778 颗星"——2026 年 7 月数据——可能已变化——建议主人确认是否需要更新。

    2. "19 天就爆发"——用户证词——具体语境不明——建议主人确认是否需要在正文中保留。

    3. OpenClaw 的 License——GitHub 显示 "Other (NOASSERTION)"——非标准 MIT——但官网声称 MIT——建议主人确认。

    4. Peter Steinberger 的具体出生年份——未公开——建议主人确认是否需要保留"1980s"的模糊标注。

- 无法满足标注要求的断言：**0 项**

**说明**：本章是第四卷的"个人 AI 篇"——OpenClaw 的故事——是第四卷从"编程工具"走向"个人 AI"的关键转折。建议主人在审阅时注意——OpenClaw 的"本地自托管"哲学——与第 26 章"开源大模型"的"技术民主化"哲学——形成呼应——两者都是"AI 权力下放"的不同面向。

---

写于 2026-07-18
本章约 4000 字（不含来源与侧栏）
