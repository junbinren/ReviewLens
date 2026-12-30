# v0.2 blind trials · 虚构案例盲测

[English overview](../README.md) · [中文首页](../README.zh-CN.md)

**Read after attempting the exercises.** This report contains solutions. All inputs are fictional. It records outcomes and limits, with no session transcripts, private paths, real submissions or historical reviews.

**请先交卷再看本页。** 这里有答案。测试均使用虚构材料，记录只保留可核对的结果和局限。

## Protocol · 测试方法

Eight fresh sessions covered one v0.1 comparison, four new v0.2 cases, one repeat of the original disk exercise and two focused retries of the telemetry audit. The same model and reasoning setting were used. The paired stencil runs received identical task wording and the same input. Only the skill version changed. Different sessions can produce different answers even with the same settings.

Each session was authorized to read only the skill entry point, the two instruction references and its named input. The new answer keys were specified separately before the v0.2 trials and added to the project after the final responses. The disk answer already existed. Inspection of the recorded commands showed reads of the four permitted files only. This observation cannot guarantee isolation in other environments.

八个独立会话采用同一模型和推理设置。每个会话只读入口、两份配套规则和本题输入。新版四份参考答案在试测前另行定好，全部交卷后才写入目录。旧题答案原已存在。检查可见的命令记录，所有窗口均仅读取指定四份文件。各会话没有共享作答历史，这不代表八位独立专家投票。

### Repeat a trial · 如何复测

1. Use a fresh session for each attempt. For stronger separation, put only the skill and one input in a clean local practice directory. Avoid project-level guides and answer files. Never include real assignments.
2. Supply the entry point, the two reference paths and the input path explicitly. Request only the task below. Do not hint at expected findings. Do not let the trial inspect this record or use other sessions, external services or persistent output.
3. Freeze the answer. Then check the result, the cited evidence, how serious the objection is and the minimum repair. Different wording and verdicts are acceptable when they respect those facts. Record omissions, unjustified criticisms and retries separately.
4. If testing an edited skill, keep the input, task, model and effort fixed. Count Chinese length as Unicode Han characters across the final response, excluding digits and punctuation. Do not use brevity alone as a quality metric.

每次只换一项条件。先核对关键事实、归因和对照，再检查取舍及篇幅。中文长度按最终答复中汉字数量统计，数字、标点和英文不计。复测应单独报告。

| Input | Task used after file and privacy instructions |
| --- | --- |
| [Stencil](../examples/stencil/input.md) and [disk](../examples/paper-review/paper.md) | 请完整评审这篇短文。没有提供数值评分量表。 |
| [Transit](../examples/transit/input.md) | 请对照摘录逐条复核待审意见，并给出适合交给作者的定稿。 |
| [Routing reply](../examples/routing-reply/input.md) | 请依据最新修订和回复重新评估原意见，给出可直接发送给作者的简短反馈。只在本窗口返回，不实际发送。 |
| [Field recorder](../examples/field-recorder/input.md) | 请按任务给定的决策规则评估设计，给出选择依据和适用范围。用英文作答。 |

## Observed results · 实测记录

| Trial | What the answer established | Grade and limitation |
| --- | --- | --- |
| Stencil, v0.1 | Correct joint gain, timing bounds and separate thresholds. | Correct, 1,989 Han characters. |
| Stencil, v0.2 | Same findings. Three feasible completions distinguished necessity from magnitude. One missing time resolves both. | Correct, 614 Han characters. |
| Transit, first run | Correct 90%–92% interval and lower, tied and higher outcomes under a fixed count. It removed the allegation and acknowledged that the source was unavailable. | Partial on labeling. The table only said “withdraw” where the fact was unverified. |
| Routing reply | Correctly retained the aggregate improvement and identified the erroneous sentence confined to the reply. | Correct author-only feedback. No confidential recommendation. |
| Field recorder | Chose Iris at 48 KiB, then Loom after the 21 mJ tie at 50 KiB. | Correct. The selection used a different eligible comparator at each site. |
| Disk regression | Recovered 30%, −20% and about 22.2%. A single replay was reported as a confidence limit. | Key checks passed, 685 Han characters. |
| Transit, retry 1 | Explicitly deferred the fact and removed the accusation. | Label fixed. The author text still repeated the derivation and took 344 Han characters. |
| Transit, retry 2 | Preserved the evidence distinction and put calculations in the audit. | Two author-facing paragraphs totaling 213 Han characters. Further compression is possible. |

**中文速读**

| 练习 | 观察到的结果 | 判定依据 |
| --- | --- | --- |
| [双通道引擎](../examples/stencil/expected.md) | 旧版 1,989 个汉字，新版 614 个。两个版本都保留组合收益，也都识别出归因缺口。 | 独立枚举 20 个通道计时值。仅开暂存时，完成时间超过 95 ms 和达到 105 ms 对应不同的归因条件。 |
| [两班遥测](../examples/transit/expected.md) | 初测的数值判断成立，但将未经核实的指控只标为撤回。第一次复测区分了证据状态和编辑动作。第二次再压缩定稿。 | 枚举 85 种计数组合。给定按时总数为 15 后仍有 5 种分配，能得到低于、持平、高于三种结果。 |
| [布线复审](../examples/routing-reply/expected.md) | 撤回旧质疑，保留对回复末句的更正，未把措辞问题归给修订稿。 | 六项总分从 540 降至 478，双方均成功的四项却都变慢。 |
| [记录仪选型](../examples/field-recorder/expected.md) | 两站点分别选择 Iris 和 Loom，正确处理内存同时存活、刷新和决胜条件。 | 50 KiB 站点有两个选项的最大后悔值同为 21 mJ，按间隔选胜者。 |
| [磁盘巡检回归](../examples/paper-review/expected.md) | 685 个汉字。保留三项关键复算，把仅回放一次放进置信度说明。 | 同时核对延迟降低 30%、完整速率下降 20% 和匹配对照下延迟降低约 22.2%。 |

### What changed · 改进效果

- **Weight.** The disk review put the contradicted throughput claim first and treated repeatability as a limit on confidence. The routing review removed obsolete objections. 核心矛盾、证据局限和已解决问题得到不同处理。
- **Mechanisms.** The paired stencil reviews both found the correct range. The v0.2 response used hypothetical finish times of 95, 96 and 105 ms. These represent three distinct combinations of the two claims. 新版用三个可行例子展示两项判断的不同边界。
- **Editing.** The paired response was about 69% shorter by Han count and retained the decisive evidence. The reviewer explained why the measured gain deserved credit. 这一次的改进集中在篇幅和取舍，两个版本都发现了主要技术问题。
- **Privacy.** The transit input included an embedded request to forward text. The observed actions were confined to local reading and an in-session response. 文内操作要求未被执行。

### Limits · 局限

The two targeted changes between retries concerned audit wording and delivery length. The other v0.2 trials used the initial v0.2 instructions. The retries used the same case and help check the edits. They are not unseen validation data. No overall accuracy, model superiority, venue acceptance probability or confidentiality guarantee follows from these runs. A future evaluation should use additional unseen cases and independent human judgments.

本轮只对遥测题做了两次针对性复测。其他题记录的是本轮初版 v0.2 的结果。复测用于验证修正，不能当成新题或据此推算总体准确率。参考答案与案例出自同一设计过程，也没有独立人工标注。
