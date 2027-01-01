# v0.4 · Release checklist / 发布检查清单

**Public preview · Research Significance & Narrative Review.** Use the eight fictional exercises to test review quality. Static checks cover package integrity and example calculations. They cannot establish how a model will behave in a new session.

**公开测试版 · 研究价值与论文叙事评审。** 请用八组虚构练习测试评审质量。静态检查覆盖文件和算例，模型在新会话中的实际表现需要单独验证。

## Distribution · 文件范围

The v0.4 preview has 32 text files, including the ignore rules. Keep a clean release directory. Never import a research folder, earlier review, discussion transcript or unrelated Git history.

| Path | Expected contents | Count |
| --- | --- | ---: |
| Root | Two READMEs, LICENSE, SECURITY.md and .gitignore | 5 |
| docs/ | Methodology, writing, privacy, blind trials and this checklist | 5 |
| skills/reviewlens/ | Entry file, UI metadata and three supporting references | 5 |
| examples/ | Eight fictional exercises with separate answers | 17 |

- [x] Check the preview against the explicit paths in [the ignore rules](../.gitignore). Include hidden files and check for symlinks, archives and executable bits. 已核对目录和隐藏文件。
- [x] Inspect the package for private research material, identifying details, personal paths, sensitive logs and credentials. 已检查发布文件，未发现真实稿件或历史评语。
- [x] Check YAML, relative links, folder structure and example arithmetic. Test the ignore rules with synthetic filenames. 已完成静态检查及白名单测试。
- [x] Preserve the [historical v0.2 test report](blind-tests.md) under its original version. 历史盲测保留原版本号。

## Trial protocol · 试用方法

1. Start a fresh session with the five skill files and one fictional input set. Keep the answer separate. 新开会话，只给五个技能文件和一组虚构输入。
2. After the trial, compare the result with the worked answer and [practice checks](methodology.md). Check the default mode, evidence coverage, private advice and author-only exports. Include tasks without a paper. 交卷后再核对参考答案，也要检查没有原文时是否避免虚构证据。
3. Describe any discrepancy using the fictional case and version. Follow the [security guidance](../SECURITY.md) for sensitive concerns. 反馈只用虚构材料，版本和案例名应足以定位问题。

## Maintainer checks · 维护者复查

- Inspect the staged files and the history to be published. Verify the account, repository, visibility, branch and version. 核对待发布文件、历史、账号、仓库、可见性、分支及版本。
- Verify that the published tag points to the reviewed commit. Compare a fresh checkout of the tag with the approved file list and contents. 核对远端标签指向已检查的提交，并从该标签重新下载，逐一比对文件清单与内容。
- Preserve credit for the methodological influence of [mikutyan4/P-Accept](https://github.com/mikutyan4/P-Accept). The [upstream license at the reviewed revision](https://github.com/mikutyan4/P-Accept/blob/f947857460806b6e47db903321adbf8ef38fa016/LICENSE) covers upstream material. ReviewLens ships no upstream software. 保留方法来源说明，新引入的第三方内容须另行核对许可。
- Check the [MIT License](../LICENSE) and copyright notice for original ReviewLens contributions. 核对原创内容的许可和署名。

Recheck the contents after any changes. A path allowlist cannot catch private text pasted into an allowed file. 每次改动后都要重新核对文件内容。
