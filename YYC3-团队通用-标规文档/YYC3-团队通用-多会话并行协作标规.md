---
file: YYC3-团队通用-多会话并行协作标规.md
title: YYC³ 团队通用-多会话并行协作标规
description: 多 AI 会话/Agent 并行操作同一工作区与仓库的协作纪律——单仓单写者原则、git 操作红线、worktree 隔离、写冲突恢复 SOP 与违例案例库
author: YYC³ Team <admin@0379.email>
version: v1.0.0
created: 2026-12-05
updated: 2026-12-05
status: stable
tags: [collaboration, git, concurrency, agent, worktree, session]
category: general
language: zh-CN
audience: developers,agents
complexity: intermediate
---

# YYC³ 团队通用-多会话并行协作标规

> **_YYC³_**（YanYuCloudCube™ · 注册商标）
> _言启象限 | 语枢未来_
> **_Words Initiate Quadrants, Language Serves as Core for Future_**
> _万象归元于云枢 | 深栈智启新纪元_
> **_All things converge in cloud pivot; Deep stacks ignite a new era of intelligence_**

---

## 第一章 总则

### 1.1 效力定位

1. 本标规约束**多 AI 会话 / 多 Agent 并行**操作同一工作区（`~/YYC-Cube`）及同一仓库时的 git 行为，是《YYC³ 代码资产台账管理大纲》与《YYC³ 团队通用-开发标准》在并行协作维度的执行规范。
2. 适用对象：主控会话、后台 Agent（subagent）、跨会话交接（衔接提示词）中的一切会写仓库的角色。
3. 与《YYC3-Package-Ops 包资产运维治理标规》冲突时，发布线操作以彼为准；git 行为纪律以本规为准。

### 1.2 立规背景（实证案例）

2026-12-05 education batch3 工程期间，两个并行会话同时操作 Component-Library 仓：A 会话正在 `feat/education-batch3-*` 分支推进覆盖率冲刺时，B 会话将仓 HEAD 切回 `main` 并直接提交 V4 修复 commit（e412138），导致 A 会话的 batch3 提交一度误落本地 `main`。经 cherry-pick 迁移 + `main` 指针还原至 `origin/main` 后零损失恢复（PR#101 合并实证）。此前另有域仓 cwd 漂移致 `reset --hard` 吞掉未提交锚定改动、误建分支等事故。本规将上述教训固化为可执行纪律。

---

## 第二章 核心原则

| # | 原则 | 内容 |
|---|---|---|
| P1 | **单仓单写者** | 同一仓库同一时刻只允许一个写者（主会话或一个 Agent）。需要并行时，按仓分配，禁止两会话写同一仓的工作区。只读者（`gh pr view` / `npm view` / 日志查看）不限。 |
| P2 | **显式路径** | 每条 git 命令显式 `git -C <绝对路径>` 或先 `cd <绝对路径> &&`。禁止依赖上条命令残留的 cwd——工作区 131 仓，cwd 漂移即在错误仓执行操作。 |
| P3 | **分支 + PR** | 一切变更走分支 + PR，禁直推 `main`（AGENTS.md 铁律 1）。`--force` / `--mirror` / `reset --hard` / `rm -rf` 必须先确认。 |
| P4 | **只读不扰** | 进入他人活跃仓时只读不写：不 checkout、不 stash、不切分支、不碰他人 untracked 文件与 worktree（先 `git status` + `git worktree list` 识别现场）。 |
| P5 | **写前核场** | 任何写操作前核验三件事：当前分支、当前 HEAD 与 `origin/<分支>` 的关系、工作区是否有他人未提交改动。 |
| P6 | **外向动作授权** | push/PR 合并/npm publish/云资源变更等外向动作，须有会话内明示授权或既有裁决依据；无依据时先请示。 |

---

## 第三章 分级规范

### 3.1 并行任务仓分配（开工裁决）

1. 主会话派发并行 Agent 前，先产出**仓分配表**：任务 → 目标仓 → 写者身份（主会话自身 / 哪个 Agent）→ 只读仓清单。
2. 同仓多任务**串行编排**（完成后接棒），或将任务合并进同一个 Agent 的步骤序列；禁止拆给两个并行 Agent。
3. 跨仓无依赖的任务方可真并行（例：CL 仓测试工程 ∥ Package-Ops 文档同步 ∥ ECS 运维）。

### 3.2 git 操作纪律

1. **写前核场五连**：`git -C <仓> status`（分支+现场）→ `git -C <仓> log --oneline -1`（HEAD 位置）→ `git -C <仓> worktree list`（隔离现场）→ 确认无他人现场后方可操作。
2. 禁止在共享仓执行 `git checkout`（切分支）除非自己是该仓唯一写者且已核场。
3. 需要隔离的重量级任务用 **git worktree**（`git worktree add ../<仓>-<任务> <分支>`）——物理隔离工作区，天然规避 HEAD 竞争；用后 `git worktree remove` 清理。
4. 提交前再核一次当前分支（`git branch --show-current`）——防止上一步操作的 HEAD 漂移把提交落错分支。

### 3.3 写冲突恢复 SOP（发现提交落错分支时）

1. **停写**：立即停止该仓一切写操作。
2. **取证**：记录误提交的 commit 哈希（`git log --oneline -3`）与 `origin/main` 指针（`git rev-parse origin/main`）。
3. **迁移**：`git checkout -b <正确分支>` → `git cherry-pick <误提交哈希>`。
4. **还原**：`git branch -f main origin/main` 将本地 `main` 指针还原至远程一致点（前提：误提交**未 push**）。
5. **核验**：`git log origin/main..main` 为空（零漂移）+ `git diff origin/main main` 为空 + 正确分支上内容完整 → 报告事件并继续。
6. 若误提交**已 push**：禁止 `--force`，走 revert + PR 流程并在 PR 描述中说明事故。

### 3.4 状态留痕

1. 并行任务的事件（冲突/竞争/恢复）必须写入该任务交付报告（Agent prompt 即约定此项），主会话汇总留档。
2. 衔接提示词（跨会话交接）必须包含：各仓活跃分支清单、他人现场（worktree/untracked）清单、禁止触碰项。

---

## 第四章 违例案例库

| 案例 | 根因 | 处置 | 教训落点 |
|---|---|---|---|
| education batch3 HEAD 竞争（2026-12-05） | B 会话共享仓直接切 HEAD 提交，A 会话提交误落 main | cherry-pick 迁移 + 指针还原，零损失（PR#101） | P1/P4/§3.3 |
| 域仓 cwd 漂移 reset --hard（2026-11-28） | 未显式路径，在他仓目录执行 reset --hard 吞掉未提交改动 | 重做改动，教训入 AGENTS.md | P2 |
| 域仓误建分支（2026-11-28） | cwd 漂移致分支建错仓 | 删误建分支重做 | P2 |
| CL 仓 worktree 现场被误报为脏（2026-12-05） | Agent 未先 `worktree list` 即判"他人 dirty 文件" | 确认系既有 worktree 后原样保留 | P4/§3.2-1 |

---

## 第五章 检查清单

**会话开工前**：□ 目标仓分配表已定（单仓单写者）□ `git status`/`worktree list` 核场完成
**每次提交前**：□ 当前分支正确（`branch --show-current`）□ HEAD 与远程关系已核 □ 无他人 untracked 文件混入
**任何 reset/checkout/force 前**：□ 已确认自己是唯一写者 □ 未提交改动已保全（stash 或另存）□ 破坏性命令已有授权
**发现竞争后**：□ 停写 □ 取证 □ 按 §3.3 SOP 恢复 □ 事件写入交付报告

---

## 关联文档

- 《YYC³ 团队通用-开发标准》——代码/提交质量门禁
- 《YYC³ 团队通用-包资产运维治理标规》——发布线操作（四关/锚定/台账）
- 《YYC³ 团队通用-开发文档》——AI 协同开发流程（入职/存档/衔接/收尾）
- 工作区总规约：`~/YYC-Cube/AGENTS.md`（三源四区/操作铁律）

---

<p align="center">
  <b>YYC³</b>（YanYuCloudCube™ · 注册商标）<br>
  言启象限 | 语枢未来<br>
  <i>Words Initiate Quadrants, Language Serves as Core for Future</i><br>
  万象归元于云枢 | 深栈智启新纪元<br>
  <i>All things converge in cloud pivot; Deep stacks ignite a new era of intelligence</i><br>
  <sub>© 2026 YanYuCloudCube™（YYC³）· <a href="mailto:admin@0379.email">admin@0379.email</a></sub>
</p>
