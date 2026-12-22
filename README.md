# OKR Writer — 防假大空 OKR 撰写助手 / Anti-Fluff OKR Assistant

<p align="center">
  <a href="#简体中文"><strong>简体中文</strong></a> · <a href="#english"><strong>English</strong></a>
</p>

---

## 简体中文

一个遵循标准 Agent Skills（`SKILL.md`）规范的 OKR 与重点工作成果撰写/评审技能，兼容 **Antigravity、Claude Code、Codex、Cursor** 等主流智能体工具。

### 解决什么问题

写季度/年度 OKR 与重点工作成果时，常见三类失效写法：

1. **O 写成空话**：堆砌“进一步提升”“持续优化”“赋能”“闭环”，看不出到底要达成什么状态。
2. **KR 写成 To-do 清单**：写“完成某某搭建”“上线某某功能”“输出调研报告”，做完动作不代表结果变好。
3. **缺乏 SMART 约束与聚焦**：列出十几项杂活，既没有基线/目标数字，也没有明确截止时间，且与核心指标脱节。

### 核心能力与硬约束

- **聚焦 3~5 项重点工作成果**：整体收敛至最重要的 3~5 项重点工作成果（单个 O 限 2~4 条 KR），主动合并同质项与低价值项。
- **严格遵循 SMART 原则**：每项成果 / KR 逐条满足：
  - **S（Specific 具体的）**：明确业务对象、模块、场景或交付范围。
  - **M（Measurable 可衡量的）**：遵循 `[指标名称] 从 [基线值/X] 提升/降低/缩短至 [目标值/Y]`，缺失数字用 `[当前值]` / `[目标值]` 占位追问，绝不编造。
  - **A（Achievable 可达成的）**：结合基线与资源保持合理挑战度，失真目标主动提醒校准。
  - **R（Relevant 有相关性的）**：与对应 O 及团队其他核心指标有明确支撑或联动关系。
  - **T（Time-bound 有时间限制的）**：每条强制带明确截止时间（缺失时用 `[截止时间]` 占位）。
- **O（目标）定性聚焦**：一句话定性回答“为什么要做”，不放具体数字，拦截假大空词汇黑名单。
- **结果与护栏平衡**：同时包含核心结果指标（留存、营收、转化、效率等）与质量/护栏指标（故障率、耗时、成本、Bug 率等）。
- **直出成品**：去掉客套话和理论说教，直接输出可复制填表的 OKR 表格，并逐条指出原稿问题与改法。

### 安装方式

#### 方式一：通过 `skills` CLI 一键安装

```bash
npx skills add JacyWang1128/okr-writer
```

#### 方式二：手动放置到技能目录

将本仓库的 [`SKILL.md`](./SKILL.md) 放入对应平台的 `skills/okr-writer/` 目录：

- **Antigravity / 通用 `.agents`**：`~/.agents/skills/okr-writer/SKILL.md`
- **Claude Code**：`~/.claude/skills/okr-writer/SKILL.md`
- **项目级共享**：`<repo>/.agents/skills/okr-writer/SKILL.md`

### 使用示例

直接对智能体说：

- “帮我把这份 Q3 工作清单收敛成 3~5 项符合 SMART 原则的研发团队 OKR”
- “评审一下我这版年度 OKR，看看哪些 KR 写成了动作或漏了时间限制”
- “我负责增长团队，目标下季度拉高留存并控制获客成本，帮我起草一版 OKR”

---

## English

A standard Agent Skill (`SKILL.md`) for drafting, sharpening, and reviewing quarterly or annual OKRs and key outcomes. Compatible with **Antigravity, Claude Code, Codex, Cursor**, and other Agent-Skills-enabled tools.

### Why This Skill

Most OKR drafts fail in three predictable ways:

1. **Vague Objectives**: Stuffed with corporate fluff (`further improve`, `continuously optimize`, `empower`, `synergy`) without stating the desired outcome or business value.
2. **To-Do Lists Disguised as KRs**: Listing activities (`launch`, `complete`, `build`, `host`, `draft`) instead of measurable changes in results.
3. **Unfocused & Missing SMART Rigor**: Listing 10+ scattered tasks with no baseline, no target metric, no deadline, and weak alignment to core metrics.

### Core Rules Enforced

- **Focus on Top 3–5 Key Outcomes**: Converges the plan onto the **3–5 highest-leverage outcomes** (2–4 KRs per Objective), actively merging overlapping items and cutting low-value busywork.
- **Strict SMART Compliance** on every KR / key outcome:
  - **S (Specific)**: Names the exact scope, product surface, or audience.
  - **M (Measurable)**: Uses `Increase/Reduce [Metric] from [Baseline/X] to [Target/Y]`. Uses explicit `[Current]` / `[Target]` placeholders and asks follow-up questions rather than fabricating numbers.
  - **A (Achievable)**: Realistic stretch grounded in current baseline and team capacity; flags unrealistic targets for calibration.
  - **R (Relevant)**: Directly supports the Objective and connects clearly to adjacent core metrics.
  - **T (Time-bound)**: Every item includes a concrete deadline (`[Deadline]` placeholder if omitted).
- **Qualitative Objectives**: One inspiring, jargon-free sentence answering *why*—no numbers inside O.
- **Outcome + Guardrail Balance**: Pairs core outcome metrics (retention, revenue, conversion, delivery speed) with quality/guardrail metrics (error rate, P99 latency, cost, incident count).
- **Zero-Fluff Output**: Skips textbook lectures and pleasantries—delivers a copy-ready OKR table directly, followed by crisp critiques of any weak drafts.

### Installation

#### Option 1: Install via `skills` CLI

```bash
npx skills add JacyWang1128/okr-writer
```

#### Option 2: Manual Placement

Copy [`SKILL.md`](./SKILL.md) into your agent's skills directory:

- **Antigravity / `.agents` standard**: `~/.agents/skills/okr-writer/SKILL.md`
- **Claude Code**: `~/.claude/skills/okr-writer/SKILL.md`
- **Project-scoped**: `<repo>/.agents/skills/okr-writer/SKILL.md`

### Example Prompts

- *"Turn this Q3 engineering task list into 3–5 SMART key outcomes and OKRs."*
- *"Review my annual OKR draft and flag any KRs that are actually to-do actions or missing deadlines."*
- *"Draft a Q2 growth OKR focused on improving day-7 retention without hurting acquisition cost."*

---

## License

[MIT](./LICENSE)
