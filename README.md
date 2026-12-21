# Main2Main 两版修复对比 · Workflow #27331 与 Codex #27326

核对日期为 2026-12-21。本文比较两个已推送的 PR 快照。文中的补充建议尚未计入 Codex 版本。

**建议以 #27326 为本次升级基础，补 Qwen4Exp 辅助隐状态和 Host Pinned 配置拒绝。** #27331 在这两处识别到了真实差异，但目前被 mypy 阻塞，且漏改 HiSparse C8 调用。QSA null block 按当前决定暂缓，仅在本文记录差异。两版都尚无当前提交完整 E2E 通过的证据。

## 一、对比口径与验证状态

| 项目 | [Workflow #27331](https://github.com/vllm-project/vllm-ascend/pull/27331/files) | [Codex #27326](https://github.com/vllm-project/vllm-ascend/pull/27326/files) |
| --- | --- | --- |
| 核对提交 | [`749797fe`](https://github.com/vllm-project/vllm-ascend/commit/749797fe415838600a79dc2e3a6796b94bd5bef6)，2 个提交 | [`4956ce40`](https://github.com/vllm-project/vllm-ascend/commit/4956ce40aca916bdde673ba4f84fc7be2e320aa4)，7 个提交 |
| 共同起点和目标 | Ascend `5282d54e`，vLLM `99330f37 → f990bbe3` | 同左。两版均保留 `v0.35.0` |
| 最终改动 | 76 个文件，+1,143 / −496 | 40 个文件，+384 / −94 |
| 生产代码 / 测试 / 其他 | 30 / 44 / 2 | 14 / 25 / 1 |
| 当前提交基础检查 | [pre-commit 失败](https://github.com/vllm-project/vllm-ascend/actions/runs/50713885862/job/156490738812)，三版 Python 均报同一错误 | [ci-basic 通过](https://github.com/vllm-project/vllm-ascend/actions/runs/50709408052) |
| 当前提交双版本验证 | [10:28 门禁快照](https://github.com/vllm-project/vllm-ascend/pull/27331#issuecomment-7893120239) 显示未运行 | [main CPU UT](https://github.com/vllm-project/vllm-ascend/actions/runs/50709941947/job/156478561673) 和 [0.35.0 CPU UT](https://github.com/vllm-project/vllm-ascend/actions/runs/50709941947/job/156478561667) 均通过。[E2E](https://github.com/vllm-project/vllm-ascend/actions/runs/50709941947) 仍有任务运行中 |

通过 GitHub 比较两边的实际合并基点，确认均为 [`5282d54e`](https://github.com/vllm-project/vllm-ascend/commit/5282d54e83addee04e32e88a9b9d6709b18f9804)。Workflow 页面显示的目标分支 [`9b06263b` 只多一项文档变更](https://github.com/vllm-project/vllm-ascend/compare/5282d54e83addee04e32e88a9b9d6709b18f9804...9b06263befde79a355133a7ec800c2e9c26bd3ba)。完整上游区间见 [vLLM 比较页](https://github.com/vllm-project/vllm/compare/99330f377dc502ffdfeec5a9912aa884f61cf871...f990bbe307ffeeecf9cdcde976cbbed038ed6cf1)。

两边共涉及 82 个不同路径，34 个共同修改，42 个仅 Workflow 修改，6 个仅 Codex 修改。34 个共同路径里有 4 个补丁文本完全相同。其余差异包括注释、导入和测试写法，不能直接按文件数量判断适配质量。文末附逐文件统计。

## 二、决定选型的关键差异

### 1. PCP 元数据改造直接阻塞 Workflow

- **Workflow** 在 [AscendCommonAttentionMetadata](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/vllm_ascend/attention/utils.py#L476-L521) 的同一类中，按版本在第 483 行定义 `pcp_partitioned` 字段，在第 499 行定义同名属性。运行时分支互斥，mypy 仍会检查两种定义。
- **实证** 见 [pre-commit 日志](https://github.com/vllm-project/vllm-ascend/actions/runs/50713885862/job/156490738812)。Python 3.10、3.11、3.12 均报 `Name "pcp_partitioned" already defined on line 483 [no-redef]`，错误位置为 `attention/utils.py:499`。这是已确认的静态检查失败，不能据此断言 Python 启动必然失败。
- **Codex** 沿用[共同基线的属性与 setter](https://github.com/vllm-project/vllm-ascend/blob/5282d54e83addee04e32e88a9b9d6709b18f9804/vllm_ascend/attention/utils.py#L476-L518)，当前基础检查已过。建议保留已有实现，若要改 PCP 语义，先覆盖真实 batch、dummy batch、`replace` 和 `unpadded` 的标志传递。

### 2. HiSparse C8 只迁移了部分调用，存在运行时错误

上游 [#71629](https://github.com/vllm-project/vllm/pull/71629) 将每轮状态拆到不同微批。两版都迁移了 PCP 和 host mirror 的部分字段。区别发生在 Ascend 自定义的 C8 overlap 路径。

| 调用步骤 | Workflow 当前行为 | Codex 当前行为 |
| --- | --- | --- |
| decode 决定是否启用 overlap | [仍读 cache.prefetch_decode_group](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/vllm_ascend/hisparse/ascend_hisparse_cache_handle.py#L64-L87) | [main 从 cache.forward 读取](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/vllm_ascend/hisparse/ascend_hisparse_cache_handle.py#L82-L89) |
| leader 计算行范围和请求索引 | [仍调用 _step_rows(rows)](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/vllm_ascend/hisparse/ascend_hisparse_cache_handle.py#L110-L145)，表按整轮使用 | [传入 token_offset，按 request_offset 切表](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/vllm_ascend/hisparse/ascend_hisparse_cache_handle.py#L113-L153) |
| follower 记录、消费事件 | [直接写布尔值](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/vllm_ascend/hisparse/ascend_hisparse_cache_handle.py#L152-L164)，[读取时判断整个容器](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/vllm_ascend/attention/sfa_hisparse.py#L820-L833) | [调用 _mark_staged](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/vllm_ascend/hisparse/ascend_hisparse_cache_handle.py#L168-L182)，[按当前微批键检查](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/vllm_ascend/attention/sfa_hisparse.py#L828-L840) |

[目标上游函数签名](https://github.com/vllm-project/vllm/blob/f990bbe307ffeeecf9cdcde976cbbed038ed6cf1/vllm/v1/hisparse/runtime.py#L928-L937) 要求 `_step_rows(self, num_tokens, token_offset)`，即使偏移为 0 也必须传参。Workflow 如执行到旧调用会缺参。[上游事件状态](https://github.com/vllm-project/vllm/blob/f990bbe307ffeeecf9cdcde976cbbed038ed6cf1/vllm/v1/hisparse/runtime.py#L1075-L1086) 按微批键存取。举例说，`{0: False}` 这个字典整体为真，直接判断字典可能放过尚未就绪的 follower。此风险限定在对应 C8 路径，未实机复现。

**取舍** 保留 Codex 修复及[连续两轮、多 follower 回归](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/tests/ut/distributed/kv_transfer/test_hisparse_foundation_cpu.py#L1155-L1249)。验证时还要覆盖非零 token 和 request 偏移、当前微批未就绪、另一微批已就绪的组合。只验证 `dummy_batch` 和 `num_actual_tokens` 无法覆盖这条链。

### 3. Xlite 修复了同一处签名变化，但清理时机不同

上游 [#70083](https://github.com/vllm-project/vllm/pull/70083) 在 [Qwen3-VL 下一批准备输入时](https://github.com/vllm-project/vllm/blob/f990bbe307ffeeecf9cdcde976cbbed038ed6cf1/vllm/model_executor/models/qwen3_vl.py#L2691-L2703) 清除上一批 DeepStack 暂存。两版都避免了 main 继续传 token 数导致的参数异常。

- [Workflow](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/vllm_ascend/xlite/xlite.py#L2003-L2013) 在 main 的 forward 后仍额外调用一次无参清理。该操作偏离上游清理时机，现有证据不足以认定必然造成精度下降。
- [Codex](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/vllm_ascend/xlite/xlite.py#L2001-L2014) 只在 0.35.0 的 forward 后清理，main 交给上游，另有[双版本测试](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/tests/ut/xlite/test_xlite.py)检查缓冲区内容。建议采用这一版。

### 4. Workflow 识别更完整的两项

| 问题 | Workflow | Codex 当前快照 | 最小处理 |
| --- | --- | --- | --- |
| [Qwen4Exp 辅助隐状态](https://github.com/vllm-project/vllm/pull/72364) | [main 使用上游 forward](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/vllm_ascend/models/qwen4_exp/model.py#L248-L270)，[校验包装器在 main 直通](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/vllm_ascend/patch/platform/patch_speculative_config.py#L250-L268) | [采集层非空就走旧循环](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/vllm_ascend/models/qwen4_exp/model.py#L251-L269)，本地只求均值，漏掉 `hc_mix`、层 0 和注入顺序 | 参考 Workflow。旧循环只留给 0.35.0，旧补丁可只在该版本安装。核实 draft 的 `aux_hidden_state`，缺字段时可能在构造阶段先报错 |
| [KV Cache Host Pinned](https://github.com/vllm-project/vllm/pull/60843) | [Worker 调用上游支持性校验](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/vllm_ascend/worker/worker.py#L1496-L1510) | [普通 NPU 初始化固定传入 allocate=None](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/vllm_ascend/patch/worker/patch_model_runner.py#L212-L223)，显式开启可能被静默忽略 | 建议在 Ascend 公共配置入口仅对 main 且显式开启时报错，普通 NPU 和 310P 都验证，默认关闭不受影响 |

两个方向值得保留。Workflow 的测试增量里没有直接比较 `hc_mix` 与 `hc_mean` 的结果，Host Pinned 相关测试增量主要补了 `False`。移植时要补真正触发差异的用例。

### 5. QSA null block 暂缓

Workflow 在 [qsa.py](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/vllm_ascend/ops/triton/qwen4_exp/qsa.py) 和 [qsa_compressed_cache.py](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/vllm_ascend/ops/triton/qwen4_exp/qsa_compressed_cache.py) 三处用编译期参数区分版本，main 排除 block 0，符合[上游 #75342](https://github.com/vllm-project/vllm/pull/75342)。Codex 保留 `>= 0`。本次不改，仍需知悉读取共享 null block 的风险，未验证 Ascend 上一定出现越界或精度问题。

## 三、其他改动如何取舍

| 模块 | 实际差异与建议 |
| --- | --- |
| Scheduler、主机共享映射、采样函数迁移 | 两版都补了三处同步加载块记录，适配共享映射的释放责任，按版本切换采样模块。主要方向一致，沿用 Codex，避免叠加重复改动 |
| draft early exit 和 LM-head TP | [基线已先后调用两个验证器](https://github.com/vllm-project/vllm-ascend/blob/5282d54e83addee04e32e88a9b9d6709b18f9804/vllm_ascend/platform.py#L898-L907)，已有专门拒绝逻辑。[Workflow 又在 adaptive 验证器重复拒绝](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/vllm_ascend/platform.py#L2768-L2794)。[Codex 省略默认参数](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/vllm_ascend/worker/v2/model_runner.py#L1404-L1418)，测试按真实签名补齐缺省值，保留显式差异比较 |
| HCCL 权重同步 | [共同基线已经使用暂停钩子](https://github.com/vllm-project/vllm-ascend/blob/5282d54e83addee04e32e88a9b9d6709b18f9804/vllm_ascend/distributed/weight_transfer/hccl_engine.py#L242-L276)。Workflow 还调整线程池和上下文退出顺序。需要单独论证生命周期收益，不应归为本次首次新增暂停能力 |
| PCP Indexer | [Workflow 新分支](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/vllm_ascend/attention/indexer.py#L855-L916) 位于旧的提前返回之后。[新增用例](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/tests/ut/attention/test_indexer.py#L443-L518) 使用 4 个本地行、4 个 slot、2 个复制 token，已被第 859 行旧分支处理。新分支真正多处理的是复制数为 0 的本地映射，会切出空结果。先确认此输入是否可达、应写几行，再决定是否移植 |
| KV offload | [Workflow 将 main 全部转到本地布局转换](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/vllm_ascend/distributed/kv_transfer/kv_pool/kv_offload/native/offloading_connector.py#L180-L205)，Codex 对无需转换的布局仍沿用上游。需分别验证普通布局、拆分布局和共享层的内存视图，现有差异不足以认定哪边在所有场景正确 |
| Worker 清理与其他小改动 | Workflow 额外处理 staging 线程池关闭等路径。逐项核对 Ascend 是否真实创建对应资源，按证据独立取舍。不能将 Workflow 独有的 42 个文件一概视为多余 |

## 四、Workflow 适配流程的主要问题

1. **合并冲突处理完后，缺少对新基线的再次核查。** [机器人记录](https://github.com/vllm-project/vllm-ascend/pull/27331#issuecomment-7899132455) 列出 18 个冲突文件，已将重放后的提交更新为后续继承基线。最终补丁既出现重复校验，也漏掉了基线中已存在的 C8 调用。建议在重放后基于最终差异重新检查上游变更的所有下游调用者，再区分已适配、需补齐和应撤掉的改动。
2. **类型检查处理范围过宽。** 按当前 diff 新增行统计，Workflow 在 31 个文件加入 380 行含 `type: ignore` 的代码，其中测试 357 行、生产代码 23 行。另有 5 个测试文件新增文件级错误类别禁用，[mypy.ini](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/mypy.ini#L71-L80) 对 NumPy 设置跳过跟随导入。Codex 没有新增上述行。数量不等于真实缺陷数，但会扩大检查盲区，且当前重复定义依然失败。建议先在同一依赖环境复现，再只处理升级新增的类型问题。
3. **测试没有命中新分支。** Indexer 用例会被原分支提前返回，HiSparse 的 PCP 状态测试也覆盖不到 C8 事件消费。每个行为修复至少要有一条旧版失败、修复后通过的用例，断言返回值、偏移或状态变化。
4. **报告与当前提交、真实测试版本不一致。** [Workflow PR 正文](https://github.com/vllm-project/vllm-ascend/pull/27331) 的目标为 `f990bbe3`，页尾却写 `99330f37`，并列出 28 个 Gate 用例通过。首行还将 Xlite 变更放在 `npu.py` 名下并混入原始报告字段。当前门禁未记录同一提交的双版本通过。无法仅凭正文认定 28 个用例实际跑错版本，也不能把它们当成当前提交验收结果。建议自动从最终 diff 和实际安装日志生成文件、提交及结果映射，重放后旧结果单独标注。

**验证边界** 本文核对了 GitHub 两个 PR 的逐文件补丁、共同基线、相关上游源码、当前提交门禁及 Workflow 失败日志。未重新运行两套完整 UT 或 NPU 测试。CI 状态为查询时快照。

## 附录 · 82 个路径逐文件对照

数值为 GitHub 补丁中的新增行 / 删除行，点击可打开对应提交的文件。横线表示该 PR 未改这个路径。补丁相同按 GitHub 返回的文本逐字比较。

| 路径 | Workflow | Codex | 对比 |
| --- | ---: | ---: | --- |
| `.github/vllm-main-verified.commit` | [+1 / −1](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/.github/vllm-main-verified.commit) | [+1 / −1](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/.github/vllm-main-verified.commit) | 补丁相同 |
| `mypy.ini` | [+6 / −0](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/mypy.ini) | — | 仅 Workflow |
| `tests/e2e/nightly/single_node/ops/singlecard_ops/triton/test_sampling_mask.py` | [+6 / −1](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/tests/e2e/nightly/single_node/ops/singlecard_ops/triton/test_sampling_mask.py) | [+8 / −1](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/tests/e2e/nightly/single_node/ops/singlecard_ops/triton/test_sampling_mask.py) | 补丁不同 |
| `tests/ut/attention/test_attention_v1.py` | [+62 / −17](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/tests/ut/attention/test_attention_v1.py) | — | 仅 Workflow |
| `tests/ut/attention/test_dsa_metadata_builders.py` | [+7 / −5](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/tests/ut/attention/test_dsa_metadata_builders.py) | — | 仅 Workflow |
| `tests/ut/attention/test_dsa_v1.py` | [+98 / −64](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/tests/ut/attention/test_dsa_v1.py) | — | 仅 Workflow |
| `tests/ut/attention/test_dsa_v41_cp.py` | [+26 / −13](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/tests/ut/attention/test_dsa_v41_cp.py) | — | 仅 Workflow |
| `tests/ut/attention/test_dsa_v41_flashmla.py` | [+8 / −2](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/tests/ut/attention/test_dsa_v41_flashmla.py) | [+6 / −1](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/tests/ut/attention/test_dsa_v41_flashmla.py) | 补丁不同 |
| `tests/ut/attention/test_glm_cache_views.py` | [+22 / −10](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/tests/ut/attention/test_glm_cache_views.py) | — | 仅 Workflow |
| `tests/ut/attention/test_indexer.py` | [+87 / −29](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/tests/ut/attention/test_indexer.py) | — | 仅 Workflow |
| `tests/ut/attention/test_mla_cp.py` | [+11 / −4](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/tests/ut/attention/test_mla_cp.py) | [+10 / −4](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/tests/ut/attention/test_mla_cp.py) | 补丁不同 |
| `tests/ut/attention/test_mla_pcp_dcp.py` | [+7 / −1](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/tests/ut/attention/test_mla_pcp_dcp.py) | [+6 / −1](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/tests/ut/attention/test_mla_pcp_dcp.py) | 补丁不同 |
| `tests/ut/attention/test_mla_v1.py` | [+1 / −0](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/tests/ut/attention/test_mla_v1.py) | — | 仅 Workflow |
| `tests/ut/attention/test_replay_visibility_sharing.py` | [+3 / −3](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/tests/ut/attention/test_replay_visibility_sharing.py) | — | 仅 Workflow |
| `tests/ut/attention/test_sfa_cp.py` | [+65 / −47](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/tests/ut/attention/test_sfa_cp.py) | — | 仅 Workflow |
| `tests/ut/core/test_circular_buffer.py` | [+4 / −3](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/tests/ut/core/test_circular_buffer.py) | [+3 / −3](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/tests/ut/core/test_circular_buffer.py) | 补丁不同 |
| `tests/ut/core/test_decoder_append_prefill_scheduler.py` | [+1 / −1](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/tests/ut/core/test_decoder_append_prefill_scheduler.py) | — | 仅 Workflow |
| `tests/ut/core/test_kv_cache_interface.py` | [+1 / −1](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/tests/ut/core/test_kv_cache_interface.py) | [+1 / −1](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/tests/ut/core/test_kv_cache_interface.py) | 补丁不同 |
| `tests/ut/core/test_recompute_scheduler_short_request_first.py` | [+3 / −0](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/tests/ut/core/test_recompute_scheduler_short_request_first.py) | — | 仅 Workflow |
| `tests/ut/core/test_scheduler_encoder_inputs.py` | [+3 / −0](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/tests/ut/core/test_scheduler_encoder_inputs.py) | [+30 / −3](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/tests/ut/core/test_scheduler_encoder_inputs.py) | 补丁不同 |
| `tests/ut/distributed/ascend_store/test_pool_scheduler.py` | [+44 / −34](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/tests/ut/distributed/ascend_store/test_pool_scheduler.py) | — | 仅 Workflow |
| `tests/ut/distributed/ec_transfer/test_worker_mock.py` | [+16 / −1](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/tests/ut/distributed/ec_transfer/test_worker_mock.py) | [+8 / −5](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/tests/ut/distributed/ec_transfer/test_worker_mock.py) | 补丁不同 |
| `tests/ut/distributed/kv_transfer/kv_p2p/sfa_pd_rd2h/test_dspark_resident_kv.py` | [+7 / −1](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/tests/ut/distributed/kv_transfer/kv_p2p/sfa_pd_rd2h/test_dspark_resident_kv.py) | — | 仅 Workflow |
| `tests/ut/distributed/kv_transfer/kv_pool/kv_offload/native/test_npu_offload_spec.py` | [+85 / −4](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/tests/ut/distributed/kv_transfer/kv_pool/kv_offload/native/test_npu_offload_spec.py) | [+5 / −0](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/tests/ut/distributed/kv_transfer/kv_pool/kv_offload/native/test_npu_offload_spec.py) | 补丁不同 |
| `tests/ut/distributed/kv_transfer/kv_pool/kv_offload/native/test_shared_mmap_pinning.py` | [+25 / −4](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/tests/ut/distributed/kv_transfer/kv_pool/kv_offload/native/test_shared_mmap_pinning.py) | [+35 / −5](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/tests/ut/distributed/kv_transfer/kv_pool/kv_offload/native/test_shared_mmap_pinning.py) | 补丁不同 |
| `tests/ut/distributed/kv_transfer/test_hisparse_pcp_cpu.py` | [+31 / −11](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/tests/ut/distributed/kv_transfer/test_hisparse_pcp_cpu.py) | [+23 / −11](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/tests/ut/distributed/kv_transfer/test_hisparse_pcp_cpu.py) | 补丁不同 |
| `tests/ut/models/qwen4_exp/test_qsa_dcp.py` | [+4 / −3](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/tests/ut/models/qwen4_exp/test_qsa_dcp.py) | — | 仅 Workflow |
| `tests/ut/models/qwen4_exp/test_qsa_upstream_abi.py` | [+47 / −29](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/tests/ut/models/qwen4_exp/test_qsa_upstream_abi.py) | [+6 / −1](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/tests/ut/models/qwen4_exp/test_qsa_upstream_abi.py) | 补丁不同 |
| `tests/ut/models/test_glm5next_kv_cache.py` | [+5 / −4](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/tests/ut/models/test_glm5next_kv_cache.py) | [+4 / −4](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/tests/ut/models/test_glm5next_kv_cache.py) | 补丁不同 |
| `tests/ut/ops/test_qsa_compressed_cache.py` | [+1 / −0](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/tests/ut/ops/test_qsa_compressed_cache.py) | — | 仅 Workflow |
| `tests/ut/ops/test_triton_kernel_overrides.py` | [+1 / −1](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/tests/ut/ops/test_triton_kernel_overrides.py) | [+1 / −1](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/tests/ut/ops/test_triton_kernel_overrides.py) | 补丁相同 |
| `tests/ut/patch/platform/test_patch_balance_schedule.py` | [+3 / −0](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/tests/ut/patch/platform/test_patch_balance_schedule.py) | — | 仅 Workflow |
| `tests/ut/patch/platform/test_patch_kv_cache_admission.py` | [+2 / −2](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/tests/ut/patch/platform/test_patch_kv_cache_admission.py) | [+2 / −2](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/tests/ut/patch/platform/test_patch_kv_cache_admission.py) | 补丁不同 |
| `tests/ut/patch/platform/test_patch_qwen4_frontend.py` | [+6 / −1](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/tests/ut/patch/platform/test_patch_qwen4_frontend.py) | — | 仅 Workflow |
| `tests/ut/patch/platform/test_prefix_cache_cp_patches.py` | [+4 / −3](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/tests/ut/patch/platform/test_prefix_cache_cp_patches.py) | [+2 / −3](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/tests/ut/patch/platform/test_prefix_cache_cp_patches.py) | 补丁不同 |
| `tests/ut/platform/test_platform.py` | [+26 / −0](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/tests/ut/platform/test_platform.py) | — | 仅 Workflow |
| `tests/ut/spec_decode/test_dflash_model_loading.py` | [+2 / −0](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/tests/ut/spec_decode/test_dflash_model_loading.py) | [+2 / −0](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/tests/ut/spec_decode/test_dflash_model_loading.py) | 补丁相同 |
| `tests/ut/spec_decode/test_dynamic_sd.py` | [+9 / −3](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/tests/ut/spec_decode/test_dynamic_sd.py) | [+9 / −1](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/tests/ut/spec_decode/test_dynamic_sd.py) | 补丁不同 |
| `tests/ut/worker/test_attn_utils_v2.py` | [+35 / −26](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/tests/ut/worker/test_attn_utils_v2.py) | [+11 / −0](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/tests/ut/worker/test_attn_utils_v2.py) | 补丁不同 |
| `tests/ut/worker/test_model_runner_v2_finegrained_tp.py` | [+2 / −0](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/tests/ut/worker/test_model_runner_v2_finegrained_tp.py) | [+6 / −1](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/tests/ut/worker/test_model_runner_v2_finegrained_tp.py) | 补丁不同 |
| `tests/ut/worker/test_model_runner_v2_kv_cache.py` | [+3 / −1](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/tests/ut/worker/test_model_runner_v2_kv_cache.py) | — | 仅 Workflow |
| `tests/ut/worker/test_pcp_manager_v2.py` | [+24 / −15](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/tests/ut/worker/test_pcp_manager_v2.py) | — | 仅 Workflow |
| `tests/ut/worker/test_worker_inheritance.py` | [+3 / −0](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/tests/ut/worker/test_worker_inheritance.py) | — | 仅 Workflow |
| `tests/ut/worker/test_worker_v1.py` | [+56 / −43](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/tests/ut/worker/test_worker_v1.py) | — | 仅 Workflow |
| `tests/ut/worker/test_worker_v2.py` | [+19 / −15](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/tests/ut/worker/test_worker_v2.py) | — | 仅 Workflow |
| `tests/ut/worker/v2/test_speculator.py` | [+5 / −0](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/tests/ut/worker/v2/test_speculator.py) | [+4 / −0](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/tests/ut/worker/v2/test_speculator.py) | 补丁不同 |
| `vllm_ascend/_310p/worker/v2/model_runner.py` | [+6 / −1](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/vllm_ascend/_310p/worker/v2/model_runner.py) | [+5 / −1](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/vllm_ascend/_310p/worker/v2/model_runner.py) | 补丁不同 |
| `vllm_ascend/_310p/worker/v2/rejection_sampler.py` | [+1 / −1](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/vllm_ascend/_310p/worker/v2/rejection_sampler.py) | — | 仅 Workflow |
| `vllm_ascend/attention/indexer.py` | [+7 / −1](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/vllm_ascend/attention/indexer.py) | — | 仅 Workflow |
| `vllm_ascend/attention/sfa_hisparse.py` | [+7 / −2](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/vllm_ascend/attention/sfa_hisparse.py) | [+15 / −4](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/vllm_ascend/attention/sfa_hisparse.py) | 补丁不同 |
| `vllm_ascend/attention/utils.py` | [+35 / −14](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/vllm_ascend/attention/utils.py) | — | 仅 Workflow |
| `vllm_ascend/core/dyntra_lb_scheduler.py` | [+5 / −1](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/vllm_ascend/core/dyntra_lb_scheduler.py) | [+4 / −0](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/vllm_ascend/core/dyntra_lb_scheduler.py) | 补丁不同 |
| `vllm_ascend/core/recompute_scheduler.py` | [+5 / −1](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/vllm_ascend/core/recompute_scheduler.py) | [+4 / −0](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/vllm_ascend/core/recompute_scheduler.py) | 补丁不同 |
| `vllm_ascend/distributed/kv_transfer/kv_pool/kv_offload/native/cpu_npu.py` | [+13 / −1](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/vllm_ascend/distributed/kv_transfer/kv_pool/kv_offload/native/cpu_npu.py) | [+13 / −1](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/vllm_ascend/distributed/kv_transfer/kv_pool/kv_offload/native/cpu_npu.py) | 补丁不同 |
| `vllm_ascend/distributed/kv_transfer/kv_pool/kv_offload/native/npu.py` | [+2 / −0](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/vllm_ascend/distributed/kv_transfer/kv_pool/kv_offload/native/npu.py) | [+4 / −0](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/vllm_ascend/distributed/kv_transfer/kv_pool/kv_offload/native/npu.py) | 补丁不同 |
| `vllm_ascend/distributed/kv_transfer/kv_pool/kv_offload/native/offloading_connector.py` | [+2 / −2](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/vllm_ascend/distributed/kv_transfer/kv_pool/kv_offload/native/offloading_connector.py) | — | 仅 Workflow |
| `vllm_ascend/distributed/weight_transfer/hccl_engine.py` | [+6 / −5](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/vllm_ascend/distributed/weight_transfer/hccl_engine.py) | — | 仅 Workflow |
| `vllm_ascend/distributed/weight_transfer/sparse_hccl_engine.py` | [+6 / −5](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/vllm_ascend/distributed/weight_transfer/sparse_hccl_engine.py) | — | 仅 Workflow |
| `vllm_ascend/hisparse/host_mirror.py` | [+4 / −1](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/vllm_ascend/hisparse/host_mirror.py) | [+2 / −1](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/vllm_ascend/hisparse/host_mirror.py) | 补丁不同 |
| `vllm_ascend/hisparse/host_pool.py` | [+2 / −0](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/vllm_ascend/hisparse/host_pool.py) | — | 仅 Workflow |
| `vllm_ascend/hisparse/pcp.py` | [+30 / −4](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/vllm_ascend/hisparse/pcp.py) | [+22 / −4](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/vllm_ascend/hisparse/pcp.py) | 补丁不同 |
| `vllm_ascend/models/deepseek_v41/decoder_replay_state.py` | [+1 / −0](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/vllm_ascend/models/deepseek_v41/decoder_replay_state.py) | — | 仅 Workflow |
| `vllm_ascend/models/qwen4_exp/model.py` | [+5 / −4](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/vllm_ascend/models/qwen4_exp/model.py) | — | 仅 Workflow |
| `vllm_ascend/ops/triton/qwen4_exp/qsa.py` | [+21 / −6](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/vllm_ascend/ops/triton/qwen4_exp/qsa.py) | — | 仅 Workflow |
| `vllm_ascend/ops/triton/qwen4_exp/qsa_compressed_cache.py` | [+7 / −1](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/vllm_ascend/ops/triton/qwen4_exp/qsa_compressed_cache.py) | — | 仅 Workflow |
| `vllm_ascend/patch/__init__.py` | [+10 / −9](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/vllm_ascend/patch/__init__.py) | — | 仅 Workflow |
| `vllm_ascend/patch/platform/patch_balance_schedule.py` | [+5 / −1](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/vllm_ascend/patch/platform/patch_balance_schedule.py) | [+4 / −0](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/vllm_ascend/patch/platform/patch_balance_schedule.py) | 补丁不同 |
| `vllm_ascend/patch/platform/patch_speculative_config.py` | [+6 / −1](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/vllm_ascend/patch/platform/patch_speculative_config.py) | — | 仅 Workflow |
| `vllm_ascend/platform.py` | [+9 / −1](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/vllm_ascend/platform.py) | — | 仅 Workflow |
| `vllm_ascend/triton_kernel_overrides.py` | [+1 / −1](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/vllm_ascend/triton_kernel_overrides.py) | [+1 / −1](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/vllm_ascend/triton_kernel_overrides.py) | 补丁相同 |
| `vllm_ascend/worker/v2/attn_utils.py` | [+35 / −26](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/vllm_ascend/worker/v2/attn_utils.py) | — | 仅 Workflow |
| `vllm_ascend/worker/v2/model_states/default.py` | [+1 / −0](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/vllm_ascend/worker/v2/model_states/default.py) | — | 仅 Workflow |
| `vllm_ascend/worker/v2/model_states/mamba_hybrid.py` | [+1 / −0](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/vllm_ascend/worker/v2/model_states/mamba_hybrid.py) | — | 仅 Workflow |
| `vllm_ascend/worker/v2/sample/apply_top_k_top_p.py` | [+8 / −3](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/vllm_ascend/worker/v2/sample/apply_top_k_top_p.py) | [+8 / −1](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/vllm_ascend/worker/v2/sample/apply_top_k_top_p.py) | 补丁不同 |
| `vllm_ascend/worker/worker.py` | [+10 / −0](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/vllm_ascend/worker/worker.py) | — | 仅 Workflow |
| `vllm_ascend/xlite/xlite.py` | [+5 / −1](https://github.com/vllm-project/vllm-ascend/blob/749797fe415838600a79dc2e3a6796b94bd5bef6/vllm_ascend/xlite/xlite.py) | [+6 / −2](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/vllm_ascend/xlite/xlite.py) | 补丁不同 |
| `tests/e2e/pull_request/one_card/test_hisparse_attention.py` | — | [+13 / −3](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/tests/e2e/pull_request/one_card/test_hisparse_attention.py) | 仅 Codex |
| `tests/e2e/pull_request/one_card/test_hisparse_integration.py` | — | [+18 / −4](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/tests/e2e/pull_request/one_card/test_hisparse_integration.py) | 仅 Codex |
| `tests/ut/distributed/kv_transfer/test_hisparse_foundation_cpu.py` | — | [+23 / −17](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/tests/ut/distributed/kv_transfer/test_hisparse_foundation_cpu.py) | 仅 Codex |
| `tests/ut/xlite/test_xlite.py` | — | [+38 / −0](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/tests/ut/xlite/test_xlite.py) | 仅 Codex |
| `vllm_ascend/hisparse/ascend_hisparse_cache_handle.py` | — | [+21 / −4](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/vllm_ascend/hisparse/ascend_hisparse_cache_handle.py) | 仅 Codex |
| `vllm_ascend/worker/v2/model_runner.py` | — | [+0 / −2](https://github.com/vllm-project/vllm-ascend/blob/4956ce40aca916bdde673ba4f84fc7be2e320aa4/vllm_ascend/worker/v2/model_runner.py) | 仅 Codex |
