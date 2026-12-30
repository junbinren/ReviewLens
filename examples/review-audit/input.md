# 路由后时序是否得到验证

**虚构练习。** 以下短文、数据和待核评语专为本例编写。All content in this exercise is synthetic.

## 稿件摘录

**第 2 节。** 在两个教学电路上比较相邻单元交换策略和固定顺序策略。两种策略使用相同工艺库、时钟约束和每个电路 45 秒的搜索预算。本文声称两个电路在布线后的最差时序裕量都得到改善。

**表 1。** 布局阶段的最差时序裕量，单位为 ps。数值越大越好。

| 电路 | 固定顺序 | 相邻交换 |
| --- | ---: | ---: |
| 甲 | −90 | −42 |
| 乙 | −70 | −45 |

**附录 A，表 A1。** 电路甲在布线后的最差时序裕量分别为 −64 ps 和 −51 ps。电路乙的布线结果未列出。两种方法的布线阶段均使用同一设置。论文未声称任一电路已满足时钟约束。

正文提到另附一份搜索日志。本练习未提供该日志。

## 待核评语

1. 作者完全没有报告布线后的结果，因此两个电路的布线后改善都没有证据。
2. 新方法的搜索预算是基线的两倍，比较不公平。
3. 对电路甲而言，裕量虽然提高，仍然小于零。
4. 搜索日志证明新方法提前停止过三次。

## English brief

The paper claims improved post-route slack on both circuits. Both searches have a 45 s budget per circuit. Table 1 is pre-route. Appendix A reports post-route slack for A only, moving from −64 to −51 ps. The paper makes no timing-closure claim. A separate search log is unavailable. Audit four statements about missing post-route data, a doubled search budget, remaining negative slack and three alleged early stops.
