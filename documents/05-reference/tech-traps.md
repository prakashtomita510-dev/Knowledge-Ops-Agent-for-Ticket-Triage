---
doc_id: "reference-001"
title: "技术陷阱库（tech-traps）"
category: "reference"
role: "[Cold]"
status: "published"
date: "2026-09-08"
updated: "2026-09-08"
author: "maxdamema"
tags: ["tech-traps", "pitfalls", "benchmark", "windows", "powershell", "llm", "cold-memory"]
related:
  - "01-planning/EXECUTION-HANDBOOK.md"
  - "03-handoff/benchmark-handoff-2026-08-14.md"
---

# 技术陷阱库（tech-traps）

> **角色**：`[Cold]` 冷记忆 —— 仅在涉及对应技术时按需加载，不与代码同步
> **地位**：本项目**唯一**技术陷阱真相源（原 `.codebuddy/harness/tech-traps.md` 已收敛为指针）
> **来源**：项目实战踩坑记录 | **过期条件**：升级对应依赖版本后重新评估每条
> **使用**：每新增一条陷阱，追加到对应分类末尾。格式：触发条件 + 错误做法 + 为什么错 + 正确做法 + 检测方法

---

## 目录

- [1. LLM 与第三方 provider](#1-llm-与第三方-provider)
- [2. 数据与索引](#2-数据与索引)
- [3. 评测与大规模 bench](#3-评测与大规模-bench)
- [4. 架构与代码](#4-架构与代码)
- [5. 环境与命令（Windows / PowerShell）](#5-环境与命令windows--powershell)
- [6. 文档治理](#6-文档治理)

---

## 1. LLM 与第三方 provider

### 1.1 第三方提供商结构化输出不稳定

- **触发条件**：使用非官方 OpenAI 端点（本项目为 MiniMax / 备用 sub2api），要求模型输出 JSON
- **错误做法**：直接 `json.loads(model_output)`，失败即报错
- **为什么错**：第三方 chat-completions 端点可能返回 Markdown 包裹、追加解释或部分字段缺失
- **正确做法**：`_coerce_agent_output` 兜底链——AgentAnswer 实例 → dict → 提取 JSON 对象 → 文本 regex fallback；每级失败降级下一级
- **检测方法**：regression 用例中观察 `pass_fail_summary` 中的解析类失败

### 1.2 rate limit（429）处理

- **触发条件**：端点并发/频率超限，报 429 / rate_limit
- **错误做法**：不重试直接让评估中断
- **为什么错**：离线评估批量跑时必然撞限流，整个跑批报废
- **正确做法**：`_run_agent_with_retry`（识别 429 → 指数退避重试 3 次）；评估单样本失败容忍继续
- **检测方法**：eval 输出 `error` 字段含 "429" 字样

### 1.3 硬编码路径 / 密钥陷阱

- **触发条件**：代码中硬编码 `C:\Users\...`、`/Users/...` 绝对路径或 API key
- **错误做法**：`Path("/Users/me/knowledge-ops-agent/data/tickets.json")` 或把 key 写进常量
- **为什么错**：换机器/换环境即挂；密钥进 git 历史后即使删除也泄露
- **正确做法**：相对仓库根路径（`data/tickets.json`）+ `.env` 环境注入
- **检测方法**：review 时搜索 `C:\`、`/home/`、`/Users/` 前缀及 `sk-` 等 key 特征串

---

## 2. 数据与索引

### 2.1 工单 ID 变体归一化

- **触发条件**：用户输入 `tkt-1004`、`TKT1004`、`TKT 1004`、`TKT:1004`、裸数字 `1004`
- **错误做法**：直接字符串比较 `ticket_id == "TKT-1004"`
- **为什么错**：用户形态多样，直接比较必然漏匹配
- **正确做法**：统一走 `normalize_ticket_id`（NFKC 归一化 + 正则提取），所有查询/比对共用
- **检测方法**：regression 用例 ticket_lowercase / ticket_compact / ticket_spaced / ticket_digits_only

### 2.2 数据文件编码（BOM）

- **触发条件**：读取 `data/tickets.json` 等文件
- **错误做法**：`read_text(encoding="utf-8")` 不带 `-sig`
- **为什么错**：Windows 下文件常带 UTF-8 BOM，首字段解析出错（如 ticket_id 前多出 `\ufeff`）
- **正确做法**：`encoding="utf-8-sig"`（`ticket_tools.py` 已采用）
- **检测方法**：工单查询结果首条字段异常时检查 BOM

### 2.3 文档变更后不重建 FAISS 索引

- **触发条件**：修改 `data/kb_docs/*.md` 后直接查询
- **错误做法**：只改文档不跑 `python -m src.rag.build_index`
- **为什么错**：检索读的是静态索引快照，文档改动不生效，grounding 评估失真
- **正确做法**：kb_docs 变更 → 重建索引 → 跑 regression 验证 KB 路径
- **检测方法**：检索结果不包含新文档内容时检查索引时间戳

### 2.4 数据锚点被就地改写

- **触发条件**：为修 eval 而调整 `data/kb_docs/`、`data/tickets.json` 既有条目
- **错误做法**：直接修改既有样例的语义
- **为什么错**：它们是 eval 集与 demo 的锚点，改动会破坏评估基线
- **正确做法**：**只增不改**；确需调整则追加新条目
- **检测方法**：`git diff` 检查既有条目是否被修改

---

## 3. 评测与大规模 bench

### 3.1 并发打爆端点（重演过的事故）

- **触发条件**：多模型/多 worker 并行打同一端点
- **错误做法**：双模型各 18 workers 并行（36 并发）
- **为什么错**：曾导致 15000+ HTTP 502，整轮数据报废（2026-08-13 事故）
- **正确做法**：**单模型串行**；knot ≤18 workers、sub2api ≤8 workers；**禁止双模型并行打同一端点**
- **检测方法**：错误率 >10% 立即降并发

### 3.2 hash 随机化致 resume 失效

- **触发条件**：用内置 `hash()` 生成 sample_id 做断点续跑
- **错误做法**：`sample_id = hash(text)`
- **为什么错**：`PYTHONHASHSEED` 随机化，跨进程 ID 永不匹配，resume 形同失效
- **正确做法**：`hashlib.md5(text[:80])` 稳定 ID；且 resume 只跳过 `ok` 行（失败行重试）
- **检测方法**：resume 后进度未衔接，或样本被重复处理

### 3.3 字段缺失导致整批统计崩溃

- **触发条件**：指标聚合阶段直接索引字段
- **错误做法**：`r["content_len"]`
- **为什么错**：单条缺字段即崩溃，曾导致 Tobi 18537×2 条统计丢失
- **正确做法**：一律 `r.get(...)` 兼容，缺字段按缺省处理并计数

### 3.4 timeout 过小造成假超时

- **触发条件**：后端负载高时响应变慢
- **错误做法**：`--timeout 30`
- **为什么错**：曾出现最新 200 条中 187 条"失败"，实为超时阈值太紧
- **正确做法**：`--timeout` 宁大勿小（90s），配合 `--max-retries 3`

### 3.5 指标刷分诱惑

- **触发条件**：66 条自写样本全指标 100%、检索 20 query recall@1 = 1.00
- **错误做法**：把 100% 当作真实能力对外宣称
- **为什么错**：样本量小且自写，缺乏困难负样本；规则式指标不等于 benchmark
- **正确做法**：扩容样本并分区报告；对外表述必须带 caveat（样本量 + 指标类型）

### 3.6 主观标签用 accuracy 硬评

- **触发条件**：Tobi `priority` / `queue` 这类主观业务判断
- **错误做法**：直接用 accuracy 与多数类基线比较
- **为什么错**：GT 本身噪声大，实测 priority 0.3653、queue 0.2883 **劣于多数类基线**
- **正确做法**：改序数指标（Spearman / 相邻准确率）+ 允许"不可判"弃权；负向结论留档

---

## 4. 架构与代码

### 4.1 加关键词修 eval 失败（回到"规则堆"老路）

- **触发条件**：eval 出现失败样本
- **错误做法**：新增 `*_KEYWORDS` / `*_HINTS` 决策分支或 `if/elif`
- **为什么错**：违反 D008 去规则化方向，系统退化为"规则堆 + LLM 打补丁"
- **正确做法**：样本驱动 —— 加标注样本，不加决策规则（advisory signal 只能进 prompt 上下文）

### 4.2 经验/词典直接裁决 route

- **触发条件**：接入经验库或词典信号后
- **错误做法**：经验匹配成功 → 直接决定 route
- **为什么错**：违反 D008（硬安全之外的决策权归属 LLM + 工具证据）
- **正确做法**：经验只作为 **advisory hint** 注入 LLM，永不作为确定性裁决

### 4.3 重写 `main_agent.py` 大文件

- **触发条件**：需要修改主决策管线
- **错误做法**：整体重写该 41KB 文件
- **为什么错**：风险高、diff 不可审、易丢失兼容 shim
- **正确做法**：`replace_in_file` 定点改；旧函数保留为兼容 shim

### 4.4 LLM-as-judge 未校准即启用

- **触发条件**：想用 judge 替代规则式指标时
- **错误做法**：直接启用并对外报数
- **为什么错**：两次校准一致性仅 66.7% / 50% / 75%（阈值 85%），已于提交 `f203bad` 判定禁用
- **正确做法**：满足先决条件（≥3 judge 模型 × ≥100 样本 × 一致性 ≥85%）才可重启；否则保持禁用并记录负面结论

---

## 5. 环境与命令（Windows / PowerShell）

### 5.1 `git log | cat` 在 PowerShell 失败

- **触发条件**：`git log --oneline | cat`
- **错误做法**：沿用 Unix 管道习惯
- **为什么错**：PowerShell 的 `cat` 不接收管道输入对象，报 `ParameterBindingException`
- **正确做法**：`git --no-pager log --oneline -20`（`--no-pager` 必须放在 `log` 之前）

### 5.2 路径分隔符与解释器路径

- **触发条件**：跨 Windows / Linux 复制命令
- **错误做法**：混用分隔符或解释器路径
- **正确做法**：Windows 用 `\` 与 `.venv\Scripts\python.exe`；Linux 用 `/` 与 `.venv/bin/python`

### 5.3 中文路径的控制台编码误报

- **触发条件**：PowerShell 处理含中文的文件名
- **错误做法**：把 `Test-Path` 返回 False 直接判定为死链/文件缺失
- **为什么错**：控制台编码导致路径字符串显示为乱码（如 `文档治理…` → `鏂囨。娌荤悊…`），判定失真
- **正确做法**：用 `Get-ChildItem -Filter "*关键字*"` 取实际文件名后再 `Test-Path` 复核

### 5.4 大规模 bench 在本地跑

- **触发条件**：需要跑 Tobi 全量 18537
- **错误做法**：本地 Windows 环境直接全量
- **正确做法**：本地只跑 `--limit 200` 冒烟，全量走云端 Linux（knot-proxy / sub2api）

### 5.5 依赖膨胀

- **触发条件**：想加新库
- **错误做法**：直接 `pip install` 并写入 `requirements.txt`
- **为什么错**：当前 7 个主依赖已覆盖全部功能
- **正确做法**：加依赖前先确认必要性

---

## 6. 文档治理

### 6.1 新建文档不补 frontmatter / 不注册索引

- **触发条件**：新建 `documents/**/*.md`
- **错误做法**：只写正文
- **为什么错**：Agent 无法解析 `doc_id`/`role`/`status`；未注册即"幽灵文档"，检索不到
- **正确做法**：补 frontmatter 必填字段 + 同步注册 `documents/README.md`

### 6.2 裸代码块

- **触发条件**：写 ASCII 架构图、目录树
- **错误做法**：```` ``` ```` 不带语言
- **正确做法**：标语言（ASCII 图/目录树用 `text`，命令用 `bash`/`powershell`，代码用 `python`）

### 6.3 绝对路径误判

- **触发条件**：审计"硬编码绝对路径"反模式时
- **错误做法**：把 CLI 命令示例中的 `cd d:\...` 也判为违规
- **正确做法**：反模式针对**文档间链接**；**CLI 命令示例允许绝对路径**（可执性要求）

### 6.4 结论型报告被改写

- **触发条件**：修改 `[Delta]` 类文档（计划/审查/报告/交接）
- **错误做法**：直接改历史结论
- **为什么错**：`[Delta]` 描述"做过什么"，改写会丢失证据链
- **正确做法**：完成后只新增不改；确需修正则新增修订说明或标注 `superseded`

---

<!-- 新陷阱追加到对应分类末尾，模板：

### N.N {陷阱名称}

- **触发条件**：什么情况下会踩坑
- **错误做法**：错误的代码或操作
- **为什么错**：根因分析
- **正确做法**：正确的代码或操作
- **检测方法**：如何通过代码审查或工具检测
-->
