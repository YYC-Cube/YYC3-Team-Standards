---
file: "YYC3-模型训练知识集.md"
title: "YYC3-模型训练知识集"
description: "YYC³ 团队通用标准规范 · YYC3-模型资产-路径详情"
author: "YanYuCloudCube Team <admin@0379.email>"
version: "v1.0.0"
created: "2026-10-29"
updated: "2026-10-29"
status: "active"
license: "MIT"
---

# Nemotron-Post-Training-v3 Dataset Collection
> Collection of datasets used in the post-training phase of Nemotron Nano v3
> Repository Source: nv-community @ ModelScope
> Publish Date: 2026-03-30

> ***YanYuCloudCube***
> *言启象限 | 语枢未来*
> ***Words Initiate Quadrants, Language Serves as Core for Future***
> *万象归元于云枢 | 深栈智启新纪元*
> ***All things converge in cloud pivot; Deep stacks ignite a new era of intelligence***

---

## 简介
本合集为 **Nemotron Nano v3** 模型后训练（Post-Training）阶段全套数据集。原始合集收录 8 个子数据集，覆盖**指令对话、Agent智能体、数学推理、形式化定理证明、竞赛编程、软件工程、科学推理、强化学习混合数据**八大方向；经 2026-10-20 目录实测，本卷实际落盘 **24 个子数据集**（新增 16 项见「实测补充收录数据集」章节），并额外覆盖**音视频多模态技能、NeMo-Gym RL 环境、Agentic SFT 与 SWE 轨迹**方向。
数据集由 NVIDIA nv-community 社区开源，可用于大模型监督微调（SFT）、专项能力增强、强化学习对齐（RL）、奖励模型训练等后训练任务。

> 2026-10-20 已按「规范分类」完成卷内重组：24 个子数据集物理归入 **六大能力族子目录**（中文命名），便于区分与按族选用。详见下节「目录结构」。

> 本自述文档作为数据集合集根目录说明文件，描述每个子数据集的定位、开源协议、标签、核心内容、适用场景与使用注意事项。

## 目录结构

> 卷根为 SMB 网络卷（`//YYC@192.168.3.45/YYC3-Model-Post-Training`）。24 个子数据集按六大能力族归入 6 个中文子目录，各族容量为 `du -sh` 实测值。

```text
/Volumes/YYC3-Model-Post-Training/
├── 音视频技能/                              3 项 ·  10 GB
│   ├── AudioSkills
│   ├── av-skills
│   └── MMOU
├── RL环境/                                  3 项 · 6.5 GB
│   ├── Nemotron-3-Nano-RL-Training-Blend
│   ├── Nemotron-RL-agent-calendar_scheduling
│   └── Nemotron-RL-agent-workplace_assistant
├── Agentic-RL/                              4 项 · 9.9 GB
│   ├── Nemotron-RL-Agentic-Conversational-Tool-Use-Seed-v1
│   ├── Nemotron-RL-Agentic-Function-Calling-Pivot-v1
│   ├── Nemotron-RL-Agentic-SWE-Pivot-v1
│   └── Nemotron-RL-Agentic-Terminal-Pivot-v1
├── Agentic-SFT/                             4 项 ·  43 GB
│   ├── Nemotron-Agentic-v1
│   ├── Nemotron-SFT-Agentic-Finance-v1
│   ├── Nemotron-SFT-Agentic-v2
│   └── Nemotron-SFT-Agentic-v4
├── 数学科学指令/                            5 项 · 232 GB
│   ├── Nemotron-Math-v2
│   ├── Nemotron-Math-Proofs-v1
│   ├── Nemotron-SFT-Math-v4
│   ├── Nemotron-Science-v1
│   └── Nemotron-Instruction-Following-Chat-v1
├── SWE与轨迹/                               5 项 · 272 GB
│   ├── Nemotron-Competitive-Programming-v1
│   ├── Nemotron-SFT-SWE-v2
│   ├── Nemotron-SFT-SWE-v3
│   ├── Nemotron-SWE-v1
│   └── Open-SWE-Traces
├── README.md                                ← 本文件
└── #recycle/                                ← NAS 回收站
```

| 子目录 | 能力族定位 | 子数据集数 | 实测容量 |
| --- | --- | --- | --- |
| `音视频技能/` | 音视频多模态感知与推理（含评测基准） | 3 | 10 GB |
| `RL环境/` | NeMo-Gym 强化学习环境与 RL 混合训练 | 3 | 6.5 GB |
| `Agentic-RL/` | 智能体工具调用 / SWE / 终端 RL 专项 | 4 | 9.9 GB |
| `Agentic-SFT/` | 智能体工具调用监督微调 | 4 | 43 GB |
| `数学科学指令/` | 数学推理、形式化证明、科学推理与基础指令遵循 | 5 | 232 GB |
| `SWE与轨迹/` | 软件工程、算法竞赛与 Agent 轨迹 | 5 | 272 GB |
| **合计** | — | **24** | **575 GB** |

## 数据集总览列表

> 本表 1–8 项为合集原始收录；9–24 项为 2026-10-20 按本目录实际内容实测补充收录（此前仅在目录中存在、未写入本文档）。
> `实测容量` 列为 `du -sh` 实测值，卷合计 575 GB。

| Index | 分组 | Dataset Name | License | Core Tags | 实测容量 |
| --- | --- | --- | --- | --- | --- |
| 1 | RL环境 | Nemotron-3-Nano-RL-Training-Blend | odc-by | nemo-gym | 6.4 GB |
| 2 | Agentic-SFT | Nemotron-Agentic-v1 | cc-by-4.0 | - | 5.4 GB |
| 3 | SWE与轨迹 | Nemotron-Competitive-Programming-v1 | cc-by-4.0 | - | 177 GB |
| 4 | 数学科学指令 | Nemotron-Instruction-Following-Chat-v1 | cc-by-4.0 | - | 6.6 GB |
| 5 | 数学科学指令 | Nemotron-Math-Proofs-v1 | cc-by-sa-4.0 | proof-generation, theorem-proving, synthetic-data, mathematical-reasoning, lean4 | 27 GB |
| 6 | 数学科学指令 | Nemotron-Math-v2 | cc-by-4.0, cc-by-sa-4.0 | long-context, tool-use, mathematical-reasoning | 191 GB |
| 7 | 数学科学指令 | Nemotron-Science-v1 | cc-by-4.0 | - | 2.4 GB |
| 8 | SWE与轨迹 | Nemotron-SWE-v1 | cc-by-4.0 | - | 10 GB |
| 9 | 音视频技能 | AudioSkills | other（NVIDIA audio-flamingo 系） | synthetic, audio-llm, audio-question-answering, reasoning, speech, sound, music | 4.8 GB |
| 10 | 音视频技能 | av-skills（AV-Skills / AV-Think） | other | multimodal, video, audio, audio-visual, instruction-tuning, long-video, chain-of-thought, temporal-grounding | 5.3 GB |
| 11 | 音视频技能 | MMOU | apache-2.0 | multimodal, video, audio, audio-visual, benchmark, long-video, reasoning | 49 MB |
| 12 | RL环境 | Nemotron-RL-agent-calendar_scheduling | cc-by-4.0 | nemo-gym, rl-environment | 43 MB |
| 13 | RL环境 | Nemotron-RL-agent-workplace_assistant | cc-by-4.0 | nemo-gym | 29 MB |
| 14 | Agentic-RL | Nemotron-RL-Agentic-Conversational-Tool-Use-Seed-v1 | openmdw-1.1 | text-generation | 3.6 GB |
| 15 | Agentic-RL | Nemotron-RL-Agentic-Function-Calling-Pivot-v1 | cc-by-4.0 | nemo-gym | 272 MB |
| 16 | Agentic-RL | Nemotron-RL-Agentic-SWE-Pivot-v1 | cc-by-4.0 | nemo-gym | 4.8 GB |
| 17 | Agentic-RL | Nemotron-RL-Agentic-Terminal-Pivot-v1 | cc-by-4.0 | text-generation | 1.3 GB |
| 18 | Agentic-SFT | Nemotron-SFT-Agentic-Finance-v1 | openmdw-1.1 | - | 27 MB |
| 19 | Agentic-SFT | Nemotron-SFT-Agentic-v2 | cc-by-4.0, apache-2.0, mit | - | 20 GB |
| 20 | Agentic-SFT | Nemotron-SFT-Agentic-v4 | openmdw-1.1 | - | 18 GB |
| 21 | 数学科学指令 | Nemotron-SFT-Math-v4 | cc-by-4.0, cc-by-sa-4.0 | - | 5.2 GB |
| 22 | SWE与轨迹 | Nemotron-SFT-SWE-v2 | cc-by-4.0, apache-2.0, mit, bsd-3-clause | - | 17 GB |
| 23 | SWE与轨迹 | Nemotron-SFT-SWE-v3 | cc-by-4.0, apache-2.0, mit, bsd-3-clause | - | 11 GB |
| 24 | SWE与轨迹 | Open-SWE-Traces | cc-by-4.0 | code, synthetic, tools, agents, software | 58 GB |

## 子数据集详细说明

### 1. Nemotron-3-Nano-RL-Training-Blend
**开源协议**：odc-by
**标签**：nemo-gym
> 发布日期：2026-10-16

#### 核心概述
面向 Nemotron Nano v3 定制的**强化学习训练混合数据集**，适配 NeMo-Gym 训练环境。数据集为多任务混合样本，专门用于模型RL对齐流程，可用于奖励模型训练、在线RL微调、偏好优化，是整套后训练套件中负责模型行为对齐的核心RL数据源。

#### 适用场景
- Nemotron Nano系列模型的强化学习（RLHF / DPO / ORPO）对齐训练
- NeMo-Gym 环境下奖励模型、价值模型构建
- 模型输出偏好优化、行为约束与策略调优

#### 使用备注
协议为 `odc-by`，使用时需要保留原作者署名；该数据集偏向RL训练，一般不直接用于普通SFT。

---

### 2. Nemotron-Agentic-v1
**开源协议**：cc-by-4.0
> 发布日期：2025-12-16

#### 核心概述
Agent智能体专项SFT数据集。样本聚焦多步骤任务规划、工具调用、任务拆解、链式决策等智能体能力，包含工具调用动作、思考轨迹、工具返回结果整合、多轮任务闭环样本，用于增强模型自主规划与工具使用能力。

#### 适用场景
- 大模型Agent能力监督微调
- 工具调用、多步骤任务规划、复杂链式推理Agent训练
- 构建能自主调用外部工具完成复合任务的大模型

#### 使用备注
CC-BY 4.0协议，可商用，使用需要标注来源；适合在基础对话SFT之后，做Agent专项能力二次微调。

---

### 3. Nemotron-Competitive-Programming-v1
**开源协议**：cc-by-4.0
> 发布日期：2025-12-16

#### 核心概述
竞赛编程专项数据集，收录算法竞赛类题目、解题思路、完整代码实现、边界用例。重点考察算法思维、逻辑推导、数据结构、复杂算法实现能力，偏向ACM/算法竞赛风格代码。

#### 适用场景
- 竞赛算法代码能力SFT微调
- 复杂算法题求解、逻辑代码生成、程序正确性推理
- 提升模型在高难度算法竞赛题上的解题通过率

#### 使用备注
CC-BY 4.0，可商用；与Nemotron-SWE-v1区分：本数据集侧重**算法竞赛**，SWE侧重真实软件工程业务开发。

---

### 4. Nemotron-Instruction-Following-Chat-v1
**开源协议**：cc-by-4.0
> 发布日期：2025-12-16

#### 核心概述
基础指令遵循与对话SFT数据集，为本合集**通用基座对齐数据**。包含大量通用用户指令、多轮对话、问答样本，目标是教会模型遵循用户指令、稳定完成基础对话，作为全套专项能力微调前的基础对齐底座。

#### 适用场景
- 基座模型基础指令遵循、对话能力SFT
- 通用聊天模型基础对齐
- 作为其他专项数据集微调前的前置基础SFT数据

#### 使用备注
CC-BY 4.0，可商用；一般作为第一轮SFT，后续再叠加数学、代码、Agent等专项数据集。

---

### 5. Nemotron-Math-Proofs-v1
**开源协议**：cc-by-sa-4.0
**标签**：proof-generation, theorem-proving, synthetic-data, mathematical-reasoning, lean4
> 发布日期：2026-01-06

#### 核心概述
形式化数学定理证明数据集，基于 Lean4 交互式定理证明器构建，大量合成数据样本。样本包含自然语言命题、形式化证明推导、Lean4代码证明脚本，训练模型完成严谨定理推导、生成形式化证明。

#### 适用场景
- 形式化数学推理、定理证明模型微调
- Lean4 证明脚本生成
- 高阶严谨数学逻辑推导训练

#### 使用备注
CC-BY-SA 4.0：衍生作品必须采用相同协议开源；适合数学推理进阶任务，不适合普通中小学应用题训练。

---

### 6. Nemotron-Math-v2
**开源协议**：cc-by-4.0, cc-by-sa-4.0
**标签**：long-context, tool-use, mathematical-reasoning
> 发布日期：2026-02-12

#### 核心概述
通用数学推理数据集，支持长上下文与工具调用。样本包含长文本复杂数学应用题、多步算术、代数、微积分类题目，部分样本设计工具调用链路，允许模型调用计算工具完成复杂数学求解。

#### 适用场景
- 通用数学解题能力微调
- 长上下文数学问题推理
- 结合工具调用的数学计算任务训练

#### 使用备注
双协议共存，使用前需要区分样本协议；适合常规数学任务，和Math-Proofs-v1（形式证明）形成数学能力双分支。

---

### 7. Nemotron-Science-v1
**开源协议**：cc-by-4.0
> 发布日期：2025-12-16

#### 核心概述
基础科学领域推理数据集，覆盖物理、化学、生物、基础地球科学等学科，包含科学知识问答、科学现象解释、假设推理、实验相关问题样本，训练模型理科知识与科学逻辑推理。

#### 适用场景
- 科学知识问答、理科推理SFT微调
- 学科知识问答、科学现象解释任务
- 提升模型自然科学领域基础知识与推理能力

#### 使用备注
CC-BY 4.0，可商用；侧重基础科学问答，不包含高精尖前沿科研论文级复杂推导。

---

### 8. Nemotron-SWE-v1
**开源协议**：cc-by-4.0
> 发布日期：2026-01-13

#### 核心概述
软件工程（SWE）专项数据集，面向真实工业软件开发场景。样本偏向工程级代码理解、代码阅读、Bug定位与修复、大型项目代码任务、工程需求转代码，区别于竞赛算法题。

#### 适用场景
- 软件工程能力SFT微调
- 真实项目代码阅读、Debug、业务代码开发
- 提升模型在工业软件开发场景的实用性

#### 使用备注
CC-BY 4.0，可商用；与Competitive-Programming-v1互补：SWE面向工程业务，CP面向算法竞赛。

---

## 实测补充收录数据集（9–24）

> 以下 16 项在 2026-10-20 的目录实测中被发现真实落盘，但此前未写入本文档。描述依据各子目录自带的 `README.md` / `dataset_infos.json` 元数据整理，容量为 `du -sh` 实测值。

### 9. AudioSkills
**开源协议**：other（NVIDIA audio-flamingo 系）
**标签**：synthetic, audio-llm, audio-question-answering, reasoning, speech, sound, music
**论文 / 代码**：https://huggingface.co/papers/2507.08128 ｜ https://github.com/NVIDIA/audio-flamingo
> 实测容量：4.8 GB

#### 核心概述
音频理解技能数据集，`task_categories` 为 `audio-text-to-text`，`size_categories` 为 `1M<n<10M`。配置使用 `audioskills_xl/` 下的多来源 JSON 分片，覆盖 WavText5K、SONNISS、MusicCaps、BBC Sound Effects、AudioSet、MusicBench、YouTube8M、MACS、ESC-50 等 9 个以上音频子集，配套 `assets/` 音频样例，用于音频大模型的感知与推理技能训练。

#### 适用场景
- 音频问答（Audio QA）与音频推理能力微调
- 语音 / 环境音 / 音乐多域音频理解训练
- 作为音频多模态模型的技能增强数据

#### 使用备注
协议为 `other`，使用前需核对 NVIDIA 官方许可条款；属技能型合成数据，建议与基础音频 SFT 数据配合使用。

---

### 10. av-skills（AV-Skills / AV-Think）
**开源协议**：other
**标签**：multimodal, video, audio, audio-visual, instruction-tuning, long-video, reasoning, captioning, question-answering, chain-of-thought, temporal-grounding
> 实测容量：5.3 GB

#### 核心概述
音视频联合技能数据集，`task_categories` 为 `video-text-to-text`，`size_categories` 为 `1M<n<10M`。含两个配置：`AV-Skills`（`data/AV-Skills/*.jsonl.gz`）与 `AV-Think`（`data/AV-Think/audio_video_cot_qa.jsonl.gz`，带思维链的音视频问答）。附 `av_captions_time.json`、`ego4d_avf_long.json`、`lfav_avf_long.json`、`celebvtext_avf_long.json`、`longvale_avf_long.json` 等长视频标注，支撑时序定位与长视频推理。

#### 适用场景
- 音视频指令微调与长视频理解
- 音视频思维链（CoT）问答训练
- 视频时序定位（temporal grounding）与字幕生成

#### 使用备注
协议为 `other`；`AV-Think` 子集为 CoT 增强数据，适合在 `AV-Skills` 基础能力之后做推理强化。

---

### 11. MMOU
**开源协议**：apache-2.0
**标签**：multimodal, video, audio, audio-visual, benchmark, long-video, reasoning
> 实测容量：49 MB

#### 核心概述
音视频多模态理解**评测基准**，`task_categories` 为 `video-text-to-text`，`size_categories` 为 `10K<n<100K`，标注由专家生成。字段包含 `question_id`、`question_type`、`question`、`options`、`domain`；提供全量 `MMOU.json` 与 `MMOU_TEST_MINI.json` 迷你测试集两个配置（`test` / `test-mini`）。

#### 适用场景
- 音视频多模态模型评测与能力基线对比
- 长视频 + 音频联合推理能力验证
- 快速回归：使用 `MMOU_TEST_MINI.json` 做冒烟测试

#### 使用备注
apache-2.0，可商用且宽松；作为 benchmark 使用，**不建议**将其直接混入训练集以免污染评测。

---

### 12. Nemotron-RL-agent-calendar_scheduling
**开源协议**：cc-by-4.0
**标签**：nemo-gym, rl-environment
> 实测容量：43 MB

#### 核心概述
日历排程（Calendar Scheduling）强化学习环境数据集，NeMo-Gym 格式。字段包含 `responses_create_params`、`exp_cal_state`（期望日历状态）、`agent_ref`；提供 `train.jsonl` 与 `validation.jsonl` 两分片。以"期望日历状态"作为奖励校验目标，用于训练智能体完成日程新建、改期、冲突消解等多步操作。

#### 适用场景
- 日程管理类 Agent 的 RL 对齐训练（RLHF / DPO）
- NeMo-Gym 环境下的工具型智能体策略优化
- 日历 / 排程场景的奖励模型构建

#### 使用备注
CC-BY 4.0，可商用、需署名；属 RL 环境数据，一般不直接用于普通 SFT。

---

### 13. Nemotron-RL-agent-workplace_assistant
**开源协议**：cc-by-4.0
**标签**：nemo-gym
> 实测容量：29 MB

#### 核心概述
职场助理（Workplace Assistant）工具使用型多步智能体环境数据集，NeMo-Gym 格式。字段包含 `id`、`responses_create_params`、`ground_truth`、`category`、`environment_name`。据其卡面说明，Workbench 沙箱环境内置 5 个数据库、26 个工具与 690 个任务，任务覆盖职场常见多步复合操作。

#### 适用场景
- 多步工具使用（multi-step tool use）Agent 训练
- 职场场景任务规划与执行链路强化学习
- 智能体在受限沙箱环境下的决策能力评估

#### 使用备注
CC-BY 4.0；以沙箱环境形式提供，需在 NeMo-Gym 运行时中加载，依赖 26 个工具的实现。

---

### 14. Nemotron-RL-Agentic-Conversational-Tool-Use-Seed-v1
**开源协议**：openmdw-1.1
**标签**：text-generation
> 实测容量：3.6 GB

#### 核心概述
对话式工具调用（Conversational Tool Use）强化学习**种子**数据集，`task_categories` 为 `text-generation`。以多轮对话中的工具选择与参数生成为训练信号，作为更大规模 Agentic 工具调用 RL 数据的种子起点。

#### 适用场景
- 对话场景下工具调用能力的 RL 冷启动
- 多轮对话中函数选择 / 参数填充策略训练
- 作为其他 Agentic-RL 数据集的种子扩展基础

#### 使用备注
协议为 `openmdw-1.1`（Open MDW License 1.1），使用前需核对条款；名含 `Seed` 表示适配后续规模化扩展。

---

### 15. Nemotron-RL-Agentic-Function-Calling-Pivot-v1
**开源协议**：cc-by-4.0
**标签**：nemo-gym
> 实测容量：272 MB

#### 核心概述
通用函数调用（general function-calling）RL 数据集。据其卡面说明，该数据集复用已有专家工具使用轨迹，将轨迹中**每个 assistant 步骤单独建模为一个行为克隆问题**，激励策略模型与专家模型的工具调用选择对齐。

#### 适用场景
- 通用函数调用能力的 RL / 行为克隆训练
- 工具选择对齐（tool-call alignment）与策略蒸馏
- 复用专家轨迹做低成本 RL 数据构造

#### 使用备注
CC-BY 4.0；按"单步行为克隆"组织样本，适合逐步对齐而非整轨迹端到端优化。

---

### 16. Nemotron-RL-Agentic-SWE-Pivot-v1
**开源协议**：cc-by-4.0
**标签**：nemo-gym
> 实测容量：4.8 GB

#### 核心概述
软件工程 Agent 的 RL 数据集。据其卡面说明，提供 GitHub issues 用于训练与验证真实软件的工程智能体，运行环境为 NeMo-Gym 中的 OpenHands；该数据集是 SWE-Gym 与 R2E-Gym 的重构版本，以适配 NeMo Gym 的输入格式。

#### 适用场景
- 真实仓库 Issue 修复类 SWE Agent 的 RL 训练
- OpenHands 环境下的软件工程智能体策略优化
- 作为 SWE-Gym / R2E-Gym 数据的 NeMo-Gym 兼容替代

#### 使用备注
CC-BY 4.0；源自 SWE-Gym 与 R2E-Gym 的重构，引用时建议同时标注原始数据集。

---

### 17. Nemotron-RL-Agentic-Terminal-Pivot-v1
**开源协议**：cc-by-4.0
**标签**：text-generation
**pretty_name**：Nemotron-RL-Agentic-Terminal-Pivot-v1
> 实测容量：1.3 GB

#### 核心概述
终端（Terminal）操作类 Agentic RL 数据集，`task_categories` 为 `text-generation`。字段包含 `schema_version`、`uuid`、`task_name`、`tool_name`、`responses_create_params`；发布文件为 `atcb_terminal_pivot_release_final_v2.jsonl`，提供 `train` 分片。

#### 适用场景
- 终端命令执行类 Agent 的 RL 训练
- 命令行工具选择与参数构造策略优化
- 运维 / 脚本自动化场景的智能体能力强化

#### 使用备注
CC-BY 4.0；样本以 `tool_name` + `responses_create_params` 描述动作，需配合终端执行环境使用。

---

### 18. Nemotron-SFT-Agentic-Finance-v1
**开源协议**：other（license_name: openmdw-1.1）
**标签**：Agentic SFT · 金融
> 实测容量：27 MB

#### 核心概述
金融领域 Agentic 监督微调数据集，`pretty_name` 为 `Nemotron-SFT-Agentic-Finance-v1`。字段为 `messages`（对话消息序列）与 `metadata`，提供 `train` 分片。以对话格式组织金融场景下的智能体任务样本，属体量精简的专项 SFT 集。

#### 适用场景
- 金融场景 Agent 能力的专项 SFT 微调
- 对话式金融任务样本的补充训练
- 小样本低成本领域适配

#### 使用备注
协议为 `openmdw-1.1`（卡面 `license_link` 指向 openmdw.ai），使用前需核对条款；体量极小（27 MB），更适合做领域增量对齐而非主力 SFT。

---

### 19. Nemotron-SFT-Agentic-v2
**开源协议**：cc-by-4.0, apache-2.0, mit
**标签**：Agentic SFT · 多协议
> 实测容量：20 GB

#### 核心概述
Agentic 能力监督微调数据集 v2 版，`task_categories` 为 `text-generation`。数据以 `data/` 目录多分片组织，三项协议并存（cc-by-4.0 / apache-2.0 / mit），是 SFT-Agentic 系列中体量较大的一档，用于智能体任务规划、工具调用与多步执行的监督微调。

#### 适用场景
- Agent 能力主力 SFT 微调
- 多步任务规划与工具调用能力强化
- 与 RL 系列数据配合的 SFT 前置阶段

#### 使用备注
**多协议混装**：使用前须逐样本核对协议归属（cc-by-4.0 需署名、apache-2.0 / mit 宽松可商用）。

---

### 20. Nemotron-SFT-Agentic-v4
**开源协议**：openmdw-1.1
**标签**：Agentic SFT · v4 迭代
> 实测容量：18 GB

#### 核心概述
Agentic 监督微调数据集 v4 版，`task_categories` 为 `text-generation`，数据以 `data/` 目录多配置组织。为 SFT-Agentic 系列的最新迭代，协议统一为 `openmdw-1.1`。

#### 适用场景
- Agent 能力 SFT 微调（推荐优先于 v2 使用）
- 智能体多步任务与工具调用能力强化

#### 使用备注
`openmdw-1.1` 单一协议，条款较统一，便于合规核对；与 v2 为迭代关系，一般择一或按需叠加。

---

### 21. Nemotron-SFT-Math-v4
**开源协议**：cc-by-4.0, cc-by-sa-4.0
**标签**：数学推理 SFT · 含工具调用
> 实测容量：5.2 GB

#### 核心概述
数学推理 SFT 数据集 v4 版，字段包含 `uuid`、`problem`、`expected_answer`、`messages`、`tools`，提供 `train` 分片。样本自带 `tools` 字段，支持工具调用链路下的数学求解，是 Math-v2（RL/通用）之外的 SFT 侧数学能力数据。

#### 适用场景
- 数学解题能力 SFT 微调
- 带工具调用的数学推理训练
- 与 `Nemotron-SFT-SWE-v2/v3` 组合的理工能力强化

#### 使用备注
**双协议共存**：cc-by-4.0 与 cc-by-sa-4.0 需逐样本区分，后者衍生作品须保持同协议开源。

---

### 22. Nemotron-SFT-SWE-v2
**开源协议**：cc-by-4.0, apache-2.0, mit, bsd-3-clause
**标签**：软件工程 SFT · 多协议
> 实测容量：17 GB

#### 核心概述
软件工程（SWE）监督微调数据集 v2 版，`task_categories` 为 `text-generation`，数据以 `data/` 目录组织。四项协议并存（cc-by-4.0 / apache-2.0 / mit / bsd-3-clause），面向真实工程场景的代码理解、Bug 定位与修复类样本。

#### 适用场景
- 软件工程能力 SFT 微调
- 真实项目代码阅读、Debug 与业务开发能力强化
- 与竞赛编程数据互补的工程侧训练

#### 使用备注
**四协议混装**，使用前须逐样本核对；bsd-3-clause 与 mit / apache-2.0 宽松可商用，cc-by-4.0 需署名。

---

### 23. Nemotron-SFT-SWE-v3
**开源协议**：cc-by-4.0, apache-2.0, mit, bsd-3-clause
**标签**：软件工程 SFT · v3 迭代
> 实测容量：11 GB

#### 核心概述
软件工程 SFT 数据集 v3 版，字段包含 `messages`、`uuid`、`license`（**样本级携带许可字段**），提供 `train` 分片。相比 v2 的目录多分片组织，v3 在样本内显式标注 `license`，便于按样本粒度做协议审查。

#### 适用场景
- 软件工程能力 SFT 微调（推荐优先于 v2）
- 需严格协议分离的工程数据训练场景
- 真实工程任务代码能力强化

#### 使用备注
`license` 字段为样本级，**可按字段直接过滤**可再分发样本，是本卷中协议治理最友好的一档。

---

### 24. Open-SWE-Traces
**开源协议**：cc-by-4.0
**标签**：code, synthetic, tools, agents, software
> 实测容量：58 GB

#### 核心概述
开放软件工程智能体**轨迹**数据集，以 Parquet 分片组织，按 `config_name` 分版本、按 agent 框架与基座模型分层：

- **v1.2**：`openhands` / `sweagent` / `minisweagent` 三个 split，轨迹来自 `qwen38_27b` 与 `qwen38_flash_next`
- **v1.1**：`openhands`（`qwen36_27b` / `deepseek_v4_flash_0731`）、`sweagent`（`qwen36_27b`）、`minisweagent`（`qwen36_27b`）
- **v1.0**：`openhands` / `sweagent`（`minimax_m25` / `qwen35_122b`）

#### 适用场景
- 软件工程 Agent 轨迹数据的 SFT / 蒸馏训练
- 不同 agent 框架（OpenHands / SWE-agent / mini-SWE-agent）行为对比
- 跨基座模型（Qwen3.8 / Qwen3.6 / DeepSeek V4 / MiniMax / Qwen3.5）轨迹复用

#### 使用备注
CC-BY 4.0，可商用、需署名；数据已按 `框架/基座模型` 分层，**使用时务必锁定 config 版本**（v1.2 / v1.1 / v1.0），避免跨版本混用导致分布偏移。

---

## 训练推荐流程
> 推荐Nemotron Nano v3后训练顺序
1. 基础对齐：`Nemotron-Instruction-Following-Chat-v1` 第一轮SFT，建立指令遵循底座
2. 专项能力SFT（可按需选择组合）
   - 数学：`Nemotron-Math-v2`（通用数学） + `Nemotron-Math-Proofs-v1`（形式证明） + `Nemotron-SFT-Math-v4`（含工具调用）
   - 代码：`Nemotron-Competitive-Programming-v1`（竞赛算法） + `Nemotron-SWE-v1`（软件工程） + `Nemotron-SFT-SWE-v2/v3`（工程SFT迭代）
   - 科学推理：`Nemotron-Science-v1`
   - Agent能力：`Nemotron-Agentic-v1` + `Nemotron-SFT-Agentic-v2`（或 v4） + `Nemotron-SFT-Agentic-Finance-v1`（金融专项）
   - 多模态（音视频）：`AudioSkills`（音频技能）→ `av-skills`（AV-Skills → AV-Think 递进）
3. 强化学习对齐：`Nemotron-3-Nano-RL-Training-Blend` 做RL偏好优化
4. Agent专项RL（NeMo-Gym环境）
   - 环境类：`Nemotron-RL-agent-calendar_scheduling`、`Nemotron-RL-agent-workplace_assistant`
   - Agentic类：`Nemotron-RL-Agentic-Conversational-Tool-Use-Seed-v1`（种子）→ `Nemotron-RL-Agentic-Function-Calling-Pivot-v1` → `Nemotron-RL-Agentic-Terminal-Pivot-v1` → `Nemotron-RL-Agentic-SWE-Pivot-v1`
5. 轨迹数据补充：`Open-SWE-Traces`（按 v1.2 / v1.1 / v1.0 锁定版本）用于蒸馏或行为对比

> 评测环节可选：`MMOU`（音视频多模态基准，**勿混入训练集**）

## 开源协议总说明
> ⚠️ **重要提醒：各子数据集协议不同，使用前务必单独核对每个数据集许可**
- `cc-by-4.0`：署名4.0，可商用，分发、修改，**只需要标注原作者来源**
- `cc-by-sa-4.0`：署名-相同方式共享4.0，修改/衍生后，衍生作品必须保持相同开源协议
- `odc-by`：Open Data Commons Attribution，开放数据署名协议，保留来源署名
- `openmdw-1.1`：Open MDW License 1.1（NVIDIA 系新协议），条款见 https://openmdw.ai/license/1-1/ ，使用前需自行核对
- `apache-2.0` / `mit` / `bsd-3-clause`：宽松许可，可商用、可修改，需保留版权与许可声明
- `other`：NVIDIA 自定义或来源数据集自带协议，**必须回源核对**

> ⚠️ **多协议混装提醒**：`Nemotron-SFT-Agentic-v2`、`Nemotron-SFT-SWE-v2`、`Nemotron-SFT-SWE-v3`、`Nemotron-SFT-Math-v4` 等在同一目录内并存多种协议，使用前须**逐样本**核对；其中 `Nemotron-SFT-SWE-v3` 在样本内自带 `license` 字段，可按字段直接过滤。

## 引用信息
```bibtex
@misc{nemotron-post-training-v3,
  title={Nemotron-Post-Training-v3: Collection of datasets used in the post-training phase of Nemotron Nano v3},
  author={nv-community},
  year={2026},
  publisher={ModelScope},
  url={https://modelscope.cn/collections/nv-community/Nemotron-Post-Training-v3}
}
```

## 免责声明
1. 本合集数据仅用于大模型研究、模型后训练实验；使用者需要遵守各子数据集对应的开源许可协议。
2. 数据集由 nv-community 发布，文档仅为整理说明，不代表对数据集内容质量担保。
3. 禁止将数据集用于违法、有害内容生成相关场景，请遵守国家相关法律法规。

## Contact
nv-community @ ModelScope

---

> 「***YanYuCloudCube***」
> 「***<admin@0379.email>***」
> 「***Words Initiate Quadrants, Language Serves as Core for the Future***」
> 「***All things converge in cloud pivot; Deep stacks ignite a new era of intelligence***」

**© 2025-2026 YanYuCloudCube™. All Rights Reserved.**
