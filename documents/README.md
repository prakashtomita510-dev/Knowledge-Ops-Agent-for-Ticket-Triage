---
doc_id: "spec-001"
title: "documents 文档体系索引"
category: "spec"
role: "[State]"
status: "published"
date: "2026-09-08"
updated: "2026-09-08"
author: "maxdamema"
tags: ["index", "doc-governance", "navigation", "entry-point"]
related:
  - "02-review/文档治理诊断报告_2026-09-08.md"
  - "01-planning/ROADMAP-2026-09-08.md"
---

# documents 文档体系索引

> **摘要**：`documents/` 统一检索入口。新增文档必须在此注册，并遵循 frontmatter 规范。
> **治理依据**：`doc-governance` Skill（`references/documentation-governance.md`）

---

## 一、场景查找表

| 我想... | 先看这个 | 再看这个 |
|---|---|---|
| 了解项目长期方向与分阶段计划 | `01-planning/ROADMAP-2026-09-08.md` | `01-planning/EXECUTION-HANDBOOK.md` |
| 干活（改代码/跑评测/提交） | `01-planning/EXECUTION-HANDBOOK.md` | 根目录 `AGENTS.md` |
| 查当前进度与未提交清单 | 根目录 `PROGRESS.md` | 根目录 `DECISIONS.md` |
| 理解为什是五层金字塔架构 | `02-review/refactor-report-20260817.md` | `01-planning/ROADMAP` §4 |
| 查安全/对抗评测结果 | `02-review/external-benchmark-total-report-2026-08-13.md` | `02-review/external-benchmark-report-2026-08-12.md` |
| 查大规模工单基准怎么跑 | `02-review/ticket-benchmark-cloud-run-guide-2026-08-13.md` | `03-handoff/benchmark-handoff-2026-08-14.md` |
| 查企业就绪度差距与补齐情况 | `02-review/enterprise-gap-analysis-2026-08-12.md` | `01-planning/ROADMAP` §5 H3 |
| 查踩过的坑（bench / 环境 / 架构 / 治理） | `05-reference/tech-traps.md` | — |
| 了解本次文档治理做了什么 | `02-review/文档治理诊断报告_2026-09-08.md` | 本文 §六 |
| 新增一份文档该怎么做 | 本文 §五 治理规范速查 | `doc-governance` Skill |

---

## 二、目录结构

```text
documents/
├── README.md                 ← [State] 本索引（检索起点）
│
├── 01-planning/              ← [Delta] 计划与路线图
│   ├── ROADMAP-2026-09-08.md
│   └── EXECUTION-HANDBOOK.md
│
├── 02-review/                ← [Delta] 审查、审计、评测报告
│   ├── enterprise-gap-analysis-2026-08-12.md
│   ├── external-benchmark-report-2026-08-12.md
│   ├── external-benchmark-total-report-2026-08-13.md
│   ├── local-endpoint-tool-eval-report-2026-08-13.md
│   ├── refactor-report-20260817.md
│   ├── ticket-benchmark-cloud-run-guide-2026-08-13.md
│   └── 文档治理诊断报告_2026-09-08.md
│
├── 03-handoff/               ← [Delta] 跨会话/跨环境交接
│   └── benchmark-handoff-2026-08-14.md
│
└── 05-reference/             ← [Cold] 冷记忆：技术陷阱库
    └── tech-traps.md
```

> **目录映射说明**：`doc-governance` 标准结构为 `03-releases` / `04-reports` / `05-reference`。本项目沿用既有的 `03-handoff`（交接类，对应标准 `04-reports`），**不迁移**以避免历史引用断裂；后续新增报告类文档建议直接用标准命名。

---

## 三、分类索引

### 01-planning（计划与路线图）

| 文档 | doc_id | 角色 | 日期 | 状态 |
|---|:--:|:--:|:--:|:--:|
| [ROADMAP-2026-09-08.md](01-planning/ROADMAP-2026-09-08.md) | `planning-001` | `[Delta]` | 2026-09-08 | published |
| [EXECUTION-HANDBOOK.md](01-planning/EXECUTION-HANDBOOK.md) | `planning-002` | `[State]` | 2026-09-08 | published |

### 02-review（审查与评测报告）

| 文档 | doc_id | 角色 | 日期 | 状态 |
|---|:--:|:--:|:--:|:--:|
| [enterprise-gap-analysis-2026-08-12.md](02-review/enterprise-gap-analysis-2026-08-12.md) | `review-001` | `[Delta]` | 2026-08-12 | published |
| [external-benchmark-report-2026-08-12.md](02-review/external-benchmark-report-2026-08-12.md) | `review-002` | `[Delta]` | 2026-08-12 | published |
| [external-benchmark-total-report-2026-08-13.md](02-review/external-benchmark-total-report-2026-08-13.md) | `review-003` | `[Delta]` | 2026-08-13 | published |
| [local-endpoint-tool-eval-report-2026-08-13.md](02-review/local-endpoint-tool-eval-report-2026-08-13.md) | `review-004` | `[Delta]` | 2026-08-13 | published |
| [refactor-report-20260817.md](02-review/refactor-report-20260817.md) | `review-005` | `[Delta]` | 2026-08-17 | published |
| [ticket-benchmark-cloud-run-guide-2026-08-13.md](02-review/ticket-benchmark-cloud-run-guide-2026-08-13.md) | `review-006` | `[Delta]` | 2026-08-13 | published |
| [文档治理诊断报告_2026-09-08.md](02-review/文档治理诊断报告_2026-09-08.md) | `review-007` | `[Delta]` | 2026-09-08 | published |

### 03-handoff（交接）

| 文档 | doc_id | 角色 | 日期 | 状态 |
|---|:--:|:--:|:--:|:--:|
| [benchmark-handoff-2026-08-14.md](03-handoff/benchmark-handoff-2026-08-14.md) | `report-001` | `[Delta]` | 2026-08-14 | published |

### 05-reference（冷记忆 / 技术陷阱库）

| 文档 | doc_id | 角色 | 日期 | 状态 |
|---|:--:|:--:|:--:|:--:|
| [tech-traps.md](05-reference/tech-traps.md) | `reference-001` | `[Cold]` | 2026-09-08 | published |

---

## 四、ADR 索引区

> 本项目 ADR（架构决策记录）集中于根目录 `DECISIONS.md`，未单独建 `architecture-decisions/` 目录。

| ADR | 标题 | 状态 | 日期 |
|:--:|---|:--:|:--:|
| D001 | Harness 五子系统架构 | 生效 | 2026-08-12 |
| D002 | 规则 MDC 风格分层管理 | 生效 | 2026-08-12 |
| D003 | OpenAI 兼容端点 + 可配置模型 | 生效 | 2026-08-12 |
| D004 | 单决策者架构（main_agent 唯一 owner） | 生效 | 2026-08-12 |
| D005 | 规则式评估指标（非 LLM judge） | 生效 | 2026-08-12 |
| D006 | SDK tracing 关闭，用自有日志 | 生效 | 2026-08-12 |
| D008 | 五层控制金字塔 + 决策回放语料库 | 生效 | 2026-08-17 |
| D009 | retrieval_agent → retrieval_grader | 生效 | 2026-08-17 |
| D010 | 澄清决策权移交 LLM | 生效 | 2026-08-17 |

> 补充事实：LLM-as-judge 经两次校准失败（一致性 66.7% / 50% / 75% < 85%），已于提交 `f203bad` 判定**禁用**；重启须满足 `ROADMAP` H1-T08 先决条件。

---

## 五、治理规范速查（新增文档必读）

### 5.1 Frontmatter 必填

```yaml
---
doc_id: "{category}-{NNN}"     # planning / review / report / reference / spec ...
title: "{与一级标题一致}"
category: "{受控词表内取值}"
role: "[State]"                # [State] 可改 | [Delta] 只读 | [Cold] 参考
status: "published"            # draft | review | published | archived | superseded
date: "YYYY-MM-DD"
author: "{作者}"
tags: ["英文小写关键词"]
related: ["相对路径"]
---
```

### 5.2 角色与目录对应

| 角色 | 含义 | 落地目录 |
|:--:|---|---|
| `[State]` | 当前是什么（架构/规范/手册） | `01-planning`（手册类）、根目录 |
| `[Delta]` | 做过什么（计划/审查/报告/交接） | `01-planning`（计划）、`02-review`、`03-handoff` |
| `[Cold]` | 外部知识（参考/调研） | `05-reference`（待建） |

### 5.3 反模式清单（禁止）

| 反模式 | 说明 |
|---|---|
| 🔥 无 frontmatter | 缺 YAML 元数据头 |
| 🔥 幽灵文档 | 存在但未在本 README 注册 |
| 🔥 巨型单文件 | > 500 行需拆分 |
| ⚠️ 死链接 / 岛文档 | 内部链接失效 / 无 `related` 交叉引用 |
| ⚠️ 裸代码块 | 代码块未标语言（ASCII 图用 `text`） |
| ⚠️ 硬编码绝对路径 | **文档间链接**须相对路径（CLI 命令示例豁免） |
| ⚠️ 文件名含空格或特殊字符 | 用 `_` 连接，日期用 `YYYY-MM-DD` |

### 5.4 新增文档流程

1. 查本索引确认无重复主题（有则更新，不新建）
2. 按角色选目录，文件名 `{主题}_{日期}.md`（中文或 kebab-case，同项目一致）
3. 补 frontmatter，`doc_id` 按 category 递增（查本索引最大值 +1）
4. 正文用相对路径互链，代码块标语言
5. **回到本文件注册索引条目**（§三 对应分类表 + 必要时更新 §一 场景表）

---

## 六、治理状态

| 项 | 值 |
|---|---|
| 最近治理 | 2026-09-08（首次，同日完成第二轮收尾） |
| 文档总数 | 11 份（含本索引） |
| frontmatter 覆盖率 | 11/11（100%） |
| 索引注册率 | 11/11（100%） |
| 裸代码块 | 0（新建 4 处 + 历史 4 处全部标注语言） |
| Agent 友好度评分 | 98/100（治理前 38/100） |
| 诊断报告 | [文档治理诊断报告_2026-09-08.md](02-review/文档治理诊断报告_2026-09-08.md) |
| 已知待办 | 无 P0/P1 遗留；`templates/` 未本地化（复用 Skill 自带模板，避免冗余副本） |
