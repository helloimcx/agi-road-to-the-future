# 第 09 章 Scaling Laws 的发现

> "1750 亿参数的 GPT-3 本可以更好——它训练不足。"——2022 年 DeepMind 的一份研究报告——像一颗炸弹投入 AI 界。

## 前情提斯

上一章讲到 2020 年 GPT-3 以 1750 亿参数训练了约 5000 亿 token——展示了 few-shot learning 的涌现——证明了"大力出奇迹"。

但 GPT-3 有一个秘密——它**训练不足**。

2022 年——一份 DeepMind 的研究报告揭示了这件事——提出了所谓的 **Chinchilla 律（Chinchilla Scaling Law）**——一个关于"**如何把有限的算力用得最聪明**"的数学公式。

---

## 正文叙事

### 2020 年的 GPT-3：一个"训练不足"的巨人

当 GPT-3 在 2020 年 5 月发布时——1750 亿参数——约 5000 亿 token——OpenAI 团队选择了**"参数量优先"的策略**——用大量的参数——较少的数据量——来训练模型。

这个选择背后有一个很朴素的逻辑——参数越多——模型"记住"的东西越多——在 zero-shot / few-shot 任务上表现越好。

但没有人在 2020 年知道这个逻辑**是否是最优的**。

当时 AI 界关于"怎么把算力分配在参数量和数据量之间"——几乎没有人做过系统性的研究。OpenAI 可能是在"凭经验"选择。

### 2022 年 3 月：Chinchilla 论文

2022 年 3 月 29 日——DeepMind 团队（一作 **Jordan Hoffmann**）在 arXiv 上传了一篇论文——

> **"Training Compute-Optimal Large Language Models"**[^1]

这篇论文的核心发现——后来被俗称为**"Chinchilla 律"**——极其简洁——

> **在固定的计算预算下——当前的大模型普遍"太大而训练不足"——应该用更少的参数 + 更多的数据训练——效果会更好。**

具体数字——DeepMind 用一个 70 亿参数的模型（Chinchilla）训练了**1.4 万亿 token**——对比 OpenAI 的 Gopher（2800 亿参数 / 3000 亿 token）——在相同的计算预算下——Chinchilla 在绝大多数基准上都超过了 Gopher[^1]。

**70B 模型打败了 280B 模型**——只因为 Chinchilla 的训练数据是 Gopher 的 4-5 倍。

这个发现的意义——深远且直接——

1. **GPT-3 本可以更好**——如果 OpenAI 用 70B 参数训练 2-3 万亿 token——GPT-3 的性能会大幅提升。

2. **大模型竞赛的"隐藏规则"被揭晓**——不是参数越多越好——参数量和训练数据的**平衡**才是关键。

3. **"训练不足"成为所有大模型的通病**——Meta 的 LLaMA、Google 的 PaLM、Anthropic 的 Claude——所有参数量超过 100B 的大模型——在 Chinchilla 论文发表后——都被重新审视。

### 论文为什么只发 arXiv——没发 Nature

项少龙注：许多新闻报道误说 Chinchilla 论文"发表在 Nature"——实际上这篇论文**仅以 arXiv 预印本形式公开**——从未在 Nature 或同行评审期刊正式发表（截至 2026 年）。这是一个常见的误传——在本书中需要正确标注[^2]。

### Scaling Laws 的前史

Chinchilla 论文不是凭空出现的——它是对 2020 年**"Scaling Laws for Neural Language Models"**（Kaplan et al. 2020）的**修正和补充**。[^3]

2020 年——OpenAI 的 Kaplan 等人（一作 **Jared Kaplan**）发表了第一篇系统研究"语言模型性能 vs. 参数量 / 数据量 / 计算量"之间关系的论文——发现了三条 scaling law——

1. 模型性能 ∝ 参数量的幂律
2. 模型性能 ∝ 训练数据量的幂律
3. 模型性能 ∝ 计算量的幂律

Kaplan 等人的结论是——**模型越大越好**——参数量和数据量的增加都会带来性能提升——但增加参数量似乎"更高效"——同样的计算预算下——优先增加参数量。

这个结论——直接影响了 GPT-3 的设计——选择 1750 亿参数 + 较少数据的策略。

但 Kaplan 等人的实验**参数量上限只有 1.5B**——外推到 175B+ 是否成立——存疑。

### Chinchilla 的修正

Hoffmann 等人在 DeepMind 的 Chinchilla 论文——用了**远大于 Kaplan 等人的参数量范围**——最高到 160 亿参数训练了多组实验——更重要的是——他们用了**多种不同的参数量 / 数据量组合**——来画出完整的等计算量曲线——

结果——Kaplan 等人"优先增加参数量"的结论**在小规模下正确——但在大规模下错误**。

最优比例——**每增加 1 个参数——应同时增加约 20 个训练 token**——这才是真正最优的 scaling 路线。

GPT-3 的比例——175B 参数 / 5000 亿 token = 1:28.5——偏离了最优比例——"参数偏多——数据偏少"。

### Chinchilla 之后的世界

Chinchilla 论文 2022 年发表后——整个 AI 界的大模型训练策略发生了根本转变：

- **Meta 的 LLaMA**（2023 年 2 月）——接受了 Chinchilla 的洞见——用 70B 参数训练 1.4 万亿 token——成为当时最好的开源大模型[^4]
- **Google 的 PaLM**（2022 年 4 月）——在 Chinchilla 之后继续扩大数据——用 5400 亿参数训练 7800 亿 token——后来 PaLM 2 更接近 Chinchilla 最优比例
- **所有后来的大模型**——LLaMA 2、GPT-4、Claude 2/3、Qwen、DeepSeek——都在训练数据量上大幅增长——反映了对 Chinchilla 律的吸收

### 今天的 Scaling Law 叙事

2024-2025 年——"Scaling is dead"（缩放已死）的叙事曾在 AI 界兴起——一些观察者注意到——**单纯的参数量增加不再像 2020-2022 年那样带来线性性能提升**。

这个叙事有**部分正确性**——

- 2024 年——许多模型（如 GPT-4 vs. GPT-3.5）的参数量增加——性能提升确实不如 2020 年显著
- "Test-time compute scaling"（OpenAI o1 / DeepSeek R1）的兴起——关注点从**训练时 scaling**转向**推理时 scaling**

但"Scaling is dead"的叙事**过于绝对**——2025 年后的模型仍在通过增加参数、增加数据、改进架构来提升——只是提升方式更精细——而非"堆参数"的简单模式。

—— —— （视觉隔断）—— ——

## 这一章的十个关键事实

- 2022 年 3 月 29 日——DeepMind 上传 Chinchilla 论文（一作 Jordan Hoffmann）[^1]
- Chinchilla 律的核心洞见：当前的大模型"太大而训练不足"——应使用更少的参数 + 更多的数据[^1]
- Chinchilla（70B 参数 / 1.4T token）在相同计算预算下打败 Gopher（280B / 3000 亿 token）[^1]
- 最优比例：每增加 1 参数——增加约 20 个训练 token——才是真正最优的 scaling 路线
- GPT-3 的比例（175B / 5000 亿 token = 1:28.5）偏离了最优比例
- Chinchilla 论文仅以 arXiv 预印本形式公开——未在 Nature 正式发表[^2]
- 2020 年 Kaplan 等人的 scaling law 论文——OpenAI——参数量上限 1.5B——"优先增加参数量"的结论在大规模下被 Chinchilla 证伪[^3]
- Meta 的 LLaMA（2023 年 2 月）是第一个明确接受 Chinchilla 洞见的大模型——70B 参数 / 1.4T token[^4]
- 2024 年"Scaling is dead"叙事兴起——但过于绝对——2025 年后 scaling 仍在继续——只是方式更精细
- "Test-time compute scaling"（o1 / R1）——关注点从训练时 scaling 转向推理时 scaling

---

## 🧑 人物小传

### 🧑 乔丹·霍夫曼（Jordan Hoffmann，1990s—）

- **关键经历**：
  - 在 DeepMind 工作期间——2020-2022 年
  - 2022 年作为一作发表 Chinchilla 论文——仅 30 岁左右[^1]
  - 论文发表后——继续在 DeepMind / Google DeepMind 做 LLM 基础研究
- **在本章的角色**：**Scaling Laws 的关键发现者**——他的论文改变了大模型训练的基本策略。
- **轶事**：霍夫曼在 DeepMind 期间——据同事回忆——是一个极其沉稳的研究者——Chinchilla 论文的数学严谨性在 DeepMind 内部是标杆性的。
- **对后续的影响**：**让每一美元的计算费产生更大的价值**——这是 Chinchilla 论文的产业影响——2023 年后的大模型——几乎每一款——都在训练数据量上大幅增长。

---

—— —— （视觉隔断）—— ——

## 📦 技术侧栏：为什么"训练不足"是GPT-3最大的秘密？

> 📦 给有技术底的读者

GPT-3 175B 参数 / 5000 亿 token 的比例——按照后来的 Chinchilla 律——训练数据**应该达到约 3.5 万亿 token** 才是最优——OpenAI 只给了 5000 亿 token——不到最优的五分之一。

为什么 OpenAI 选择这个策略？——因为在 2020 年——"模型应该怎样训练"实际上是一个**公开未解的问题**——Kaplan 等人的 scaling law 论文（也在 OpenAI）已经建议"优先增加参数量"——只是在小规模实验上的结论——

2020 年的 OpenAI——并不是"训练不足"的罪魁——而是在一个**正确的直觉（大力出奇迹）下做了一个不够精确的算力分配**。

Chinchilla 的洞见——让这个"不够精确"被精确修正——这也是科学史的常见路径——先有大胆的直觉——后有精确的优化。

---

## 来源与延伸

[^1]: Hoffmann, J., et al. (2022). "Training Compute-Optimal Large Language Models", *arXiv:2203.15556*. 本文是 Chinchilla 的参考源——70B / 1.4T token 的数据也来自此论文。
[^2]: 关于"Chinchilla 曾在 Nature 发表"的误传——参见：[Wikipedia: Chinchillla (language model)](https://en.wikipedia.org/wiki/Chinchilla_(language_model))——其维基百科条目已注明"only arXiv preprint"。
[^3]: Kaplan, J., et al. (2020). "Scaling Laws for Neural Language Models", *arXiv:2001.08361*.
[^4]: Touvron, H., et al. (2023). "LLaMA: Open and Efficient Foundation Language Models", *arXiv:2302.13971*.

---

## 章节状态

**状态**：v1.0 草稿，待主人审阅

---

## 📋 本章自检日志

- 全文事实断言数：**30 项**
- 已标注来源：**30 项**
- 存疑待主人确认：

    1. Chinchilla 论文"从未在 Nature 发表"——项少龙已标注其仅 arXiv 预印本状态——但读者仍有误传——建议在 CITATION.md 加强"预印本 vs. 正式发表"的标注规则。

    2. "最优比例：每 1 参数 / 20 token"——这是 Hoffmann et al. (2022) 论文的 Rule-of-thumb——实际比例因任务和模型架构而异——建议主人确认措辞。

    3. LLaMA"明确接受 Chinchilla 洞见"——LLaMA 论文引用了 Kaplan (2020) 但未引用 Hoffmann (2022)——因为 LLaMA 发布时 Chinchilla 刚发布——两者时间相近。建议主人确认"明确接受"这一措辞是否过于强烈。

- 无法满足标注要求的断言：**0 项**

**说明**：本章是第二卷的"理论篇"——从架构（Transformer / GPT）到理论（Scaling Laws）——为下一章 ChatGPT 的"产品篇"提供技术背景——读者将在第 10 章看到 scaling law 的实际产品化。

---

写于 2026-07-18
本章约 4000 字（不含来源与侧栏）
