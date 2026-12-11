---
title: "OpRaptor: Risk-Guided Agentic Testing for ML Operators (EuroSys 2027 Under Review)"
date: "2026-12-09"
category: "Research"
excerpt: "Empirical study of 555 CANN precision bugs + risk-guided agentic testing across CPU/GPU/NPU: 126 issues filed, 91 fix PRs merged upstream, adopted by internal QA teams."
---

> **Venue / Status**: EuroSys 2027 (Under Review, First Author) + CANN Open-Source Ecosystem Contributor  
> **Authors**: **Yujie Huang**, Guangba Yu, Yuedong Zhong, Michael R. Lyu

---

## 中文介绍：面向 AI 芯片算子生态的质量保障与社区影响

### 1. 企业痛点（Business & Infra Pain Point）
在异构 AI 芯片（如昇腾 NPU / GPU）的底层软件栈中，**算子数值精度缺陷（Numerical Precision Defects）**是最隐蔽、破坏力最强的隐患之一：
- **静默错误（Silent Data Corruption）**：算子不报错、不崩溃，却在特定 shape、tiling 对齐或低精度/混合精度（FP16/BF16）组合下输出错误数值，导致万卡训练发散或线上推理质量劣化。
- **传统测试盲目且低效**：算子参数空间巨大，随机 Fuzzing 很难命中多条件叠加的真实缺陷边界。

### 2. 核心架构与工程实践（Architecture & Engineering Rigor）
- **实证缺陷模式库**：系统分析了昇腾 CANN 五个开源算子仓中 **555 个已确认的精度故障**，归并提炼出 **6 大类、31 个可复用的触发子类**（其中 33.2% 涉及低精度/混合精度，24.3% 涉及 tiling 对齐，且 **67.7% 由多个触发条件叠加引发**）。
- **风险引导的 Agentic 测试（OpRaptor）**：结合**缺陷触发模式库**与**算子源码特征**，由 Planner 按风险动态分配测试预算，形成“输入生成 → 多后端执行（CPU/GPU/NPU）→ 反馈精化”的自动化闭环。
- **大规模集群自动化测试平台**：在真实异构集群上跑通“规格解析 → 输入生成 → 多后端差分验证 → 资源调度”全流程流水线。

### 3. 企业级收益与开源社区影响（Enterprise ROI & Open-Source Impact）
- **大规模开源社区贡献**：截止 2026 年 11 月，向昇腾 **CANN 开源社区累计提交 126 个真实精度缺陷 Issue，其中 91 个修复 PR 已被官方合入**。
- **企业内部测试团队采纳**：自动化测试流水线已被相关内部测试团队大规模投入使用，持续在上线前拦截此前未知的底层算子精度缺陷，直接降低硬件软件栈交付风险与人工排障成本。

---

## English Overview: Production Reliability & Open-Source Ecosystem Impact

### 1. The Production Problem
In AI accelerator software stacks (NPU/GPU operator libraries), **numerical precision defects** cause silent data corruption—operators do not crash, yet produce subtle numerical errors under specific shapes, tiling alignments, or low/mixed-precision (FP16/BF16) combinations. At scale, a single faulty operator can silently destabilize multi-million-dollar training runs or degrade production inference quality.

### 2. Architectural Innovation & Engineering Rigor
- **Empirical Precision Defect Taxonomy**: Systematically analyzed **555 confirmed precision bugs** across 5 Ascend CANN repositories, distilling **6 major categories and 31 reusable trigger patterns** (33.2% low/mixed precision, 24.3% tiling/alignment, and **67.7% multi-trigger compound conditions**).
- **Risk-Guided Agentic Testing (OpRaptor)**: Combines the defect pattern knowledge base with operator source-code analysis. A risk-aware Planner allocates testing budgets dynamically across a closed loop of test generation, multi-backend differential execution (**CPU / GPU / NPU**), and feedback-driven refinement.
- **Cluster-Scale Testing Pipeline**: Engineered an end-to-end automated pipeline covering spec parsing, input synthesis, heterogeneous backend execution, and cluster resource scheduling.

### 3. Quantified Business Impact & Open-Source Adoption
- **126 Issues Filed, 91 Fix PRs Merged**: As of Nov 2026, contributed **126 real precision defect reports** to the open-source **CANN** community, with **91 fix PRs merged** upstream.
- **Internal Production Adoption**: Adopted at scale by internal QA/testing teams to continuously catch previously unknown operator precision bugs before release, hardening accelerator software reliability.

---

## 最困难的工程挑战与解决方案 / Hardest Challenge & How We Solved It

### 中文：如何攻克“多条件叠加触发”与“跨后端浮点误报爆炸”？
- **最困难的点**：一方面，实证发现 **67.7% 的真实算子精度缺陷需要多个边界条件同时叠加**（如非规整 Shape + Tiling 对齐 + FP16/BF16 混合精度），传统随机 Fuzzing 几乎无法命中；另一方面，CPU/GPU/NPU 硬件累加顺序与舍入行为天然存在微小差异，直接做差分比对会产生海量假阳性（误报），导致社区维护者无法采信。
- **解决过程**：
  1. **实证驱动的风险引导**：从 555 个真实 CANN 故障中提炼出 6 大类 / 31 个可复用触发模式库，结合算子源码特征由 Planner 动态倾斜测试预算至高风险分支。
  2. **精度感知的差分 Oracle 校准**：针对 FP16/BF16/FP32 不同数据类型精细校准 `rtol/atol` 容差阈值并结合多后端交叉验证，彻底过滤良性浮点舍入噪声，最终向 CANN 社区提交 126 个高置信度 Issue 并获 91 个修复 PR 合入。

### English: Overcoming Compound Multi-Trigger Blindness & Differential False Positives
- **Hardest Challenge**: **67.7% of real operator precision bugs require compound multi-condition triggers** (non-aligned shapes + tiling boundaries + FP16/BF16), defeating random fuzzing; meanwhile, benign hardware rounding/accumulation differences across CPU/GPU/NPU cause severe false-positive explosions in naive differential testing.
- **Solution**: Distilled a 6-category / 31-trigger defect taxonomy from 555 real CANN bugs to guide a source-aware risk Planner, and calibrated precision-aware `rtol/atol` multi-backend differential oracles to filter benign numerical noise—yielding 126 verified issues and 91 merged fix PRs.
