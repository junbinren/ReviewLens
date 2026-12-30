# Reference decision · Field recorder

All readings and choices are fictional. The first site should choose **Iris**. The second should choose **Loom**.

The memory peak is 8 + max(setup, input + output) KiB. Section 2 therefore gives 48, 48 and 50 KiB. All intervals qualify, including Reed at equality. Reed pays its refresh only in the long session.

| Mode | Energy for 3 / 12 bursts (mJ) | Worst regret at 48 KiB | Worst regret at 50 KiB |
| --- | --- | ---: | ---: |
| Iris | 30 / 102 | 3 | 24 |
| Reed | 42 / 99 | 12 | 21 |
| Loom | 51 / 78 | Ineligible | 21 |

At 48 KiB the best eligible energies by count are 30 and 99. Reed wins on the long trace alone, but the decision must precede the burst count. Its worst regret is four times that of Iris. The sales note gives the wrong prescription.

At 50 KiB the eligible minima change to 30 and 78. Reed and Loom tie at 21 mJ of worst regret. Section 3 breaks the tie by interval, so Loom wins at 4 ms against 6 ms.

**中文核对要点**

同时存活的两块缓存要相加，互斥阶段要取最大值。两个站点分别重算每种长度下可行方案的最低能耗。48 KiB 时选 Iris，50 KiB 时 Reed 与 Loom 的最大后悔值均为 21 mJ，按间隔选 Loom。不能使用事后得知的会话长度为现场策略切换模式。
