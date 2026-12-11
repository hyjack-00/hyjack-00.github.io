---
title: "RSI-Infra Bench: Ascend 910B3 Inference Optimization Extension"
date: "2026-12-11"
category: "Research"
excerpt: "Hardware-isolated Ascend 910B3 inference benchmark with frozen verifiers (118 runs: 66 PASS / 52 FAIL): 25.8x B=1 & 14.6x B=8 via Super-NPUGraph speculative decoding, 2.7x on vLLM-Ascend."
---

> **Hardware / Stack**: Ascend 910B3 (64GB HBM) + Kunpeng-920 Host · PyTorch-NPU & vLLM-Ascend v0.30.0  
> **Scale**: 2 Isolated Inference Tasks · **118 Runs (66 PASS / 52 FAIL)** · **4h 11m** Real NPU Optimization · Frozen Verifier

---

## 中文介绍：昇腾推理栈标准化评测基准与极限性能调优

### 1. 场景背景与生态空白（Scenario & Gap）
当前面向自主编程 Agent 的基础设施优化基准（如 RSI-Infra Bench）在昇腾生态的已有 8 个迁移任务全部为训练或后训练负载，而社区相关推理基准（如 `ml-rsi-inference-bench`）仅面向 CUDA GPU。**昇腾 910B3 推理栈**（涵盖 Kunpeng-920 Host 调度下发、ACLGraph 图捕获、Super-NPUGraph 投机解码融合、FRACTAL_NZ 数据排布、FIA 融合注意力与 vLLM-Ascend 显存池调优）缺乏隔离、防作弊的标准化推理评测题目。

### 2. 双推理题目设计与实测结果（Tasks & Verified Speedups）
基于 Docker 单卡设备隔离与**只读冻结验证器（Frozen Verifier，采用 BF16 容差 + 贪婪探针门禁防 Reward Hacking）**，构建并实测验证了两类代表性推理任务（共 118 次实验，**66 次 PASS / 52 次 FAIL**，失败用例有效拦截了图捕获异常与全层 FRACTAL_NZ 精度劣化，所有汇报最优配置均 PASS）：
- **Task 1 · PyTorch-NPU 自回归解码优化（`Qwen3-8B BF16`，Baseline: HF Transformers Eager，41 次实验 / 36 PASS）**：
  - `B=1` 解码吞吐：**5.84 → 150.6 tok/s（25.8× 加速，PASS）**
  - `B=8` 批处理吞吐：**46.44 → 676.1 tok/s（14.6× 加速，PASS）**
  - *关键技术路径*：先通过 ACLGraph + FIA 消除 Kunpeng-920 Host 下发瓶颈（`5.84 → 58.07 tok/s`，逼近单步 HBM 带宽墙），再通过**无损贪婪投机解码（`Qwen3-0.6B` Draft + `Qwen3-8B` Verify 融合进单个 260 层 Super-NPUGraph）** + Prefill NPUGraph + 选择性 MLP `FRACTAL_NZ` 突破单步 HBM 带宽上限。
- **Task 2 · vLLM-Ascend 在线服务吞吐优化（`v0.30.0`，Baseline: `enforce_eager=True`，77 次实验 / 30 PASS）**：
  - 输出吞吐（64-prompt 负载 + 8 Greedy Probes）：**264.6 → 713.8 tok/s（2.7× 加速，PASS）**
  - *关键技术路径与权衡*：开启 ACLGraph (`FULL_DECODE_ONLY` + `npugraph_ex`) + `async_scheduling` + `weight_nz_mode=1` + CPU 绑核达 `383.0 tok/s` (`1.45×`)；进一步将 `gpu_memory_utilization` 从 `0.92` 调至 `0.45` 紧凑显存池实现 `713.8 tok/s`（适用于当前 64-prompt 工作集，更高并发/长上下文场景需权衡 KV 抢占风险）。

### 3. 最困难的工程挑战与解决方案
- **最困难的点**：一方面，910B3 上单步 BF16 解码受限于 ~16GB 权重的 HBM 带宽上限（约 13.7 ms/tok），纯算子/图优化很快撞墙；另一方面，在多小时自动化优化中，放宽图捕获或全层 `FRACTAL_NZ` 极易引发静默数值偏移（如探针匹配率跌至 `0.024` 或 logit 偏差达 `0.375`）。
- **解决过程**：
  1. **严格设备隔离 + BF16 容差冻结验证器**：为每个任务设计独立单卡 Docker 容器与只读 `verify.py`（`mean_top32_logit_diff <= 0.08`、`mean_probe_token_match >= 0.95`），在 118 次运行中精准拦截 52 次失效/精度劣化配置。
  2. **突破 HBM 带宽墙的全栈协同**：将投机解码与 260 层 Super-NPUGraph 融合，结合选择性 MLP `FRACTAL_NZ` 与 vLLM-Ascend 调度/显存池协同调优，在通过全部门禁的前提下实现最高 `25.8×` 加速。

---

## English Overview: Ascend 910B3 Inference Extension for RSI-Infra Bench

### 1. Scenario & Benchmark Gap
Existing Ascend tasks in RSI-Infra Bench focused exclusively on training and post-training workloads, while inference-focused benchmarks targeted CUDA GPUs only. There was no standardized, hardware-isolated benchmark for the **Ascend 910B3 inference stack** (Kunpeng-920 host dispatch, ACLGraph, Super-NPUGraph speculative decoding, FRACTAL_NZ, FIA fused attention, and vLLM-Ascend serving).

### 2. Benchmark Tasks & Verified Speedups (118 Runs: 66 PASS / 52 FAIL, 4h 11m NPU Time)
Engineered two Docker-isolated tasks backed by **read-only Frozen Verifiers** (BF16 logit-tolerance + greedy probe gates) to prevent reward hacking—52 failed runs actively caught silent numerical corruption, while all reported best configs pass:
- **Task 1 (`task1-qwen3-8b-decode-npu`, Qwen3-8B BF16 vs. HF Eager baseline, 41 runs / 36 PASS)**: `B=1` **5.84 → 150.6 tok/s (`25.8×`)**; `B=8` **46.44 → 676.1 tok/s (`14.6×`)**—achieved via ACLGraph+FIA (`58.07 tok/s`) followed by **lossless greedy speculative decoding (`Qwen3-0.6B` draft + `Qwen3-8B` verify fused into a 260-layer Super-NPUGraph)** and selective MLP `FRACTAL_NZ`.
- **Task 2 (`task2-vllm-ascend-serving`, vLLM-Ascend v0.30.0 vs. `enforce_eager=True`, 77 runs / 30 PASS)**: Output throughput **264.6 → 713.8 tok/s (`2.7×`)** via ACLGraph + `async_scheduling` + `weight_nz_mode=1` (`1.45×`) and compact KV-pool tuning (`gpu_memory_utilization=0.45` for the 64-prompt working set, with explicit concurrency/preemption trade-off).