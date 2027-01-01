# How to write a fair review · 评审原则与写法

[English overview](../README.md) · [中文首页](../README.zh-CN.md)

## Judge the question as well as the answer · 判断问题是否值得解决

Use [research value and narrative](../skills/reviewlens/references/narrative.md) to assess what the paper allows someone to do or understand. A rigorous negative result may substantially change a design choice. A large percentage improvement may leave the stated obstacle untouched. Make that connection explicit in the overall assessment, even when the experiments are sound.

“动机不够好”可能指四件事。若现有证据表明即使解决也改变不了目标决策，解释为什么贡献有限，并检查是否另有知识价值。若缺少判断影响的前提，指出哪条事实尚待建立。若问题成立但设计选择跳了一步，说明读者还需要看到什么区别。若后文已有答案，给足肯定并建议前移。

**虚构评语示例。** “引言只说记录更多信息便于维护。读到附录 A 我才理解，两个需要采取不同动作的故障会留下完全相同的旧记录。表 1 已覆盖这两种情况。我会用这个例子引出新设计，保留现有实验。”这条意见把读者的误解、证据位置和无需补测的理由连在了一起。

## Give credit precisely · 优点要写具体

A useful strength names a design decision, the alternative it rules out and the evidence that matters. Explain why holding a variable fixed changes the interpretation.

“实验很充分”难以体现判断力。可以写成“附录 A 固定前台请求和后台完成量，队列策略的读延迟仍低于匀速策略，因此减少后台工作量不足以解释全部收益。”这句话告诉作者哪项实验值得保留。

## Use the right verb · 区分证据状态

| Observation | A fair sentence | 中文表达 |
| --- | --- | --- |
| Numbers conflict under matching conditions | The values in Table 1 imply a lower completion rate. | 按表 1 的完整用时复算，完成速率下降。 |
| Two inputs change at once | The comparison leaves the contribution of the policy unresolved. | 两项设置同时变化，尚无法区分策略的独立贡献。 |
| The appendix answers one case | The claim is supported for A and remains open for B. | 甲已有验证，剩余问题仅涉及乙。 |
| The supplement is unavailable | The supplied excerpt does not permit verification. | 当前材料不含补充数据，暂时无法核实。 |
| The paper makes a narrower claim | Timing improved even though slack remained negative. | 裕量有所改善，仍为负值，两者可以同时成立。 |

## Make the requested revision proportionate · 让补证与问题相称

Choose the smallest intervention that changes the conclusion. Ask for a unit or an existing table cell when it would settle an ambiguity. Request a new run when the current measurements cannot answer the central question. If a narrower claim is useful on its own, say so.

作者无需回应论文从未许诺的全部场景。要求跨平台泛化时，先找出作者作出该承诺的位置。确有外推，但现有数据只支持某一条件时，可以建议收窄表述。

## Set the weight before writing · 动笔前先决定分量

| Weight | Which decision changes? | 怎么写 |
| --- | --- | --- |
| Critical · 核心缺陷 | The sole capability lacks a valid demonstration, or the evidence defeats the essential result or its only rationale. | 说清哪条必要条件失效，区分已经被推翻和缺少证明，检查有无独立价值。 |
| Major · 重要不足 | A consequential premise, rationale, comparison or interpretation is unresolved or materially misrepresented. | 保留成立的部分，说明更正主张、澄清前提或补充哪项证据能改变判断。 |
| Minor · 次要问题 | Clarification improves precision but leaves the main decision intact. | 单列一句或并入相关段落，不据此拒稿。 |
| Optional · 可选建议 | The request would explore a different goal. | 默认不列，作者主动征求拓展意见时再提。 |

Apply these labels to the surviving claim. A deterministic replay can establish a result on that replay. A broad statement about run-to-run reliability requires evidence about variation. If the wording changes during rebuttal, reassess the actual revision and distinguish any error confined to the response letter.

不要把等级当成扣分表。对固定轨迹的实测陈述和对跨次稳定性的承诺应分别判断。若作者收窄后仍有独立价值，就重新评估现稿。没有重大问题时允许直说。

## Keep a recognizable voice · 保留个人判断

Use the overall discussion to say what carried the most weight and why. A technical paragraph can begin directly with its conclusion. Follow it with a locator and a consequence. Keep first-person phrasing in the overall discussion, and reserve questions for a form that asks for them.

总评可以写“我更看重附录中的等进度对照，因为它排除了一个直接的替代解释”。技术条目则直接给出判断。“我觉得这个实验不够好”缺少可回应的对象。避免每段都套用同一套转折和客套话。

**A short edit.** “Additional analysis would strengthen the work” gives the authors no priority. “The control in Appendix A would change how I present the paper. It shows that the latency advantage survives at matched progress” identifies what matters. Any personal judgment must come from the material actually supplied.

**短文压缩示例。** 把“方法描述较为清晰，实验也较为充分，建议作者进一步完善实验并加强分析”改成“我会把附录 A 的限速对照移到正文。它是唯一能在相同后台进度下判断调度收益的比较。”一句说取舍，一句交代理由。不要为了模仿风格引入其他评审人的措辞或保密材料。

## Know when to stop · 适时收笔

A serious flaw can deserve an entire paragraph. Several cosmetic preferences may deserve no mention. If a defense resolves a criticism, remove it from the final list. Keep the conclusion and the score aligned with the surviving evidence.

优缺点不用凑齐同样的条数。一条问题只计一次。若最初的拒稿理由已经解决，应根据剩余贡献重新判断。没有量表时不随意补分。只需定稿复核时，先告诉用户哪些意见会影响结论。

**Full Review is the default.** On a complete systems manuscript, allow roughly 1,800–3,500 Chinese characters for the report itself. Quick Review is for explicit triage, roughly 500–1,000 characters. Deep Review extends the analysis to roughly 3,000–6,000 characters. These are guides. Prioritize the supplied form, scope and essential evidence. A narrow exercise may need much less.

**完整评审是默认模式。** 简表写定位，主讨论先说取舍，再分设优点、缺点两个小节。按简表顺序展开每条实质性意见，写清论文已经验证了什么、仍有争议的解释以及它对判断的影响。编辑时删去重复论证，保留关键证据和具体对照。

## Private author guidance · 私人投稿建议

For an author's own draft, finish the formal assessment first. Then separate the best contribution to protect, the headline result to verify, up to three decisive revisions in priority order and any counterproductive requests to avoid. State what each test could change. Leave private advice out of a formal third-party report.

针对本人投稿前自查，先独立完成正式评审，再单列建议。用“论文叙事与贡献定位”说明当前主线、最弱的衔接和最值得保留的贡献，给出有依据的引言组织与主图建议。接着交代核心数字或推理能核到哪一步、最应优先投入的修改，以及原文已经解答的潜在质疑。若只改措辞就能解决，不要求多做实验。只要正式表单时省略附加建议，交给作者的评语不包含评审专用字段。

[Seven-field format and audit worksheet · 七栏模板和复核表](../skills/reviewlens/references/comments.md)
