# Reference comparison · Shared constraints

Both designs and all results are fictional.

| Mode | Interval ≤ 4 ms | Working memory ≤ 64 KiB | Meets both |
| --- | --- | --- | --- |
| A compact | No | Yes | No |
| A wide | Yes | No | No |
| B streaming | Yes | Yes | Yes |

**Decision.** Table B demonstrates an eligible mode on the supplied trace, with 0.2 ms and 4 KiB to spare. No row of Table A satisfies both constraints. The two extrema in A's summary belong to different modes. This leaves the possibility of another feasible A configuration open.

**Sensitivity.** With an 80 KiB budget, A wide also qualifies. If the next objective is the shortest observed worst-case interval, A wide then wins at 2.5 ms. A compact uses the least memory but still misses the time target. Applying the same criteria in reverse reading order gives the same answer. A repeated reading supplies no independent vote.

**中文核对要点**

按原约束，只有 B 在同一配置下同时达标。A 的两个最优数字来自不同配置，不能拼接。若内存上限放宽到 80 KiB，且达标后优先考虑更短的间隔，A 的宽模式更合适。这个判断只覆盖给定轨迹和已测配置，不代表某个方案全面领先。
