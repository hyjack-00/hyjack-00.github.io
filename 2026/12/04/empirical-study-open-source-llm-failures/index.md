---
title: "Why Does the LLM Stop Computing: Empirical Study of 705 LLM Failures (TOSEM 2026 Under Review)"
date: "2026-12-04"
category: "Research"
excerpt: "Empirical analysis of 705 user-reported failures across DeepSeek, Llama, and Qwen ecosystems, providing production reliability blueprints for self-hosted LLMs."
---

> **Venue / Status**: TOSEM 2026 (Under Review)  
> **Authors**: Guangba Yu, Zirui Wang, **Yujie Huang**, Renyi Zhong, Yuedong Zhong, Yilun Wang, Michael R. Lyu  
> **Links**: [arXiv](https://arxiv.org/abs/2601.13655)

---

## 中文介绍：开源大模型部署可靠性全景实证研究

### 1. 企业痛点（Business & Infra Pain Point）
随着 DeepSeek、Llama、Qwen 等开源大模型成为企业私有化部署的主流选择，工程团队在实际落地中频繁遭遇各类隐蔽故障——从底层 CUDA/环境依赖崩溃、Tokenizer 静默功能缺陷，到微调与推理阶段截然不同的配置陷阱。缺乏系统性的故障画像使得企业反复“踩坑”。

### 2. 核心发现与工程指导价值（Key Findings & Engineering Insights）
我们对 **DeepSeek、Llama、Qwen** 三大主流开源生态中的 **705 个真实用户报告故障**进行了系统性实证分析：
- 清晰区分了导致崩溃的**基础设施/环境摩擦（Infrastructure Friction）**与隐蔽的**Tokenizer/配置类功能缺陷**。
- 揭示了部署障碍在**微调（Fine-tuning）**与**推理（Inference）**阶段之间的迁移规律。
- 公开发布高质量故障数据集，为企业构建自动化自检工具与可靠性护栏提供数据基座。

### 3. 企业级收益（Enterprise Value）
- **降低企业私有化部署试错成本**：为 AI 平台团队提供“避坑清单”与自动化 Preflight Check 设计依据，直接减少开源模型上线时的排障人力消耗。

---

## English Overview: Production Reliability Insights Across DeepSeek, Llama, and Qwen

### 1. The Production Problem
Enterprises increasingly self-host open-source LLMs (DeepSeek, Llama, Qwen), yet face recurring deployment failures across infrastructure dependencies, tokenizers, configurations, and runtime environments.

### 2. Key Findings & Released Dataset
Through a systematic empirical study of **705 real user-reported failures** across the DeepSeek, Llama, and Qwen ecosystems, we:
- Distinguish crash-inducing infrastructure friction from subtle tokenizer and configuration functional defects.
- Trace how deployment reliability bottlenecks shift between fine-tuning and inference stages.
- Release a curated dataset supporting automated preflight checks and dependable self-managed LLM deployment.

### 3. Enterprise Value
- Provides actionable reliability blueprints for enterprise AI platform teams to harden self-hosted LLM pipelines and cut onboarding/debugging overhead.

---

## 最困难的工程挑战与解决方案 / Hardest Challenge & How We Solved It

### 中文：如何从海量杂乱的开源社区 Issue 中提炼出真正指导企业落地的可靠性规律？
- **最困难的点**：DeepSeek、Llama、Qwen 生态的用户报告高度非结构化，混杂着环境配置失误、驱动版本冲突、Tokenizer 静默错误与框架 Bug，很容易流于表面统计而缺乏工程可操作性。
- **解决过程**：
  1. **多维度交叉核验分类体系**：对 705 个真实故障建立严格的根因复核与多标签分类流程，清晰剥离“导致崩溃的基础设施/环境摩擦”与“不报错但结果异常的 Tokenizer/配置缺陷”。
  2. **阶段迁移对比分析**：横向对比微调与推理阶段的故障分布迁移，沉淀出可直接用于企业私有化部署的 Preflight Check 清单与公开数据集。

### English: Separating Systemic Reliability Patterns from Noisy Open-Source Issue Trackers
- **Hardest Challenge**: User-reported failures across DeepSeek, Llama, and Qwen are noisy and span drivers, serving frameworks, quantization, and tokenizers—making it difficult to separate systemic deployment barriers from isolated user errors.
- **Solution**: Built a rigorous multi-annotator root-cause taxonomy across 705 verified failures, cleanly distinguishing crash-inducing infrastructure friction from silent tokenizer/config functional defects and mapping how reliability barriers shift between fine-tuning and inference.
