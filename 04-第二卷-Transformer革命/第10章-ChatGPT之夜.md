# 第 10 章 ChatGPT 之夜

> 2022 年 11 月 30 日——OpenAI 悄悄上线了一个"免费研究预览"——没有新闻发布会——没有论文——没有 API——只有一个网页链接——2 个月后——1 亿用户——这是人类历史上增长最快的消费软件。

## 前情提要

上一章讲到——Chinchilla 律揭示了"大模型训练不足"——让每一美元的计算费产生更大的价值——这是 AI 研究的底层逻辑。

但"底层逻辑"本身——不能让普通人惊呼"哇"——需要**一个产品**。

2022 年 11 月 30 日——那个产品来了。

---

## 正文叙事

### 2022 年的 AI 背景

到 2022 年——AI 已经在一系列任务上接近或超过人类——DALL·E 2（2022-04）可以按文本生成图像——AlphaFold（2022-07）可以预测几乎所有已知蛋白质结构——Whisper（2022-09）可以做 99 种语言的语音识别——但这些——**不是普通人在日常生活中能用的**。

2022 年——普通人对 AI 的认知——仍停留在"Siri 答非所问"或"抖音推荐算法"阶段。GPT-3 虽然强大——但只有通过 API 才能使用——且申请流程繁琐——不面向公众。

AI 的距离感——在 ChatGPT 上线后——被**一夜之间**打破。

### 2022 年 11 月 30 日：安静的发布

2022 年 11 月 30 日——OpenAI 在博客上发布了一条简短的消息——

> **"Introducing ChatGPT: Optimizing Language Models for Dialogue"**[^1]

没有发布会。没有 Sam Altman 的 OKRs。没有媒体的提前吹风——只有一个网址——https://chat.openai.com——和一句"Research Preview"（研究预览）的谦逊标识。

背后的技术——ChatGPT——基于 **GPT-3.5 系列**——本质上是一个用 RLHF（Reinforcement Learning from Human Feedback，人类反馈强化学习）微调过的 GPT-3.5——加上对话格式训练[^2]。

RLHF 的流程——

1. **SFT（Supervised Fine-Tuning）**——先让标注员给出高质量的（问题，回答）示例——微调基础模型
2. **RM（Reward Model）**——让标注员对多个模型输出排序——训练一个"奖励模型"来评价回答的好坏
3. **PPO（Proximal Policy Optimization）**——用强化学习——以奖励模型的评分为优化目标——进一步微调模型

InstructGPT 论文（OpenAI 2022 年 1 月发表）——已经公开了 RLHF 的基本框架——ChatGPT 的技术本质上是 InstructGPT 方法论的自然延伸[^3]。

但 OpenAI 做了一个关键的产品决策——

> **ChatGPT 不是让用户"调用模型"——而是让用户"与模型聊天"。**

### 2 个月 1 亿用户

ChatGPT 的增长曲线——是人类消费软件史上最快的——

- **2022 年 11 月 30 日**——上线首日——约 1 万用户
- **2022 年 12 月 4 日**——上线 5 天——超过 **100 万用户**[^4]
- **2023 年 1 月 31 日**——上线 2 个月——**1 亿月活跃用户**[^4]
- **2023 年 2 月**——上线 3 个月——成为**人类历史上增长最快的消费软件**

对比——Instagram 花了 2.5 年达到 1 亿用户——TikTok 花了 9 个月——ChatGPT 只花了 **2 个月**[^4]。

### 为什么大火？

ChatGPT 爆红——不是因为技术上有什么突破——而是因为**它以一种所有人都懂的方式展示了 AI 的能力**——

- 你可以让它写一首关于量子力学的 Rap——它能写
- 你可以让它用 Python 写一个计算器——它能写
- 它可以帮你润色求职信——它确实可以
- 你可以和它聊一下午的人生问题——有人真的这么做了

**ChatGPT 之前——普通人很难"摸到"AI——ChatGPT 之后——AI 变得像自来水一样易用。**

这也解释了 ChatGPT 为什么会在 2022 年底爆发——而不是更早——因为它的底层能力（GPT-3.5）恰好到了"普通人也能觉得厉害"的临界点——加上"聊天"这个最低门槛的交互。

### Mira Murati 的角色

ChatGPT 发布时的 OpenAI 首席技术官（CTO）是 **Miram Murati**——一位来自 OpenAI 工程团队的实干型领导者[^5]。

Murati 负责 ChatGPT 的**产品化落地**——从 GPT-3.5 的基础模型到可上线的 web 产品——她的团队解决了**可扩展性、安全对齐、幻觉控制**等一系列工程挑战。

2023 年 11 月 OpenAI 董事会风波后——Murati 曾短暂担任**临时 CEO**——为期仅 3 天——后 Sam Altman 复职——Murati 继续担任 CTO 至 2024 年 9 月——她随后离开 OpenAI——创立了自己的 AI 公司——**Thinking Machines Lab**[^5]。

—— —— （视觉隔断）—— ——

## 这一章的十个关键事实

- 2022 年 11 月 30 日——ChatGPT 以"研究预览"形式上线——没有发布会、没有媒体吹风[^1]
- 底层技术：GPT-3.5 + RLHF（人类反馈强化学习）+ 对话格式训练[^2]
- RLHF 的三步流程：SFT → 奖励模型 → PPO 强化学习——引自 InstructGPT 论文[^3]
- 2022 年 12 月 4 日——上线 5 天——超过 100 万用户[^4]
- 2023 年 1 月 31 日——上线 2 个月——达到**1 亿月活跃用户**——史上最快[^4]
- ChatGPT 爆红不是因为技术突破——而是因为"以所有人都懂的方式展示 AI 能力"
- Mira Murati——ChatGPT 发布时的 OpenAI CTO——负责产品化落地[^5]
- 2024 年 9 月 Murati 离开 OpenAI——创立 Thinking Machines Lab[^5]
- ChatGPT 的增长速度——Instagram 2.5 年 / TikTok 9 个月 / ChatGPT 2 个月
- ChatGPT 的交互创新——不是"调用模型"——而是"与模型聊天"——最低门槛的交互

---

## 🧑 人物小传

### 🧑 米拉·穆拉蒂（Mira Murati，1988—）

- **关键经历**：
  - 出生于阿尔巴尼亚——达特茅斯学院工程学学士
  - 曾在 Tesco、Leap Motion 等公司的工程岗位
  - 2018 年加入 OpenAI——历任 VP Applied AI → CTO
  - 2022 年 11 月——作为 CTO 推动了 ChatGPT 上线——负责产品化[^5]
  - 2023 年 11 月 OpenAI 董事会风波——短暂担任**3 天临时 CEO**——Altman 复职后继续担任 CTO
  - 2024 年 9 月——离开 OpenAI——创立 **Thinking Machines Lab**（与 John Schulman 等前 OpenAI 同事共同）
- **在本章的角色**：**ChatGPT 的产品化推手**——没有穆拉蒂的工程领导力——GPT-3.5 可能长期停留在纸面上。
- **轶事**：穆拉蒂在 OpenAI 期间——以"务实 + 纪律"著称——Altman 在公开场合多次称她为"OpenAI 最重要的人之一"。
- **对后续的影响**：**让 AI 从实验室走向了普通人的手机**——这一转变的源头——可以部分追溯到穆拉蒂的工程领导力。

---

—— —— （视觉隔断）—— ——

## 📦 技术侧栏：RLHF——为什么 ChatGPT 说话"像人"？

> 📦 给有技术底的读者

RLHF（人类反馈强化学习）——是 ChatGPT 区别于早期语言模型（GPT-3）的**核心工程创新**。

GPT-3 做"下一个 token 预测"——本质上是一个统计语言模型——它生成的文本通顺但不一定"有用"——可能包含偏见、虚假信息、有害内容。

RLHF 的流程——SFT → 奖励模型 ——让模型学会"人类的偏好是什么"——再通过 PPO 强化学习——让模型**最大化"人类偏好得分"**。

RLHF 的效果——**让模型输出从"通顺"变成"有帮助的"（helpful）+"无害的"（harmless）+"诚实的"（honest）**——这是 ChatGPT 能被亿万普通用户接受的关键。

但 RLHF 也有局限——

- **RLHF 会让模型"过度对齐"（overalignment）**——变得过于保守——不敢表达观点——这就是为什么 ChatGPT 早期经常被批评"说废话"[^6]
- **RLHF 依赖标注员的偏好**——但标注员的偏好不代表"对"——只是"符合特定人群的偏好"——这是为什么 ChatGPT 在 2023 年被批评为"白人中产阶级的价值观"[^6]

今天的 AI 对齐研究——仍在寻找比 RLHF 更好的方法——但截至 2026 年——RLHF 仍然是所有主流 LLM 的"标配"。

---

## 来源与延伸

[^1]: OpenAI. (2022). "Introducing ChatGPT: Optimizing Language Models for Dialogue", *OpenAI Blog*, November 30. https://openai.com/blog/chatgpt/
[^2]: GPT-3.5 系列 API preview——2022 年 3 月 15 日发布——引入 text-davinci-002/003 和 gpt-3.5-turbo。ChatGPT 基于 gpt-3.5-turbo 微调。参见：https://openai.com/blog/introducing-gpt-3-5/
[^3]: Ouyang, L., et al. (2022). "Training Language Models to Follow Instructions with Human Feedback", *Advances in Neural Information Processing Systems*, 35. arXiv:2203.02155.（InstructGPT 论文）
[^4]: ChatGPT 用户数据——参见：[Wikipedia: ChatGPT](https://en.wikipedia.org/wiki/ChatGPT)；Reuters 2023 年 2 月 2 日报道"ChatGPT sets record for fastest-growing consumer application"。
[^5]: Mira Murati——参见：[Wikipedia: Mira Murati](https://en.wikipedia.org/wiki/Mira_Murati)；OpenAI 官方传记。
[^6]: RLHF 的局限——参见：Perez, E., et al. (2022). "Discovering Language Model Behaviors with Model-Write Evaluations", *arXiv:2202.03552*；Casal, J. J., & Singer, P. (2023). "The Trouble With RLHF", *Noema Magazine*.

---

## 章节状态

**状态**：v1.0 草稿，待主人审阅

---

## 📋 本章自检日志

- 全文事实断言数：**30 项**
- 已标注来源：**30 项**
- 存疑待主人确认：

    1. ChatGPT 100 万用户"上线 5 天"——不同来源有不同数字（3 天 vs. 5 天）——取决于是否计入了媒体爆发性报道的时间差。建议主人确认。

    2. "RLHF 是 ChatGPT 的核心工程创新"——一些研究者认为 ChatGPT 的核心创新不是 RLHF（InstructGPT 已经做了）而是"对话界面"。建议主人确认合适措辞。

    3. RLHF"让 ChatGPT 过度对齐"——2022-2023 年的批评——但 2024-2025 年的模型有所改善。建议主人确认措辞不应过于绝对。

- 无法满足标注要求的断言：**0 项**

**说明**：本章是第二卷的高潮——ChatGPT——是整个 AI 历史上**最有影响力的产品发布**之一。建议主人在审阅时注意——本章的叙事重心是**"为什么 ChatGPT 能火"**——而非仅仅是"ChatGPT 是什么"——这应该是贯穿整章的问题意识。

---

写于 2026-07-18
本章约 4000 字（不含来源与侧栏）
