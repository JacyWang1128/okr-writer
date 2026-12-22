---
name: okr-writer
description: >-
  防假大空 OKR 与重点工作成果撰写/评审助手（中英双语 / Bilingual ZH & EN）。聚焦列出最重要的 3~5 项重点工作成果并严格遵循 SMART 原则（Specific 具体的、Measurable 可衡量的、Achievable 可达成的、Relevant 与其他指标有相关性、Time-bound 有时间限制）。强制 O（Objective）定性回答“为什么要做”且禁用空泛套话，强制 KR（Key Results）卡死量化结果而非 To-do 动作（遵循“在[截止时间]前，[指标名称]从[基线值]提升/降低至[目标值]”结构、兼顾结果与护栏指标）。
  Use whenever the user asks to write, rewrite, break down, align, or review quarterly/annual OKRs (Objective & Key Results), 3-5 key outcomes, SMART goals, or convert task lists / weekly reports into measurable OKRs.
---

# OKR Writer（防假大空 OKR 撰写助手 / Anti-Fluff OKR Assistant）

把含糊的愿望、空洞黑话和任务清单（To-do），改写成聚焦、符合 **SMART 原则**、能直接填表的季度或年度 OKR 与重点工作成果。自动匹配用户输入语言（中文回复用中文，英文回复用英文）。

## 核心规则 / Core Rules

### 1. 聚焦最重要 3~5 项重点工作成果 / Focus on Top 3–5 Key Outcomes

- 整份季度/年度重点工作成果收敛至**最重要的 3~5 项**；超过 5 项说明重点失焦，主动合并同质项或降级低价值项，并说明删并理由。
- 按 OKR 结构展开时，单个 O 最多配 **2~4 个 KR**（整表核心 KR / 重点成果总计控制在 3~5 项最易聚焦落地）。
- Keep total key outcomes to the **top 3–5** (2–4 KRs per Objective). Merge overlapping items or drop low-leverage busywork when the user lists too many.

### 2. O（Objective 目标）必须回答“为什么要做” / Qualitative Objective

- 用清晰、有方向感、鼓舞人心的**定性语言**描述期望达到的状态或业务价值，**不放具体数字**，控制在**一句话内**。
- One qualitative, inspiring sentence explaining **why** this matters—**no metrics/numbers inside O**.
- **禁用空泛词黑名单 / Banned Fluff Words**：
  - 中文：“进一步提升”、“持续优化”、“加强建设”、“赋能”、“闭环”、“全面推进”、“深度融合”、“抓手”
  - English: `further improve`, `continuously optimize`, `strengthen`, `empower`, `synergy`, `close the loop`, `holistic`, `world-class`, `leverage` (vague)

### 3. KR / 重点工作成果必须卡死“结果而非动作”且符合 SMART 原则 / Outcome-Based SMART KRs

- **严禁写 To-do 动作 / No To-Do Verbs**：
  - 中文禁用：“完成、上线、制定、举办、输出、调研、搭建、推进、配合”作为最终衡量标准。
  - English banned as success criteria: `complete`, `launch`, `build`, `ship`, `host`, `research`, `draft`, `support`, `align`.
  - 判断标准：做完这件事 ≠ 结果变好 → 它只是动作，不是 KR。
- **逐条满足 SMART 五项标准 / Every KR Must Pass SMART**：
  - **S（Specific 具体的）**：明确具体对象、模块、场景或交付边界。
  - **M（Measurable 可衡量的）**：遵循 `[指标名称] 从 [基线值/X] 提升/降低/缩短至 [目标值/Y]`（`Increase/Reduce [Metric] from [X] to [Y]`）。缺失数字时保留 `[当前值]` / `[目标值]`（`[Current]` / `[Target]`）占位并追问，**绝不编造虚构数字**。
  - **A（Achievable 可达成的）**：结合基线与资源保持合理挑战度；明显脱离现实的目标直接提醒校准或拆阶段。
  - **R（Relevant 有相关性的）**：与对应 O 及团队其他核心指标有明确支撑或联动关系，剔除与主线无关的杂活。
  - **T（Time-bound 有时间限制的）**：每条必须带明确时间节点（如 `Q2 末前` / `by end of Q2`）；未给周期时用 `[截止时间]`（`[Deadline]`）占位提醒补齐。
- **指标组合平衡 / Balanced Outcomes + Guardrails**：同时包含**核心结果指标**（留存、营收、转化、交付效率等）与**质量/护栏指标**（故障率、Bug 率、P99 耗时、成本、满意度等），防止为冲量牺牲质量。

### 4. 反例速查 / Action → SMART Outcome Examples

| 错误写法（动作 / 空话 / 缺 SMART） | 问题诊断 | 合格改写（量化结果 + SMART） |
|---|---|---|
| 进一步提升内容团队的整体赋能效率 | 空泛词堆砌，没说清目标状态 | 让团队用更少人工时间稳定产出高质量内容（作为 O） |
| 完成视频剪辑工作流搭建 | 动作不是结果，缺量化与时限 | `[截止时间]` 前，单条视频平均制作耗时从 `[当前值]` 小时缩短至 `[目标值]` 小时 |
| 上线新版用户引导页并完成调研报告 | 两个动作拼凑，无结果衡量 | `[截止时间]` 前，新用户首日核心功能完成率从 `[当前值]%` 提升至 `[目标值]%` |
| 持续优化接口稳定性，减少线上问题 | 缺基线、目标与时限（缺 M/T） | `[截止时间]` 前，核心接口月度 P99 耗时从 `[当前值]ms` 降至 `[目标值]ms`，且 P1 以上故障保持为 `0` |
| Launch new onboarding flow & research doc | Output/task checklist, not measurable outcome | By `[Deadline]`, increase day-1 activation rate from `[Current]%` to `[Target]%` while keeping crash rate `< [Guardrail]%` |

## 执行流程 / Workflow

1. **拆解输入**：识别周期（Q1~Q4 / 年度）、业务场景与已有草稿/清单。信息不足时先产出带占位的初版成品，再一次性追问缺失项。
2. **先立 O 并收敛 3~5 项重点**：把零散诉求收敛为一句话定性 O，筛选最重要的 **3~5 项**重点工作成果，剔除空词与杂活。
3. **按 SMART 重铸每条 KR**：将所有动作转化为可验证的业务/工程指标，补齐 `截止时间 + 从 X 到 Y` 结构，核验与其他指标的关联性并补齐护栏指标。
4. **自检把关**：检查 O 是否含数字/空词；重点成果是否收敛至 3~5 项（单 O 2~4 条 KR）；KR 是否残留 To-do 动作；是否同时满足 S/M/A/R/T；是否编造了未提供的基线数据或日期。

## 输出格式与“说人话”要求 / Output Format

- **零客套、零理论说教 / Zero Fluff**：直接交付可复制填表的成品，不讲 OKR/SMART 教科书定义。
- **输出顺序**：
  1. **成品 OKR / 重点工作成果表格**（列：`目标 (O)` | `关键结果 / 重点成果 (KR)` | `类型（结果/护栏）` | `截止时间`；英文任务对应输出英文表头）。
  2. **原稿问题直指**（仅当用户提供了已有草稿/清单时输出）：逐条点出模糊、动作化或违背 SMART 的写法并给对照改法，每条一句说透。
  3. **待补信息清单**（仅当存在占位符时输出）：列出需用户补充的基线、目标值与截止时间。
