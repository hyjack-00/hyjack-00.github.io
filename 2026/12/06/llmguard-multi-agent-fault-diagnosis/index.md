---
title: "LLMGuard: Multi-Agent Fault Diagnosis for 10,000+ Accelerator LMaaS (DSN 2026)"
date: "2026-12-06"
category: "Research"
excerpt: "Verifiable SOP Checking Tree & auditable evidence chain for multi-agent fault diagnosis: validated on 10,000+ accelerators, seconds-level TTI, +12.6% accuracy over SOTA."
---

> **Venue**: DSN 2026  
> **Authors**: Yuedong Zhong, Guangba Yu, **Yujie Huang**, Qunchao Fu, Rui Ren, Cong Feng, Yongqiang Yang, Michael R. Lyu  
> **Paper**: [DSN'26 PDF](https://www.cse.cuhk.edu.hk/lyu/_media/conference/yzhong_dsn2026_llmguard.pdf)

---

## 中文介绍：万卡级集群的可审计多智能体故障诊断

### 1. 企业痛点（Business & Infra Pain Point）
在**万卡级大规模 LLM 训推集群**中，硬件、网络、驱动与框架故障频发，每次停机都意味着巨额算力损失。传统基于通用 LLM Agent 的故障排查存在两大生产障碍：
- **自由探索不可控且幻觉严重**：纯探索式 Agent 在海量日志与监控指标中容易走偏，诊断耗时不可预测。
- **缺乏可审计的证据链**：SRE 团队无法信任“黑箱结论”，仍需人工二次复核，无法真正缩短 MTTR/TTI。

### 2. 核心架构与工程实践（Architecture & Engineering Rigor）
LLMGuard 将故障根因排查建模为**受控、可验证的树搜索问题**，采用“离线编译 + 在线规划 + 证据审计”的三阶段多智能体工作流：
- **离线 · SOP Agent**：将企业非结构化的 SRE 排障手册（TSG）自动编译为带工具调用接口的原子 SOP。
- **规划 · Plan Agent**：针对实时告警动态组合相关原子 SOP，合成一棵可验证的**检查树（SOPCT）**。
- **在线 · Check Agent**：沿检查树逐步验证候选根因，自动剪枝无证据支持的分支，并输出**可供 SRE 人工核查的完整证据链**。

### 3. 企业级收益与生产验证（Enterprise ROI & Production Scale）
- **万卡级生产集群实测**：在拥有 **10,000+ 加速器**的真实生产基础设施上完成评估与验证。
- **秒级故障定位（TTI）**：将根因识别时间（Time-to-Identify）压缩至**秒级**，大幅减少集群停机导致的算力空转损失。
- **诊断准确率大幅领先**：相比 SOTA 方法准确率最高提升 **+12.6%**，且每条诊断结论均附带可审计证据链，真正达到企业 SRE 可信赖标准。

---

## English Overview: Auditable Multi-Agent Fault Diagnosis at 10,000+ Accelerator Scale

### 1. The Production Problem
In production LMaaS and training clusters with **10,000+ accelerators**, failures across hardware, interconnects, and software stacks occur daily. Free-form LLM agents suffer from unbounded exploration, hallucinations, and opaque conclusions that on-call SREs cannot trust without manual re-verification.

### 2. Architectural Innovation & Engineering Rigor
LLMGuard reframes fault diagnosis as a **deterministic, verifiable search workflow** across three specialized agents:
- **Offline SOP Agent**: Compiles unstructured SRE troubleshooting guides (TSGs) into tool-backed atomic SOPs.
- **Plan Agent**: Composes relevant SOPs into a verifiable **SOP Checking Tree (SOPCT)**.
- **Online Check Agent**: Traverses the tree to test candidate root causes, prunes unsupported branches, and records a **fully auditable evidence chain**.

### 3. Quantified Business Impact & Production Scale
- **Validated on 10,000+ Accelerators**: Proven on real large-scale production AI infrastructure.
- **Seconds-Level TTI & +12.6% Accuracy**: Reduces Time-to-Identify to seconds while improving root-cause accuracy by up to **+12.6% over SOTA**, directly cutting cluster downtime and SRE toil.

---

## 最困难的工程挑战与解决方案 / Hardest Challenge & How We Solved It

### 中文：如何在万卡集群噪声遥测中抑制 Agent 幻觉并赢得 SRE 信任？
- **最困难的点**：在万卡级生产集群中，一次硬件或网络抖动会瞬间触发成百上千条衍生告警。自由探索式 LLM Agent 极易在海量噪声日志中发散、产生幻觉根因，且缺乏可追溯的排查逻辑，一线 SRE 绝不敢在高压事故现场直接采信“黑箱结论”。
- **解决过程**：
  1. **确定性检查树（SOPCT）约束搜索空间**：离线将企业 SRE 排障手册（TSG）编译为带工具调用的原子 SOP，在线由 Plan Agent 动态合成为可验证的检查树，彻底消除无边界自由发散。
  2. **证据链剪枝与可审计输出**：Check Agent 沿树逐步调用监控工具验证假设、剪枝无证据分支，并输出可供 SRE 人工秒级核查的完整证据链，在万卡集群实现秒级 TTI 与 `+12.6%` 准确率提升。

### English: Taming Agent Hallucinations & Noisy Telemetry at 10,000+ Accelerator Scale
- **Hardest Challenge**: In 10k-accelerator clusters, a single fault triggers cascading alert storms. Free-form LLM agents hallucinate or wander through noisy telemetry, producing opaque conclusions that on-call SREs cannot trust during live outages.
- **Solution**: Replaced unbounded exploration with a deterministic **SOP Checking Tree (SOPCT)** compiled from real SRE troubleshooting guides; Check Agents verify each branch via live tools, prune unsupported hypotheses, and emit a fully auditable evidence chain (seconds-level TTI, `+12.6%` accuracy over SOTA).
