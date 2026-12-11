---
title: "PreServe: Intelligent Management for LMaaS via Hierarchical Prediction (ICSE 2026 Distinguished Paper)"
date: "2026-12-08"
category: "Research"
excerpt: "Two-tier workload & request-demand prediction ready for real MaaS platforms: -49.38% GPU resource consumption, -41.3% TTFT tail latency, +0.23% overhead."
---

> **Venue / Award**: ICSE 2026 — **ACM SIGSOFT Distinguished Paper Award** (Second Author)  
> **Authors**: Zhihan Jiang, **Yujie Huang**, Guangba Yu, Junjie Huang, Jiazhen Gu, Michael R. Lyu  
> **Links**: [ICSE'26 PDF](https://www.zhihan-jiang.com/files/ICSE26/PreServe.pdf) · [arXiv](https://arxiv.org/abs/2504.03702) · [Code (`OpsPAI/PreServe`)](https://github.com/OpsPAI/PreServe)

---

## 中文介绍：MaaS 平台两级预测式弹性扩缩容与路由

### 1. 场景痛点（Production Scenario & Bottleneck）
在大型语言模型即服务（LMaaS）生产平台中，流量兼具**日周期波动与突发峰值**，且单请求的 Prompt/Response 长度差异极大（KV Cache 显存占用动态增长）：
- **被动扩缩容永远慢半拍**：等 GPU 负载飙升再扩容，冷启动期间必然出现严重的尾延迟（TTFT）违约；为了保 SLO 而常驻冗余算力又造成巨额 GPU 闲置浪费。
- **传统负载均衡只看“当前状态”**：忽略正在生成中的请求未来还会持续占用显存与算力，导致路由决策很快引发局部实例过载。

### 2. 核心架构与工程权衡（Architecture & Engineering Rigor）
PreServe 将服务管理从“被动响应”升级为**基于分层预测的主动决策**：
- **服务级粗粒度预测**：基于 Token Density 的在线学习模型，预测中长期周期性工作负载趋势。
- **请求级细粒度预测**：逐请求估计未来显存与计算资源需求，精准推演每个推理实例在“下一时刻”的真实负载。
- **两级主动调度闭环**：同时结合“当前负载 + 预测未来负载”，驱动多实例**主动弹性扩缩容（Proactive Scaling）**与**未来负载感知路由（Load-Aware Routing）**。

### 3. 实测效果与真实落地（Verified Impact & MaaS Deployment）
- **极致降本**：在真实生产数据集评估中，**GPU 资源消耗降低 49.38%**，直接转化为近一半的推理算力成本节省。
- **SLO 体验跃升**：**TTFT 尾延迟降低 41.3%**，显著提升高并发突发流量下的用户体验稳定性。
- **超低系统开销**：预测与调度决策仅引入 **0.23%** 的额外开销，完全满足生产级高并发低延迟要求；预测器设计轻量且可直接应用于真实 MaaS 平台，代码已在 `OpsPAI/PreServe` 开源。

---

## English Overview: Cost-Efficient Elastic Serving for Production LMaaS

### 1. The Production Problem
Production Language-Model-as-a-Service (LMaaS) platforms face diurnal traffic patterns punctuated by sudden bursts, alongside extreme variance in prompt/response lengths. Reactive autoscaling consistently lags behind spikes—violating TTFT SLOs during cold starts or forcing expensive GPU over-provisioning—while myopic load balancers ignore the growing KV-cache footprint of in-flight requests.

### 2. Architectural Innovation & Engineering Rigor
PreServe introduces a **two-tier hierarchical prediction framework** to power proactive cluster management:
- **Service-Level Workload Forecasting**: Online learning over token density to anticipate coarse-grained, longer-horizon traffic trends.
- **Request-Level Demand Estimation**: Predicts per-request memory and compute trajectories to forecast future per-instance load.
- **Proactive Two-Level Control**: Combines present and predicted load to drive both **proactive autoscaling** and **load-aware request routing**.

### 3. Quantified Business Impact
- **-49.38% GPU Resource Consumption**: Nearly halves serving compute costs on production traces.
- **-41.3% TTFT Tail Latency**: Dramatically improves P99 responsiveness under bursty workloads.
- **+0.23% Negligible Overhead & Open-Source**: Production-ready lightweight control plane, open-sourced at [`OpsPAI/PreServe`](https://github.com/OpsPAI/PreServe) and honored with the **ICSE 2026 ACM SIGSOFT Distinguished Paper Award**.

---

## 最困难的工程挑战与解决方案 / Hardest Challenge & How We Solved It

### 中文：如何在流量突发与输出长度高度不确定下实现“低开销 + 不违约”的主动调度？
- **最困难的点**：LMaaS 负载同时存在两重不确定性——宏观上的日周期+突发流量尖峰，以及微观上单个请求输出长度未知导致的 KV Cache 显存动态膨胀。一旦预测失准，主动扩缩容反而可能引发连锁冷启动与 TTFT 尾延迟雪崩；同时预测模块本身绝不能引入高昂延迟开销。
- **解决过程**：
  1. **两级解耦预测**：将粗粒度服务级 Token Density 在线预测（指导提前扩缩容）与细粒度请求级显存/算力需求估计（指导实例级路由）分层解耦，各司其职。
  2. **轻量控制面 + 被动安全护栏**：将预测与决策控制面开销压缩至 **+0.23%**，并设计实时异常兜底护栏，当突发流量超出预测置信区间时平滑切换至被动应急扩容，最终实现 GPU 资源 `-49.38%` 与 TTFT 尾延迟 `-41.3%`。

### English: Balancing Proactive Cost Savings Against Unpredictable Spikes & KV-Cache Growth
- **Hardest Challenge**: LMaaS workloads combine bursty arrival rates with unpredictable per-request decode lengths that dynamically expand KV-cache memory. Forecast errors risk cascading cold starts and SLO violations, while heavy predictors add unacceptable routing latency.
- **Solution**: Decoupled forecasting into a lightweight two-tier hierarchy (online service-level token-density forecasting for scaling + request-level demand estimation for routing) paired with a reactive safety guardrail for out-of-distribution spikes—achieving `-49.38%` GPU cost and `-41.3%` TTFT tail latency at only `+0.23%` overhead.