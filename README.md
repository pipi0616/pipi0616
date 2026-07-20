<div align="center">

# Shaopei Ye · 叶少培

**Computational biologist working on clinical variant interpretation**
*Protein language models · machine learning · rare-disease genomics*

Universitat de Barcelona, Spain

[![English](https://img.shields.io/badge/📖_English-Current-2ea44f?style=for-the-badge)](#shaopei-ye--叶少培)
[![简体中文](https://img.shields.io/badge/📖_简体中文-点击切换-lightgrey?style=for-the-badge)](#中文简介)

[![ORCID](https://img.shields.io/badge/ORCID-0009--0006--3598--0469-A6CE39?style=flat-square&logo=orcid&logoColor=white)](https://orcid.org/0009-0006-3598-0469)
[![Email](https://img.shields.io/badge/Email-shaopeiye55%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:shaopeiye55@gmail.com)
[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-ee4c2c?style=flat-square&logo=pytorch&logoColor=white)](https://pytorch.org/)

</div>

---

## What I work on

Roughly 30,000 missense variants in rare-disease genes sit in ClinVar labelled "uncertain significance." For a family, that is neither a diagnosis nor an all-clear. Expert panels curate a few hundred per year. The gap is not closing.

I build machine-learning systems that close it — and, more importantly, that a clinical geneticist can actually audit. Across four projects the recurring theme is the same: **general-purpose predictors give you one number, and clinical decisions need more than one number.** They need direction of effect, quantitative severity, graded evidence with citations, and confidence that updates as the databases grow.

Two of these are peer-review accepted, one placed **first in a blind international competition**, and all four are open source.

---

## Projects

```mermaid
flowchart LR
    R(("Clinical variant<br/>interpretation"))

    R --> H["🧬 Hearing loss"]
    R --> E["⚡ Epilepsy"]
    R --> P["📊 Pan-protein"]

    H --> H1["HEARS-LM<br/>domain-adapted protein LM<br/>thermodynamic transfer"]
    H --> H2["OtoVCE<br/>LLM evidence layer<br/>auditable ACMG points"]
    E --> E1["SeizeVar<br/>mechanism direction<br/>gain vs loss of function"]
    P --> P1["QAFI<br/>quantitative functional impact<br/>CAGI7 rank 1"]

    style R fill:#2d3748,stroke:#1a202c,color:#fff
    style H1 fill:#e8f4f8,stroke:#4a90a4
    style H2 fill:#e8f4f8,stroke:#4a90a4
    style E1 fill:#f8e8f0,stroke:#a44a7a
    style P1 fill:#f0f4e8,stroke:#7a9a4a
```

| Project | What it does | Headline | Status |
|---|---|---|---|
| **[SeizeVar](https://github.com/pipi0616/seizevar)** | Predicts whether an epilepsy variant causes **gain or loss** of channel function — the distinction that flips drug choice | Mechanism AUROC **0.736** where AlphaMissense scores 0.428 | ✅ **Clinical Genetics** |
| **[OtoVCE](https://github.com/pipi0616/OtoVCE)** | Uses an LLM as a **graded evidence extractor**, never a classifier; every call traces to a verified citation | **0 hallucinations** across 3,185 cited PMIDs; AUC 0.997 | ✅ **Frontiers in Genetics** |
| **[HEARS-LM](https://github.com/pipi0616/hears-lm)** | ESM-2 adapted to inner-ear biology with a thermodynamic auxiliary objective | ρ **0.826** on genes never seen during ΔΔG supervision | 📄 Under review |
| **[QAFI](https://github.com/pipi0616/QAFI)** | Predicts **how much function is left**, not just pathogenic/benign | 🥇 **CAGI7 rank 1** on the LPL challenge, all four metrics | 🏆 Competition-validated |

<details>
<summary><b>A bit more on each →</b></summary>

<br/>

**SeizeVar** — In monogenic epilepsy, *SCN1A* loss-of-function variants are worsened by sodium-channel blockers while *SCN8A* gain-of-function variants are an indication for them. Same drug, opposite direction. Existing tools return a single pathogenicity score that performs *at chance* on this task. SeizeVar treats direction as its own supervised problem and adds dynamic evidence features recomputed against live ClinVar at inference time, so predictions improve as the database grows without retraining. 45,143 variants end to end; 29,293 VUS prospectively scored.

**OtoVCE** — The obvious way to use an LLM here is to ask it to classify the variant. That produces unauditable opinions and performs badly (50–59 % sensitivity when prompted directly). OtoVCE instead confines the LLM to one job: read the literature and grade what it finds against the published Brnich rubric. Classification stays with a deterministic Bayesian engine. Cost is USD 0.0004 per variant.

**HEARS-LM** — Trained entirely on an Apple laptop in ~4 hours. Its interesting result is transfer: a FoldX thermodynamic auxiliary objective generalises to 10 genes withheld from that supervision at ρ 0.826, and it prospectively anticipates ClinVar reclassifications 16 months early. It also ships an adversarial self-audit documenting where it *loses* — including a retracted headline finding.

**QAFI** — Developed at VHIR Barcelona. CPU-only gradient boosting on 28 interpretable features, matching EVE and ESM-1v on 393 protein domains and beating AlphaMissense by a wide margin — no GPU, no pretrained language model. Validated blind at CAGI7, where it ranked first on two challenges.

</details>

---

## Publications

**Peer-reviewed, accepted**

- Ye S., Chen P. *From pathogenicity to mechanism: a variant interpretation framework for monogenic epilepsy.* **Clinical Genetics**, 2026.
- Ye S., Wang L., Chen P. *OtoVCE: a mechanism-aware language-model evidence layer for hereditary hearing-loss variant interpretation.* **Frontiers in Genetics**, 2026.

**Under review**

- Ye S., Chen P. *HEARS-LM: a hearing-loss-specialized protein language model integrating molecular biophysics for clinical variant interpretation.*

**Selected presentations**

- 🎤 **CAGI7**, Boston, June 2025 — oral talk, *Variant Impact Prediction via the QAFI family* (team CLINTRABI, **rank 1** on the LPL challenge)
- 🖼️ 8th Annual Mutational Scanning Symposium, Barcelona, 2025 · ELIXIR 3D-BioInfo / 3DSig, 2025 · VIG Porto, 2024 · CNAG Symposium Barcelona, 2023–2025

---

## Technical focus

| Area | |
|---|---|
| **Protein language models** | ESM-2 fine-tuning · LoRA / PEFT parameter-efficient adaptation · cross-attention fusion of embeddings with tabular biology · zero-shot masked-marginal scoring |
| **Classical ML** | Gradient boosting · random forests · two-stage residual models · ensemble fusion · calibration and selective prediction |
| **LLM systems** | Structured extraction with enforced JSON schemas · prompt ensembling · retrieval over PubMed / PMC / LitVar2 · hallucination auditing · multi-agent debate architectures |
| **Clinical genomics** | ACMG/AMP criteria · ClinGen VCEP specifications · Tavtigian Bayesian point frameworks · ClinVar, gnomAD, DVD, MaveDB, AlphaFold |
| **Engineering** | Reproducible multi-stage pipelines · leakage auditing · API caching and resumable jobs · publication figure systems · bootstrap statistics |

**What I care about methodologically:** leakage control that is *proven* rather than asserted, benchmarks that are not gamed by allele frequency, and reporting the numbers that make the method look worse alongside the ones that make it look good. Every one of these repositories documents where its model fails.

---

## Contact

📧 [shaopeiye55@gmail.com](mailto:shaopeiye55@gmail.com) · 🆔 [ORCID 0009-0006-3598-0469](https://orcid.org/0009-0006-3598-0469)

*Open to positions in computational biology, ML for genomics, and clinical variant interpretation.*

<br/>

---

<div align="center">

## 🌏 中文版本 / Chinese Version

**点击下方展开中文简介 · Click below to expand the Chinese version**

</div>

<details>
<summary><h3>👉 中文简介（点击展开 / Click to expand）</h3></summary>

<br/>

<div align="center">

# 叶少培 · Shaopei Ye

**从事临床变异解读研究的计算生物学者**
*蛋白质语言模型 · 机器学习 · 罕见病基因组学*

西班牙巴塞罗那大学（Universitat de Barcelona）

[![English](https://img.shields.io/badge/📖_English-点击切换-lightgrey?style=for-the-badge)](#shaopei-ye--叶少培)
[![简体中文](https://img.shields.io/badge/📖_简体中文-当前-2ea44f?style=for-the-badge)](#中文简介)

</div>

---

## 我在做什么

ClinVar 中约有三万个罕见病基因的错义变异被标注为"意义未明"。对一个家庭来说，这既不是诊断，也不是排除。而专家小组每年只能审校几百个——这个缺口并没有在缩小。

我构建的机器学习系统正是为了填补这个缺口，而且更重要的是：**让临床遗传学家能够真正审查它的每一步推理**。贯穿四个项目的主线是同一个判断：**通用预测工具只给你一个数字，而临床决策需要的远不止一个数字。** 它需要效应方向、定量的严重程度、带文献引用的分级证据，以及随数据库增长而自动更新的置信度。

其中两项已被同行评审接收，一项在**国际盲法竞赛中获得第一名**，四个项目全部开源。

---

## 项目

```mermaid
flowchart LR
    R(("临床变异解读"))

    R --> H["🧬 听力损失"]
    R --> E["⚡ 癫痫"]
    R --> P["📊 泛蛋白"]

    H --> H1["HEARS-LM<br/>领域适配蛋白质语言模型<br/>热力学迁移"]
    H --> H2["OtoVCE<br/>大模型证据抽取层<br/>可审计的 ACMG 分值"]
    E --> E1["SeizeVar<br/>机制方向判定<br/>功能获得 vs 功能缺失"]
    P --> P1["QAFI<br/>功能影响定量评估<br/>CAGI7 第一名"]

    style R fill:#2d3748,stroke:#1a202c,color:#fff
    style H1 fill:#e8f4f8,stroke:#4a90a4
    style H2 fill:#e8f4f8,stroke:#4a90a4
    style E1 fill:#f8e8f0,stroke:#a44a7a
    style P1 fill:#f0f4e8,stroke:#7a9a4a
```

| 项目 | 解决什么问题 | 核心结果 | 状态 |
|---|---|---|---|
| **[SeizeVar](https://github.com/pipi0616/seizevar)** | 判断癫痫变异导致通道**功能获得还是缺失**——这个区别直接决定用药方向 | 机制判定 AUROC **0.736**，而 AlphaMissense 仅 0.428 | ✅ **Clinical Genetics** |
| **[OtoVCE](https://github.com/pipi0616/OtoVCE)** | 把大模型用作**分级证据抽取器**而非分类器；每条判定都可追溯到经核实的文献 | 3,185 条引用文献**零幻觉**；AUC 0.997 | ✅ **Frontiers in Genetics** |
| **[HEARS-LM](https://github.com/pipi0616/hears-lm)** | 用热力学辅助目标把 ESM-2 适配到内耳生物学 | 在从未参与 ΔΔG 监督的基因上 ρ **0.826** | 📄 审稿中 |
| **[QAFI](https://github.com/pipi0616/QAFI)** | 预测**还剩多少功能**，而不只是致病/良性 | 🥇 **CAGI7 LPL 挑战赛第一名**，四项指标全部第一 | 🏆 竞赛验证 |

<details>
<summary><b>每个项目的更多细节 →</b></summary>

<br/>

**SeizeVar** — 在单基因癫痫中，*SCN1A* 功能缺失变异会被钠通道阻滞剂加重，而 *SCN8A* 功能获得变异恰恰是该药的适应证。同一种药，相反的方向。现有工具只给出单一致病性分数，在这个任务上表现*等同随机*。SeizeVar 把方向判定作为独立的监督任务，并引入在推理时针对最新 ClinVar 重新计算的动态证据特征——数据库增长时预测能力随之提升，无需重新训练。端到端处理 45,143 个变异，前瞻性打分 29,293 个 VUS。

**OtoVCE** — 使用大模型最直觉的做法是让它直接做分类判定。但那会产生无法审计的意见，而且效果很差（直接提示时灵敏度仅 50–59%）。OtoVCE 把大模型限定在一件事上：阅读文献，并依据已发表的 Brnich 规范为所读内容定级。分类判定始终交给确定性贝叶斯引擎。单个变异成本 0.0004 美元。

**HEARS-LM** — 完全在一台苹果笔记本上训练完成，耗时约 4 小时。其最有价值的结果是迁移能力：FoldX 热力学辅助目标能泛化到 10 个未参与该监督的基因（ρ 0.826），并能比专家提前 16 个月预判 ClinVar 的重分类。项目还附带一份对抗性自查日志，明确记录模型*失败*的地方——包括一项被主动撤回的主结果。

**QAFI** — 在巴塞罗那 VHIR 研究院完成。纯 CPU 的梯度提升 + 28 个可解释特征，在 393 个蛋白结构域上与 EVE、ESM-1v 持平，大幅领先 AlphaMissense——不用 GPU，不用预训练语言模型。在 CAGI7 盲法评测中，两个挑战赛均获第一。

</details>

---

## 论文发表

**已被同行评审接收**

- Ye S., Chen P. *From pathogenicity to mechanism: a variant interpretation framework for monogenic epilepsy.* **Clinical Genetics**, 2026.
- Ye S., Wang L., Chen P. *OtoVCE: a mechanism-aware language-model evidence layer for hereditary hearing-loss variant interpretation.* **Frontiers in Genetics**, 2026.

**审稿中**

- Ye S., Chen P. *HEARS-LM: a hearing-loss-specialized protein language model integrating molecular biophysics for clinical variant interpretation.*

**主要学术报告**

- 🎤 **CAGI7**，波士顿，2025 年 6 月 —— 口头报告，*Variant Impact Prediction via the QAFI family*（CLINTRABI 团队，LPL 挑战赛**第一名**）
- 🖼️ 第八届突变扫描年会，巴塞罗那，2025 · ELIXIR 3D-BioInfo / 3DSig，2025 · VIG 波尔图，2024 · CNAG 研讨会巴塞罗那，2023–2025

---

## 技术方向

| 领域 | |
|---|---|
| **蛋白质语言模型** | ESM-2 微调 · LoRA / PEFT 参数高效适配 · 嵌入与表格化生物学特征的交叉注意力融合 · 零样本掩码边际打分 |
| **经典机器学习** | 梯度提升 · 随机森林 · 两阶段残差模型 · 集成融合 · 校准与选择性预测 |
| **大模型系统** | 强制 JSON 模式的结构化抽取 · 提示词集成 · PubMed / PMC / LitVar2 检索 · 幻觉审计 · 多智能体辩论架构 |
| **临床基因组学** | ACMG/AMP 判据 · ClinGen VCEP 规范 · Tavtigian 贝叶斯计分框架 · ClinVar、gnomAD、DVD、MaveDB、AlphaFold |
| **工程能力** | 可复现的多阶段流程 · 数据泄漏审计 · API 缓存与断点续跑 · 出版级图表系统 · 自助法统计 |

**方法论上我在意的事：** 数据泄漏管控必须是*被证明的*而非口头声明的；基准测试不能被等位基因频率钻空子；把让方法显得难看的数字和让它显得漂亮的数字一并报告。以上每一个仓库都记录了自身模型失效的地方。

---

## 联系方式

📧 [shaopeiye55@gmail.com](mailto:shaopeiye55@gmail.com) · 🆔 [ORCID 0009-0006-3598-0469](https://orcid.org/0009-0006-3598-0469)

*正在寻找计算生物学、基因组学机器学习、临床变异解读方向的职位机会。*

</details>
