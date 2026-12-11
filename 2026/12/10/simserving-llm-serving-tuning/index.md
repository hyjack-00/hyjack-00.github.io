---
title: "SimServing & msmodeling: Evolution-Resilient LLM Serving Tuning (ASE 2026)"
date: "2026-12-10"
category: "Research"
excerpt: "Hybrid native-execution simulation for LLM serving config tuning: 21.18x faster search, +10.2% throughput, error 13.8%->4.9%, integrated into Ascend MindStudio-Modeling (vLLM/MindIE/AISBench)."
---

> **Venue / Status**: ASE 2026 (First Author) + Open-Source Contributor to Ascend `MindStudio-Modeling` (`msmodeling`)  
> **Authors**: **Yujie Huang**, Jiazhen Gu, Zhihan Jiang, Michael R. Lyu  
> **Paper**: [ASE'26 PDF](https://www.zhihan-jiang.com/files/ASE26/SimServing.pdf)

---

## 中文介绍：面向企业的降本增效与开源落地

### 1. 企业痛点（Business & Infra Pain Point）
在大规模 LLM 推理服务部署中（如 vLLM、MindIE 等引擎），吞吐量与尾延迟（TTFT/TPOT）高度依赖并行策略、Batching 大小、KV Cache 显存比例等数十个配置参数。企业在生产上线前通常面临两大难题：
- **真实集群压测极慢且昂贵**：每次配置评估都需要占用多卡 GPU/NPU 跑完整推理负载，搜索空间大、算力成本高昂。
- **传统离散事件模拟器快速失真**：vLLM 等开源引擎迭代极快，重写调度与显存管理逻辑的模拟器很快与上游语义脱节，维护成本极高。

### 2. 核心架构与工程权衡（Architecture & Engineering Rigor）
基于关键洞察——**推理框架的 CPU 侧管理代码（调度、Batching、KV Cache 管理）仅占不到 10% 的执行时间，却决定了系统核心语义**——我们提出了**“框架层原生执行 + 算子层精准拦截”**的混合模拟边界：
- **原生执行（Zero Drift）**：直接在 CPU 侧运行真实推理框架的调度与显存管理代码，天然跟随上游框架演进，彻底消除语义漂移。
- **可插拔延迟估计器（Pluggable Estimator）**：仅拦截高开销的 GPU/NPU 算子计算，替换为轻量级延迟预测模型。
- **自动化配置搜索**：结合可并行的粒子群优化（PSO）与代理模型，在无卡或极低算力开销下高效搜索最优部署配置。

### 3. 企业级收益与开源社区影响（Enterprise ROI & Open-Source Impact）
- **算力成本与调优效率**：模拟调优加速最高达 **21.18×**，大幅削减上线前的 GPU/NPU 压测算力消耗。
- **预测保真度与吞吐收益**：吞吐量预测误差从 **13.8% 降至 4.9%**；自动搜索出的配置带来最高 **+10.2%** 的真实吞吐量提升。
- **开源社区长期落地（`msmodeling`）**：作为昇腾 GitCode 社区 `MindStudio-Modeling` 仓库贡献者，我将 SimServing 模拟器与调优闭环接入真实推理生态（**vLLM / MindIE / AISBench**），并将搜索策略从论文中的 PSO 持续演进至 **TPE（树状结构 Parzen 估计器）** 以及 **Agent 驱动的自动化调优**。

---

## English Overview: Enterprise Value & Open-Source Impact

### 1. The Production Problem
Deploying LLM serving engines (e.g., vLLM, MindIE) at scale requires tuning dozens of coupled configuration knobs (parallelism, batching, KV-cache allocation) to balance throughput against strict TTFT/TPOT SLOs. Production teams face two costly bottlenecks:
- **Expensive GPU Benchmarking**: Exhaustive online profiling burns thousands of scarce GPU/NPU-hours.
- **Simulator Maintenance Drift**: Standalone simulators that re-implement scheduling and KV-cache logic quickly diverge as upstream serving engines evolve weekly.

### 2. Architectural Innovation & Engineering Rigor
Guided by the observation that **serving control-plane code accounts for <10% of execution time while defining exact scheduling and memory semantics**, SimServing establishes a **hybrid simulation boundary**:
- **Native Control-Plane Execution**: Runs the unmodified upstream serving framework's scheduler and KV-cache manager on CPU, guaranteeing zero semantic drift across engine upgrades.
- **Pluggable Operator Latency Estimator**: Intercepts only heavy GPU/NPU compute kernels and substitutes fast, accurate latency estimates.
- **Parallel Automated Tuning**: Integrates Particle Swarm Optimization (PSO) with surrogate modeling to rapidly explore high-dimensional serving configurations.

### 3. Quantified Business Impact & Open-Source Adoption
- **21.18× Faster Configuration Search**: Eliminates costly trial-and-error GPU benchmarking before production rollouts.
- **3× Higher Fidelity & +10.2% Throughput**: Cuts throughput prediction error from **13.8% to 4.9%** and discovers production configurations achieving up to **+10.2% higher throughput**.
- **Real-World Open-Source Ecosystem (`MindStudio-Modeling`)**: Active contributor to Ascend's `MindStudio-Modeling` (`msmodeling`) repository—integrating the closed-loop tuning pipeline with **vLLM, MindIE, and AISBench**, and evolving the optimizer from **PSO → TPE → Agent-driven tuning**.

---

## 最困难的工程挑战与解决方案 / Hardest Challenge & How We Solved It

### 中文：如何在引擎周级重构下保持“零语义漂移”与高仿真保真度？
- **最困难的点**：vLLM、MindIE 等推理引擎每周都在重构调度器、Continuous Batching、Chunked Prefill 与 KV Cache 显存块管理逻辑。如果重写模拟器，很快会与上游语义脱节；如果直接跑真实引擎，又绕不开昂贵的 GPU 算子执行与异步状态机耦合。
- **解决过程**：
  1. **精准量化切分边界**：通过 Profiling 证实 CPU 侧控制面管理代码仅占 `<10%` 执行时间，却完整决定了调度与显存语义。
  2. **原生控制面 + 算子层 Hook 拦截**：在算子执行边界设计轻量级拦截器，让真实框架的调度器与 KV Cache 管理器在 CPU 侧原生运行，仅将高开销 GPU/NPU 计算替换为可插拔延迟估计器。
  3. **解耦搜索与引擎适配层**：在 `msmodeling` 中抽象出统一的配置/指标接口，使调优算法（PSO → TPE → Agent）无需感知底层引擎差异即可对接 vLLM / MindIE / AISBench。

### English: Preserving Zero Semantic Drift Across Weekly Engine Refactors
- **Hardest Challenge**: Upstream engines (vLLM, MindIE) refactor scheduling, continuous batching, and KV-cache management weekly. Standalone simulators quickly drift, while native execution is bottlenecked by GPU compute and tightly coupled async state machines.
- **Solution**: Proved via profiling that CPU control-plane logic accounts for `<10%` of runtime while defining exact system semantics; engineered a clean operator-level interception hook to run native schedulers/KV-cache managers on CPU with a pluggable GPU latency estimator, and decoupled optimizers (`PSO → TPE → Agent`) via a unified engine adapter.
