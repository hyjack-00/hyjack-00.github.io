---
title: "LLMPrism: Black-Box Performance Diagnosis for Production LLM Training (DSN 2025 Industry)"
date: "2026-12-05"
category: "Research"
excerpt: "Zero-intrusion network-flow performance diagnosis for multi-tenant LLM training platforms with <0.3% timeline reconstruction error in production."
---

> **Venue**: DSN 2025 (Industry Track)  
> **Authors**: Zhihan Jiang, Rui Ren, Guangba Yu, Yulun Wu, Wenwei Gu, Yichen Li, **Yujie Huang**, Cong Feng, Zengyin Yang, Yongqiang Yang, Michael R. Lyu  
> **Links**: [DSN'25 PDF](https://www.zhihan-jiang.com/files/DSN25/LLMPrism.pdf) · [arXiv](https://arxiv.org/abs/2505.00342)

---

## 中文介绍：多租户大模型训练平台的零侵入性能诊断

### 1. 企业痛点（Business & Infra Pain Point）
在云厂商与大型企业的多租户 GPU/NPU 训练平台中，平台运维团队面临严峻的**“黑箱可观测性困境”**：
- **无法侵入租户训练代码**：出于隐私、安全与框架多样性限制，平台方不能要求客户在训练脚本中插入 Profiler 埋点。
- **慢节点（Straggler）与通信瓶颈难定位**：缺少执行时间线视角，导致大量昂贵算力在通信等待（AllReduce / PP Bubble）中被静默浪费。

### 2. 核心架构与工程实践（Architecture & Engineering Rigor）
LLMPrism 仅通过观测底层**黑箱网络流（Network Flow）**实现零侵入持续性能诊断：
- **自动识别训练任务与并行策略**：从网络通信流量模式中自动推断分布式训练任务及其 3D 并行策略（DP/TP/PP）。
- **高精度执行时间线重建**：无需修改任何训练负载，自动重建各阶段计算与通信时间线，精准暴露慢节点与性能瓶颈。

### 3. 企业级收益与生产部署（Enterprise ROI & Impact）
- **零侵入、轻量级持续监控**：完美契合多租户云平台隐私与低开销要求，可直接全天候运行。
- **生产级重建精度**：在真实生产训练平台部署验证，**时间线重建误差小于 0.3%**，帮助平台快速定位通信异常与性能劣化，提升集群有效算力利用率（MFU）。

---

## English Overview: Zero-Intrusion Performance Diagnosis for Multi-Tenant LLM Training

### 1. The Production Problem
Cloud and enterprise operators running multi-tenant LLM training platforms lack visibility into tenant workloads: instrumenting customer code with profilers is infeasible due to privacy, security, and framework heterogeneity, leaving stragglers and communication bottlenecks hidden.

### 2. Architectural Innovation & Engineering Rigor
LLMPrism delivers **black-box, zero-intrusion continuous performance diagnosis** purely from underlying network-flow telemetry:
- Automatically identifies distributed training jobs and their parallelism strategies (DP/TP/PP) from traffic signatures.
- Reconstructs fine-grained execution timelines without modifying tenant training code to pinpoint performance regressions and stragglers.

### 3. Quantified Business Impact
- **<0.3% Reconstruction Error in Production**: Validated in live production training deployments with negligible overhead, enabling multi-tenant platform operators to protect cluster MFU without touching user code.