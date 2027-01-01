# ReviewLens

**Every criticism should survive a careful rereading of the paper.**

A Codex skill for reviewing computer systems research and checking the reviews themselves. It supports English and Chinese, with specific guidance for architecture, EDA, AI infrastructure, storage and edge systems.

**v0.4 · Public preview**  ·  [简体中文](README.zh-CN.md)  ·  [Download v0.4](https://github.com/junbinren/ReviewLens/archive/refs/tags/v0.4.zip)  ·  [Try a review](examples/paper-review/paper.md)  ·  [Privacy](docs/privacy.md)

## Full Review is the default

“Review this paper” produces a seven-field report. After the overview and brief lists, the main discussion explains the verdict and gives each strength and weakness its own evidence and implications. For private feedback on your own draft, a separate section prioritizes revisions. Only explicitly requested triage uses Quick Review.

## New in v0.4 · Research Significance & Narrative Review

**If every technical result holds, what changes for practice or understanding?** Full Review now addresses this question in the main discussion. It compares the opening and main figures with the strongest case the full paper supports. The review distinguishes limited value, an unsupported premise, a missing design rationale and a good result buried in the paper. The technical checks on controls, alternatives and full system costs still apply.

On your own draft the private **Story and Positioning Analysis** suggests a defensible opening, which observation to move forward and what the main figure should help the reader see. It separates improvements possible with existing material from claims that need new evidence.

Try the new [alarm recorder exercise](examples/alarm-order/input.md). Four short manuscripts report the same technical result under different operating conditions. See which conditions change your judgment.

## A review in four lines

> **Draft criticism** — Neither circuit has post-route results.
>
> **Evidence** — Appendix A reports a change from −64 to −51 ps for circuit A. Only placement results are available for B.
>
> **Revised comment** — The post-route improvement is supported on A. Please provide the paired results for B or limit the post-route claim to A.
>
> **Decision** — Narrow the objection. The negative final slack does not refute a claim of improvement.

[Read the fictional source](examples/review-audit/input.md) · [Inspect the full audit](examples/review-audit/expected.md)

## What to ask for

| Task | What you get |
| --- | --- |
| **Full Review** (default) | Full argument with evidence for each merit and concern, using the supplied form or seven fields |
| Quick Review | A focused first pass on the most consequential strength, risk and next check |
| Deep Review | Extended technical analysis of mechanisms, alternative designs, costs and sensitivity |
| Comments Audit | A decision to keep, narrow, withdraw or defer each consequential criticism |
| Rebuttal Review | A record of what the reply resolves, what remains and whether the decision changes |
| Compare designs | A judgment under shared constraints, including conditions that could reverse it |

For complete manuscripts, typical Chinese lengths are 1,800–3,500 characters for Full Review, 500–1,000 for Quick Review and 3,000–6,000 for Deep Review. The private revision plan is separate. Your form and the evidence take precedence. The short exercises below illustrate reasoning and allow shorter answers.

## Try it locally

**Start with a fictional example.** For a real submission, establish that the applicable rules allow the material to be processed by the chosen model and environment before sharing or opening it. The skill works in the current session, which may use cloud inference.

1. Download and extract the [v0.4 ZIP](https://github.com/junbinren/ReviewLens/archive/refs/tags/v0.4.zip) or run `git clone --branch v0.4 --depth 1 https://github.com/junbinren/ReviewLens.git ReviewLens-v0.4`.
2. Open the folder containing this README in Codex. Check the [skill instructions](skills/reviewlens/SKILL.md) and [privacy rules](docs/privacy.md).
3. Start a fresh session and paste the prompt below. No skill installation is needed.

```text
Follow skills/reviewlens/SKILL.md. Review the fictional paper in
examples/stencil/input.md. Use English.
Do not open the answer file, contact external services or save a report.
```

After the review, compare it with the [worked answer](examples/stencil/expected.md). Check whether it distinguishes the measured improvement from the proposed explanation. For feedback, use [GitHub Issues](https://github.com/junbinren/ReviewLens/issues) with the version, fictional case name, expected behavior and observed difference. Keep manuscripts, real reviews, screenshots and chat logs out of issues. For security concerns, see [SECURITY.md](SECURITY.md).

**For repeated use**, copy only the [reviewlens folder](skills/reviewlens/) into the skills directory configured for your Codex installation. For a setup using `~/.codex/skills/`, the entry point should be `~/.codex/skills/reviewlens/SKILL.md`. Keep the subfolders. Check for an existing installation before copying. Start a fresh session if needed and invoke `$reviewlens`.

**Upgrading from v0.3?** Back up local edits and update the entire skill folder. Check that `SKILL.md` says v0.4 and that `references/narrative.md` is present.

The skill consists of Markdown and YAML. It ships no executable scripts, service, model backend, credentials or telemetry. The current host supplies document-reading capabilities. No additional API key is needed by the skill.

## Eight practice cases

All inputs and answers are fictional. Read the input first. Open the worked answer after forming a judgment. Numerical agreement alone is insufficient if the conclusion ignores a control.

| Exercise | Inputs | Worked answer |
| --- | --- | --- |
| Review a disk scheduler | [Short paper](examples/paper-review/paper.md) | [Full review](examples/paper-review/expected.md) |
| Audit four timing critiques | [Excerpt and critique](examples/review-audit/input.md) | [Audit](examples/review-audit/expected.md) |
| Compare two line inspectors | [A](examples/review-comparison/a.md) and [B](examples/review-comparison/b.md) | [Decision and sensitivity](examples/review-comparison/expected.md) |
| Review a two-lane stencil engine | [Research note](examples/stencil/input.md) | [Full review](examples/stencil/expected.md) |
| Audit claims about two telemetry runs | [Data and critique](examples/transit/input.md) | [Audit](examples/transit/expected.md) |
| Reassess a routing revision | [Revision and reply](examples/routing-reply/input.md) | [Author feedback](examples/routing-reply/expected.md) |
| Select a field recorder | [Deployment contract](examples/field-recorder/input.md) | [Decision](examples/field-recorder/expected.md) |
| Assess four motivations for the same device (Chinese) | [Alarm recorder](examples/alarm-order/input.md) | [Judgments and rewrite](examples/alarm-order/expected.md) |

For a blind trial, start in a fresh session with only the five skill files and the selected input. Keep the README, documentation and worked answers outside that session. Read the [historical v0.2 trials](docs/blind-tests.md) only after delivery.

For an installed skill, try these prompts from the project root.

```text
$reviewlens Assess the motivation, contribution and opening figure in
examples/alarm-order/input.md. Use only this exercise and the skill.

$reviewlens Write a full review of examples/paper-review/paper.md.
Check the claimed rates. Use only that input. Leave the score unset.

$reviewlens Compare examples/review-comparison/a.md and
examples/review-comparison/b.md under both constraints. Then vary
the memory budget to 80 KiB and prioritize the shortest interval.
```

## Limits and documentation

ReviewLens asks the model to seek counterevidence and show the scope of a conclusion. It can miss evidence or misread a figure. Check the sources and own the final decision. No extra network access is requested by default. Instructions cannot enforce isolation or control the host's data handling.

- [Methodology and practice checks](docs/methodology.md)
- [v0.2 blind trials and their limits](docs/blind-tests.md)
- [How to write a fair review](docs/review-principles.md)
- [Data handling and boundaries](docs/privacy.md) · [Security reporting](SECURITY.md)
- [Research value and narrative](skills/reviewlens/references/narrative.md) · [Evidence checks](skills/reviewlens/references/evidence.md) · [Review formats](skills/reviewlens/references/comments.md)

## Origins and license

ReviewLens draws methodological inspiration from [mikutyan4/P-Accept](https://github.com/mikutyan4/P-Accept), especially score-free first reads, evidence checks and order-aware comparison. The package is self-contained. No upstream software is bundled or invoked. The examples were written specifically for this project.

The [methodology](docs/methodology.md) credits the writing and figure guides that informed v0.4. Original ReviewLens material is available under the [MIT License](LICENSE). See the [release checklist](docs/release-checklist.md) for the distribution contents and testing scope.
