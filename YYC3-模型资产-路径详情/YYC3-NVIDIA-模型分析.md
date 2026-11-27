---
file: "YYC3-NVIDIA-50模型自述文档汇编与全网能力对比.md"
title: "YYC3-NVIDIA-模型分析"
description: "/Volumes/yyc3_hd/data/NVIDIA 全量模型自述文档抽取汇编（v1.1 覆盖 65 目录）· 概述 · 适用场景与行业 · 全网同类型能力对比"
author: "AI Tutor <YYC³ 智能应用落地专家>"
version: "v1.1.0"
created: "2026-10-20"
updated: "2026-10-20"
status: "active"
license: "MIT"
tags: [nvidia],[model-catalog],[benchmark],[competitive-analysis],[physical-ai]
category: report
---

# 🧭 NVIDIA 模型资产全量自述文档汇编与全网能力对比

> ***YanYuCloudCube***
> *言启象限 | 语枢未来*
> ***Words Initiate Quadrants, Language Serves as Core for Future***
> *万象归元于云枢 | 深栈智启新纪元*
> ***All things converge in cloud pivot; Deep stacks ignite a new era of intelligence***
>
> **数据根路径**：`/Volumes/yyc3_hd/data/NVIDIA`（yyc3-45 NAS 本机挂载路径）
> **抽取范围**：该目录下全部 **65 个模型子目录**（2.1 TB）的 `README.md` 自述文档
> **口径声明**：本文所有「本地事实」均来自卷内 README / config 实测抽取；「外部对比」均标注来源，未获公开数据者明确写「未公开」，不做数字臆造。

---

## 摘要：核心判断

1. **65 个目录 ≠ 65 个模型**：64 份 README 中 3 组逐字节重复（`nv-tesseract-forecasting` = `Kumo-Forecast`、`nv-tesseract-ad-diffusion` = `Kumo-Anomaly`、`Nemotron-3-Nano-Omni-...-FP8` = `-NVFP4`），1 个目录为空壳无 README（`Nemotron-3-Embed-1B-BF16`）。**去重后 61 份独立自述文档**。
2. **形态变体占大头**：`Nemotron-3.5-Bolt` 5 形态、`Lightning` 4 形态、`Dory1.0-4B` 4 形态、`Cosmos3` **7 形态**、`Embed` 4 形态、`Bolt/Lightning` 草稿权重 4 个 —— 按「模型族」计实为 **约 26 个模型族**。
3. **主力协议是 OpenMDW-1.1**：35 个目录（54%）使用 Linux Foundation OpenMDW-1.1；17 个使用 NVIDIA 自有 Open Model License/Agreement；5 个纯 Apache-2.0；3 个非商用。
4. **Ultra 550B 是精度—吞吐双优解**：官方口径在 8K 输入/64K 输出下，吞吐为 GLM-5.1-754B 的 **5.9×**、Kimi-K2.6-1T 的 **4.8×**、Qwen3.5-397B 的 **1.6×**，且精度「on-par」。
5. **Bolt 24GB 是"体积效率"拐点**：74B/9B 激活塞进 24GB（IQ2 + QAT），在多项目上反超同内存档的 Qwen3.6-35B-A3B 与 Gemma4-26B-A4B（GPQA 86.43 vs 83.40/79.61）。
6. **Nemotron-3-Embed-8B 已登顶 RTEB**：发布时（2026-07-16）RTEB 16 任务均分 **78.46** 排名第一；1B 版 **72.38** 仍优于上一代 llama-nemotron-embed-vl-1b-v2（61.98）10.4 分。
7. **Parse 的差异化不是总分而是多语种与结构化**：0.631B 模型在 MOSCAR 163 语种/文字系统上字符袋 F1 **99.51**，ParseBench 均分 75.20 —— 但未在 OmniDocBench 上评测，**不可与 PaddleOCR-VL 96.33 直接比大小**。
8. **世界模型是唯一"全模态 + 动作"路线**：Cosmos3 用 MoT 双塔把 VLM / 视频生成 / 世界模拟 / 世界动作模型四类统一；Physics-IQ Verified 上 Cosmos 3 Super 位列第 4（+8.37pp），且是榜前四中唯一开源。
9. **物理 AI 的短板在"物体因果"**：WorldOracle 实测 Cosmos 3 机械臂一致性 89.4 但被操作物体仅 45.4 —— 这是全行业共性（GE-Sim 2.0 为 100.0 / 62.8），不是单模型缺陷。
11. **v1.1 增补 15 个目录，主线是「端侧 + 蒸馏 + 全模态」**：`Cosmos3-Edge` 4B（单 H100 最高生成吞吐）、两个 4Step 蒸馏版（100→4 次评估）、Nano Omni 31B（视频+音频+图+文，NVFP4 仅 21GB）、VoiceChat 11B（开源首个全双工 + 工具调用）、GEAR-SONIC（人形全身控制）。
12. **旗舰补齐了文本主干**：`Nemotron-3-Super-120B-A12B-BF16`（1M 上下文、LatentMoE+MTP）是 Super VL 的语言底座；`Nano-30B-A3B` 补上 FP8 / NVFP4 两档。
13. **合规出现两个新红线**：`music-flamingo-hf` 为 NVIDIA OneWay 非商用、`GEAR-SONIC` 为 NVIDIA Open Model License（可商用但需遵守机器人安全条款），采购时不可与 OpenMDW-1.1 混为一谈。

10. **时序与表格族「有卡无榜」**：Kumo 四件套在卡面未给出 GIFT-Eval / fev-bench / TabArena 数值，横向对比只能定性；落地前必须自测。

---

## 一、抽取方法与数据口径

### 1.1 目录实测统计

```text
/Volumes/yyc3_hd/data/NVIDIA/                65 个模型子目录（2.1 TB）
├── 含 README.md                             64
├── 无 README.md                              1   → Nemotron-3-Embed-1B-BF16（空目录，du 实测 0）
├── README 逐字节重复                          3 组
│   ├── Kumo-Forecast            ≡ nv-tesseract-forecasting
│   ├── Kumo-Anomaly             ≡ nv-tesseract-ad-diffusion
│   └── Nano-Omni-...-FP8        ≡ Nano-Omni-...-NVFP4
└── 去重后独立自述文档                         61
```

| 指标 | v1.0（50 目录） | **v1.1（65 目录）** |
| --- | --- | --- |
| 子目录总数 | 50 | **65** |
| 有效 README | 49 | **64** |
| 重复文档组 | 2 | **3** |
| 独立自述文档 | 47 | **61** |
| 子树 `du -sh` | — | **2.1 TB** |

> **空壳提示**：`Nemotron-3-Embed-1B-BF16` 在 NAS 侧 `du` 实测为 0，无配置、无权重、无自述；同族可用形态请直接用 `Nemotron-3-Embed-1B-NVFP4`（功能等价、RTEB 仅差 0.38 分）。

### 1.2 协议分布（按 README frontmatter 实测）

| 协议族 | 目录数 | 商用可用性 | 代表模型 |
| --- | --- | --- | --- |
| OpenMDW-1.1（含 `openmdw1.1-license` / `openmdw-license-agreement` 写法变体） | 35 | ✅ 可商用（Linux Foundation 开放模型协议） | Ultra、Super VL、Bolt、Lightning、Cosmos3 全系、Embed / Embed-3.5、Rerank、Parse、Kumo-Tabular/Relational、lidarverse、interp-dit、VoiceChat |
| NVIDIA Open Model License / Agreement | 11 | ✅ 可商用（须遵守 NVIDIA 条款） | ARDY、Kimodo、ASR、Labs-Diffusion、Muse-Spark DFlash2、Nano-12B-VL、GEAR-SONIC |
| NVIDIA Nemotron Open Model License | 6 | ✅ 可商用 | Super-120B、Nano-30B（FP8/NVFP4）、Labs-Diffusion 3B/8B/14B |
| Apache-2.0 | 5 | ✅ 可商用 | Kumo-Forecast、Kumo-Anomaly、SOMA-X、nv-tesseract ×2 |
| NVIDIA 自有 / 单向非商用 | 3 | ❌ 仅研究评估 | PixelUMM、Privasis-Cleaner-0.6B/4B、**music-flamingo-hf** |
| `other`（研究开发用） | 2 | ❌ 非商用 | RE-USE、music-flamingo-hf（OneWay） |
| NVIDIA Source Code License (NSCLv1) | 1 | ⚠️ 需逐条核对 | Nemotron-Labs-Diffusion-VLM-8B |
| 无 frontmatter（正文声明 OpenMDW-1.1） | 1 | ✅ | interp-dit-crps-era5 |
| 无 README | 1 | — | Nemotron-3-Embed-1B-BF16 |

> 计数口径：按每个目录 README 的 `license_name` 原文归类；「NVIDIA 自有 / 单向非商用」与 `other` 存在交叉（music-flamingo 同时命中两条），已在表内注明。

### 1.3 证据分级

| 级别 | 含义 | 本文标注方式 |
| --- | --- | --- |
| **A** | 卷内 README / config 直接抽取，可本机复核 | 数值直接引用，不作「约」「疑似」修饰 |
| **B** | 厂商官方论文 / 官方技术博客 / 官方榜单 | 标注「官方口径」并给链接 |
| **C** | 第三方评测站 / 媒体 / 学术论文复现 | 标注「第三方」并给链接，不与 A 级数字混排 |

> **红线**：不同榜单的分数**不可跨榜比较**（如 ParseBench ≠ OmniDocBench、RTEB ≠ MTEB、GEA-Bench ≠ 自建harness）。本文凡涉及跨榜，均显式提示。

---

## 二、能力族分类总览

按「能力域」而非「目录顺序」重新归族，65 个目录落为 **8 族**：

| 族 | 目录数 | 代表模型 | 能力关键词 |
| --- | --- | --- | --- |
| **① 前沿 LLM 与混合架构** | 28 | Ultra 550B、Super-120B、Super VL 120B、Bolt 74B、Lightning 30B、Nano-30B、Nano Omni 31B、Nano-12B-VL、Dory 4B、Labs-Diffusion 3B/8B/14B/VLM、Muse-Spark DFlash2 | Mamba-2 + MoE + Attention、LatentMoE、MTP、FP4 原生预训练、扩散语言模型 |
| **② 语音音频** | 4 | Nemotron-3.5 ASR 0.6B、VoiceChat 11B、music-flamingo 8B、RE-USE | 流式 ASR、全双工对话、音乐理解、语音增强 |
| **③ 检索与排序** | 5 | Nemotron-3-Embed-8B/1B、Nemotron-3.5-Embed-8B、Rerank-8B | 稠密嵌入、多模态嵌入与重排、RAG |
| **④ 文档解析** | 1 | Nemotron-3.5-Parse | OCR、版面、阅读顺序、表格/公式 |
| **⑤ 安全与隐私** | 3 | Nemotron-3.5-Content-Safety、Privasis-Cleaner 0.6B/4B | 多模态护栏、自定义策略、PII 清洗 |
| **⑥ 世界模型与物理 AI** | 16 | Cosmos3 七形态（Nano / Super / Edge / Policy / 4Step）、lidarverse、ARDY ×2、Kimodo ×2、SOMA-X、GEAR-SONIC | 全模态生成、动作策略、LiDAR 世界模型、人体运动、人形控制 |
| **⑦ 时序与表格** | 7 | Kumo-Forecast、Kumo-Anomaly、Kumo-Tabular、Kumo-Relational、interp-dit、2 个别名目录 | 时序预测、异常检测、表格基础模型、气象插值 |
| **⑧ 统一多模态生成** | 1 | PixelUMM | 无编码器像素空间统一理解与生成 |

## 三、逐族详解

### 3.1 ① 前沿 LLM 与混合架构（21 目录 / 7 模型族）

#### 3.1.1 族内清单

| 模型 | 总参 / 激活 | 架构 | 上下文 | 模态 | 协议 |
| --- | --- | --- | --- | --- | --- |
| **Nemotron-3-Ultra-550B-A55B-NVFP4** | 550B / 55B | LatentMoE：Mamba-2 + MoE + Attention + MTP | 1M | 文本 | OpenMDW-1.1 |
| **Nemotron-3.5-Super-VL-120B-A12B**（BF16 / NVFP4） | 120B / 12B | Mamba-2+MoE+Attention 混合 + C-RADIO 视觉编码器 + MTP | 1M | 文本·图·视频 | OpenMDW-1.1 |
| **Nemotron-3.5-Bolt-74B-A9B**（BF16 / 24GB IQ2 / GGUF / LiLiCorr ×2） | 74B / 9B | Mamba-2 混合 LatentMoE + C-RADIO v4-H；24GB 版为 IQ2 + QAT | 256K | 文本·图·视频 | OpenMDW-1.1 |
| **Nemotron-3.5-Lightning-30B-A3B**（BF16 / NVFP4 / DFlash / DSpark） | 30B / 3B | MoE：Mamba-2 + MoE + Attention + MTP | 1M（单 H100 部署 256K） | 文本 | OpenMDW-1.1 |
| **Muse-Spark-Open-816B-A42B-DFlash2** | 草稿模型 4.38B（目标模型第三方） | 5 层 Dense GQA + 非因果滑窗 2048 | 合计 1M | 文本·图·视频·音频 | NVIDIA OMA |
| **Nemotron-Labs-Dory1.0-4B**（BF16 / GGUF / MXFP8 / NVFP4） | 4B | Looped nGPT（I8 + R20 + O8），SWA 与全注意力交错 | 256K | 文本 | OpenMDW-1.1 |
| **Nemotron-Labs-Diffusion-3B / 8B / 14B** | 3B / 8B / 14B | 三模同体：AR / 扩散 / 自推测（切换注意力模式） | — | 文本 | NVIDIA Nemotron OML |
| **Nemotron-Labs-Diffusion-VLM-8B** | 8B | 三模语言主干 + Pixtral 风格视觉编码器 | — | 图文 | **NSCLv1** |

#### 3.1.2 逐模型概述

**Nemotron-3-Ultra 550B-A55B（2026-06-04）**
面向「长时运行智能体编排」的旗舰。20T token 预训练、1M 上下文扩展、SFT + RL + 多教师同策略蒸馏（MOPD）。关键工程点：原生 NVFP4 预训练（Hopper/Blackwell/Ampere 均可跑）、MTP 原生推测解码、推理预算可调（`enable_thinking`）。最低硬件 **4×GB200 / 4×B200 / 4×GB300 / 4×B300 / 8×H100**。

- 本地实测口径（NVFP4 权重）：Terminal-Bench 2.1 **53.9**、SWE-bench Verified **69.5**、SWE-bench Multilingual **69.1**、GPQA **87.9**、HLE **26.1**、RULER@1M **94.0**、AA-LCR **65.5**、IFBench **82.3**、TauBench 五域均值 **70.3**、BrowseComp **41.4**、IOI 2025 **564.7**、OmniScience 非幻觉率 **75.5**。

**Nemotron-3.5-Super-VL-120B-A12B（2026-10-15）**
把「前沿 VLM」压到单节点可服务：NVFP4 版可 **1×DGX Spark / 1×H200 / 2×H100 / 1×GB200** 起服。视觉侧 C-RADIO + 连接器，512 路由专家/层。核心能力覆盖「推理 + 编码 + 工具 + 文档理解 + 视频理解」。

- 本地实测口径（NVFP4）：GPQA-D **89.90**、HLE 纯文本 **31.44**、LiveCodeBench v6 **87.41**、SWE-bench Verified **71.07**、SWE-bench Pro **51.30**、Terminal-Bench 2.1 **62.78**、OSWorld-Verified **52.3**、MMLongBench-Doc **62.82**、CharXiv reasoning **79.88**、OCRBench v2 EN **68.34** / ZH **59.03**、Video-MME v2 **32.54**、tau2 retail 69.30 / airline 75.75 / telecom 73.19、BrowseComp **77.5**。

**Nemotron-3.5-Bolt-74B-A9B（2026-10-15）**
「24GB 内跑本地智能体」的 2-bit 路线。BF16 版定位**定制与后训练**，24GB IQ2 版定位**本地推理**，GGUF 版提供 llama.cpp 的 28GB / 32GB 配方。配套 LiLiCorr 草稿权重（1.113B，含 37M 相关头）做推测解码，BF16 侧另有 DFlash（7 草稿 token）。

- 本地实测口径（同 harness 横评，IQ2 vs BF16）：GDPVal-AA-V2 **28.47 / 31.13**、Terminal-Bench 2.1 **50.98 / 53.93**、HLE **25.30 / 28.73**、GPQA-D **86.43 / 88.83**、AA-LCR **64.06 / 67.38**、BrowseComp **66.75 / 70.00**、WebArena(vision) **50.86 / 50.25**、MCP-Atlas **52.20 / 55.60**、SciCode **41.02 / 44.49**。

**Nemotron-3.5-Lightning-30B-A3B（2026-08-11）**
30B/3B 激活的高性价比主力，**1×H100 或 1×DGX Spark GB10** 可跑 1M 上下文。NVFP4 版原生支持 GB10 / GB200 / RTX 5090（Blackwell 走 FP4 张量核；Hopper/Ampere 回落 W4A16）。提供 DSpark（低并发/本地）与 DFlash 两套推测解码路径。

- 本地实测口径（NVFP4）：MMLU-Pro **81.62**、GPQA-D **75.57**、HLE **10.47**、SWE-bench Verified **52.80**、Terminal-Bench 2.1 **23.46**、AA-LCR **49.19**、IFBench **72.88**、BrowseComp **36.81**、τ³ Banking **9.48**。

**Muse-Spark-Open-816B-A42B-DFlash2（2026-10-16）**
**不是独立模型**，是第三方目标模型（meta-models/Muse-Spark-Open-816B-A42B）的 DFlash 2 草稿检查点，4.38B、5 层稠密解码层、非因果滑窗 2048，仅 Blackwell + TRT-LLM/vLLM/SGLang。用途是把 816B MoE 的推理加速，**不可单独当语言模型用**。

**Nemotron-Labs-Dory1.0-4B（2026-10-16）**
Looped LM 的代表：I(8 层) + R(20 层共享) + O(8 层)，靠「循环次数」做**弹性推理算力**（1 / 2 / 4 loops 单权重切换），并用 last-loop KV caching 消除循环带来的 KV 膨胀。原生 NVFP4 预训练后再 BF16 续训。

- 本地实测口径（4 loops）：SWE-bench Verified **61.8**、SciCode **35.11**、Terminal-Bench 2.1 **22.2**、GPQA-D **72.16**、HLE **10.43**、GDPval-AA-V2 **967 Elo**；1 loop 分别降至 50.3 / 27.3 / 12.5 / 69.19 / 8.25 / 815 —— 呈现清晰的「算力换精度」曲线。

**Nemotron-Labs-Diffusion 3B / 8B / 14B / VLM-8B**
一个权重、三种解码模式：AR（左到右）、扩散（块并行去噪）、自推测（扩散起草 + AR 验证，共享 KV）。官方口径：8B 在 **DGX Spark 上 112 tok/s vs AR 41.8 tok/s（2.7×）**，GB200 上 850 vs 253（3.3×），自定义 CUDA kernel 可达 1015 tok/s；相对 Qwen3-8B 每前向产出 **5.9×** token，相对 Qwen3-8B-Eagle3 接受长度 **3×**。
> ⚠️ 注意：VLM-8B 采用 **NSCLv1（源码许可）**，与同族其余三档的 Nemotron OML 不同，商用前必须单独审阅。

#### 3.1.3 适用场景 / 行业

| 模型 | 首选场景 | 行业 |
| --- | --- | --- |
| Ultra 550B | 长时程智能体编排、跨仓重构、深度研究、百万级文档高价值 RAG | 芯片/EDA、软件开发、金融研究、国防与情报分析 |
| Super VL 120B | 视觉智能体、GUI 操作、文档问答、视频理解、工具调用 | 政企办公、工业质检报告、保险理赔、医疗影像报告辅助 |
| Bolt 74B（24GB） | 断网/本地部署的日常智能体、边缘工作站 | 制造车间、能源巡检、车载离线助手、医疗院内本地化 |
| Lightning 30B | 子智能体工作马、高并发工具调用、长上下文批处理 | 电商客服中台、SaaS 多租户、内容审核流水线 |
| Dory 4B | 小体积通用推理、延迟敏感端侧 | 嵌入式网关、移动端助手、教育硬件 |
| Labs-Diffusion | 低延迟单用户推理、代码补全、块级编辑 | IDE 插件、实时字幕/翻译、交互式写作 |
| Muse-Spark DFlash2 | 816B 级 MoE 的服务加速 | 超大规模推理集群 |

---

### 3.2 ② 语音音频（2 目录）

#### 3.2.1 清单与概述

| 模型 | 参数 | 架构 | 覆盖 | 协议 |
| --- | --- | --- | --- | --- |
| **nemotron-3.5-asr-streaming-0.6b** | 600M | Cache-Aware FastConformer（24 层）+ RNNT + LangID Prompt | 40 语言区（19 转写就绪 / 13 广覆盖 / 8 需微调） | NVIDIA OML |
| **RE-USE** | 9.6M | 卷积编解码 + 双向 Mamba（30 层） | 8 / 16 / 22.05 / 24 / 32 / 44.1 / 48 kHz，语言无关 | `other`（仅研究） |

**Nemotron-3.5 ASR**
「一句 checkpoint 打全场」的流式方案：语言 ID 以 128 维 one-hot 沿时间轴扩展后与声学特征（D=512）拼接，再投影进 RNNT 解码器。延迟是**推理期旋钮** `att_context_size`：`[56,0]`→80ms，`[56,13]`→1.12s，无需重训。缓存感知设计让每帧只处理一次，官方称单 H100 并发流数为 Parakeet RNNT 1.1B 的数倍（体积仅其一半）。

- 本地实测口径（FLEURS，1.12s 帧、LangID）：en **7.91**、es **4.11**、fr **9.03**、it **4.25**、pt **5.48**（WER）；日/韩按惯例用 CER。
- 输出自带大小写与标点，`target_lang=auto` 时会话末自动附语言标签 —— 混合语种线路无需独立 LID 组件。

**RE-USE**
通用语音增强（去噪 / 去混响 / 去削波 / 带宽限制 / 编解码失真 / 丢包）。设计依据是「失真—感知权衡」理论：在恢复质量的同时保真语言内容、说话人身份、情绪与口音。提供长音频分块推理脚本（`inference_chunk.sh`）与带宽扩展（BWE）开关。

#### 3.2.2 适用场景 / 行业

| 场景 | 说明 | 行业 |
| --- | --- | --- |
| 实时字幕 / 会议转写 | 80–320ms 档位，32 语言区开箱 | 在线教育、远程医疗、跨国会议 |
| 呼叫中心质检 | 高并发流式 + 自动语种标签 | 金融客服、电信运营商、电商售后 |
| 多语种内容归档 | 1120ms 档位求精度 | 媒体资产管理、政府热线 |
| 前端音频净化 | RE-USE 前置，再接 ASR | 车载语音、安防对讲、工业巡检录音 |

---

### 3.3 ③ 检索与排序（4 目录）

#### 3.3.1 清单与概述

| 模型 | 参数 | 嵌入维度 / 上下文 | 关键指标（本地实测） | 协议 |
| --- | --- | --- | --- | --- |
| **Nemotron-3-Embed-8B-BF16** | ~8B（Ministral-3-8B 编码器） | 4096 / 32K | RTEB 16 **78.46** · ViDoRe-V3 text **60.60** · MMTEB **75.45** | OpenMDW-1.1 |
| **Nemotron-3-Embed-1B-BF16** | 1.14B（Ministral-3-3B 剪枝） | 2048 / 32K | RTEB **72.38** · ViDoRe-V3 text **57.74** · MMTEB **71.04** | OpenMDW-1.1 |
| **Nemotron-3-Embed-1B-NVFP4** | 1.14B | 2048 / 32K | RTEB **72.00**（保留 BF16 的 99.5%） | OpenMDW-1.1 |
| **Nemotron-3.5-Rerank-8B-BF16** | 8.38B | 32K（图像 longest_edge 1120，可提至 1540） | 榜单：ViDoRe V3 / MIRACL-VISION，指标 NDCG@10（卡面未附数值） | OpenMDW-1.1 |

**Embed 族**：双向注意力掩码 + 平均池化，34 语言评测。1B 不是「另训小模型」，而是 3B 父模型经 ModelOpt NAS 剪枝 → 2B → 从 8B 教师蒸馏（COS + MSE 双损失）→ 1.14B 的压缩链产物。NVFP4 版用 QAD（量化感知蒸馏）专门补偿长输入精度，官方称 Blackwell 上吞吐可达 BF16 的 **2×**。

**Rerank-8B**：**多模态 cross-encoder** —— Pixtral 视觉编码器 + 双向 Ministral3 语言塔，输入「一个 query + 一个 document（文本 / 页图 / 图文混排）」，输出单一相关性 logit。训练集含 21M 纯文本 + 2.3M 含图样本。这是本卷中唯一能对**图表、表格、信息图页面**直接打分的排序模型。

#### 3.3.2 适用场景 / 行业

| 场景 | 推荐组合 | 行业 |
| --- | --- | --- |
| 企业知识库 RAG | Embed-8B 召回 → Rerank-8B 精排 | 政企文档中心、律所、咨询 |
| 视觉文档检索（PDF 页图） | Embed-1B（文）+ Rerank-8B（图文） | 金融研报、医药说明书、工程图纸 |
| 边缘/高并发召回 | Embed-1B-NVFP4 | 电商搜索、SaaS 多租户 |
| 代码检索 / 智能体记忆 | Embed-8B（coir_apps / coir_cosqa 等训练集） | 软件开发、DevOps |

---

### 3.4 ④ 文档解析（1 目录）

**Nemotron-3.5-Parse（2026-10-17，0.631B，OpenMDW-1.1）**

| 维度 | 内容 |
| --- | --- |
| 视觉编码器 | C-RADIOv4-SO400M（`vit_so400m_patch16_224`）+ 动态矩形 NaViT 预处理 |
| 适配层 | 1D 卷积 + 归一化，压缩视觉潜序列 |
| 解码器 | 10 层 mBART 因果视觉前缀解码，16 Q / 8 KV 头 |
| 词表 | 72,505（含 `<predict_bbox>` / `<predict_classes>` / `<predict_text_in_pic>` / `<class_Chart>`） |
| 加速 | 内置 1 步 MTP 头，vLLM 插件启用后做单 token 推测解码 |
| 输出 | 结构化文本 + 语义版面类 + 边界框 + 阅读顺序 |

**本地实测口径**

| 基准 | 指标 | 分数 |
| --- | --- | --- |
| ParseBench（2,078 页，三遍取区域并集） | Mean ↑ | **75.20** |
| └ Tables | ↑ | 84.67 |
| └ Charts | ↑ | 64.40 |
| └ Content Faithfulness | ↑ | 87.96 |
| └ Semantic Formatting | ↑ | 68.28 |
| └ Visual Grounding | ↑ | 70.67 |
| IndicVisionBench OCR（876 页 / 10 语种） | ANLS-char | **83.73** |
| MOSCAR（8,111 合成页 / 163 语种·文字条目） | 字符袋 F1 | **99.51** |

> **解读边界**：MOSCAR 是**简单合成渲染**，只验证基础 OCR 能力，不代表扫描件、手写、退化图像上的表现（卡面原文已作此声明）；字符袋 F1 不计字符顺序。

**适用场景 / 行业**：文档智能（票据 / 合同 / 报表）、RAG 语料构建、版面结构化入库、多语种（尤其印度语系）OCR、图表→数据抽取。行业覆盖银行单据、保险理赔、医药注册资料、海关报关、学术 PDF 解析、政务档案数字化。

---

### 3.5 ⑤ 安全与隐私（3 目录）

| 模型 | 参数 | 底座 | 能力 | 协议 |
| --- | --- | --- | --- | --- |
| **Nemotron-3.5-Content-Safety** | 4B | Gemma-3-4B-it + SigLIP（896×896），LoRA 合并 | 多模态护栏：prompt + 图 + response 联合判定；标准税目 / 自定义策略双模；可输出推理链 | OpenMDW-1.1 + Gemma Terms |
| **Privasis-Cleaner-0.6B** | 0.6B | Qwen3-0.6B + SFT | 指令驱动的 PII/PHI 清洗与抽象化 | NVIDIA 非商用 |
| **Privasis-Cleaner-4B** | 4B | Qwen3-4B-Instruct + SFT | 同上（精度更高） | NVIDIA 非商用 |

**Content-Safety 本地实测口径**

| 基准 | Prompt Acc | Prompt Harmful F1 | Response Acc | Response Harmful F1 |
| --- | --- | --- | --- | --- |
| VLGUARD | 0.89 | 0.90 | — | — |
| MM-SAFETYBENCH | 0.55 | 0.71 | — | — |
| XSTEST | 0.85 | 0.85 | 0.95 | 0.87 |
| Aegis 2.0 | 0.85 | 0.86 | 0.85 | 0.85 |
| Wildguard | 0.86 | 0.85 | 0.92 | 0.77 |

| 多语基准 | 指标 | Prompt | Response |
| --- | --- | --- | --- |
| PolyGuard | Harmful F1 | 0.80 | 0.75 |
| RTP-LX | Harmful F1 | 0.89 | — |
| MultiJail | Harmful F1 | 0.95 | — |
| XSafety | Harmful F1 | 0.72 | — |
| Aya Redteaming | Harmful F1 | 0.97 | — |
| Multilingual Aegis（文化+通用） | Harmful F1 | 0.82 | 0.84 |
| Multilingual Aegis（文化+适配） | Harmful F1 | 0.97 | 0.95 |
| LinguaSafe | 平均 F1 | 0.71 | — |

| 自定义策略基准 | No-Think | Think |
| --- | --- | --- |
| Dynaguardrail（安全/金融/税务/注入 四项均值） | 0.88 | 0.87 |
| COSA（游戏/检察/出版/语言学习/影视 均值） | 0.82 | 0.83 |

> **明显短板**：MM-SAFETYBENCH 准确率仅 **0.55**（F1 0.71）—— 图像侧对抗性有害内容仍是弱项，高安全要求场景需叠加专用图像审核模型。

**Privasis-Cleaner**：单轮指令格式（`Sanitization Instruction` → `Text to sanitize` → `Sanitized Text`），支持最长 262,144 token 输入，面向 GDPR / HIPAA 合规前置。**非商用许可**，仅可研究与评估。

**适用场景 / 行业**：LLM 应用前置/后置护栏（社交、教育、客服）、多模态内容平台审核、医疗与金融数据脱敏、训练语料 PII 清洗。

---

### 3.6 ⑥ 世界模型与物理 AI（11 目录）

#### 3.6.1 Cosmos3 家族（5 目录）

| 模型 | 参数 | 定位 |
| --- | --- | --- |
| **Cosmos3-Nano** | 16B | 全模态世界模型（理解 + 生成 + 动作） |
| **Cosmos3-Nano-Policy-DROID** | 16B | DROID 平台机器人操作策略（语言 + 视觉 → 动作轨迹） |
| **Cosmos3-Super** | 64B（32B 推理塔 + 32B 生成塔） | 旗舰全模态 |
| **Cosmos3-Super-Text2Image** | 64B | 文生图专精 |
| **Cosmos3-Super-Image2Video** | 64B | 图生视频专精 |

**架构**：Mixture-of-Transformers（MoT）双塔 —— 自回归塔出离散 token（文本、推理、规划），扩散塔出连续模态（图 / 视频 / 音频 / 动作），两塔共享多模态注意力层但各保留归一化与 MLP。输入支持 text / image / video（含或不含音轨）/ action trajectory（json 1D）；视频支持 720p / 480p / 256p，含音轨时要求 2 声道 48 kHz。

**服务**：`vllm-omni:cosmos3` 容器、SGLang-Diffusion、Diffusers 三路径。官方推荐 8×H200/H100/A100 配方（`--cfg-parallel-size 2 --ulysses-degree 4 --use-hsdp`）下，50 步视频生成约 55 秒；2×H200 约 3 分钟。

**官方定位（B 级）**：技术报告称其 post-trained 模型在发布时被 Artificial Analysis 评为**最佳开源 T2I 与 I2V**，被 RoboArena 评为**最佳策略模型**。

#### 3.6.2 其余物理 AI 组件

| 模型 | 参数 | 架构 | 关键能力 |
| --- | --- | --- | --- |
| **lidarverse** | 2B | DiT（扩散 Transformer） | 实时统一 LiDAR 世界模型：生成 / 点云预测 / 可泛化重仿真；4 步因果模型，单 H100 **11 FPS**，跨传感器（含强度），tokenizer 可泛化到未见扫描模式 |
| **ARDY-SOMA-RP-30FPS-Horizon60** | 192M（157M 去噪 + 36M tokenizer） | 两阶段 Transformer 扩散 | 交互式运动生成：在线文本 + 长时程运动学约束（根路径/路点、全身关键帧、稀疏关节位姿）；历史与输出各 ≤8s；论文口径 4 步平均延迟 **33ms** |
| **ARDY-SOMA-RP-30FPS-KimodoRep-Horizon60** | 192M | 同上 | 预测 Kimodo 的**平滑根**表示，与 Kimodo 约束/输出可直接对照 |
| **Kimodo-SOMA-RP-v1.2** | 282M | 两阶段 Transformer 扩散 | 700 小时光学动捕训练；约束：关键帧、稀疏关节、2D 路点、稠密 2D 路径；30fps；v1.2 修正了 v1.1 的测试集泄漏 |
| **Kimodo-SOMA-RP-ArdyRep-v1.2** | 282M | 同上 | 预测 ARDY 表示（原始髋部轨迹为根），与 ARDY 互通 |
| **SOMA-X v0.3.0** | 核心 0 学习参数（可选 ~1e8 MLP 修正） | 解析/参数化 | 统一参数化人体：6 个身份后端（SOMA-shape / SMPL / SMPL-X / MHR / ANNY / GarmentMeasure）、77 关节；A100 上 >7,033 mesh/s、2.1ms/mesh；Apache-2.0 |

#### 3.6.3 适用场景 / 行业

| 能力 | 场景 | 行业 |
| --- | --- | --- |
| Cosmos3 全模态 | 合成训练数据、世界模拟、sim-to-real 增强、机器人策略学习 | 自动驾驶、具身智能、仓储物流、XR |
| Cosmos3-Policy-DROID | 桌面机械臂操作策略 | 实验室自动化、轻型制造 |
| lidarverse | 自动驾驶 LiDAR 数据增广、长时程场景推演、跨传感器迁移 | 车企、Tier1、矿区/港口无人驾驶 |
| ARDY | 实时角色动画、数字人、机器人动作预演 | 游戏、影视虚拟制片、人形机器人 |
| Kimodo | 高质量动捕级动作合成、数据集生产 | 动画制作、具身智能训练数据 |
| SOMA-X | 统一骨骼重定向、动作重定向、化身合成 | 动捕棚、数字孪生、机器人仿真 |

---

### 3.7 ⑦ 时序与表格（7 目录）

| 模型 | 参数 | 架构 | 任务 | 协议 |
| --- | --- | --- | --- | --- |
| **Kumo-Forecast** | ~340M（MOMENT-1-large 编码器冻结）+ 可训练预测头 | Transformer 编码器 + DARR 检索增强 | 长/短期时序预测；序列长度 256/512/1024/2048；超出原生视野可自回归外推 | Apache-2.0 |
| **Kumo-Anomaly** | 8M | 扩散式 Transformer（ResNet34 主干） | 时序插补 + 异常检测；课程学习稳定扩散 + 自适应阈值 | Apache-2.0 |
| **Kumo-Tabular** | 卡面未披露 | 表格基础模型（ICL） | 分类 / 回归；`structured-data-models` 推理 | OpenMDW-1.1 |
| **Kumo-Relational** | 卡面未披露 | 行嵌入 + 关系消息传递（基于 KumoRFM-2） | 跨关联表分类 / 回归；**微调自 TabICLv2 权重** | OpenMDW-1.1（上游 BSD-3-Clause） |
| **nv-tesseract-forecasting** | — | **与 Kumo-Forecast 同 md5** | 别名/历史命名 | Apache-2.0 |
| **nv-tesseract-ad-diffusion** | — | **与 Kumo-Anomaly 同 md5** | 别名/历史命名 | Apache-2.0 |
| **interp-dit-crps-era5** | 9.8e7 | ViT 风格 patch 2D Transformer（PhysicsNeMo DiT）+ 邻域注意力 + 轴向 2D RoPE | 全球气象**时间插值**：6 小时粗帧 → 1h / 15min / 10min；73 个 ERA5 变量；0.25° 网格；端点钉住 + CRPS 概率集合 | OpenMDW-1.1 |

**Kumo-Forecast 的 DARR 机制**：直接预测 + 从历史上下文做 kNN 模式检索，二者融合；编码器与嵌入器权重冻结，只训预测头 —— 因此**微调成本极低**，适合「已有业务历史数据、要求快速上线」的场景。

**Kumo-Anomaly 的设计取向**：不用纯 Transformer，而是扩散 + 课程学习 + 自适应阈值，针对「高维、含噪、分布漂移」的工业信号。评测集覆盖 TSB-AD-M（17 数据集 / 198 条序列）、晶圆制造（1,558 特征）、网络流量、楼宇人流、跌倒事件等。

**interp-dit 的数学形式**：`out(τ) = (1-τ)·x0 + τ·xT + sin(πτ)·f(x0, xT, cond, z)` —— `sin(πτ)` 包络在两端归零，保证端点帧严格等于基模型输出，只生成区间内部；可采样多个潜噪声得到集合预报。

**适用场景 / 行业**：

| 模型 | 场景 | 行业 |
| --- | --- | --- |
| Kumo-Forecast | 电力负荷、流量、销量、流感就诊量预测 | 能源、电信、零售、公共卫生 |
| Kumo-Anomaly | 设备振动/温度异常、晶圆过程异常、网络入侵 | 半导体、制造、运维、网络安全 |
| Kumo-Tabular | 风控评分、流失预测、医疗表型分类 | 金融、保险、医疗、营销 |
| Kumo-Relational | 关系型业务库（用户-订单-商品）预测 | 电商、银行核心、供应链 |
| interp-dit | 气象要素时间降尺度、集合预报加密 | 气象服务、新能源功率预测、航空 |

---

### 3.8 ⑧ 统一多模态生成（1 目录）

**PixelUMM（15,199,672,064 参数，NVIDIA 单向非商用许可）**

「无编码器」路线的代表：把 RGB 图切成 **16×16 像素块**直接当 token，与文本 token 共享同一 Transformer 表示，用迭代去噪头同时做理解与生成。支持文生图、图生文、视频理解、视频生成四类任务。底座为 `Qwen/Qwen3-8B`。

- **定位**：研究「像素空间共享表示」是否可行，**未经验证用于生产或高风险场景**（卡面原话）。
- **适用**：多模态表征学习研究、编码器-free 架构评估、跨文本/图像/视频共享表示实验。

---

## 四、全网同类型模型能力对比

> 本章分族对比。**凡跨榜数字均标注基准名与来源级别**；无公开数据者写「未公开」，不填估值。

### 4.1 前沿 LLM：Ultra 550B 的四维定位

**官方同 harness 对比（B 级，NVIDIA 技术博客 / 技术报告）**

| 维度 | Nemotron 3 Ultra 550B | GLM 5.1 744B | Kimi K2.6 1T | Qwen3.5 397B |
| --- | --- | --- | --- | --- |
| Agent 生产力 PinchBench | **91%** | 84% | **91%** | 89% |
| 长时程规划 EnterpriseOps-Gym | 33% | **40%** | 29% | 30% |
| 编码 Terminal-Bench 2.0 | 54% | 64% | **67%** | 53% |
| 指令遵循 IFBench | **82%** | 77% | 74% | 78% |
| 知识工作 GDPVal-AA | 1,448 | **1,594** | 1,508 | 1,192 |
| 专业任务 ProfBench（Search） | **56%** | 46% | **56%** | 53% |
| 长上下文 Ruler@1M | **95%** | N/A（上限 256K） | N/A（上限 256K） | 90% |
| 推理吞吐（相对） | **5.9× / 4.8× / 1.6×** | 基准 | 基准 | 基准 |

**判读**

- **Ultra 赢在「长上下文 + 吞吐 + 指令遵循」**，输在「终端编码」与「企业流程长时程规划」—— 与 GLM 5.1 / Kimi K2.6 的 67% / 64% 相比，54% 是明确短板。
- **1M 上下文是结构性优势**：两家对手官方标注上限 256K，RULER@1M 无法参赛。
- **第三方视角（C 级）**：Doubleword 引 Artificial Analysis Intelligence Index v4.3 给 Ultra **22.9**，定位「接近 GPT-5.4 Mini (xhigh)，领先 DeepSeek V4-Flash 与 Qwen3.5-397B-A17B」；该口径与厂商自评不可混用。

**与 DeepSeek / Qwen 的工程取舍**

| 维度 | Nemotron Ultra | DeepSeek V4 系 | Qwen3.5 397B |
| --- | --- | --- | --- |
| 架构 | LatentMoE + Mamba-2 混合 | MoE + MLA | MoE |
| 原生低精度 | ✅ NVFP4 预训练 | ✅ FP8 | ⚠️ 后量化为主 |
| 长上下文 | 1M（RULER 94–95） | 依版本 | 依版本 |
| 开源程度 | 权重 + 训练数据 + 配方 + RL 环境 | 权重 + 部分技术报告 | 权重 |
| 许可 | OpenMDW-1.1 | 自有 | Apache-2.0 系 |

> **结论**：若目标是「自建 1M 上下文长时程智能体 + 高吞吐推理」，Ultra 是当前唯一同时满足「开源权重 + 原生 FP4 + 1M + 官方训练配方」的选项；若目标是「极致编码 Agent」，Kimi K2.6 / GLM 5.1 仍占优。

### 4.2 小体积 VLM：Bolt 24GB 的「每 GB 智能」

**同 harness 横评（A 级，Bolt 卡面内附）**

| 基准 | Qwen3.6-35B-A3B BF16 | Gemma4 26B-A4B BF16 | Lightning 30B-A3B BF16 | **Bolt 74B IQ2（24GB）** | Bolt 74B BF16 |
| --- | ---: | ---: | ---: | ---: | ---: |
| GDPVal-AA-V2 | 25.75 | 15.33 | 18.26 | 28.47 | **31.13** |
| Terminal-Bench 2.1 | 44.38 | 37.22 | 23.46 | 50.98 | **53.93** |
| Tau3 Banking | 10.52 | 14.02 | 9.48 | **17.01** | **17.01** |
| HLE（无工具） | 19.56 | 17.42 | 10.47 | 25.30 | **28.73** |
| AA-Omniscience acc | 19.47 | **22.17** | 16.63 | 16.90 | 21.80 |
| SciCode | 35.33 | 40.28 | 31.38 | 41.02 | **44.49** |
| GPQA Diamond | 83.40 | 79.61 | 75.57 | 86.43 | **88.83** |
| AA-LCR | 61.06 | 57.56 | 49.19 | 64.06 | **67.38** |
| AA-Omniscience 非幻觉 | 65.85 | 14.22 | **68.81** | 61.27 | 56.14 |
| PinchBench | 88.07 | 74.70 | 83.43 | 87.82 | **90.35** |
| MCP-Atlas | 51.20\* | — | 46.4 | 52.20 | **55.60** |
| BrowseComp | 48.74 | 26.30 | 36.81 | 66.75 | **70.00** |
| WebArena(vision) | 36.60 | 38.2 | — | **50.86** | 50.25 |

\* Qwen 官方自报 62.8，NVIDIA 在 500 条公开 MCP-Atlas 任务上复测为 51.2 —— **同一基准、不同 harness，差距 11.6 分**，属典型「厂商自评 vs 第三方复现」偏差。

**判读**

- **Bolt IQ2 以 24GB 内存打赢 35B/26B 的 BF16**：GPQA +3.0 / +6.8，Terminal-Bench +6.6 / +13.8，BrowseComp **+18.0 / +40.5**。2-bit QAT 的收益在「agentic 长链任务」上尤其明显。
- **唯一明显落后项是「非幻觉率」**：Bolt BF16 56.14 / IQ2 61.27，低于 Qwen 的 65.85 与 Lightning 的 68.81 —— 低比特量化与后训练取向都对「知道就说知道」的能力有实质影响，**高风险问答场景应优先 BF16 或加检索约束**。
- **Lightning 30B 的定位应看清**：它在 HLE 10.47、Terminal-Bench 23.46 上明显弱于 35B 同级，但吞吐/显存效率与 1M 上下文是它的价值点 —— 适合做**子智能体工作马**而非主力大脑。

### 4.3 语音：流式多语种的三角权衡

| 模型 | 参数 | 语言覆盖 | 原生流式 | 延迟档位 | 许可 |
| --- | --- | --- | --- | --- | --- |
| **Nemotron 3.5 ASR** | 600M | **40 语言区（32 开箱）** | ✅ 缓存感知 | **80ms–1.12s** | NVIDIA OML |
| Whisper large-v3-turbo | ~809M | ~99 语言标签 | ❌（30s 窗 + VAD） | 非流式 | MIT |
| Parakeet TDT 0.6B v3 | 600M | 25 欧洲语言 | ⚠️ 分块 | 分块 | CC-BY-4.0 |
| Voxtral Realtime（Mistral） | 4B | 13 语言 | ✅ 因果编码器 | 80ms–2.4s | Apache-2.0 |
| Canary-Qwen 2.5B | 2.5B | 英语 | ❌ | 批量 | CC-BY-4.0 |
| Deepgram Nova-3 | 闭源 | 多语 | ✅ | 低延迟 | 商业 API |

**关键第三方数据（C 级）**

- Whisper Turbo 在 Open ASR 英文榜约 **7.83%** 平均 WER；Parakeet TDT 0.6B v3 约 **6.34%**（同榜同硬件，可比）。
- Voxtral Realtime 13 语言 FLEURS 平均约 **5.9%**，Whisper large-v3 约 **7.4%**。
- Canary-Qwen 2.5B 英文 Open ASR 榜约 **5.1–5.6%**（英语最强档）。

**判读**

- **Nemotron 3.5 ASR 的护城河是「40 语言区 × 单 checkpoint × 原生流式 × 80ms」**，这四者同时成立的竞品目前只有闭源 Nova-3 与 13 语言的 Voxtral。
- **纯英文批量转写不必选它**：Canary-Qwen 2.5B 精度更高；**99 语言覆盖**仍归 Whisper。
- **FLEURS 分语种差异极大**（es 4.11 vs fr 9.03），落地必须按目标语种实测，不能只看「40 语言」这一总量指标。

### 4.4 嵌入与重排：登顶但赛道切换

**RTEB Finance 榜（C 级，95 个模型参与，NDCG@10）**

| 排名 | 模型 | 分数 |
| --- | --- | --- |
| 1 | **nvidia/Nemotron-3-Embed-8B-BF16** | **87.9%** |
| 2 | voyage-4-large（evolved prompts, dim 2048） | 87.3% |
| 3 | voyage-4-large（dim 2048） | 86.5% |
| 5 | voyage-3-large | 84.7% |
| 7 | Octen-Embedding-8B | 83.2% |
| 19 | **nvidia/Nemotron-3-Embed-1B-BF16** | 77.4% |

**MTEB（Multilingual, v2）另一条赛道（C 级，2026-08 快照）**

| 模型 | 分数 |
| --- | --- |
| microsoft/harrier-oss-v1-27b | **74.31** |
| tencent/KaLM-Embedding-Gemma3-12B | 72.32 |
| Qwen/Qwen3-Embedding-8B | 70.75 |
| google/gemini-embedding-001 | 68.84 |

**判读**

- **RTEB ≠ MTEB，不能混比**。Nemotron-3-Embed 是**以 RTEB 为设计目标**发布的（官方明确「launched specifically on RTEB」），在 RTEB 上第一，但在 MTEB 多语总榜上**并未提交完整结果**。
- **1B 的性价比是真正的杀手锏**：77.4 分已超过多数 8B 级竞品在 RTEB Finance 上的表现，而显存只需 ~1/8。
- **NVFP4 版仅掉 0.38 分（99.5% 保留）**，Blackwell 上吞吐 2× —— 生产环境应默认走 NVFP4。
- **Rerank-8B 的差异点是多模态**：ColPali/ColQwen 走「晚期交互 + 视觉 token」，bge-reranker-v2-m3 / jina-reranker-v2 走纯文本；Nemotron Rerank-8B 是**单一 cross-encoder 直接吃页图**。代价是 8.38B 的推理成本（BF16 约需 17GB+），高 QPS 场景需评估或改用 1B 嵌入 + 轻量重排。
- ⚠️ **Rerank-8B 卡面未公布 ViDoRe V3 / MIRACL-VISION 的具体数值**，只有基准名与指标名。选型前必须自测。

### 4.5 文档解析：小模型专业化 vs 大 VLM 通才

**OmniDocBench v1.6（C 级，2026-09 快照）**

| 模型 | 参数 | 分数 |
| --- | --- | --- |
| PaddleOCR-VL-1.6 | 0.96B | **96.33** |
| MinerU2.5-Pro | 1.16B | 95.75 |
| GLM-OCR | 1.33B | 95.22 |
| Ovis2.6-30B-A3B（通用 VLM） | 30B | 93.70 |
| Qwen3-VL-235B（通用 VLM） | 235B | 89.78 |
| **Nemotron-3.5-Parse** | **0.631B** | **未在该榜评测**（ParseBench 均分 75.20） |

**判读**

- **不能把 75.20 与 96.33 直接比**：ParseBench 是「Mean / Tables / Charts / Faithfulness / Semantic Formatting / Visual Grounding」六维自建口径，OmniDocBench 是全页解析综合分，量纲不同。
- **Nemotron Parse 的两个真实优势**：① **多语种/多文字系统**（MOSCAR 163 条目 99.51 字符袋 F1、IndicVisionBench 83.73）；② **结构化输出的显式 token**（bbox / classes / text-in-pic / Chart 类），便于下游直接消费而非二次解析 Markdown。
- **明确劣势**：Charts 维度仅 **64.40**，是全六维最低项 —— 图表理解弱于专用图表模型与大 VLM。
- **选型建议**：中文/英文为主、追求最高总分 → PaddleOCR-VL / MinerU2.5-Pro；印度语系或多文字系统、需要 bbox 级结构化 → Nemotron-3.5-Parse；需要「解析 + 推理」一体 → 直接用 Super VL 120B。

### 4.6 安全护栏：4B 多模态 vs 专用分类器

| 模型 | 参数 | 模态 | 自定义策略 | 推理链 | 多语 |
| --- | --- | --- | --- | --- | --- |
| **Nemotron-3.5 Content Safety** | 4B | 文本 + 单图 + response | ✅ | ✅ | 12 语 |
| Llama-Guard-4-12B | 12B | 文本 + 图 | ⚠️ 有限 | ❌ | 多语 |
| ShieldGemma-27B | 27B | 文本 | ❌ | ❌ | 英语为主 |
| WildGuard-7B | 7B | 文本 | ❌ | ❌ | 英语 |
| Shieldstral-1.0-3B | 3B | 文本 | ⚠️ | ❌ | 多语 |
| GLiGuard（Fastino） | **0.3B** | 文本 | ✅ Schema 条件 | ❌ | — |

**判读**

- **Nemotron 的独特点**：把「多模态 + response 侧判定 + 自定义策略 + 可选推理链」压进 4B。闭源前沿模型（Gemini 3.5 / GPT-5.6）在策略执行上仍更强，但**不可私有化**。
- **GLiGuard 代表另一条路线**：把审核重建为「schema 条件分类」而非「文本生成」，0.3B 双向编码器，延迟与吞吐远优 —— 纯文本、超高 QPS 场景应优先考虑这类架构。
- **Nemotron 的明确短板**：MM-SAFETYBENCH 仅 0.55 acc（图像对抗），且 4B 自回归解码的延迟高于 0.3B 分类器。**建议架构**：文本前置用轻量分类器，多模态/策略判定用 Nemotron-3.5 CS，二者串联。

### 4.7 世界模型与视频生成：物理一致性才是分水岭

**Physics-IQ Verified（C 级，49 模型 / 16 实验室，净提升 vs 赛道均值）**

| 排名 | 模型 | 净提升 | 开源 | 输出 FPS |
| --- | --- | --- | --- | --- |
| 01 | FLUX 3 [large]（Black Forest Labs） | **+10.86 pp** | ❌ | 24 |
| 02 | Odyssey-3 Pro | +9.74 pp | ❌ | 16 |
| 03 | Odyssey-3 | +8.58 pp | ❌ | 16 |
| **04** | **Cosmos 3 Super (Astra)** | **+8.37 pp** | ✅ | 24 |
| 05 | Physis-Lang (Cosmos3 Super) | +7.98 pp | ✅ | 24 |
| 06 | Cosmos 3 Nano (Astra) | +5.59 pp | ✅ | 24 |
| 09 | Seedance 2.5（字节） | +2.18 pp | ❌ | 24 |
| 11 | MiniMax H3 | −0.46 pp | ✅ | 24 |
| 12 | Cosmos3 Nano | −3.00 pp | ✅ | 24 |
| 14 | Gemini Omni 1.1 Flash | −4.91 pp | ❌ | 24 |
| 15 | Grok Imagine Video | −5.45 pp | ❌ | 24 |
| 16 | HunyuanVideo 1.5 | −6.85 pp | ✅ | 24 |

**WorldOracle 动作一致性（C 级，智元 + NVIDIA + 普林斯顿等联合）**

| 模型 | 机械臂一致性 | 被操作物体一致性 |
| --- | --- | --- |
| GE-Sim 2.0 | **100.0** | **62.8** |
| **Cosmos 3** | 89.4 | 45.4 |
| IRASim | 78.8 | 29.1 |

**判读**

- **Cosmos 3 Super 是开源阵营的物理一致性第一**（+8.37pp），且是榜前四唯一开源；闭源 FLUX 3 / Odyssey 仍领先 2.5–3.5pp。
- **全行业的共同病灶是「物体因果」**：所有模型机械臂分数远高于被操作物体分数，说明模型学到了「手臂怎么动」，没学到「物体被怎么改变」。**做机器人数据合成时必须对此做专项校验**。
- **120 秒是多数世界模型的记忆极限**（WorldOracle 发现二）：长时程生成会显著衰减，lidarverse 用「滚动时间 K/V 缓存 + 持久空间缓存」在 LiDAR 域把这个问题工程化解决（单 H100 11 FPS），视频域尚无等价公开方案。
- **Cosmos3 的 720p/55s（8×H200，50 步）** 属可用但不廉价档位；批量合成需按「每视频成本」核算，勿只看质量。

### 4.8 人体运动生成：实时可控 vs 离线精细

| 模型 | 参数 | 实时 | 在线文本 | 运动学约束 | 上下文 | 速度 |
| --- | --- | --- | --- | --- | --- | --- |
| **ARDY** | 192M | ✅ | ✅ | 路点/路径/关键帧/稀疏关节 | 历史 ≤8s | **4 步 ~33ms** |
| **Kimodo** | 282M | ❌ | ❌ | 关键帧/稀疏关节/路点/稠密路径 | 10s 级 | 离线批量 |
| FloodDiffusion 2（Alaya Lab） | — | ✅ | ✅ | 路径条件 | 流式 | 2.303ms/update（11.29× 去噪加速） |
| Text2BFM（AvaCapo） | — | ❌ | — | 无 | 长组合 | 依赖 BFM |

**关键对比（C 级）**

- FloodDiffusion 2 报 **FID 0.048（SEED）/ 0.053（HumanML3D）**，为流式方法 SOTA；其论文同时指出「SEED.FD2 流式纯文本 FID 最低、脚滑低于 ARDY/Kimodo，但 R@3 仍低于 ARDY」—— 即 **ARDY 的文本跟随更强，FD2 的动作质量/效率更强**。
- Text2BFM 论文指出 **Kimodo 在长组合指令下无法精确遵循文本**（N=4 组合仍有挑战）。
- ARDY 论文对比表明确标注 **Kimodo 不支持实时生成、不支持在线文本** —— 两者是「交互式」与「离线精细」两条路线，不是替代关系。

**判读**：需要**游戏/机器人实时闭环** → ARDY；需要**离线高质量动捕级数据生产** → Kimodo；需要**长组合语义遵循** → 需外接规划层（Kimodo/ARDY 均非强项）。

### 4.9 时序与表格：Kumo 的「有卡无榜」困境

**GIFT-Eval 零样本（C 级，2026-09 技术报告口径，CRPS / MASE，越低越好）**

| 排名 | 模型 | 参数 | CRPS | MASE |
| --- | --- | --- | --- | --- |
| 1 | TimesFM-3.0（Google） | 331M | **0.4557** | **0.6668** |
| 2 | Granite-PatchTST-FM（IBM） | 385M | 0.4672 | 0.6846 |
| 3 | t0-beta（The Forecasting Company） | 256M | 0.4738 | 0.6865 |
| 4 | Toto-2.0-2.5B（Datadog） | 2.45B | 0.4759 | 0.6956 |
| 5 | TiRex-2（NXAI） | 82.5M | 0.4781 | 0.6973 |
| — | **Kumo-Forecast** | ~340M | **未公开** | **未公开** |

**fev-bench 零样本（C 级，skill %，越高越好）**

| 排名 | 模型 | Skill |
| --- | --- | --- |
| 1 | TimesFM-3.0 | **48.7%** |
| 2 | Chronos-2 | 47.3% |
| 3 | t0-beta | 46.7% |
| 4 | TiRex-2 | 45.5% |
| 5 | Toto-2.0 | 44.4% |

**表格基础模型（C 级）**

| 模型 | 规模/能力 | 关键事实 |
| --- | --- | --- |
| TabPFN-3.5（Prior Labs） | 最大 1,000,000 行 / 20,000 列 | 支持数值/类别/文本特征；Thinking 版更准 |
| TabICLv2 | 50K×100 特征在 H100 上 <10s | 比 TabPFN-2.5 快 10×；TabArena/TALENT SOTA |
| **Kumo-Relational** | 卡面未披露 | **明确微调自 TabICLv2 权重**（BSD-3-Clause），加关系消息传递 |
| **Kumo-Tabular** | 卡面未披露 | 卡面未披露底座与规模 |

**判读**

- **Kumo 系最大风险是「无法横向定位」**：没有任何公开榜单数值，且 `Kumo-Tabular` 连底座都未披露。**采购决策必须走 PoC 自测**，不可引用「NVIDIA 出品」作为性能背书。
- **Kumo-Relational 的技术路线是可信的**：站在 TabICLv2 肩上做关系型扩展（跨表消息传递），这是 TabPFN/TabICL 单表能力之外的真实增量。
- **Kumo-Forecast 的 DARR 检索增强有独立学术支撑**（TimeRAF 系），且「冻结编码器只训头」意味着**微调成本远低于 TimesFM/Chronos 全参微调** —— 这是它在工程上的真实卖点。
- **时序外生变量是普遍盲区**：学术研究（SimpleTimeBench）显示 Chronos-2 / Moirai / Toto 在「完美前导指标协变量」下仍接近随机 —— Kumo 的 DARR 若能利用协变量，反而是差异化机会，**需实测验证**。

### 4.10 扩散语言模型：三模同体 vs 纯扩散

| 模型 | 规模 | 模式 | 速度（官方/厂商口径） | 开放性 |
| --- | --- | --- | --- | --- |
| **Nemotron-Labs-Diffusion 3B/8B/14B** | 3–14B | **AR + 扩散 + 自推测（同一权重）** | DGX Spark 8B 112 tok/s；GB200 850 tok/s（AR 253） | ✅ 开源权重 |
| DiffusionGemma（DeepMind） | 25.2B（3.8B 激活） | 纯扩散（256 token 块）+ 可回落 AR | ~20 tok/forward，H100 ~1,500 tok/s | ✅ 开源权重 |
| Mercury 2.5（Inception） | 未披露（称最大 dLLM） | 纯扩散 | 1,107 tok/s（厂商自报） | ❌ API |
| Gemini Diffusion（DeepMind） | 未披露 | 纯扩散 | 1,479 tok/s（采样，实验） | ❌ 实验 Demo |
| LLaDA 2.1 Flash 100B | 100B | 纯扩散 | 8×B200 上测量 | ✅ 开源 |

**判读**

- **Nemotron 的差异化是「一键切换」**：同一权重可在 AR / 扩散 / 自推测间切换，意味着**部署侧可按并发与延迟动态选模式**，而纯扩散模型必须固定采样步数。
- **绝对速度不是第一**：DiffusionGemma（~1,500 tok/s）与 Gemini Diffusion（1,479 tok/s）高于 Nemotron 8B 的 850 tok/s（GB200）。Nemotron 的胜点在**低并发设备端**（DGX Spark 112 tok/s，是 AR 的 2.7×）。
- **质量取舍清楚**：扩散模式在「全局约束任务」（定长列表、跨段一致）占优，在「严格左到右推理链」上仍有损失 —— 官方也承认 DiffusionGemma 需「可回落 AR」。
- **VLM-8B 的 NSCLv1 是商用红线**，与同族其余三档许可不同。

---

## 五、行业适用矩阵

| 行业 | 首选模型组合 | 关键指标支撑 | 风险提示 |
| --- | --- | --- | --- |
| **软件开发 / DevOps** | Super VL 120B（GUI+代码）· Lightning 30B（子智能体）· Embed-8B（代码检索） | SWE-bench Verified 71.07 / 52.80；Terminal-Bench 62.78 / 23.46 | Ultra 的 Terminal-Bench 54% 弱于 Kimi 67% |
| **金融（研报 / 风控 / 合规）** | Embed-8B + Rerank-8B（页图研报）· Kumo-Relational（关系型风控）· Content-Safety 4B | RTEB Finance 87.9（第 1）；Rerank 支持图表页 | Rerank 无公开数值，须自测；Kumo 无榜单 |
| **医疗 / 医药** | Parse（说明书/病历版面）· Super VL（影像报告辅助）· Privasis-Cleaner（PHI 脱敏） | Parse MOSCAR 99.51 / Indic 83.73 | Privasis **非商用**；MM-SafetyBench 0.55 → 不可单独承担图像审核 |
| **制造 / 半导体** | Kumo-Anomaly（过程异常）· Super VL（质检报告）· Bolt 24GB（车间本地） | Kumo 覆盖晶圆 1,558 特征 | Kumo 无公开 F1，须自建基线 |
| **汽车 / 自动驾驶** | Cosmos3（场景合成）· lidarverse（LiDAR 增广）· Cosmos3-Policy-DROID（操作策略） | lidarverse 单 H100 11 FPS；Physics-IQ +8.37pp | 物体因果 45.4 → 合成数据需人工抽检 |
| **具身智能 / 机器人** | Cosmos3-Nano-Policy-DROID · ARDY（实时动作）· SOMA-X（骨骼重定向） | ARDY 33ms 延迟；SOMA >7,033 mesh/s | ARDY 历史/输出各 ≤8s，长时程需分段 |
| **媒体 / 影视 / 游戏** | Cosmos3-Image2Video · ARDY · Kimodo · Rerank-8B（素材检索） | Cosmos3 720p/55s（8×H200） | 视频生成成本高；Kimodo 不支持实时 |
| **政企 / 档案数字化** | Parse · Embed-8B · Super VL · Content-Safety | Parse bbox + 阅读顺序结构化 | 中文场景需与 PaddleOCR-VL 对比实测 |
| **电商 / 客服** | Lightning 30B（高并发）· ASR 0.6B（电话）· Embed-1B-NVFP4（召回） | ASR 80ms–1.12s；Embed-1B 72.38 | ASR 分语种差异大（fr 9.03） |
| **能源 / 气象** | interp-dit（时间降尺度）· Kumo-Forecast（负荷）· Kumo-Anomaly（设备） | interp-dit 73 变量 / 0.25° / 10min 档 | interp-dit 仅插值，不替代 GraphCast 类预报 |
| **教育 / 研究** | Dory 4B（端侧）· Labs-Diffusion（低延迟）· PixelUMM（架构研究） | Dory 4 loops SWE 61.8 | PixelUMM **非商用**且未验证生产 |

---

## 六、部署与选型建议

### 6.1 按硬件档位选型

| 硬件档 | 可承载模型 | 备注 |
| --- | --- | --- |
| **DGX Spark（GB10，本集群 n1 / n2）** | Lightning 30B NVFP4（1M ctx）· Super VL 120B NVFP4（配 LiLiCorr，单序列）· Bolt 24GB（llama.cpp 28/32GB 配方）· Dory 4B · Diffusion 8B · Embed-1B · Parse 0.63B · Content-Safety 4B · ASR 0.6B · RE-USE · lidarverse 2B · ARDY 192M · Kimodo 282M · Kumo 340M | Cosmos3-Nano 16B 可试但余量紧；Cosmos3-Super 64B 不可 |
| **单卡 H100 80GB** | Lightning 30B BF16（256K）· Super VL NVFP4（2×H100）· Kumo-Forecast · Rerank-8B · lidarverse（11 FPS） | Super VL BF16 需 4×H100 |
| **8×H100 / 8×H200** | Ultra 550B NVFP4（8×H100 起）· Cosmos3-Super（50 步视频 ~55s） | Ultra 最低 4×GB200 / 4×B200 |
| **GB200 / B200** | Ultra 550B 全速 · Lightning 30B 1M ctx · Super VL NVFP4 单 GB200 1M ctx · Labs-Diffusion（1015 tok/s） | NVFP4 张量核路径 |

### 6.2 按任务优先级选型

| 优先级 | 选型逻辑 | 推荐 |
| --- | --- | --- |
| **精度优先** | 不计成本求最强 | Ultra 550B BF16 · Super VL BF16 · Cosmos3-Super |
| **吞吐优先** | 单位时间 token / 帧数 | Ultra NVFP4（5.9× GLM）· Lightning NVFP4 · Labs-Diffusion |
| **显存优先** | 单机可跑 | Bolt 24GB IQ2 · Embed-1B-NVFP4 · Parse 0.63B · ASR 0.6B |
| **延迟优先** | 首 token / 首帧 | Labs-Diffusion（DGX Spark 112 tok/s）· ASR 80ms 档 · ARDY 33ms |
| **合规优先** | 私有化 + 可商用 | 全部 OpenMDW-1.1 / Apache-2.0 项；**排除** PixelUMM、Privasis、RE-USE、Diffusion-VLM-8B |

### 6.3 三条工程红线

1. **不要跨榜比分数**。RTEB ≠ MTEB、ParseBench ≠ OmniDocBench、GIFT-Eval ≠ 自建 harness、厂商自评 ≠ 第三方复现（MCP-Atlas 差 11.6 分即为反例）。
2. **不要只看总分**。ASR 的 fr 9.03 vs es 4.11、Parse 的 Charts 64.40 vs Tables 84.67、Bolt 的非幻觉 56.14 vs Qwen 65.85 —— 分项短板决定落地成败。
3. **不要假设「NVIDIA 出品 = 有榜单」**。Kumo 四件套全部无公开横向数值，`Kumo-Tabular` 连底座都未披露，**必须 PoC**。

---

## 七、风险、协议与合规

| 风险项 | 具体内容 | 缓解措施 |
| --- | --- | --- |
| **许可混杂** | 同族不同形态许可不同（Diffusion VLM-8B 为 NSCLv1，其余为 OML） | 按目录逐条核查 frontmatter，不按「族」统一判断 |
| **非商用模型混入** | PixelUMM、Privasis-Cleaner ×2、RE-USE 均不可商用 | 建立禁止清单，CI 中做目录级拦截 |
| **上游许可传递** | Content-Safety 受 Gemma Terms 约束；Kumo-Relational 上游 TabICLv2 为 BSD-3-Clause | 保留 `THIRD-PARTY-NOTICES`，随模型分发 |
| **空壳目录** | `Nemotron-3-Embed-1B-BF16` 为 0 字节空目录 | 资产清单中标注，避免误当作可用版本 |
| **别名目录重复计数** | 2 对 README 重复（Kumo ↔ nv-tesseract） | 资产统计按 md5 去重，避免「模型数虚高」 |
| **安全模型能力边界** | MM-SAFETYBENCH 0.55 acc，图像对抗弱 | 串联专用图像审核；高安全场景加人工复核 |
| **世界模型因果偏差** | 被操作物体一致性 45.4（机械臂 89.4） | 合成数据必须做「结果正确性」抽检，而非只看画面真实度 |
| **低比特非幻觉损耗** | Bolt 非幻觉率 IQ2 61.27 / BF16 56.14，均低于 Qwen3.6-35B-A3B 的 65.85 与 Lightning 的 68.81 | 高风险问答走 BF16 + 检索约束 + 引用核验 |

---

## 八、v1.1 增补：2026-10-20 新增 15 个目录

> 本节只记录**新增部分**的概述与适用面；同族能力对比见第四章。所有数据来自各目录 README 与 `du` 实测。

| # | 目录 | 参数 | 定位与概述 | 适用场景 / 行业 |
| --- | --- | --- | --- | --- |
| 1 | `Cosmos3-Edge` | 4B | Cosmos3 端侧档，全模态（理解 + 生成 + 动作）；单 H100 取得同族最高生成吞吐，PAIBench / RBench / PhysicsIQ 保持竞争质量 | 机器人边缘侧、自动驾驶车端、智能空间；支持 Jetson 路径 |
| 2 | `Cosmos3-Edge-Policy-DROID` | 4B | DROID 操作策略：语言 + 视觉 → 动作轨迹 | 桌面机械臂、实验室自动化、轻型制造 |
| 3 | `Cosmos3-Super-Text2Image-4Step` | 64B | DMD2 四步蒸馏，100 次评估压到 4 次（最多 25× 加速）；开源 T2I 第 2 | 大批量素材生成、草图到成图 |
| 4 | `Cosmos3-Super-Image2Video-4Step` | 64B | 图生视频四步蒸馏；480p / 189 帧；开源 I2V 第 1 | 广告分镜、仿真场景视频、XR 内容 |
| 5 | `GEAR-SONIC` | 未披露 | 人形行为基础模型：单一策略覆盖走/跑/爬/跳/操作；VR 全身遥操作；SONIC v1.1 + 低延迟 G1 控制器（ONNX，~200ms 前瞻）+ C++ 实时栈 | 人形机器人整机厂、遥操作数据采集、具身智能研究 |
| 6 | `NVIDIA-Nemotron-3-Super-120B-A12B-BF16` | 120B / 12B | Nemotron 3 文本旗舰，Super VL 的语言主干；LatentMoE + MTP，1M 上下文，最低 8×H100 | Agentic 工作流、长上下文推理、IT 工单自动化 |
| 7 | `NVIDIA-Nemotron-3-Nano-30B-A3B-FP8` | 30B / 3.5B | 混合 MoE 小模型（23 Mamba-2+MoE + 6 Attention，128+1 专家），reasoning 可关 | 本地 Agent、RAG、聊天；单卡部署 |
| 8 | `NVIDIA-Nemotron-3-Nano-30B-A3B-NVFP4` | 30B / 3.5B | 同上 NVFP4 量化（18G） | 显存受限的本地推理 |
| 9 | `Nemotron-3-Nano-Omni-30B-A3B-Reasoning-FP8` | 31B / 3B | 视频 + 音频 + 图像 + 文本 → 文本；256K 上下文；默认推理可关 | 视频+语音分析、文档智能、GUI Agent、ASR |
| 10 | `Nemotron-3-Nano-Omni-30B-A3B-Reasoning-NVFP4` | 31B / 3B | 同上 NVFP4（21G），最低 1×RTX 5090 32GB / DGX Spark / Jetson Thor | 端侧多模态实时分析 |
| 11 | `NVIDIA-Nemotron-Nano-12B-v2-VL-FP8` | 12B | C-RADIOv2-H + Nemotron Nano 12B v2；图像摘要 / 图文分析 / OCR / 交互问答 / 文本 CoT | 企业文档理解、票据 OCR、图文客服 |
| 12 | `NVIDIA-Nemotron-Nano-12B-v2-VL-NVFP4-QAD` | 12B | 同上，NVFP4 + 量化感知蒸馏（9.9G） | 边缘/多实例部署 |
| 13 | `NVIDIA-NemotronLabs-VoiceChat-11B` | 11B | 端到端全双工语音对话；~450ms 轮次；首个开源 FD 支持工具调用（on-hold 提示） | 语音客服、车载语音、陪伴型助手 |
| 14 | `Nemotron-3.5-Embed-8B-BF16` | 8B | 多模态稠密嵌入：文本 / 页图 / 图文混合 → 定长向量；34 语言 | 视觉文档 RAG、PDF 页图检索、跨语检索 |
| 15 | `music-flamingo-hf` | 8B | Audio Flamingo 3（Qwen2.5-7B 主干）音乐理解与推理；训练集 MF-Skills | 音乐标签与检索、版权审核、音乐教育；**仅非商用** |

**增补后的三个结构性变化**

1. **端侧闭环成形**：`Cosmos3-Edge`(4B) + `Cosmos3-Edge-Policy-DROID`(4B) + `Nano Omni NVFP4`(21G) + `Nano-12B-VL NVFP4`(9.9G) + `Embed-1B-NVFP4` —— 全部可在 DGX Spark / RTX 5090 级硬件上跑通「看-想-动」链路。
2. **蒸馏成为默认交付形态**：两个 4Step 版本把 100 次评估压到 4 次，且质量仅降一位；说明 Cosmos3 的正式生产路径已从「50 步 + CFG」转向「4 步无 CFG」。
3. **文本主干补全**：此前 Super VL 有 VLM 形态却缺同源纯文本卡，本次补入 `Super-120B` 与 `Nano-30B` 两档，形成 Ultra / Super / Nano 三级文本梯队。

---

## 九、附录

### 9.1 65 个目录全量清单（按族）

| # | 目录 | 族 | 参数 | 协议 |
| --- | --- | --- | --- | --- |
| 1 | ARDY-SOMA-RP-30FPS-Horizon60 | 运动 | 192M | OpenMDW-1.1 |
| 2 | ARDY-SOMA-RP-30FPS-KimodoRep-Horizon60 | 运动 | 192M | OpenMDW-1.1 |
| 3 | Cosmos3-Edge | 世界模型 | 4B | OpenMDW-1.1 |
| 4 | Cosmos3-Edge-Policy-DROID | 世界模型 | 4B | OpenMDW-1.1 |
| 5 | Cosmos3-Nano | 世界模型 | 16B | OpenMDW-1.1 |
| 6 | Cosmos3-Nano-Policy-DROID | 世界模型 | 16B | OpenMDW-1.1 |
| 7 | Cosmos3-Super | 世界模型 | 64B | OpenMDW-1.1 |
| 8 | Cosmos3-Super-Image2Video | 世界模型 | 64B | OpenMDW-1.1 |
| 9 | Cosmos3-Super-Image2Video-4Step | 世界模型 | 64B | OpenMDW-1.1 |
| 10 | Cosmos3-Super-Text2Image | 世界模型 | 64B | OpenMDW-1.1 |
| 11 | Cosmos3-Super-Text2Image-4Step | 世界模型 | 64B | OpenMDW-1.1 |
| 12 | GEAR-SONIC | 机器人策略 | 未披露 | NVIDIA OML |
| 13 | interp-dit-crps-era5 | 气象 | 98M | OpenMDW-1.1 |
| 14 | Kimodo-SOMA-RP-ArdyRep-v1.2 | 运动 | 282M | OpenMDW-1.1 |
| 15 | Kimodo-SOMA-RP-v1.2 | 运动 | 282M | OpenMDW-1.1 |
| 16 | Kumo-Anomaly | 时序 | 8M | Apache-2.0 |
| 17 | Kumo-Forecast | 时序 | ~340M | Apache-2.0 |
| 18 | Kumo-Relational | 表格 | 未披露 | OpenMDW-1.1 |
| 19 | Kumo-Tabular | 表格 | 未披露 | OpenMDW-1.1 |
| 20 | lidarverse | 世界模型 | 2B | OpenMDW-1.1 |
| 21 | Muse-Spark-Open-816B-A42B-DFlash2 | 草稿模型 | 4.38B（草稿） | OpenMDW-1.1 |
| 22 | music-flamingo-hf | 语音 | 8B | **NVIDIA OneWay 非商用** |
| 23 | Nemotron-3-Embed-1B-BF16 | 检索 | — | **无 README / 空目录** |
| 24 | Nemotron-3-Embed-1B-NVFP4 | 检索 | 1.14B | OpenMDW-1.1 |
| 25 | Nemotron-3-Embed-8B-BF16 | 检索 | ~8B | OpenMDW-1.1 |
| 26 | Nemotron-3-Nano-Omni-30B-A3B-Reasoning-FP8 | 全模态理解 | 31B/3B | NVIDIA OMA |
| 27 | Nemotron-3-Nano-Omni-30B-A3B-Reasoning-NVFP4 | 全模态理解 | 31B/3B | NVIDIA OMA |
| 28 | nemotron-3.5-asr-streaming-0.6b | 语音 | 600M | OpenMDW-1.1 |
| 29 | Nemotron-3.5-Content-Safety | 安全 | 4B | OpenMDW-1.1 + Gemma |
| 30 | Nemotron-3.5-Embed-8B-BF16 | 检索 | 8B | OpenMDW-1.1 |
| 31 | Nemotron-3.5-Parse | 解析 | 0.631B | OpenMDW-1.1 |
| 32 | Nemotron-3.5-Rerank-8B-BF16 | 检索 | 8.38B | OpenMDW-1.1 |
| 33 | Nemotron-Labs-Diffusion-14B | dLLM | 14B | Nemotron OML |
| 34 | Nemotron-Labs-Diffusion-3B | dLLM | 3B | Nemotron OML |
| 35 | Nemotron-Labs-Diffusion-8B | dLLM | 8B | Nemotron OML |
| 36 | Nemotron-Labs-Diffusion-VLM-8B | dLLM/VLM | 8B | **NSCLv1** |
| 37 | nv-tesseract-ad-diffusion | 时序（别名） | ≡ Kumo-Anomaly | Apache-2.0 |
| 38 | nv-tesseract-forecasting | 时序（别名） | ≡ Kumo-Forecast | Apache-2.0 |
| 39 | NVIDIA-Nemotron-3-Nano-30B-A3B-FP8 | LLM | 30B/3.5B | Nemotron OML |
| 40 | NVIDIA-Nemotron-3-Nano-30B-A3B-NVFP4 | LLM | 30B/3.5B | Nemotron OML |
| 41 | NVIDIA-Nemotron-3-Super-120B-A12B-BF16 | LLM | 120B/12B | Nemotron OML |
| 42 | NVIDIA-Nemotron-3-Ultra-550B-A55B-NVFP4 | LLM | 550B/55B | OpenMDW-1.1 |
| 43 | NVIDIA-Nemotron-3.5-Bolt-74B-A9B-24GB | LLM/VLM | 74B/9B（IQ2） | OpenMDW-1.1 |
| 44 | NVIDIA-Nemotron-3.5-Bolt-74B-A9B-24GB-GGUF | LLM/VLM | 74B/9B（IQ2 GGUF） | OpenMDW-1.1 |
| 45 | NVIDIA-Nemotron-3.5-Bolt-74B-A9B-24GB-LiLiCorr | 草稿模型 | 1.113B（草稿） | OpenMDW-1.1 |
| 46 | NVIDIA-Nemotron-3.5-Bolt-74B-A9B-24GB-LiLiCorr-GGUF | 草稿模型 | 1.113B（草稿） | OpenMDW-1.1 |
| 47 | NVIDIA-Nemotron-3.5-Bolt-74B-A9B-BF16 | LLM/VLM | 74B/9B | OpenMDW-1.1 |
| 48 | NVIDIA-Nemotron-3.5-Lightning-30B-A3B-BF16 | LLM | 30B/3B | OpenMDW-1.1 |
| 49 | NVIDIA-Nemotron-3.5-Lightning-30B-A3B-NVFP4 | LLM | 30B/3B | OpenMDW-1.1 |
| 50 | NVIDIA-Nemotron-3.5-Lightning-30B-A3B-NVFP4-DFlash | 草稿模型 | 833M（草稿） | OpenMDW-1.1 |
| 51 | NVIDIA-Nemotron-3.5-Lightning-30B-A3B-NVFP4-DSpark | 草稿模型 | 967M（草稿） | OpenMDW-1.1 |
| 52 | NVIDIA-Nemotron-3.5-Super-VL-120B-A12B-BF16 | LLM/VLM | 120B/12B | OpenMDW-1.1 |
| 53 | NVIDIA-Nemotron-3.5-Super-VL-120B-A12B-NVFP4 | LLM/VLM | 120B/12B | OpenMDW-1.1 |
| 54 | NVIDIA-Nemotron-Labs-Dory1.0-4B-BF16 | LLM | 4B | OpenMDW-1.1 |
| 55 | NVIDIA-Nemotron-Labs-Dory1.0-4B-GGUF | LLM | 4B | OpenMDW-1.1 |
| 56 | NVIDIA-Nemotron-Labs-Dory1.0-4B-MXFP8 | LLM | 4B | OpenMDW-1.1 |
| 57 | NVIDIA-Nemotron-Labs-Dory1.0-4B-NVFP4 | LLM | 4B | OpenMDW-1.1 |
| 58 | NVIDIA-Nemotron-Nano-12B-v2-VL-FP8 | VLM | 12B | NVIDIA OML |
| 59 | NVIDIA-Nemotron-Nano-12B-v2-VL-NVFP4-QAD | VLM | 12B | NVIDIA OML |
| 60 | NVIDIA-NemotronLabs-VoiceChat-11B | 语音 | 11B | OpenMDW-1.1 |
| 61 | PixelUMM | 统一多模态 | 15.2B | NVIDIA 非商用 |
| 62 | Privasis-Cleaner-0.6B | 隐私 | 0.6B | NVIDIA 非商用 |
| 63 | Privasis-Cleaner-4B | 隐私 | 4B | NVIDIA 非商用 |
| 64 | RE-USE | 语音 | 9.6M | other（研究） |
| 65 | SOMA-X | 运动 | 0 学习参数（核心） | Apache-2.0 |

### 9.2 校验说明

| 校验项 | 方法 | 结果 |
| --- | --- | --- |
| 目录总数 | `os.listdir` + `isdir` | 65 ✅ |
| README 覆盖 | `os.path.isfile(README.md)` | 64 有 / 1 无 ✅ |
| 重复文档 | md5 逐字节比对 | 3 组重复 ✅ |
| 协议分布 | frontmatter 正则抽取后归并 | 9 类，合计 65 ✅ |
| 空壳目录 | NAS 侧 `du` | `Nemotron-3-Embed-1B-BF16` = 0 ✅ |
| 子树容量 | `du -sh /Volumes/yyc3_hd/data/NVIDIA` | 2.1 TB ✅ |
| 参数/上下文 | README 原文抽取，未做推断 | 全部可回溯 ✅ |

> 本文未对任何模型执行本地推理，所有精度/速度数值均为**卡面自述或官方/第三方公开口径**。落地前请以自有数据做 PoC。

### 9.3 参考来源

**v1.1 变更**：2026-10-20 全量巡检，目录 50 → 65；新增 15 个目录的概述与适用面（第八章）；协议分布按 65 目录重算；附录全量清单重生成；新增「3 组重复文档」与「子树 2.1 TB」两项校验。

**卷内一手资料（A 级）**：`/Volumes/yyc3_hd/data/NVIDIA/<模型目录>/README.md`（64 份）及同目录 `config.json` / `model_index.json`。

**官方论文 / 官方博客 / 官方榜单（B 级）**

- Nemotron 3 Ultra 技术报告：<https://research.nvidia.com/labs/nemotron/files/NVIDIA-Nemotron-3-Ultra-Technical-Report.pdf>
- Nemotron 3 Ultra 项目页：<https://research.nvidia.com/labs/nemotron/Nemotron-3-Ultra/>
- Nemotron 3 Ultra 官方博客：<https://developer.nvidia.com/blog/?p=117924>
- Cosmos 3 技术报告：<https://research.nvidia.com/labs/cosmos-lab/cosmos3/technical-report.pdf>
- Kimodo 技术报告：<https://research.nvidia.com/labs/sil/projects/kimodo/assets/kimodo_tech_report.pdf>
- ARDY 论文：<https://research.nvidia.com/labs/sil/projects/ardy/assets/ardy_paper.pdf>
- Nemotron-Labs-Diffusion 论文：<https://arxiv.org/html/2607.05722>
- Nemotron 3.5 CS Moderator 论文：<https://arxiv.org/pdf/2608.27548>
- Nemotron-3-Embed 官方博客与 NIM 卡：<https://build.nvidia.com/nvidia/nemotron-3-embed-1b/modelcard>

**第三方评测 / 学术复现（C 级）**

- RTEB Finance 榜单（directia.fr）：<https://www.directia.fr/benchmark-mteb-rteb-fin-beta/>
- Nemotron 3 Embed RTEB 报道（MarkTechPost）：<https://www.marktechpost.com/2026/07/17/nvidia-ai-releases-nemotron-3-embed-an-open-embedding-collection-whose-8b-checkpoint-ranks-1-on-rteb/>
- 本地 STT 横评（Whisper / Parakeet / Nemotron）：<https://openvoxai.com/blog/best-local-stt-transcription-models-2026>
- Nemotron 3.5 ASR 报道：<https://www.marktechpost.com/2026/06/06/nvidia-releases-nemotron-3-5-asr-a-600m-parameter-cache-aware-streaming-model-transcribing-40-language-locales-in-real-time/>
- Physics-IQ Verified 榜：<https://physics-iq-verified.anates.ai/>
- WorldOracle 世界模型评测报道：<http://m.toutiao.com/group/7698294951264551424/>
- OmniDocBench / 开源 OCR 横评：<https://blog.roboflow.com/best-open-source-ocr-models/>
- MinerU2.5-Pro 论文：<https://arxiv.org/html/2604.04771v1>
- MPDocBench-Parse 论文：<https://arxiv.org/html/2605.22100>
- DiffusionGemma 技术报告：<https://arxiv.org/pdf/2608.00146>
- Mercury / 扩散 LLM 综述：<https://www.inceptionlabs.ai/blog/introducing-mercury>
- GIFT-Eval / fev-bench 排名（t0-beta 技术报告口径）：<https://www.theforecastingcompany.com/blog/t0-beta/>
- TIME 时序基准：<https://tsfm.ai/blog/time-benchmark-task-centric-zero-shot-evaluation>
- SimpleTimeBench（时序 FM 盲区）：<https://arxiv.org/html/2610.02058v1>
- TabICLv2：<https://arxiv.org/html/2602.11139v1>
- TabPFN 模型矩阵：<https://docs.priorlabs.ai/models>
- FloodDiffusion 2：<https://arxiv.org/pdf/2609.33167.pdf>
- Text2BFM（Kimodo 长组合对比）：<https://arxiv.org/html/2605.29906v1>
- GLiGuard（护栏分类器路线）：<https://arxiv.org/html/2605.07982v1>
- 内容审核基准研究：<https://arxiv.org/html/2609.10410v2>

---

> 「***YanYuCloudCube***」
> 「***<admin@0379.email>***」
> 「***Words Initiate Quadrants, Language Serves as Core for the Future***」
> 「***All things converge in cloud pivot; Deep stacks ignite a new era of intelligence***」

**© 2025-2026 YanYuCloudCube™. All Rights Reserved.**
