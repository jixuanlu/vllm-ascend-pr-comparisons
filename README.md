# vllm-ascend-pr-comparisons

vLLM-Ascend Main2Main 升级适配的 PR 两版对比记录。

## 命名约定

每份对比报告一个文件，按**目标 tag 时间**命名（`vllm-main-verified.commit` 中 pin 的 vLLM main 提交对应的北京时间日期 + tag 短 SHA）：

```
main2main对比_YYYYMMDD_<tag短SHA>.md
```

- `YYYYMMDD`：该次适配的实际日期（北京时间，升级区间跨夜时取凌晨日期）
- `<tag短SHA>`：目标 vLLM main 提交短 SHA

## 报告索引

| 文件 | 对比对象 | 目标 tag | 适配日期 | 合入方 | 合入 commit | 审批 owner | 残留缺口 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [main2main对比_20261221_f990bbe3.md](./main2main对比_20261221_f990bbe3.md) | Workflow #27331 vs Codex/zhao-stack #27326 | `f990bbe3` | 2026-12-21 | 未记录 | - | - | - |
| [main2main对比_20261222_628f5ce8.md](./main2main对比_20261222_628f5ce8.md) | zhao-stack #27570 vs workflow #27574（刨除 #27326 基线） | `628f5ce8` | 2026-12-22 凌晨 | 未记录 | - | - | - |
| [main2main对比_20261223_1d225020.md](./main2main对比_20261223_1d225020.md) | zhao-stack #27816 vs workflow #27819 | `1d225020` | 2026-12-23 凌晨 | workflow #27819 | `0e15d9e2e9` | - | - |
| [main2main对比_20261224_c966421b.md](./main2main对比_20261224_c966421b.md) | zhao-stack #28074 vs workflow #28078 | `c966421b` | 2026-12-24 凌晨 | **workflow #28078** | `3ece431082` | weijinqian0, zhangxinyuehfad, zzzzwwjj, Tflowers-0129 | `hit_diverged` 未对齐（已在 main，需 follow-up） |

> 「合入方 / 合入 commit / 审批 owner / 残留缺口」四列自 2026-12-24 起固化；更早的报告暂未回溯填列（可按下方数据字典补采）。

## 对比方法

1. 取相关 PR 的文件清单并集；
2. 以公共升级基线（通常为前一日 main2main PR）为参照，逐文件对比两个产出方的剩余变更；
3. 分类记录：两边一致 / 仅某方改动 / 两边都改但内容不同；
4. 对内容不同的文件给出语义判断与取舍建议；
5. **事后回填**：合入结局、审批矩阵、时间线、残留风险（见下节字段）。

## 报告数据字典

每份报告用 YAML front-matter 记录以下字段，正文再做展开。字段分三层：**事实（可审计）→ 特征（可分析）→ 结论（可沉淀）**。

### A. 口径与元数据（保证可复现）

| 字段 | 含义 | 采集方式 |
| --- | --- | --- |
| `data_captured_at_utc` | 本文数据抓取时刻 | 生成时写入 |
| `base_pin` | 两笔 PR 的共同起点（上一轮已验证的 vLLM commit） | `.github/vllm-main-verified.commit` @ merge-base |
| `target_sha` / `target_merged_at_cst` | 本轮目标 vLLM main commit 及其合入时间（北京时间） | `GET /repos/vllm-project/vllm/commits/{sha}` |
| `workflow_pr` / `human_pr` | 两笔对比对象 | PR 链接 |
| merge-base | PR 的 `base.sha`，用于逐文件 diff | `GET /pulls/{n}` |

### B. 结局（人机竞赛与重复劳动成本）

| 字段 | 含义 | 采集方式 |
| --- | --- | --- |
| `outcome.merged_pr` | 最终合入的是哪一笔 | `GET /pulls/{n}` → `merged` |
| `outcome.merge_commit` / `merged_by` / `merged_at_*` | squash commit、合入人、时间（UTC+北京） | 同上 |
| `outcome.other_pr` | 另一笔的状态（open/dirty/closed/superseded）与原因 | `mergeable_state` + 时间线 |

> 用途：统计"自动化 vs 人工"胜率、同 pin 撞车率、重复劳动的时间成本。

### C. 审批与检视（门禁的真实强度）

| 字段 | 含义 | 采集方式 |
| --- | --- | --- |
| `owners.required_groups` | CODEOWNERS 最小审批集（组数） | `.github/CODEOWNERS` + `codeowner_gate.py` |
| `owners.approvers[]` | 实际 approver × 覆盖文件 × 时间 × 审批时 head | `GET /pulls/{n}/reviews`（含 `commit_id`） |
| `owners.approvers_on_final_head` | 有多少 approve 针对最终 head | 对比 `commit_id` 与最终 head |
| `owners.stale_approvals_retained` | force-push 后仍计数的旧 approve 数 | 同上 |
| review threads（total / unresolved） | 行内 review 线程与未解决数 | GraphQL `reviewThreads` |
| ai-review（run / 轮次 / 结论） | 机器审查的执行证据 | `GET /commits/{sha}/status` + run |

> 用途：衡量"审批覆盖最终实现的真实比例"；发现 `dismiss stale approvals` 是否失效。

### D. 产出特征（指导生成器/规则优化）

| 字段 | 含义 | 采集方式 |
| --- | --- | --- |
| 文件分类计数（same / workflow-only / human-only / both-different） | 两笔的并集与差异结构 | `GET /pulls/{n}/files` |
| 测试层级 | 每个改动的测试是 none / stub-assertion / real-path / e2e | 人工判定（结构化标签） |
| delta 外改动 | 不在本次上游 delta 里的文件与行数 | delta 文件集 vs `git diff --name-only` |
| 返工（churn） | 同一区域"加了又删"的轮数与净行数 | 逐 commit patch 对比 |
| resolve-review / fix 轮次 | 自动重写与修复次数 | PR 评论时间线 |

> 用途：回答"哪类 delta 最容易产出缺口/返工/浅测试"，为 adapter/QA 规则提供依据。

### E. CI 与环境（区分 infra 与 content，度量假绿）

| 字段 | 含义 | 采集方式 |
| --- | --- | --- |
| run id / attempts / 起止 | 每个 context 的执行证据 | `GET /actions/runs/{id}` |
| 失败 suite 列表 | 每轮 attempt 失败的 job 名 | `GET /actions/runs/{id}/jobs?filter=all` |
| 失败签名分类 | infra / content / rebase / unknown | `pr_ci_monitor.classify_log` 口径 |
| 白跑（no-op fix） | fix 轮次中未产生代码改动的次数与时长 | fix run 日志 |
| 人工介入 | 手动 rerun、命令评论、补 approve 次数 | PR 评论 + 时间线 |

> 用途：量化"每轮适配的 CI 浪费"，验证分类器与 marker 策略的改进效果。

### F. 观测盲区与残留风险（避免合入即遗忘）

| 字段 | 含义 | 采集方式 |
| --- | --- | --- |
| e2e 排除面 | 如 `_310p`、Mamba+connector 组合 | `test_policy.json` + 运行日志 |
| 无 UT 分支 | 新增但未被 UT 覆盖的分支 | 覆盖报告 / 人工核对 |
| patch 副本漂移 | `vllm_ascend/patch/**` 与上游同名函数体的语义差 | AST 对齐（建议建设） |
| 残留风险条目 | 缺口 / 影响面 / 触发条件 / follow-up / 责任 owner 组 / 验证方式 | 人工登记 |

> 用途：把"CI 绿但语义未验证"的部分显式登记，形成 follow-up 闭环与 owner 归属。

### G. 成本与学习

| 字段 | 含义 | 用途 |
| --- | --- | --- |
| PR 存活时长、e2e 墙钟、fix 白跑时长 | 时间成本 | 评估自动化 ROI |
| 可沉淀 lessons / decisions（谁、为什么没修） | 决策与教训 | 回灌 skill、知识库与 §10 类手册 |

## 维护建议（后续可加的自动化）

1. 用 front-matter 做**跨日聚合**：缺口率、假绿率、白跑率、审批覆盖率、测试层级分布；
2. 把「残留风险」条目单独汇总成一页 `open-risks.md`，按 owner 组分组；
3. 将每份报告的 front-matter 作为 `main2main_flow` 的输入样本，用于校准 adapter-qa / gate 规则。