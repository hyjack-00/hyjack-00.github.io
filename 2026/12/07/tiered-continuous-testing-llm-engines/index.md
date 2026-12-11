---
title: "Continuous Testing for LLM Inference Engines with Tiered Validation (MLSys 2027 Under Review)"
date: "2026-12-07"
category: "Research"
excerpt: "Bottom-up four-tier automated CI/CD validation (static reasoning, unit, integration, E2E) with failure-feedback loop for monolithic LLM inference engines."
---

> **Venue / Status**: MLSys 2027 (Under Review)  
> **Authors**: Yuedong Zhong, Guangba Yu, **Yujie Huang**, Michael R. Lyu

---

## 中文介绍：单体 LLM 推理引擎的分层持续测试

### 1. 场景痛点（Production Scenario & Bottleneck）
现代 LLM 推理引擎（如 vLLM、SGLang 等）是高度耦合的庞大单体系统，涵盖模型加载、调度器、Continuous Batching、KV Cache、并行通信与底层算子。企业在 CI/CD 持续集成中面临：
- **端到端测试定位难、成本高**：一旦 E2E 测试失败，很难快速定位究竟是调度逻辑、显存管理还是分布式配置出错，且每次全量 E2E 耗费大量 GPU 时间。
- **高频迭代回归风险大**：每周数十个 PR 合入，缺乏分层防线极易将隐蔽 Bug 带入线上推理集群。

### 2. 核心架构与工程实践（Architecture & Engineering Rigor）
基于“引擎模块 × 观测结果”的故障分布分析，我们将推理引擎的自动化持续测试拆解为**自底向上的四层验证防线**：
1. **静态分析与源码推理（Source Reasoning）**：Agent 阅读源码做局部推理验证，快速缩小可疑路径。
2. **单元测试（Unit Testing）**：针对单个核心模块（如 Scheduler、KV Cache Manager）自动生成高覆盖率单测，精准暴露局部故障条件。
3. **集成测试（Integration Testing）**：覆盖跨组件交互与复杂配置组合，捕捉端到端配置级故障。
4. **端到端验证与闭环反馈（E2E & Feedback Loop）**：将失败样本回流作为下一轮测试用例生成的先验，持续强化回归防护网。

### 3. 实际效果与工程价值（Practical Impact）
- **左移缺陷发现（Shift-Left Quality）**：在低成本的静态与单元阶段拦截大部分缺陷，大幅减少昂贵的 GPU 端到端回归测试开销。
- **加速故障定位与发版效率**：精准映射故障到具体引擎模块，缩短研发团队的 Debug 周期与 CI 反馈时间。

---

## English Overview: Shift-Left CI/CD Reliability for LLM Inference Engines

### 1. The Production Problem
Modern LLM inference engines are complex, tightly coupled monoliths spanning schedulers, continuous batching, KV-cache managers, and distributed kernels. Relying solely on heavy end-to-end (E2E) tests in CI/CD is both GPU-expensive and poor at fault localization when regressions occur under rapid weekly releases.

### 2. Architectural Innovation & Engineering Rigor
Guided by empirical failure distributions across engine modules, we architect a **bottom-up, four-tier automated continuous testing pipeline**:
- **Static Analysis & Source Reasoning**: Agents inspect source code to narrow suspicious execution paths without burning GPU cycles.
- **Module-Level Unit Testing**: Automatically synthesizes targeted unit tests to expose isolated bugs in schedulers and memory managers.
- **Integration & End-to-End Validation**: Validates cross-component interactions and complex serving configurations.
- **Failure-Feedback Loop**: Feeds discovered failures back as priors for subsequent test generation, continuously hardening the engine.

### 3. Enterprise Value
- **Lower CI GPU Cost & Faster Triage**: Shifts defect detection left to lightweight tiers while providing module-level fault localization for rapid engineering iteration.

---

## 最困难的工程挑战与解决方案 / Hardest Challenge & How We Solved It

### 中文：如何打破单体 LLM 推理引擎“E2E 烧卡且无法定位根因”的 CI 僵局？
- **最困难的点**：现代 LLM 推理引擎将 Python 调度器、分布式通信与底层 CUDA/NPU 算子紧密耦合。每次 PR 都跑全量端到端测试不仅 GPU 算力成本极高，而且一旦失败，报错信息往往被淹没在异步流水线中，很难快速定位是调度、显存还是配置引发的回归。
- **解决过程**：
  1. **故障分布驱动的四层解耦**：系统统计“引擎模块 × 观测结果”的故障分布，将验证左移拆解为静态源码推理（零 GPU）→ 模块单元测试 → 跨组件集成测试 → 按需 E2E 验证。
  2. **失败样本闭环回流**：将高层集成/E2E 捕获的新型故障模式自动抽象沉淀为底层 Tier 1/2 的回归先验，持续降低 CI 算力开销并缩短研发 Debug 周期。

### English: Breaking the GPU-Expensive, Low-Localization E2E CI Bottleneck
- **Hardest Challenge**: Monolithic LLM inference engines tightly couple schedulers, KV-cache managers, and distributed kernels—making full E2E CI runs GPU-prohibitive and poor at pinpointing which module caused an asynchronous failure.
- **Solution**: Used empirical module-by-module failure distributions to shift validation left across 4 decoupled tiers (zero-GPU source reasoning → unit → integration → on-demand E2E), with a failure-feedback loop that distills E2E regressions into lightweight Tier 1/2 priors.