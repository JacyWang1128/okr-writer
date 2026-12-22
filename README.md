# OKR Writer（防假大空 OKR 撰写助手）

一个遵循标准 Agent Skills（`SKILL.md`）规范的 OKR 撰写与评审技能，兼容 **Antigravity、Claude Code、Codex、Cursor** 等智能体工具。

## 解决什么问题

写季度/年度 OKR 时，常见两类失效写法：
1. **O 写成空话**：堆砌“进一步提升”“持续优化”“赋能”“闭环”，看不出到底要达成什么状态。
2. **KR 写成 To-do 清单**：写“完成某某搭建”“上线某某功能”“输出调研报告”，做完动作不代表结果变好。

本 Skill 在生成和评审 OKR 时强制执行以下约束：
- **O（目标）**：一句话定性表达业务价值或期望状态，不放具体数字，禁用假大空词汇。
- **KR（关键结果）**：严格区分结果与动作，统一使用 `[指标名称] 从 [基线值] 提升/降低至 [目标值]` 结构，每 O 限 2~4 条，兼顾**核心结果指标**与**质量/护栏指标**，缺失基线时显式用 `[当前值]` 占位追问而不编造数据。
- **直出成品**：跳过理论说教和客套话，直接给可填表的 OKR 表格，并对原稿模糊处逐条指出问题与改法。

## 安装方式

### 方式一：通过 `skills` CLI 一键安装

```bash
npx skills add JacyWang1128/okr-writer
```

### 方式二：手动放置到全局技能目录

将本仓库的 [`SKILL.md`](./SKILL.md) 放入对应平台的 `skills/okr-writer/` 目录：

- **Antigravity / 通用 `.agents`**：`~/.agents/skills/okr-writer/SKILL.md`
- **Claude Code**：`~/.claude/skills/okr-writer/SKILL.md`
- **项目级共享**：`<repo>/.agents/skills/okr-writer/SKILL.md`

## 使用示例

直接对智能体说：
- “帮我把这份 Q3 工作清单改写成研发团队 OKR”
- “评审一下我这版年度 OKR，看看哪些 KR 写成了动作”
- “我负责增长团队，目标下季度拉高留存并控制获客成本，帮我起草一版 OKR”

## License

[MIT](./LICENSE)
