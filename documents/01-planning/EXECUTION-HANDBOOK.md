---
doc_id: "planning-002"
title: "knowledge-ops-agent 执行手册（EXECUTION HANDBOOK）"
category: "planning"
role: "[State]"
status: "published"
date: "2026-09-08"
author: "maxdamema"
tags: ["handbook", "sop", "gating", "commands", "agent-workflow"]
related:
  - "01-planning/ROADMAP-2026-09-08.md"
  - "02-review/文档治理诊断报告_2026-09-08.md"
---

# knowledge-ops-agent 执行手册（EXECUTION HANDBOOK）

> 制定日期：2026-09-08
> 配套文档：`ROADMAP-2026-09-08.md`（先读路线图，再按本手册干活）
> 目标：接手 agent **无需询问人类**，按本手册即可领取任务 → 实现 → 验证 → 写回 → 提交
> 环境：主环境 **Windows + PowerShell**（`.venv\Scripts\python.exe`）；另有云端 Linux 工作区用于大规模 bench

---

## 0. 极速上手（30 秒版）

```powershell
# 1. 环境就位
cd d:\Knowledge-Ops-Agent-for-Ticket-Triage
.venv\Scripts\python.exe -m pip install -r requirements.txt

# 2. 全量基线验证（改任何代码前先跑一次，确认起点是绿的）
.venv\Scripts\python.exe -m pytest tests/ -q
.venv\Scripts\python.exe -m src.evals.run_evals --mode regression
.venv\Scripts\python.exe -m src.evals.replay_runner replay

# 3. 领任务 → 改代码 → 再跑上面三条 → 更新 PROGRESS.md → 提交
```

---

## 1. 上班 SOP（每次会话开始，强制顺序）

| 步 | 动作 | 命令/路径 |
|:--:|---|---|
| 1 | 读长期记忆 | `.codebuddy/memory/MEMORY.md` |
| 2 | 读入口手册 | `AGENTS.md`（会话工作流 + 硬约束 + 六项清洁检查） |
| 3 | 读进度看板 | `PROGRESS.md`（活跃任务、未提交清单、blocker） |
| 4 | 读架构决策 | `DECISIONS.md`（已定决策，**不得推翻**） |
| 5 | 读路线图定位 | `ROADMAP-2026-09-08.md` §5 中自己所在的 Horizon |
| 6 | 读最近日志 | `.codebuddy/memory/` 中最近 2 个日期文件 |
| 7 | 加载分层规则 | 按改动模块读 `.codebuddy/rules/{global,agents,evals,rag,tools,utils}.md` |
| 8 | 确认基线绿 | 跑 §0 第 2 步三条命令 |

**加载策略**：代码涉及多模块时，加载命中 glob 规则的**并集**；上下文紧张时优先 `global.md` + 当前模块规则。

---

## 2. 环境准备（首次/环境变更后）

### 2.1 本地 Windows

```powershell
cd d:\Knowledge-Ops-Agent-for-Ticket-Triage

# 建虚拟环境（若 .venv 已存在则跳过）
python -m venv .venv
.venv\Scripts\python.exe -m pip install --upgrade pip
.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe -m pip install -r requirements-dev.txt   # ruff/pytest 等

# 配置密钥（从模板复制，绝不入库）
Copy-Item .env.example .env
# 编辑 .env：LLM_BASE_URL / LLM_API_KEY / LLM_MODEL_ID（可选 LLM_ALT_* 备用端点）

# 构建 KB 索引（数据变更后必跑）
.venv\Scripts\python.exe -m src.rag.build_index
```

### 2.2 云端 Linux（仅跑大规模 ticket_bench 时使用）

```bash
cd /data/workspace/Knowledge-Ops-Agent-for-Ticket-Triage
.venv/bin/python -m src.evals.ticket_bench.run_benchmark --model <MODEL> --workers 8 --limit 200
# knot-proxy 后台服务（环境重启后需重启）：
cd /data/workspace/knot-proxy && nohup /usr/bin/python3.8 knot_proxy.py > /tmp/knot_proxy_stdout.log 2>&1 &
```

> ⚠️ 双环境差异：Windows 用 `\` 路径与 `.venv\Scripts\`；Linux 用 `/` 与 `.venv/bin/`。ticket_bench 的历史产物在云端，本地只跑小规模冒烟（H0-T04 目标）。

---

## 3. 任务执行循环（每个任务的固定动作）

```text
┌─ 领任务：PROGRESS.md 看板认领一行（无则新增，写 H*-T** ID）
│
├─ 加载规则：按模块读 .codebuddy/rules/*.md
│
├─ 写测试：先写/补单测（行为变更必须有测试）
│
├─ 实现：小步改，避免大文件重写（禁止整体重写 main_agent.py）
│
├─ 跑门禁（见 §4）：
│    ├─ ruff check .
│    ├─ pytest tests/ -q
│    ├─ regression 回归
│    ├─ replay 66/66 回放
│    └─ 数据变更 → build_index 重建
│
├─ 写回状态：PROGRESS.md 更新「状态/下一步」
│
├─ 六项清洁检查（见 §7）
│
└─ 提交：git add / commit（消息规范见 §6.2）
```

---

## 4. 门禁命令速查（按改动场景选择）

### 4.1 通用（任何改动都要跑）

```powershell
.venv\Scripts\python.exe -m ruff check .
.venv\Scripts\python.exe -m pytest tests/ -q
.venv\Scripts\python.exe -m src.evals.run_evals --mode regression
.venv\Scripts\python.exe -m src.evals.replay_runner replay     # 必须 66/66
```

### 4.2 改动 `src/agents/**`

```powershell
.venv\Scripts\python.exe -m pytest tests/test_route_fn.py tests/test_route_rules.py tests/test_clarify_signals.py tests/test_main_agent_output.py tests/test_guardrails.py tests/test_guardrails_module.py -q
.venv\Scripts\python.exe -m src.evals.run_evals --mode offline            # 66 条五项指标
.venv\Scripts\python.exe -m src.agents.main_agent "VPN 登录失败提示 token 过期怎么办"   # 五路由冒烟其一
```

**红线**：`route_fn.py` 不得新增 `*_KEYWORDS` / `*_HINTS` **决策分支**（advisory signal 可以，但必须只进 prompt 上下文，不得直接决定 route）。

### 4.3 改动 `src/rag/**` 或 `data/kb_docs/**`

```powershell
.venv\Scripts\python.exe -m src.rag.build_index                  # 必跑
.venv\Scripts\python.exe -m pytest tests/test_chunking.py tests/test_hybrid.py tests/test_kb_search.py -q
.venv\Scripts\python.exe -m src.evals.run_evals --mode offline    # grounding 指标不得下降
```

### 4.4 改动 `src/evals/**`

```powershell
.venv\Scripts\python.exe -m pytest tests/test_metrics.py tests/test_replay.py -q
.venv\Scripts\python.exe -m src.evals.run_evals --mode offline
.venv\Scripts\python.exe -m src.evals.error_analysis              # 最新结果错误分析
```

### 4.5 改动 `src/api/**` / `src/utils/**` / 部署相关

```powershell
.venv\Scripts\python.exe -m pytest tests/test_api.py tests/test_audit.py tests/test_resilience.py tests/test_config.py -q
# 启动服务冒烟
.venv\Scripts\python.exe -m uvicorn src.api.app:app --port 8000
curl http://127.0.0.1:8000/healthz
# 完整验收清单见 manual_review_checklist.md 与 §12 部署冒烟
```

### 4.6 数据变更（`tickets.json` / `eval_set.csv` / `kb_docs/`）

```powershell
.venv\Scripts\python.exe -m src.rag.build_index
.venv\Scripts\python.exe -m src.evals.run_evals --mode offline
.venv\Scripts\python.exe -m src.evals.replay_runner replay
git --no-pager diff --stat      # 确认只追加、未改既有条目语义（硬约束 3）
```

> **硬约束**：`data/kb_docs/`、`data/tickets.json` 既有条目**只增不改**（破坏 eval 基线）。

### 4.7 大规模 bench（仅云端，谨慎）

```bash
# 单模型串行，禁止双模型并行打同一端点（历史事故：36 并发 → 15000+ 502）
.venv/bin/python -m src.evals.ticket_bench.run_full \
  --model <MODEL> --workers 8 --timeout 90 --max-retries 3 --resume
.venv/bin/python monitor_bench.py --watch 1 --ansi       # 实时监控
.venv\Scripts\python.exe verify_metrics.py               # 指标独立验证
```

---

## 5. 各 Horizon 任务执行卡片

### H0 — 基线固化

| 任务 | 执行要点 | 完成判据 |
|---|---|---|
| H0-T01 产物治理 | `data/eval_results/` 保持 gitignore；`data/experience/` 入库；benchmark ckpt 参照 `1842eb3` 版本化 | `git status` 无意外未跟踪项 |
| H0-T02 一键基线 | 新建 `scripts/baseline.py`，串起：build_index → pytest → regression → replay → offline → external → 写 `baseline_report.md` | 单命令产出完整报告 |
| H0-T03 指标固化 | 建 `documents/01-planning/baseline-metrics.md`，抄 ROADMAP §1.3 全表 + 复现命令 + caveat | 与脚本输出一致 |
| H0-T04 双环境统一 | `bench_config.py` 抽端点/路径为配置；本地 `--limit 200` 可跑；README 补章节 | 本地小规模跑通 |
| H0-T05 文档对齐 | 修正 P6 状态、部署验证已闭环、judge 已禁用 | 四入口文件无过时陈述 |

### H1 — 评测飞轮（优先保障，价值最高）

| 任务 | 执行要点 | 坑 |
|---|---|---|
| H1-T01 registry | 新建 `src/evals/registry.py`，5 数据集声明 `task`+`cost_tier`+loader | 不要一次性删除旧脚本，先并列再切换 |
| H1-T02 run_evals 拆薄 | 保持旧 CLI 参数为兼容别名，避免破坏 CI | 269 测试必须全绿才能切 |
| H1-T03 ingest | 从 `data/audit/*.jsonl` 导入，优先低置信/工具失败/refusal/handoff 四类 | 审计格式以 `src/utils/audit.py` 为准 |
| H1-T04 golden 扩容 | **新样本独立分区**（`golden_v1` 66 条 / `golden_v2` 新增），分别报告指标 | 扩容后若总指标下跌，先查标注质量而非改代码 |
| H1-T05 成本护栏 | `EvalRunner` 复用 `src/utils/resilience.py`；cache 键 `question+model+commit` | 缓存失效策略：commit 变化必须失效 |
| H1-T06 CI 双模式 | `eval-smoke` 必须**无 key 可跑**（L1/L2 确定性 + mock 工具） | 见 ROADMAP §8.1 |
| H1-T07 主观指标 | priority/queue 改序数指标（Spearman/相邻准确率）+ 弃权 | 负向结论必须留档，不得美化 |
| H1-T08 judge 重启门 | **条件触发**：≥3 judge 模型 × ≥100 样本 × 一致性 ≥85%；否则保持禁用并写书面结论 | 已有两次失败（66.7%/50%/75%），不得默认启用 |

### H2 — 能力进化

| 任务 | 执行要点 | 坑 |
|---|---|---|
| H2-T01 经验库 | `src/improvement/experience_store.py` 消费 `data/experience/experiences.jsonl`；经验**只作 advisory hint 注入 prompt**，永不作确定性裁决 | 若写成"经验匹配→直接改 route"即违反 D008，必须回退 |
| H2-T02 多轮状态机 | 新增 `session_state.py`；replay 契约加 `session` 字段（向后兼容），单轮路径保持原行为 | 单轮 66/66 回放失败 = 立即回滚 |
| H2-T03 检索增强 | 查询改写 + 多路召回 + rerank；检索集 20 → 100+ query（含困难负样本） | 指标须在更大数据上仍成立，不得靠调参刷分 |
| H2-T04 HITL | `src/agents/hitl.py` 状态机 pending/approved/rejected/timeout + 审计留痕 + API 端点 | 审批动作必须进审计轨迹 |
| H2-T05 数据源适配 | `DataSource` 接口 + 本地实现 + mock 远程实现，feature flag 默认本地 | 不得破坏现有测试 |
| H2-T06 KB 扩容 | 10 → 30 篇（仅追加），重建索引后回归 | 检索指标不得下降 |

### H3 — 生产就绪

| 任务 | 执行要点 | 坑 |
|---|---|---|
| H3-T01 Redis 限流 | 内存版为默认 fallback，Redis 缺失自动降级 + 告警 | 降级路径未覆盖不得合入 |
| H3-T02 部署闭环 | `scripts/smoke_deploy.py`：build → compose 冒烟 → K8s → 12 项验收；失败回滚上一 tag | 人工验收过的 12 项必须脚本化 |
| H3-T03 可观测 | `/metrics`（QPS/延迟分位/工具调用/熔断/缓存命中）+ trace → HTML | 不得引入重型依赖（硬约束 7：依赖最小化） |
| H3-T04 SLO | 文档化可用性/延迟/拒答准确率 + 错误预算 + 告警规则 | 必须可测量 |
| H3-T05 配置密钥 | K8s Secret / 配置中心；`.env` 仅本地开发 | 代码仍不得硬编码（D003） |
| H3-T06 成本治理 | token 归因到路由/模型，超配额告警 | — |

---

## 6. 版本控制规范

### 6.1 硬约束

| # | 约束 |
|:--:|---|
| 1 | 不提交 `.env` / 任何密钥 / 硬编码 URL |
| 2 | 不提交 `data/eval_results/`（gitignore 已固化） |
| 3 | `data/kb_docs/`、`data/tickets.json` 既有条目只增不改 |
| 4 | 不引入非 OpenAI 兼容调用方式（D003） |
| 5 | 修改 `requirements.txt` 前先确认必要（当前依赖已覆盖功能） |
| 6 | `.codebuddy/memory/` 不入库；其余 harness 文件全部入库 |

### 6.2 Commit 消息规范

```text
<type>(<scope>): <一句话描述>

type:  feat | fix | refactor | docs | test | chore | data | bench
scope: agents | evals | rag | tools | api | utils | repositories | docs | ci
```

示例：`feat(evals): add registry with 5 datasets and cost tiers`

### 6.3 未提交改动登记

标记 ✅ 的任务**必须已 commit**；仅本地验证未提交的一律写「🟢 已验证待提交」并登记到 `PROGRESS.md` 的「未提交改动清单」。

---

## 7. 下班 SOP（六项清洁检查，缺一不可）

| # | 检查项 | 命令 |
|:--:|---|---|
| 1 | 索引构建通过（数据变更后） | `.venv\Scripts\python.exe -m src.rag.build_index` |
| 2 | 回归测试通过 | `run_evals --mode regression` + `pytest tests/ -q` |
| 3 | 无 lint 告警 | `ruff check .` |
| 4 | git 清洁或已登记 | `git --no-pager status --short` |
| 5 | `PROGRESS.md` 已更新 | 活跃任务看板 + 未提交清单 |
| 6 | 部署/验收闭环已执行，或记录未验证原因 | 见 §12 |

另外：
- 有新决策 → 追加 `DECISIONS.md`（含日期/决策/原因/否决方案/**回退方案**/约束）
- 重要发现 → 追加 `.codebuddy/memory/<YYYY-MM-DD>.md`
- 填写 `.codebuddy/harness/session-handoff.md`（**禁止留空占位符**）
- WIP 显式登记：切换任务前必须写回状态与下一步

---

## 8. 决策摘要与回滚（不得推翻，除非走变更流程）

| ID | 决策 | 违反后果 | 回滚方式 |
|---|---|---|---|
| D003 | OpenAI 兼容端点，配置走 `.env` | 供应商锁定 | 改 `.env` 即可，无代码改动 |
| D004 | 单决策者：`main_agent` 唯一 owner | 架构漂移为多 agent 混战 | 恢复 retrieval 层无决策权 |
| D005 | 规则式指标，不用 LLM judge | 指标不稳定 | 保持 judge 禁用 |
| D008 | 五层金字塔 + replay；**硬安全永不交给 LLM** | 安全失控 | 旧 shim 保留，可回退 |
| D009 | `retrieval_agent` → `retrieval_grader`（别名保留） | 命名误导 | 别名兼容，调用方无需改 |
| D010 | 澄清决策略：确定性层只管"可验证事实缺失" | 双重决策摇摆 | `_maybe_clarify` shim 可加回分支 |
| 事实 | **judge 两次校准失败已禁用** | 指标幻觉 | 重启须满足 H1-T08 先决条件 |

**新增决策流程**：写入 `DECISIONS.md`（D0XX 递增），必须包含「回退/可逆方案」，并在 `PROGRESS.md` 登记。

---

## 9. 陷阱清单（高频摘要）

> **完整陷阱库（唯一真相源）**：[`documents/05-reference/tech-traps.md`](../05-reference/tech-traps.md) —— 24 条，含触发条件 / 错误做法 / 根因 / 正确做法 / 检测方法。以下仅列**执行时最易踩的 6 条**。

| 场景 | 陷阱 | 规避 |
|---|---|---|
| bench | 并发打爆端点（36 并发 → 15000+ 502） | 单模型串行，knot ≤18 / sub2api ≤8，**禁止双模型并行打同一端点** |
| bench | 内置 `hash()` 致 resume 失效 | 用 `hashlib.md5(text[:80])`；resume 只跳过 ok 行 |
| bench | `r["x"]` 直接索引致整批崩溃 | 一律 `r.get(...)`；`--timeout` 宁大勿小（90s） |
| 代码 | 加关键词修 eval → 回到"规则堆" | 样本驱动，不加决策分支 |
| 代码 | 经验/词典直接裁决 route（违反 D008） | 只作 advisory hint 注入 LLM |
| PowerShell | `git log \| cat` 报绑定错误 | 用 `git --no-pager log --oneline -20` |

> 其余（BOM、索引未重建、429 重试、主观标签误用 accuracy、judge 未校准即启用、中文路径编码误报等）见完整库对应分类。

---

## 10. 常见故障诊断

| 现象 | 排查 | 处理 |
|---|---|---|
| `pytest` 大量失败 | 先确认索引是否存在 `data/index/` | 跑 `build_index` |
| offline 指标突然下降 | 先跑 `replay_runner replay` 判断是否 LLM 波动 | 查 `src/evals/error_analysis.py` 输出 |
| LLM 401/429/503 | `src/api` 已处理 HTTPError；检查 `.env` 与端点配额 | 切换到 `LLM_ALT_*` 备用端点（改 `.env` 三个值即可） |
| 检索结果全不相关 | 索引与 `kb_docs` 是否同步 | 重建索引并回归 |
| ticket_bench 大量 502 | 并发过高 | 降 workers，串行重跑（`--resume`） |
| 服务限流异常 | 多实例场景进程内限流不一致 | H3-T01（Redis）未完成时，先单实例部署 |

---

## 11. 关键路径速查

| 用途 | 路径 |
|---|---|
| 主决策管线 | `src/agents/main_agent.py`（L1-L5 编排） |
| 路由函数 | `src/agents/route_fn.py`（`decide_route` / `detect_clarify_signals`） |
| 硬安全闸 | `src/agents/guardrails.py`（`evaluate_guardrails` / `looks_like_injection_attack`） |
| 决策契约 | `src/agents/contracts.py`（`RouteDecision` / `AgentContract` / `ToolPlan`） |
| 轨迹与回放 | `src/agents/trace.py`、`src/evals/replay_store.py`、`replay_runner.py` |
| 检索 | `src/rag/{build_index,chunking,retrieve,hybrid}.py` |
| 工具 | `src/tools/{kb_search,ticket_tools,escalation_tools}.py` |
| 服务 | `src/api/{app,auth,ratelimit}.py` |
| 评测 | `src/evals/{run_evals,metrics,error_analysis,external_bench}.py`、`ticket_bench/` |
| 数据 | `data/{kb_docs,tickets.json,eval_set.csv,index,replay,audit,experience}` |
| 验收清单 | `manual_review_checklist.md` |

---

## 12. 部署与验收闭环

```powershell
# 1. 本地服务冒烟
.venv\Scripts\python.exe -m uvicorn src.api.app:app --port 8000
curl http://127.0.0.1:8000/healthz

# 2. Streamlit UI 冒烟（人工验收清单）
streamlit run app.py
# 按 manual_review_checklist.md 逐项勾选

# 3. 完整验收（人工 12 项）
#    按 manual_review_checklist.md 逐项勾选（历史记录 12/12，见 commit 8cb23c4）
```

> ⚠️ **已知缺口**：历史提交 `7590801` 曾引入统一 CLI（`src.cli`，含 `acceptance` / API smoke 子命令），但**当前代码库中已无 `src/cli.py`**（search 确认 0 命中）。因此 12 项验收目前只能人工执行。
> → 恢复/替代该 CLI 已并入 **H3-T02**（`scripts/smoke_deploy.py`）范围：把 12 项验收脚本化，使部署冒烟可自动执行。在此之前，验收一律以 `manual_review_checklist.md` 为准。

> 规则：凡只标本地通过、未走部署验证的任务，状态不得写 ✅，须显式记录「未验证原因 + 预计验证时间」。

---

## 13. 变更记录

| 日期 | 变更 | 原因 |
|---|---|---|
| 2026-09-08 | 初版：配套 ROADMAP 的执行手册（上班/执行/门禁/下班 SOP + 陷阱 + 诊断） | 用户要求后续 agent 可按手册直接执行 |
