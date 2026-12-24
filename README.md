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

| 文件 | 对比对象 | 目标 tag | 适配日期 |
| --- | --- | --- | --- |
| [main2main对比_20261221_f990bbe3.md](./main2main对比_20261221_f990bbe3.md) | Workflow #27331 vs Codex/zhao-stack #27326 | `f990bbe3` | 2026-12-21 |
| [main2main对比_20261222_628f5ce8.md](./main2main对比_20261222_628f5ce8.md) | zhao-stack #27570 vs workflow #27574（刨除 #27326 基线） | `628f5ce8` | 2026-12-22 凌晨 |
| [main2main对比_20261223_1d225020.md](./main2main对比_20261223_1d225020.md) | zhao-stack #27816 vs workflow #27819 | `1d225020` | 2026-12-23 凌晨 |
| [main2main对比_20261224_c966421b.md](./main2main对比_20261224_c966421b.md) | zhao-stack #28074 vs workflow #28078 | `c966421b` | 2026-12-24 凌晨 |

## 对比方法

1. 取相关 PR 的文件清单并集；
2. 以公共升级基线（通常为前一日 main2main PR）为参照，逐文件对比两个产出方的剩余变更；
3. 分类记录：两边一致 / 仅某方改动 / 两边都改但内容不同；
4. 对内容不同的文件给出语义判断与取舍建议。
