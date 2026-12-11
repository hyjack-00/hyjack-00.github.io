---
title: "RSI-Infra Bench: Ascend 910B3 Inference Optimization Extension"
date: "2026-12-11"
category: "Research"
excerpt: "Hardware-isolated Ascend 910B3 inference benchmark extension with frozen verifiers: 25.8x B=1 & 14.55x B=8 decode speedup on Qwen3-8B, 2.70x throughput gain on vLLM-Ascend across 118 verified runs."
---

> **Hardware / Stack**: Ascend 910B3 (64GB HBM) + Kunpeng-920 Host · PyTorch-NPU & vLLM-Ascend v0.30.0  
> **Scale**: 2 Isolated Inference Tasks · **118 Verified Runs** · **4h 11m** Real NPU Optimization · Frozen Verifier

---

## 中文介绍：昇腾推理栈标准化评测基准与极限性能调优

### 1. 场景背景与生态空白（Scenario & Gap）
当前面向自主编程 Agent 的基础设施优化基准（如 RSI-Infra Bench）在昇腾生态的已有 8 个迁移任务全部为训练或后训练负载，而社区相关推理基准（如 `ml-rsi-inference-bench`）仅面向 CUDA GPU。**昇腾 910B3 推理栈**（涵盖 Kunpeng-920 Host 调度下发、ACLGraph 图捕获、FRACTAL_NZ 数据排布、FIA 融合注意力与 vLLM-Ascend 显存池管理）缺乏隔离、防作弊的标准化推理评测题目。

### 2. 双推理题目设计与实测结果（Tasks & Verified Speedups）
基于 Harbor/Docker 硬件设备隔离（独立挂载 `/dev/davinci0` 与 `/dev/davinci3`）和**冻结验证器（Frozen Verifier，防止 Reward Hacking）**，构建并实测验证了两类代表性推理任务：
- **Task 1 · PyTorch-NPU 自回归解码优化（`Qwen3-8B BF16`，41 次验证实验）**：
  - `B=1` 解码吞吐：**5.84 → 150.6 tok/s（25.8× 加速，PASS）**
  - `B=8` 批处理吞吐：**46.44 → 676.1 tok/s（14.55× 加速，PASS）**
- **Task 2 · vLLM-Ascend 在线服务吞吐优化（`v0.30.0`，64-prompt 负载 + 8 Greedy Probes，77 次验证实验）**：
  - 输出吞吐：**264.6 → 713.8 tok/s（2.70× 加速，PASS）**

### 3. 最困难的工程挑战与解决方案
- **最困难的点**：在昇腾 910B3 异构架构下，PyTorch-NPU 侧的瓶颈高度隐蔽——Kunpeng-920 Host 侧 Python/C++ 算子下发开销常成为比 NPU 计算更早撞墙的瓶颈；同时在自动化 Agent 长周期迭代优化中，极易出现通过放宽精度或篡改评测逻辑“刷分”的 Reward Hacking 风险。
- **解决过程**：
  1. **严格设备隔离 + 冻结验证器**：为每个任务设计独立的 Docker 容器、单卡 NPU 挂载以及只读冻结的 `verify.py` + `ref_outputs.json`（含 Greedy Probes 逐 Token 正确性核对），确保所有加速比均在严格数值等价下取得。
  2. **全栈推理优化**：围绕 Host 下发瓶颈、ACLGraph 图执行、FRACTAL_NZ 内存布局、FIA 融合注意力与 vLLM-Ascend 显存池配置完成 118 次端到端实测验证，验证了题目的高优化上限与可复现性。

---

## English Overview: Ascend 910B3 Inference Extension for RSI-Infra Bench

### 1. Scenario & Benchmark Gap
Existing Ascend tasks in RSI-Infra Bench focused exclusively on training and post-training workloads, while inference-focused benchmarks (e.g., `ml-rsi-inference-bench`) targeted CUDA GPUs only. There was no standardized, hardware-isolated benchmark for the **Ascend 910B3 inference stack** (Kunpeng-920 host dispatch, ACLGraph, FRACTAL_NZ layout, FIA fused attention, and vLLM-Ascend memory-pool tuning).

### 2. Benchmark Tasks & Verified Speedups (118 Runs, 4h 11m NPU Time)
Engineered two Docker-isolated tasks backed by **Frozen Verifiers** (`verify.py` + `ref_outputs.json` / Greedy Probes) to prevent reward hacking:
- **Task 1 (`task1-qwen3-8b-decode-npu`, Qwen3-8B BF16, 41 runs)**: `B=1` decode throughput **5.84 → 150.6 tok/s (`25.8×`)**; `B=8` batch throughput **46.44 → 676.1 tok/s (`14.55×`)**.
- **Task 2 (`task2-vllm-ascend-serving`, vLLM-Ascend v0.30.0, 77 runs)**: Output throughput **264.6 → 713.8 tok/s (`2.70×`)** under 64-prompt serving workload + 8 greedy correctness probes.

### 3. Hardest Challenge & Solution
- **Hardest Challenge**: Identifying and eliminating Kunpeng-920 host-dispatch bottlenecks on Ascend 910B3 while guaranteeing zero reward hacking across multi-hour autonomous optimization loops.
- **Solution**: Enforced strict per-NPU Docker isolation and read-only frozen verifiers with exact output/probe checks, then validated full-stack optimizations across ACLGraph, FRACTAL_NZ, FIA fused attention, and vLLM-Ascend memory-pool configurations over 118 verified runs.