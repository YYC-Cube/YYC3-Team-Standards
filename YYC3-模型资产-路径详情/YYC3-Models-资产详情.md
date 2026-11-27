---
file: "YYC3-Models-资产详情.md"
title: "YYC3-Models-资产详情"
description: "YYC³ 模型资产矩阵 · 路径详情与图标可视化架构体系"
author: "AI Tutor <YYC³ 智能应用落地专家>"
version: "v2.0.0"
created: "2026-09-24"
updated: "2026-10-20"
status: "active"
license: "MIT"
tags: [assets],[model-matrix],[iconography],[paths],[baseline]
category: report
---

# 🗺️ YanYuCloudCube 模型资产总览 · 路径详情与图标可视化架构

> ***YanYuCloudCube***
> *言启象限 | 语枢未来*
> ***Words Initiate Quadrants, Language Serves as Core for Future***
> *万象归元于云枢 | 深栈智启新纪元*
> ***All things converge in cloud pivot; Deep stacks ignite a new era of intelligence***

> 本文档是 YYC³ 模型资产矩阵的**路径权威基线**，同时定义与该矩阵配套的**图标可视化架构体系**。
> 所有路径均为**本机可直接复制核验的挂载路径**；远端节点（n1 / n2 / NAS）容量均为 `ssh` + `du` 实测值。

---

## 一、模型概述

YYC³ 模型资产矩阵统一纳管 **6 个存储根**，横向覆盖 **12 个功能分类**，纵向按「域 → 节点 → 分类 → 卡片 → 详情 → 路径行」六层可视化组织。

### 1.1 节点总览（6 节点 · 全量 du 实测）

| 图标 | 节点键 | 节点身份 | 可核验路径 | 实测容量 | 纳管形态 |
| --- | --- | --- | --- | --- | --- |
| 💻 | `local` | yyc3-22 本机本地盘 | `/Users/yanyu/models` | 228 GB | 自研 Family 与 NF4 量化 |
| ⚡ | `ext` | yyc3-22 拓展高速盘 | `/Volumes/Models` | 671 GB | 全量权重 + 扩散 / 视频模型 |
| 🛰️ | `nas` | yyc3-45 NAS | `/Volumes/yyc3_hd/data` | 6.2 TB | NVIDIA（65 目录 / 2.1 TB）· GLM · DeepSeek · Qwen · Kimi · MiniCPM |
| 🧩 | `n1` | yyc3-n1 DGX Spark（GB10） | `/home/yyc3/models` | 1.6 TB | LLM 量化部署副本 + 嵌入重排 |
| 🧩 | `n2` | yyc3-n2 DGX Spark（GB10） | `/home/yyc3/models` | 1.3 TB | LLM / 多模态部署副本 |
| 🎓 | `ptv` | YYC3-Model-Post-Training 后训练数据卷 | `/Volumes/YYC3-Model-Post-Training` | 575 GB | 6 能力族 · 24 套后训练数据集 |

> **合计**：本机 899 GB + NAS 6.2 TB + 双 DGX 2.9 TB + 后训练卷 575 GB。
> 容量口径：本机与 NAS 为本机挂载侧 `du -sh`（2026-10-20 复核）；n1 / n2 经 `ssh` 实测；后训练卷按六族求和。

### 1.2 分类覆盖（12 类 CAT_META）

| 图标 | 分类键 | 分类 | 分布节点 |
| --- | --- | --- | --- |
| ⭐ | `yyc3` | 自研微调模型 | local · ext · n1 · n2 |
| 🧠 | `llm` | 大语言模型 | local · nas · n1 · n2 |
| 👁️ | `vlm` | 多模态视觉 | nas · n2 |
| 🎨 | `image` | 图像生成 | ext · nas |
| 🎬 | `video` | 视频生成 | ext · nas · n2 |
| 🎙️ | `voice` | 语音音频 | nas · n1 · n2 |
| 📐 | `embed` | 嵌入与重排 | nas · n1 · n2 |
| 🧮 | `nlp` | NLP 与解析 | nas |
| 🧭 | `world` | 世界模型与机器人 | nas |
| 🔬 | `science` | 科学预测与仿真 | nas |
| 🛡️ | `safety` | 安全合规 | nas · n1 · n2 |
| 🗂️ | `assets` | 训练与数据资产 | local · n1 · n2 · ptv |

### 1.3 形态约定

- 同族多形态（BF16 / AWQ / NVFP4 / NVFP4-RH / GGUF / FP8）**合并为一张卡片**，各形态落为独立路径行，逐路径可核验。
- 后训练数据集按**能力族**物理归入中文子目录（见第四章）。
- 容量徽章恒等于该卡所有**实测**路径容量之和；未实测路径折为 `+N处待核测` 后缀，不臆造数字。

---

## 二、图标可视化架构体系

本章定义与 `YYC3-MODELS-HUB.html` / `YYC3-NVIDIA-NIM-HUB.html` 两个仪表盘**逐字节同源**的图标与徽章规范。

### 2.1 五层可视化层级

```text
L0  域 / 页面     Domain      🌐  nim · local                 ← 仅 NVIDIA-NIM-HUB 有
L1  节点          Node        💻 ⚡ 🛰️ 🧩 🧩 🎓              ← GROUP2 驱动，位置筛选行
L2  分类          Category    ⭐ 🧠 👁️ 🎨 🎬 🎙️ 📐 🧮 🧭 🔬 🛡️ 🗂️   ← CAT_META 驱动，分类筛选行
L3  卡片          Card        标题 + 徽章行 + 标签 + 描述
L4  详情          Detail      部署位置与路径（点击复制）+ 结构化分节
L5  路径行        Path Row    节点徽章 + 绝对路径 + 实测容量 + 备注
```

### 2.2 节点图标（GROUP2）

| 键 | 图标 | 标签 | 根路径 | 徽章类 |
| --- | --- | --- | --- | --- |
| `local` | 💻 | yyc3-22 本机本地盘 | `/Users/yanyu/models` | `.pill-local` |
| `ext` | ⚡ | yyc3-22 拓展高速盘 | `/Volumes/Models` | `.pill-ext` |
| `nas` | 🛰️ | yyc3-45 NAS | `/Volumes/yyc3_hd/data` | `.pill-nas` |
| `n1` | 🧩 | yyc3-n1 DGX Spark | `/home/yyc3/models` | `.pill-n1` |
| `n2` | 🧩 | yyc3-n2 DGX Spark | `/home/yyc3/models` | `.pill-n2` |
| `ptv` | 🎓 | YYC3-Model-Post-Training（本机数据卷） | `/Volumes/YYC3-Model-Post-Training` | `.pill-ptv` |

> n1 / n2 同为 DGX Spark，共用 🧩 图标，靠徽章底色区分（n1 青 `#06b6d4` / n2 粉 `#ec4899`）；`ptv` 为独立数据节点身份，用 🎓 表示「数据 / 训练」语义。

### 2.3 分类图标（CAT_META · 12 类）

| 键 | 图标 | 分类 | 主色 |
| --- | --- | --- | --- |
| `yyc3` | ⭐ | 自研微调模型 | `#8b5cf6` |
| `llm` | 🧠 | 大语言模型 | `#06b6d4` |
| `vlm` | 👁️ | 多模态视觉 | `#22c55e` |
| `image` | 🎨 | 图像生成 | `#ec4899` |
| `video` | 🎬 | 视频生成 | `#ef4444` |
| `voice` | 🎙️ | 语音音频 | `#f59e0b` |
| `embed` | 📐 | 嵌入与重排 | `#14b8a6` |
| `nlp` | 🧮 | NLP 与解析 | `#6366f1` |
| `world` | 🧭 | 世界模型与机器人 | `#a855f7` |
| `science` | 🔬 | 科学预测与仿真 | `#0ea5e9` |
| `safety` | 🛡️ | 安全合规 | `#eab308` |
| `assets` | 🗂️ | 训练与数据资产 | `#94a3b8` |

### 2.4 徽章体系

| 类名 | 文案 / 图标 | 语义 |
| --- | --- | --- |
| `.pill-loc` | 节点图标 + 节点简称 | 位置标识前缀 |
| `.pill-local` | 💻 本机本地盘 | 节点徽章（绿） |
| `.pill-ext` | ⚡ 拓展高速盘 | 节点徽章（橙） |
| `.pill-nas` | 🛰️ yyc3-45 NAS | 节点徽章（靛蓝） |
| `.pill-n1` | 🧩 yyc3-n1 | 节点徽章（青） |
| `.pill-n2` | 🧩 yyc3-n2 | 节点徽章（粉） |
| `.pill-ptv` | 🎓 后训练数据卷 | 节点徽章（蓝绿） |
| `.pill-size` | 实测容量文本 | 容量徽章（等宽字体） |
| `.pill-hot` | 🔥 生产主力 | 生产主力标记 |

> 徽章生成顺序恒定为：**节点徽章组 → 容量 → 生产主力**。某节点路径行全部移除后，对应节点徽章同步移除。

---

## 三、节点路径详情

### 3.1 💻 yyc3-22 本机本地盘 · `/Users/yanyu/models`

> macOS M4 Max 128G 主开发机本地盘 · `du -sh` 实测 **228 GB**

- `/Users/yanyu/models`
  - YYC3-Family-Coder（自研部署目录）
  - YYC3-Family-Coder-14B-F16.gguf
  - YYC3-Family-Coder-14B-Q4_K_M.gguf
  - YYC3-Family-Coder-v3
  - MiniMax-H3-NF4
  - YYC3-UI-Dataset（🗂️ 训练数据资产）
  - models.json · README.md（清单与说明）

### 3.2 ⚡ yyc3-22 拓展高速盘 · `/Volumes/Models`

> 外置高速盘 · `du -sh` 实测 **671 GB**

- `/Volumes/Models`
  - HiDream-O1-Image
  - Z-Image-Turbo
  - Ternary-Bonsai-2-27B-gguf
  - MiniMax--MiniMax-H3（全量工程目录）
  - MiniMax-H3-NF4
  - DeepSeek-V4-Flash-Vision-Exp
  - Qwen3.8-27B
  - Qwen3.8-27B-NVFP4

### 3.3 🛰️ yyc3-45 NAS · `/Volumes/yyc3_hd/data`

> NAS 本机挂载路径（NAS 侧内部路径为 `/Volume1/yyc3_hd/data`）· `du -sh` 实测 **6.2 TB**

- `/Volumes/yyc3_hd/data`
  - NVIDIA  （NVIDIA 模型库 · 65 目录 / 2.1 TB）
  - GLM     （GLM 模型库 · 6 目录）
  - DeepSeek（DeepSeek 模型库 · 4 目录）
  - Qwen    （Qwen 模型库 · 23 目录）
  - Kimi-K2.6
  - MiniCPM-V-4.6
  - MiniCPM5-2B

#### 3.3.1 NVIDIA 模型库

- `/Volumes/yyc3_hd/data/NVIDIA`（65 个模型目录 / 2.1 TB）
  - ARDY-SOMA-RP-30FPS-Horizon60
  - ARDY-SOMA-RP-30FPS-KimodoRep-Horizon60
  - Cosmos3-Edge
  - Cosmos3-Edge-Policy-DROID
  - Cosmos3-Nano
  - Cosmos3-Nano-Policy-DROID
  - Cosmos3-Super
  - Cosmos3-Super-Image2Video
  - Cosmos3-Super-Image2Video-4Step
  - Cosmos3-Super-Text2Image
  - Cosmos3-Super-Text2Image-4Step
  - GEAR-SONIC
  - interp-dit-crps-era5
  - Kimodo-SOMA-RP-ArdyRep-v1.2
  - Kimodo-SOMA-RP-v1.2
  - Kumo-Anomaly
  - Kumo-Forecast
  - Kumo-Relational
  - Kumo-Tabular
  - lidarverse
  - Muse-Spark-Open-816B-A42B-DFlash2
  - music-flamingo-hf
  - Nemotron-3-Embed-1B-BF16
  - Nemotron-3-Embed-1B-NVFP4
  - Nemotron-3-Embed-8B-BF16
  - Nemotron-3-Nano-Omni-30B-A3B-Reasoning-FP8
  - Nemotron-3-Nano-Omni-30B-A3B-Reasoning-NVFP4
  - nemotron-3.5-asr-streaming-0.6b
  - Nemotron-3.5-Content-Safety
  - Nemotron-3.5-Embed-8B-BF16
  - Nemotron-3.5-Parse
  - Nemotron-3.5-Rerank-8B-BF16
  - Nemotron-Labs-Diffusion-14B
  - Nemotron-Labs-Diffusion-3B
  - Nemotron-Labs-Diffusion-8B
  - Nemotron-Labs-Diffusion-VLM-8B
  - nv-tesseract-ad-diffusion
  - nv-tesseract-forecasting
  - NVIDIA-Nemotron-3-Nano-30B-A3B-FP8
  - NVIDIA-Nemotron-3-Nano-30B-A3B-NVFP4
  - NVIDIA-Nemotron-3-Super-120B-A12B-BF16
  - NVIDIA-Nemotron-3-Ultra-550B-A55B-NVFP4
  - NVIDIA-Nemotron-3.5-Bolt-74B-A9B-24GB
  - NVIDIA-Nemotron-3.5-Bolt-74B-A9B-24GB-GGUF
  - NVIDIA-Nemotron-3.5-Bolt-74B-A9B-24GB-LiLiCorr
  - NVIDIA-Nemotron-3.5-Bolt-74B-A9B-24GB-LiLiCorr-GGUF
  - NVIDIA-Nemotron-3.5-Bolt-74B-A9B-BF16
  - NVIDIA-Nemotron-3.5-Lightning-30B-A3B-BF16
  - NVIDIA-Nemotron-3.5-Lightning-30B-A3B-NVFP4
  - NVIDIA-Nemotron-3.5-Lightning-30B-A3B-NVFP4-DFlash
  - NVIDIA-Nemotron-3.5-Lightning-30B-A3B-NVFP4-DSpark
  - NVIDIA-Nemotron-3.5-Super-VL-120B-A12B-BF16
  - NVIDIA-Nemotron-3.5-Super-VL-120B-A12B-NVFP4
  - NVIDIA-Nemotron-Labs-Dory1.0-4B-BF16
  - NVIDIA-Nemotron-Labs-Dory1.0-4B-GGUF
  - NVIDIA-Nemotron-Labs-Dory1.0-4B-MXFP8
  - NVIDIA-Nemotron-Labs-Dory1.0-4B-NVFP4
  - NVIDIA-Nemotron-Nano-12B-v2-VL-FP8
  - NVIDIA-Nemotron-Nano-12B-v2-VL-NVFP4-QAD
  - NVIDIA-NemotronLabs-VoiceChat-11B
  - PixelUMM
  - Privasis-Cleaner-0.6B
  - Privasis-Cleaner-4B
  - RE-USE
  - SOMA-X

#### 3.3.2 GLM 模型库

- `/Volumes/yyc3_hd/data/GLM`（6 目录）
  - Cogagent-9B
  - Cogvideox-5B
  - GLM-5.3-Flash
  - GLM-5.3-Flash-AWQ
  - GLM-Image
  - GLM-OCR

#### 3.3.3 DeepSeek 模型库

- `/Volumes/yyc3_hd/data/DeepSeek`（4 目录）
  - DeepSeek-V4-Flash
  - DeepSeek-V4-Flash-Base（基座权重，已上移至库根）
  - DeepSeek-V4.1-Flash
  - DeepSeek-V4.1-Flash-1017

#### 3.3.4 Qwen 模型库

- `/Volumes/yyc3_hd/data/Qwen`（23 目录）
  - Qwen-Image-2.1
  - Qwen-Image-2.1-Turbo
  - Qwen-Image-NVFP4
  - Qwen3-0.6B
  - Qwen3-14B
  - Qwen3-8B
  - Qwen3-ASR-0.6B
  - Qwen3-ASR-1.7B
  - Qwen3-Coder-30B-A3B
  - Qwen3-Coder-30B-A3B-Q4
  - Qwen3-Embedding-8B
  - Qwen3-Reranker-8B
  - Qwen3.5-0.8B
  - Qwen3.5-122B-A10B
  - Qwen3.5-397B-A17B
  - Qwen3.5-4B
  - Qwen3.5-9B
  - Qwen3.6-27B
  - Qwen3.6-27B-FP8
  - Qwen3.6-35B-A3B
  - Qwen3.6-35B-A3B-FP8
  - Qwen3.8-27B
  - Qwen3.8-Flash-Next

#### 3.3.5 Kimi / MiniCPM

- `/Volumes/yyc3_hd/data/Kimi-K2.6`
- `/Volumes/yyc3_hd/data/MiniCPM-V-4.6`
- `/Volumes/yyc3_hd/data/MiniCPM5-2B`

### 3.4 🧩 yyc3-n1 模型路径及详情（NVIDIA-DGX-Spark-GB10）

> 经 `ssh yyc3-n1`（hostname `yyc3-101`）实测 · `/home/yyc3/models` `du -sh` = **1.6 TB**

- `/home/yyc3/models`
  - DeepSeek-V4-Flash
  - GLM-5.3-Flash
  - GLM-5.3-Flash-AWQ
  - GLM-5.3-Flash-NVFP4
  - GLM-5.3-Flash-NVFP4-RH
  - MiniMax-H3-NF4
  - MiniMax-H3-NF4-hf
  - Modelfile-coder
  - Nemotron-3.5-Content-Safety
  - Qwen3.6-27B-FP8
  - Qwen3.6-35B-A3B-FP8
  - Qwen3.8-Flash-Next
  - Qwen3.8-Flash-Next-hf
  - Qwen3-ASR-0.6B
  - Qwen3-ASR-1.7B
  - Qwen3-Coder-30B-A3B-Q4_K_M.gguf
  - Qwen3-Embedding-0.6B
  - Qwen3-Embedding-8B
  - Qwen3-Reranker-0.6B
  - Qwen3-Reranker-8B
  - YYC3-Family-Coder
  - yyc3-manager-v1-Q4_K_M.gguf
  - （日志）glm_hf.log · minimax_hf.log · minimax.log · qwen38_hf.log · qwen38.log

### 3.5 🧩 yyc3-n2 模型路径及详情（NVIDIA-DGX-Spark-GB10）

> 经 `ssh yyc3-n2`（hostname `yyc3-102`）实测 · `/home/yyc3/models` `du -sh` = **1.3 TB**

- `/home/yyc3/models`
  - checkpoints（🗂️ 训练检查点）
  - DeepSeek-V4.1-Flash
  - DeepSeek-V4-Flash
  - GLM-5.3-Flash-AWQ
  - GLM-5.3-Flash-NVFP4
  - GLM-5.3-Flash-NVFP4-RH
  - MegaStyle-1.4M
  - MiniCPM-V-4.6-hf
  - MiniCPM-V-4.6-vllm
  - MiniMax-H3
  - MiniMax-H3-NF4
  - MiniMax-MiniMax-H3
  - Nemotron-3.5-Content-Safety
  - Qwen3.6-27B-FP8
  - Qwen3.8-27B-FP8-hf
  - Qwen3-ASR-1.7B
  - Qwen3-Embedding-8B
  - Qwen3-Reranker-8B
  - tools（🗂️ 工具资产）
  - YYC3-Family-Coder

---

### 3.6 🔄 2026-10-20 复核变更

> 本节记录本次全量巡检与实际落盘的差异，供后续会话快速对齐。所有判断均以 `ls` / `du` 实测为准。

| 类型 | 对象 | 说明 |
| --- | --- | --- |
| ➕ 新增（NVIDIA） | 15 个目录 | `Cosmos3-Edge`(4B) · `Cosmos3-Edge-Policy-DROID`(4B) · `Cosmos3-Super-Text2Image-4Step` · `Cosmos3-Super-Image2Video-4Step` · `GEAR-SONIC` · `NVIDIA-Nemotron-3-Super-120B-A12B-BF16` · `NVIDIA-Nemotron-3-Nano-30B-A3B-FP8/NVFP4` · `Nemotron-3-Nano-Omni-30B-A3B-Reasoning-FP8/NVFP4` · `NVIDIA-Nemotron-Nano-12B-v2-VL-FP8/NVFP4-QAD` · `NVIDIA-NemotronLabs-VoiceChat-11B` · `Nemotron-3.5-Embed-8B-BF16` · `music-flamingo-hf` |
| ➕ 新增（GLM） | `GLM-Image` · `GLM-OCR` | 已入卡（ym-39 / ym-36） |
| ➕ 新增（Qwen） | `Qwen-Image-2.1-Turbo` · `Qwen-Image-NVFP4` | 已入卡（ym-38 / ym-86） |
| ➖ 下盘（GLM） | `GLM-5.1` · `GLM-5.1-FP8` · `GLM-5.3-Flash-NVFP4` | 卡片 ym-22 已删除；GLM-5.3-Flash 的 NVFP4 形态仍在 n1 / n2 |
| ➖ 下盘（DeepSeek） | `DeepSeek-Base/` 目录 · `DeepSeek-V4-Pro` · `DeepSeek-V4-Pro-Base` | 卡片 ym-20 已删除；ym-18 改为 `DeepSeek-V4-Flash-Base` 单形态 |
| ➖ 下盘（NAS） | `MegaStyle-1.4M` | 仅 n2 保留 21G 副本（ym-65 已改为单路径） |
| 🔁 路径修正 | `DeepSeek/DeepSeek-Base/DeepSeek-V4-Flash-Base` → `DeepSeek/DeepSeek-V4-Flash-Base` | 目录已上移至库根 |
| 📉 容量口径 | NAS `du -sh` | 10 TB → **6.2 TB**（含下盘与快照口径变化），NVIDIA 子树 2.1 TB |

> 巡检结论：新增 19 张卡片（12 模型 + 6 训练知识集 + 1 图像量化），删除 2 张已无落盘卡，全库卡片数 **90**；MODELS-HUB 与 NIM-HUB 本地域逐字节同源。

---

## 四、🎓 后训练数据卷 · `/Volumes/YYC3-Model-Post-Training`

> SMB 网络卷（`//YYC@192.168.3.45/YYC3-Model-Post-Training`）· 2026-10-20 按「规范分类」完成卷内重组：24 套数据集物理归入 **6 个中文能力族子目录**。

```text
/Volumes/YYC3-Model-Post-Training/
├── 音视频技能/        3 项 ·  10 GB
├── RL环境/            3 项 · 6.5 GB
├── Agentic-RL/        4 项 · 9.9 GB
├── Agentic-SFT/       4 项 ·  43 GB
├── 数学科学指令/       5 项 · 232 GB
└── SWE与轨迹/          5 项 · 272 GB
```

| 子目录 | 能力族定位 | 项数 | 实测容量 |
| --- | --- | --- | --- |
| `音视频技能/` | 音视频多模态感知与推理（含评测基准） | 3 | 10 GB |
| `RL环境/` | NeMo-Gym 强化学习环境与 RL 混合训练 | 3 | 6.5 GB |
| `Agentic-RL/` | 智能体工具调用 / SWE / 终端 RL 专项 | 4 | 9.9 GB |
| `Agentic-SFT/` | 智能体工具调用监督微调 | 4 | 43 GB |
| `数学科学指令/` | 数学推理、形式化证明、科学推理与基础指令遵循 | 5 | 232 GB |
| `SWE与轨迹/` | 软件工程、算法竞赛与 Agent 轨迹 | 5 | 272 GB |
| **合计** | — | **24** | **575 GB** |

> 各数据集定位、开源协议、标签与使用注意事项见卷内 `README.md`；本页仅登记族级结构与容量。

---

## 五、核验命令（本机 / ssh 实测）

```bash
# 本机三根
du -sh /Users/yanyu/models /Volumes/Models /Volumes/yyc3_hd/data
ls -1 /Volumes/yyc3_hd/data            # NVIDIA / GLM / DeepSeek / Qwen / Kimi-K2.6 / MiniCPM*

# 后训练数据卷（六族）
du -sh /Volumes/YYC3-Model-Post-Training/*/

# 远端双 DGX（ssh 连通性已确认：n1 → yyc3-101 / n2 → yyc3-102）
ssh yyc3-n1 'du -sh /home/yyc3/models && ls -1 /home/yyc3/models'
ssh yyc3-n2 'du -sh /home/yyc3/models && ls -1 /home/yyc3/models'

# NAS 侧内部路径（挂载路径的 NAS 视角）
ssh yyc3-45 'du -sh /Volume1/yyc3_hd/data'
```

> **路径命名红线**：文档与仪表盘一律使用**本机可直接复制的挂载路径**；NAS 侧内部路径（`/Volume1/yyc3_hd/data`）仅作对照登记，不作为路径行的可复制值。

---

> 「***YanYuCloudCube***」
> 「***<admin@0379.email>***」
> 「***Words Initiate Quadrants, Language Serves as Core for the Future***」
> 「***All things converge in cloud pivot; Deep stacks ignite a new era of intelligence***」

**© 2025-2026 YanYuCloudCube™. All Rights Reserved.**
