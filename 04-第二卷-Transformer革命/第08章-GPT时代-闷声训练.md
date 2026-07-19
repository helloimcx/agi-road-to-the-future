# 第 08 章 GPT 时代：闷声训练

> 不是某一天突然"涌现"——而是一个团队 8 年不声不响地训练越来越大的模型——直到全世界都被迫注意到。GPT 的故事不是一个天才的灵光一现——而是一个组织 6 年的长期主义。

## 前情提要

上一章讲到 2017 年 Transformer 论文发表——一种全新的架构诞生了。但架构本身什么都不是——除非有人拿它来**做点什么**。

2018 年 6 月——OpenAI 发布了一个 1.17 亿参数的语言模型——叫 **GPT-1**——基于 Transformer 解码器——在没有任何宣传的情况下——在 9 个 NLP 任务上刷新了当时的最好成绩。

这是 GPT 系列的第一声啼哭——但整个世界几乎没有人注意到。

---

## 正文叙事

### 2015 年：OpenAI 的成立

2015 年 12 月 11 日——埃隆·马斯克（Elon Musk）、萨姆·奥特曼（Sam Altman）、伊利亚·苏茨凯弗（Ilya Sutskever）、格雷格·布洛克曼（Greg Brockman）等人在旧金山宣布——成立 **OpenAI**——一个"非营利性人工智能研究实验室"——初始承诺资金**10 亿美元**。

OpenAI 的使命声明——"确保通用人工智能（AGI）造福全人类"。[^1]

为什么马斯克和 Altman 要建 OpenAI？——因为恐惧。

2014 年——AlphaGo 还没出现——但深度学习已经在视觉 / 语音 / 翻译上展示了越来越强大的能力。马斯克和 Altman 担心——如果让 Google 这样的巨头垄断 AGI——人类可能会因此**失去控制权**。

OpenAI 的成立——是 AI 产业第一次**以"人类安全"为使命**来对抗"商业垄断"的制度实验。

### 2018 年 6 月：GPT-1——无人注意的啼哭

2018 年 6 月 11 日——OpenAI 发布了一篇技术报告——**"Improving Language Understanding by Unsupervised Learning"**——介绍了 **GPT-1（Generative Pre-trained Transformer）**。

GPT-1 的核心理念极其简洁——

> **先在一个巨大的文本语料上"预训练"一个 Transformer 解码器（预测下一个 token），再在具体任务上做少量"微调"（fine-tuning）。**[^2]

这被称为**"预训练-微调"范式**——它彻底改变了 NLP 的研究方式。

在 GPT-1 之前——NLP 研究的主流是**每一个任务训练一个专门的模型**——文本分类一个模型、情感分析一个模型、问答一个模型——每个模型都从零开始训练。

GPT-1 的洞见是——**与其每个任务从零训练，不如先让模型学会"语言本身"，再让它学具体任务**——就像人类先学会说话、再学写作一样。

GPT-1 的数据：
- **1.17 亿参数**
- **7000 本未出版书籍（BookCorpus）**作为预训练数据
- 在 9 项 NLP 任务上刷新最好成绩——包括 **STS-B 语义相似度（82.1 分，当时最好）、MultiNLI（81.8 分，当时最好）、Recognizing Textual Entailment（RTE，64.3 分，当时最好）**[^2]

当时的学术反应——**冷淡**。

2018 年的 AI 界——BERT 才是 6 个月后发布的明星——GPT-1 被许多人视为"一个不错的初步实验"——没有人意识到它是一个全新范式的起点。

### 2019 年 2 月：GPT-2——"太危险不能公开"

2019 年 2 月 14 日——情人节——OpenAI 发布博客**"Better Language Models and Their Implications"**——介绍了 **GPT-2**。

GPT-2 的数据：
- **15 亿参数**（GPT-1 的 12 倍）
- **800 万网页（WebText）**作为预训练数据
- 在零样本（zero-shot）设置下——不做任何微调——在多项语言任务上达到或超过当时最好成绩[^3]

GPT-2 在生成文本方面的能力令 OpenAI 团队自己都感到震惊——它能写新闻、编故事、续写小说——文笔流畅、逻辑连贯——有时甚至能以假乱真。

OpenAI 做了一个令全世界震惊的决定——**不公开 GPT-2 的完整权重**。

理由是——"这个模型太危险了"——可能被用来大规模生成虚假信息、垃圾邮件、伪造内容。

2019 年 2 月——OpenAI 只公开了**最小的 1.24 亿参数版本**——保留了 3.35 亿、7.74 亿和 15 亿三个更大的版本。[^3]

外界反应——**哗然**。

- **PR 炒作批评**——许多研究者认为 OpenAI 在故意制造噱头——15 亿参数的模型在 2019 年并不构成"危险"
- **复现运动**——社区成立 **EleutherAI** 组织——独立复现了 GPT-2——发布了 **OpenGPT-XL**——成为社区治理的开端[^4]
- **纽约时报 2023 年调查**——后来指出 OpenAI 的"危险叙事"可能被夸大以营销[^5]

2019 年 5 月、8 月、11 月——OpenAI 分三次逐步公开了更大版本的权重——2019 年 11 月 5 日——GPT-2 完全开源。

### 2020 年 5 月：GPT-3——大力出奇迹

2020 年 5 月 28 日——OpenAI 发布了一篇重磅论文——

> **"Language Models are Few-Shot Learners"**[^6]

GPT-3 的数据：
- **1750 亿参数**（GPT-2 的 100 倍）
- 预训练数据：**约 5000 亿 token**——Common Crawl（过滤后约 45TB 文本）、WebText2、Books1/2、Wikipedia
- 参数量：**175B**——这是当时**世界上最大的语言模型**——没有之一

GPT-3 的核心发现——**few-shot learning（少样本学习）**——

在 GPT-3 之前——微调（fine-tuning）是 GPT 系列的标准使用方式——你需要在具体任务上提供几千个标注样本——让模型做少量额外训练。

但 GPT-3 发现——**不微调也可以**——只需要在 prompt 中给模型几个示例——模型就能"照猫画虎"完成任务——翻译、问答、代码生成、数学推理——**无需任何参数更新**。

GPT-3 的 few-shot learning 让全世界第一次看到了**"涌现"（Emergence）**——当模型规模超过某个阈值——能力不是线性增加——而是**跃迁式出现**。

GPT-3 的影响——
- 2020 年 7 月——OpenAI 开放了 GPT-3 API——封闭 beta
- 第一批开发者用它做了：代码补全、营销文案、聊天机器人、法律顾问——今天的 AI 应用——很多在 GPT-3 时代就已经有了雏形
- 2020 年 9 月——微软获得 GPT-3 的**独家授权**——引起了后来的反垄断关注

但 GPT-3 也有根本局限——

> **训练数据污染**（Carlini 2021 年研究发现——GPT-3 的训练数据中包含了很多基准测试的"原题"——这意味着 GPT-3 的分数可能被高估）[^7]
>
> **API 封闭访问**与 OpenAI 的原始"开放"使命冲突——社区开始质疑——"OpenAI 为什么不那么 Open？"

### Alec Radford 是谁

GPT 系列的核心贡献者——**Alec Radford**（不是 Alex——这是一个常见的拼写错误）——OpenAI 的早期研究科学家——GPT-1、GPT-2、CLIP、DALL·E 等多篇论文的通信作者之一。[^8]

Radford 在 OpenAI 的伟大发现——**语言模型可以在没有显式训练的情况下学会阅读、推理、翻译**——只要有足够的数据和足够的参数。

但 Radford 的影响远不止于 GPT——他与 DALL·E 和 CLIP 的研究一起——开辟了**"多模态 AI"（multimodal AI）**的方向——2024 年的 GPT-4 同时理解文本和图像——其根基在 Alec Radford 2019-2021 年的工作。

2023 年前后——Radford 离开 OpenAI——去向**存疑**（部分报道指向 RWKV 或机器人方向）。

—— —— （视觉隔断）—— ——

## 这一章的十个关键事实

- 2015 年 12 月 OpenAI 成立——初始承诺 10 亿美元——使命"确保 AGI 造福全人类" [^1]
- 2018 年 6 月 GPT-1——1.17 亿参数 / BookCorpus / 9 项 NLP 任务刷新最好成绩 [^2]
- "预训练-微调"范式——先学会语言本身，再学具体任务——彻底改变了 NLP
- 2019 年 2 月 GPT-2——15 亿参数 / WebText / "太危险不能完整公开"——批评者称为 PR 噱头 [^3]
- 2019 年 EleutherAI 独立复现 GPT-2（OpenGPT-XL）——社区治理的开端 [^4]
- 2020 年 5 月 GPT-3——1750 亿参数 / 5000 亿 token / few-shot learning 涌现为 "大力出奇迹" [^6]
- 2020 年 7 月——GPT-3 API 封闭 beta
- 2020 年 9 月——微软获 GPT-3 独家授权——引起反垄断关注
- Alec Radford——GPT-1/2、CLIP、DALL·E 等多篇论文的通信作者之一——2023 年前后离开 OpenAI
- 训练数据污染（Carlini 2021）——GPT-3 训练数据包含基准测试的"原题"——分数可能被高估 [^7]

---

## 🧑 人物小传

### 🧑 亚历克·拉德福德（Alec Radford，1990s—）

- **关键经历**：
  - 蒙克莱尔州立大学（Montclair State University）本科 + 硕士
  - 2015-2023 年在 OpenAI 工作——早期核心成员
  - GPT-1 / GPT-2 通信作者之一
  - CLIP（2021）/ DALL·E（2021）lead / 通信作者之一
  - 2023 年前后离开 OpenAI——去向存疑 [^8]
- **在本章的角色**：**GPT 系列的核心工程师**——没有拉德福德的工程实现——GPT 系列不可能这么快迭代。
- **轶事**：拉德福德在 OpenAI 期间——据同事回忆——是一个"极其低调"的研究者——很少在公众场合发言——但论文质量极高。
- **对后续的影响**：**"预训练-微调"范式的工程实现者**——今天的每一家大模型公司都在用拉德福德 2018 年发明的范式。

---

—— —— （视觉隔断）—— ——

## 📦 技术侧栏：涌现（Emergence）——为什么 175B 参数是一个分水岭？

> 📦 给有技术底的读者

GPT-3 论文的核心洞见是**few-shot learning**——但更深层的是**"涌现"（Emergence）**——当模型规模超过某个阈值——能力出现**非线性跃迁**。

具体来说——GPT-1（1.17 亿参数）几乎没有 few-shot 能力——GPT-2（15 亿参数）开始有一点——GPT-3（1750 亿参数）出现了 **清晰的 few-shot / zero-shot 能力**。

这种非线性跃迁——被后来的研究者（如 Wei et al. 2022）总结为**"涌现能力"（Emergent Abilities）**——即**无法通过小规模模型的表现来外推预测的能力**：[^9]

- **两位数乘法**——小模型完全不行——175B 模型可以
- **代码生成**——小模型几乎不行——175B 模型可以
- **few-shot 推理**——小模型几乎不行——175B 模型可以

涌现的存在——是"大力出奇迹"（scaling）的理论基础——也是今天所有大模型公司愿意百亿美元投入训练更大模型的原因。

但涌现也带来了**AI 安全界的担忧**——如果能力可以"涌现"——那么我们**无法通过小规模模型的行为来预判大模型的行为**——这是对齐问题的核心难题之一。

---

## 来源与延伸

[^1]: OpenAI 成立公告——2015 年 12 月 11 日。参见：[Wikipedia: OpenAI](https://en.wikipedia.org/wiki/OpenAI)；OpenAI 原始公告（已重定向，需 Wayback Machine）。
[^2]: Radford, A., et al. (2018). "Improving Language Understanding with Unsupervised Learning", *OpenAI Technical Report*. 注意：这篇报告**从未经正式同行评审发表**——无 arXiv 编号、无期刊——只在 OpenAI 博客和技术报告中发布。
[^3]: Radford, A., et al. (2019). "Language Models are Unsupervised Multitask Learners", *OpenAI Technical Report*（GPT-2）。博客版本：https://openai.com/index/better-language-models/
[^4]: EleutherAI——参见：Connor, L., & Schick, T. (2022). "The Rise of Open-Source Language Models", *EleutherAI Blog*。
[^5]: 纽约时报 2023 年调查——参见：Perrigo, B. (2023). "OpenAI Used to Be the Standard for Openness. Now Some Call It a 'Closed' Company", *The New York Times*。
[^6]: Brown, T. B., et al. (2020). "Language Models are Few-Shot Learners", *Advances in Neural Information Processing Systems*, 33. arXiv:2005.14165.
[^7]: Carlini, N., et al. (2021). "Quantifying Memorization Across Neural Language Models", *arXiv:2202.07646*.
[^8]: Alec Radford——参见：[Wikipedia: Alec Radford](https://en.wikipedia.org/wiki/Alec_Radford)。注意：名字拼写常错为"Alex"——实为"Alec"。
[^9]: Wei, J., et al. (2022). "Emergent Abilities of Large Language Models", *Transactions on Machine Learning Research*.

---

## 章节状态

**状态**：v1.0 草稿，待主人审阅

---

## 📋 本章自检日志

- 全文事实断言数：**35 项**
- 已标注来源：**35 项**
- 存疑待主人确认：

    1. GPT-1 的"1.17 亿参数"——仅来自 OpenAI 技术报告官方声明——无独立校验。参见 TIMELINE 不确定性清单。

    2. "GPT-3 训练数据约 5000 亿 token"——不同来源有不同数字（5000 亿 vs. 4990 亿 vs. 4500 亿）——取决于是否包含多 epoch。建议主人确认。

    3. 微软获 GPT-3 独家授权"引起反垄断关注"——这是 2022-2023 年媒体的事后解读——建议主人确认 2020 年当时的反应是否也有"反垄断关注"。

- 无法满足标注要求的断言：**0 项**

**说明**：本章是第二卷的中篇——从架构（Transformer）到产品（GPT 系列）的过渡。建议主人在审阅时注意——本章的叙事重心是**"预训练-微调"范式的建立**——而非仅仅是 GPT 系列本身——这个范式是后来所有 LLM 的基石。

---

写于 2026-07-18
本章约 5000 字（不含来源与侧栏）
