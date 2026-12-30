# v0.3 · Release checklist / 发布检查清单

**Testing preview.** Use the fictional exercises to test review quality. Static checks cover package integrity and example calculations. They cannot establish how a model will behave in a new session.

**公开试用版。** 请用虚构案例测试评审质量。静态检查覆盖文件和算例，模型在新会话中的实际表现需要单独验证。

## Distribution · 文件范围

The v0.3 preview has 29 text files, including the ignore rules. Keep a clean release directory. Never import a research folder, earlier review, discussion transcript or unrelated Git history.

| Path | Expected contents | Count |
| --- | --- | ---: |
| Root | Two READMEs, LICENSE, SECURITY.md and .gitignore | 5 |
| docs/ | Methodology, writing, privacy, blind trials and this checklist | 5 |
| skills/reviewlens/ | Entry file, UI metadata and two supporting references | 4 |
| examples/ | Seven fictional exercises with separate answers | 15 |

- [x] Check the preview against the explicit paths in [the ignore rules](../.gitignore). Include hidden files and check for symlinks, archives and executable bits. 已核对目录和隐藏文件。
- [x] Inspect the draft contents for private research material, identifying details, personal paths, sensitive logs and credentials. 已检查预览版内容，未发现稿件或历史评语。
- [x] Check YAML, relative links, folder structure and example arithmetic. Test the ignore rules with synthetic filenames. 已完成静态检查及白名单测试。
- [x] Preserve the [historical v0.2 test report](blind-tests.md) under its original version. 历史盲测保留原版本号。

## Trial protocol · 试用方法

1. Start a fresh session with the four skill files and one fictional input. Keep the answer separate. 新开会话，只给四个技能文件和一组虚构输入。
2. After the trial, compare the result with the worked answer and [practice checks](methodology.md). Check the default mode, evidence coverage, private advice and author-only exports. Include tasks without a paper. 交卷后再核对参考答案，也要检查没有原文时是否避免虚构证据。
3. Describe any discrepancy using the fictional case and version. Follow the [security guidance](../SECURITY.md) for sensitive concerns. 反馈只用虚构材料，版本和案例名应足以定位问题。

## Maintainer checks · 维护者复查

- Inspect the staged files and the history to be published. Verify the account, repository, visibility, branch and version. 核对待发布文件、历史、账号、仓库、可见性、分支及版本。
- Preserve credit for the methodological influence of [mikutyan4/P-Accept](https://github.com/mikutyan4/P-Accept). The [upstream license at the reviewed revision](https://github.com/mikutyan4/P-Accept/blob/f947857460806b6e47db903321adbf8ef38fa016/LICENSE) covers upstream material. ReviewLens ships no upstream software. 保留方法来源说明，新引入的第三方内容须另行核对许可。
- Check the [MIT License](../LICENSE) and copyright notice for original ReviewLens contributions. 核对原创内容的许可和署名。

Recheck the contents after any changes. A path allowlist cannot catch private text pasted into an allowed file. 每次改动后都要重新核对文件内容。
