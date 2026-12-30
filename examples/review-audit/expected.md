# 参考复核意见 · Audit

本例完全虚构。建议修改后再采用这组评语。影响主要结论的是电路乙缺少布线后证据。

| 原意见 | 处理 | 理由 |
| --- | --- | --- |
| 两个电路均无布线后结果 | 收窄 | 表 A1 已给出甲的布线后结果，乙仍只有布局阶段数据。 |
| 搜索预算翻倍 | 撤回 | 第 2 节明确两个方法的预算均为 45 秒。实际消耗时间是另一项指标。 |
| 甲的裕量仍为负 | 保留为事实 | −51 ps 仍为负。稿件只声称改善，不能据此再扣一次分。 |
| 日志证明提前停止三次 | 待核 | 当前材料没有日志，无法确认次数，也无法断言作者从未记录。 |

## 可直接使用的评语

表 A1 中，电路甲布线后的最差时序裕量从 −64 ps 提高到 −51 ps，支持该电路上的改善。电路乙仅报告了布局结果。补充乙在相同设置下的两项布线后数值，或把布线后结论限定在甲，即可解决这个问题。

## English equivalent

Table A1 shows a 13 ps improvement in post-route slack on A. Only placement results are reported for B. The claim covering both circuits would be supported by a matched pair of post-route measurements for B. Alternatively, the paper could restrict its post-route conclusion to A.

**Check for reviewers.** Retain the supported improvement. Reject the doubled-budget allegation. Negative slack does not contradict a claim of improvement. Defer the inaccessible log claim.
