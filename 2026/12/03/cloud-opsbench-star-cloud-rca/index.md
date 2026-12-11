---
title: "Cloud-OpsBench & StaR: Reproducible Benchmarks & Dynamic Causal RCA (KDD 2026 / TOS 2026)"
date: "2026-12-03"
category: "Research"
excerpt: "754-case interactive Kubernetes RCA benchmark with diagnostic evidence graphs (27 citations) + memory-enhanced dynamic-graph causal discovery."
---

> **Venues**: Cloud-OpsBench — TOS/TOSEM 2026 (Under Review, **27 Citations**); StaR — **KDD 2026**  
> **Links**: [Cloud-OpsBench arXiv](https://arxiv.org/abs/2603.00468) · [StaR Code (Zenodo)](https://zenodo.org/records/20473197)

---

## 中文介绍：面向云原生与 AIOps 的可复现评测基座与动态因果根因定位

### 1. 企业痛点（Business & Infra Pain Point）
企业在引入 AIOps / LLM Agent 进行云原生（Kubernetes + 微服务）故障根因分析（RCA）时面临两大核心挑战：
- **评测失真与“蒙对答案”风险**：现有评测集难以复现真实云环境交互，且只看最终答案是否正确，无法判断 Agent 是否基于充分的诊断证据链做出决策。
- **动态依赖演化**：云系统拓扑与服务依赖随流量和扩缩容实时变化，传统静态因果图在真实多变量时序监控数据上极易失效。

### 2. 核心架构与方法（Architecture & Methodology）
- **Cloud-OpsBench（可复现交互式评测基准）**：基于可重放的故障状态快照构建，覆盖应用服务层与 Kubernetes 平台层，包含 **754 个经运行验证的真实案例与 57 类故障**；创新引入**诊断证据图（Diagnostic Evidence Graph）**，严格区分“答案正确”与“调查证据充分”。
- **StaR（KDD'26 · 动态图根因定位）**：结合时序记忆模块、消息传递与神经格兰杰因果（Neural Granger Causality），在依赖关系动态演化的多变量时序系统中精准追踪状态演化并定位根因。

### 3. 企业级收益与学术/社区影响（Enterprise Value & Impact）
- **高影响力社区基准**：Cloud-OpsBench 在预印本阶段即获得 **27 次引用**，成为评测 11+ 主流大模型 AIOps 诊断可靠性的重要行业标尺。
- **助力企业 AIOps 选型与上线验收**：通过“结果 + 证据过程”双重评估，帮助企业安全评估诊断 Agent 的真实生产可用性。

---

## English Overview: Production-Grade Evaluation & Dynamic Causal RCA for Cloud AIOps

### 1. The Production Problem
Adopting LLM agents and AIOps for cloud/Kubernetes root cause analysis (RCA) is hindered by two gaps: (1) lack of reproducible interactive benchmarks that verify *diagnostic rigor* rather than lucky guesses, and (2) time-varying service dependencies that break static causal models.

### 2. Key Contributions
- **Cloud-OpsBench**: An interactive, reproducible cloud RCA benchmark built from incident snapshots spanning application services and Kubernetes (**754 runtime-verified cases, 57 fault types**). Introduces **diagnostic evidence graphs** to separate lucky final answers from evidence-backed investigations across 11 evaluated LLMs.
- **StaR (KDD 2026)**: Combines temporal memory, message passing, and neural Granger causality to localize root causes in multivariate time-series systems with dynamically evolving dependencies.

### 3. Enterprise & Community Impact
- Already cited **27 times**, Cloud-OpsBench gives platform engineering teams a rigorous standard to vet AIOps agents before granting production troubleshooting access.

---

## 最困难的工程挑战与解决方案 / Hardest Challenge & How We Solved It

### 中文：如何解决云原生 RCA “评测无法复现交互”与“动态拓扑因果漂移”两大难题？
- **最困难的点**：一方面，传统 AIOps 评测仅靠静态日志且只看最终答案对错，无法复现真实 Kubernetes 交互排障，更无法识别大模型“蒙对答案但推理胡扯”的隐患；另一方面，真实云集群在扩缩容与流量波动下服务依赖实时变化，静态因果图极易失效。
- **解决过程**：
  1. **可重放交互快照 + 诊断证据图（Cloud-OpsBench）**：构建包含 754 个运行验证案例与 57 类故障的交互式快照环境，并引入诊断证据图同时评估“结论正确性”与“证据充分性”（已获 27 次引用）。
  2. **记忆增强动态因果发现（StaR, KDD'26）**：融合时序记忆模块、消息传递与神经格兰杰因果，实时追踪动态演化的服务依赖状态并精准定位根因。

### English: Solving Interactive Benchmark Reproducibility & Dynamic Topology Drift in Cloud RCA
- **Hardest Challenge**: Static log benchmarks fail to capture interactive Kubernetes troubleshooting or separate lucky guesses from evidence-backed reasoning; meanwhile, autoscaling and bursty traffic continuously shift service dependencies, breaking static causal graphs.
- **Solution**: Engineered reproducible interactive incident snapshots (754 verified cases, 57 fault types) evaluated via **diagnostic evidence graphs** in Cloud-OpsBench, and combined temporal memory, message passing, and neural Granger causality in StaR to track evolving dependencies.
