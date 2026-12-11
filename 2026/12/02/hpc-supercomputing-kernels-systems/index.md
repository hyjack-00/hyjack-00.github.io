---
title: "HPC & Low-Level Systems: ASC Silver (2/300+), CAS-PRA 1st Prize & ARMv8 BLAS"
date: "2026-12-02"
category: "Tech"
excerpt: "Multi-architecture systems engineering across NVIDIA GPU, AMD DCU, and Phytium ARMv8: async PP LLM inference, CSR-5 SpMM kernels, and assembly-level GEMM."
---

> **Honors**: **ASC 2024 Silver Prize (2/300+)** · **SC 2025 Online 2nd Place** · **CAS-PRA 1st Prize (1/80+ & 1/60+)** · **Phytium ARMv8 BLAS Outstanding (1/17)**  
> **Team**: SYSU SuperComputing Team (Selective, 5 students/year)

---

## 中文介绍：从汇编、算子到多卡并行的底层系统硬实力

### 1. 为什么企业 AI Infra 团队高度看重底层 HPC 经历？
AI Infra 工程师的上限取决于对底层硬件（SM、HBM、Cache、NUMA、NVLink/RDMA）与并行编程的掌控力。超算竞赛与底层计算库研发直接证明了我在**无封装黑盒依赖下，从汇编/算子到分布式多卡调度的全栈极致调优能力**。

### 2. 核心工程成果（Engineering Achievements）
- **ASC 世界大学生超算竞赛 — 全球总决赛银奖（2/300+，负责 LLM 推理加速核心赛题）**：
  - 构建高吞吐 LLM 离线推理系统：实现**异步流水线并行（Async PP）下的细粒度 Microbatch 请求调度与 GPU 显存管理**。
  - 设计**非对称异构数据并行（Heterogeneous DP）负载均衡方案**，最大化多卡吞吐。
  - 科学计算深度优化：对油藏模拟软件 OpenCAEPoro 进行访存 Profiling 与动态到静态存储布局重构；对拓扑材料软件 WannierTools 实现中间矩阵复用与 BLAS 求逆开销削减。
- **中科院“先导杯”并行应用挑战赛 — 中南赛区第一名（双赛题均 1/80+ & 1/60+）**：
  - 面向 **AMD GPU（DCU）** 架构，深度优化 CNN 中的 Conv-2D 算子，以及 GCN 中的 GEMM、SpMM、Softmax 核心算子。
  - 受 CSR-5 启发设计架构专属的高性能 **SpMM 稀疏矩阵乘法算法**，结合数据流与 Kernel 级优化大幅加速 GCN 推理。
- **飞腾 ARMv8 处理器矩阵乘法计算库 — 校级优秀项目（1/17）**：
  - 面向飞腾 FT2000 系列 ARMv8（Aarch64）多核处理器，在**汇编层（Assembly）手写优化 GEMM 算子**，性能超越现有开源 BLAS 库；并完成 CSeg 稀疏矩阵乘法算法的 ARMv8 移植与优化。

### 3. 企业级价值（Enterprise Value）
- **跨架构全栈落地能力**：覆盖 **NVIDIA GPU、AMD DCU、Ascend NPU、ARMv8 CPU** 及天河/神威/曙光超算平台，精通 C/C++/Python/CUDA/HIP/MPI/OpenMP，能够快速切入企业自研推理引擎、算子库与异构集群优化一线。

---

## English Overview: Full-Stack Systems Rigor from Assembly to Multi-GPU Parallelism

### 1. Why This Matters to Enterprise AI Infra Teams
Top AI Infra teams look beyond high-level Python APIs for engineers who can profile hardware bottlenecks and optimize down to memory layouts, custom kernels, and multi-GPU scheduling.

### 2. Key Engineering Deliverables
- **ASC 2024 Student Supercomputer Competition — Silver Prize (2/300+)** *(+ SC 2025 Online 2nd)*:
  - Led the **high-throughput LLM inference challenge**: built fine-grained microbatch request scheduling and GPU memory management for **asynchronous pipeline parallelism (PP)**, plus **heterogeneous load balancing for multi-GPU data parallelism (DP)**.
  - Optimized HPC workloads: profiling-driven dynamic-to-static memory layout refactoring for *OpenCAEPoro*; intermediate matrix reuse and BLAS overhead reduction for *WannierTools*.
- **CAS-PRA Parallel Application Competition — 1st Prize (1/80+ & 1/60+)**:
  - Optimized CNN (`Conv-2D`) and GCN (`GEMM`, `SpMM`, `Softmax`) compute kernels and data flows on **AMD GPU (DCU)** hardware; designed a CSR-5-inspired **SpMM** kernel for accelerated GCN inference.
- **Matrix Multiplication Library for Phytium ARMv8 — Outstanding (1/17)**:
  - Hand-optimized **assembly-level GEMM** on FT2000 Aarch64 multicore processors outperforming existing BLAS libraries; ported and optimized the CSeg SpGEMM algorithm on ARMv8.

### 3. Enterprise Value
- Proven **multi-architecture systems mastery** across NVIDIA GPUs, AMD DCUs, Ascend NPUs, and ARMv8 CPUs (`C/C++/Python/CUDA/HIP/MPI/OpenMP`), ready to ship production kernels and distributed serving runtimes.