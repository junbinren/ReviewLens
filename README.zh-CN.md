# ReviewLens

**每一条批评，都应该经得起对原文的再次审读。**

ReviewLens 是一个面向计算机系统研究的 Codex 审稿 Skill。它既能读论文，也能反过来审查评语是否中肯。支持中文和英文，覆盖体系结构、EDA、AI 系统、存储和端侧部署等方向。

**v0.3 · 公开试用版**  ·  [English](README.md)  ·  [试读一篇虚构短文](examples/paper-review/paper.md)  ·  [保密边界](docs/privacy.md)

## 默认使用 Full Review

说“帮我审一下这篇论文”就会得到完整七栏评审。优缺点简表用于定位，主讨论先交代评审取舍，再按顺序分别展开每条优点和缺点。审自己的投稿草稿时，正式评语之后单独列出修改优先级。只有明确要求快速初筛时才使用 Quick Review。

v0.3 增加了对可行替代方案、消融组合、系统成本和贡献独立性的核查。精简套话时保留会影响判断的对照、复算和反证。

## 一条评语是怎么改出来的

> **原评语**　作者完全没有报告布线后的结果。
>
> **回查原文**　附录 A 给出了电路甲的数据，最差时序裕量从 −64 ps 提高到 −51 ps。电路乙只有布局结果。
>
> **修改后**　电路甲的布线后改善已有证据。建议补充电路乙在相同设置下的两项布线后数值，或把结论限定在甲。
>
> **判断**　收窄批评。论文只声称裕量改善，裕量仍为负并未推翻这个结论。

[查看虚构摘录和原评语](examples/review-audit/input.md) · [查看四条意见的完整复核](examples/review-audit/expected.md)

## 适合用在什么时候

| 任务 | 交付内容 |
| --- | --- |
| **Full Review 完整评审（默认）** | 按指定表单或默认七栏输出，逐项说明证据、影响和取舍。中文约 1,800–3,500 字 |
| Quick Review 快速初筛 | 快速定位关键贡献、主要风险及最小补证。中文约 500–1,000 字 |
| Deep Review 深度评审 | 深入核查技术机制、替代方案、成本与结论成立的边界。中文约 3,000–6,000 字 |
| Comments Audit 评语复核 | 逐条判断保留、收窄、撤回或待核，给出可直接使用的改写 |
| Rebuttal Review 回复复审 | 区分已解决、部分解决和仍缺证据的问题，重新权衡推荐 |
| 横向比较 | 在共同约束下比较贡献，说明判断在什么条件下会改变 |

篇幅仅供完整论文参考，另附的私人修改建议单独计算。优先服从本次表单与实际证据。短小的虚构练习可以更简短。

## 先试一个虚构案例

**无需安装即可试读。**

1. 在 GitHub 选择 **Code → Download ZIP** 并解压，或运行 `git clone https://github.com/junbinren/ReviewLens.git`。
2. 在 Codex 中打开包含这份 README 的目录，先读 [Skill 入口](skills/reviewlens/SKILL.md) 和 [保密规则](docs/privacy.md)。
3. 新开一个会话，发送下面这段话。

```text
按 skills/reviewlens/SKILL.md 的规则，用中文审一下
examples/stencil/input.md 中的虚构论文。
只看该输入和 Skill 自带的规则，不读参考答案，不额外联网，不保存报告。
```

完成后再打开[参考答案](examples/stencil/expected.md)。重点检查评审是否区分了已验证的整体收益和仍需验证的机制解释。

反馈时请在 [GitHub Issues](https://github.com/junbinren/ReviewLens/issues) 写明版本、虚构案例名、预期表现和实际差异。请勿附上真实论文、评语、截图或聊天记录。安全问题请按[安全说明](SECURITY.md)处理。

**长期使用**时，只需把 [reviewlens 文件夹](skills/reviewlens/) 整体复制到当前 Codex 配置的技能目录，保留其内部结构。例如，若使用 `~/.codex/skills/`，入口应位于 `~/.codex/skills/reviewlens/SKILL.md`。复制前先检查有无同名目录，避免覆盖自己的版本。必要时开启新会话，用 `$reviewlens` 调用。

Skill 只有 Markdown 和 YAML 文件，不附带可执行脚本、服务器、模型后端、密钥或遥测模块。读取文档依赖当前环境已有的能力，无需为本项目单独配置 API Key。

## 七组练习

所有输入、数据和参考答案均为本项目独立虚构。可以先形成自己的判断，再与参考答案对照。

| 练习 | 输入 | 参考答案 |
| --- | --- | --- |
| 完整审稿，判断后台任务是否维持原速率 | [磁盘调度短文](examples/paper-review/paper.md) | [七栏评审](examples/paper-review/expected.md) |
| 评语复核，辨别哪些批评需要撤回 | [电路时序摘录和评语](examples/review-audit/input.md) | [逐条复核](examples/review-audit/expected.md) |
| 横向比较，判断两个约束能否同时满足 | [方案 A](examples/review-comparison/a.md) 和 [方案 B](examples/review-comparison/b.md) | [比较与条件变化](examples/review-comparison/expected.md) |
| 进阶审稿，双通道计算引擎 | [研究短文](examples/stencil/input.md) | [七栏评审](examples/stencil/expected.md) |
| 进阶复核，两班遥测 | [摘录和待核评语](examples/transit/input.md) | [逐条复核](examples/transit/expected.md) |
| 进阶复审，布线任务修订包 | [修订与回复](examples/routing-reply/input.md) | [作者可见反馈](examples/routing-reply/expected.md) |
| 进阶选型，野外记录仪 | [部署要求](examples/field-recorder/input.md) | [选型分析](examples/field-recorder/expected.md) |

想做盲测时，请开全新会话，只给 Skill 自身的四个文件和相应输入。不要让测试会话读取项目首页、其他说明或参考答案。交卷后再查阅[v0.2 历史测试记录](docs/blind-tests.md)。

安装后也可以在本目录中试用以下两条指令。

```text
$reviewlens 用中文完整评审 examples/paper-review/paper.md。
核对文中两项主张，只读指定输入，不自行设定评分量表。

$reviewlens 比较 examples/review-comparison/a.md 和
examples/review-comparison/b.md。先按原约束判断，再把内存上限
放宽到 80 KiB，优先选择间隔最短的合格方案。
```

## 保密与使用边界

在把真实稿件交给模型处理之前，先确认当前工具、模型服务和处理方式符合稿件授权及评审规则。当前会话可能使用云端推理。默认不额外联网是一条工作规则，无法隔离宿主环境或控制服务方的数据保留。涉及保密稿件且权限不明确时，可以只用空白检查表。

模型可能漏读附录、误解图表或算错数值。请核对决定性证据，并由评审人独立作出最终判断。

- [审稿流程与练习验收](docs/methodology.md)
- [v0.2 盲测记录与局限](docs/blind-tests.md)
- [评审原则和写法](docs/review-principles.md)
- [数据处理边界](docs/privacy.md) · [安全问题反馈](SECURITY.md)
- [技术证据核查](skills/reviewlens/references/evidence.md) · [评语格式](skills/reviewlens/references/comments.md)

## 来源与许可

审稿方法受到 [mikutyan4/P-Accept](https://github.com/mikutyan4/P-Accept) 启发，包括无分数初读、证据复核和改变阅读顺序后再比较。ReviewLens 可以独立使用，不附带或调用该项目的程序。

ReviewLens 的原创内容采用 [MIT 许可证](LICENSE)。发布内容与测试范围详见[发布检查清单](docs/release-checklist.md)。
