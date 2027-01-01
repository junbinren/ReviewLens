# Checking technical evidence

Use the relevant checks selectively. An audit of one comment rarely needs a full paper review. Keep any working notes in the session and return the conclusions the user requested.

## 1. Identify the claim under review

Pin down the strongest sentence the paper actually defends. Use the [narrative guide](narrative.md) to separate what the opening promises, what the full paper establishes and what a reviewer infers. Then check the relevant layers.

| Layer | Evidence to locate | A useful boundary |
| --- | --- | --- |
| Problem | Who faces the obstacle, under which conditions, with what consequences | A large share of one stage may be a small share of a request. An uncommon failure may still invalidate a guarantee. |
| Motivation | Best available response, remaining gap, observation that suggests the design | A new mechanism can be effective even when its necessity is uncertain. |
| Capability | What information or resource becomes available, and when | A decision cannot use a future observation unless prediction and its cost are included. |
| Result | Numerator, denominator, workload, configuration and uncertainty | A matched improvement can stand even when its explanation is incomplete. |
| Attribution | Which variables changed together | Adding a feature last only measures its gain given the earlier choices. |
| Relevance | Which limit, choice, belief or explanation changes | When the outcome is knowledge, state what the evidence now lets a reader distinguish. |
| Reach | Domain, input range and counterexamples | A targeted solution need not serve an application the paper excludes. |

For each decisive point, use a compact evidence record if useful.

| Claim and locator | Measurement and comparator | Best counterevidence | Judgment | What would change it |
| --- | --- | --- | --- | --- |
| Exact scope | Same units and settings | Strongest relevant passage | Supported, limited or unresolved | One specific observation |

Do not expose hidden deliberation. Give concise, verifiable reasons and public evidence locations.

### Technical depth in Full and Deep Review

Read the whole supplied argument, including the methods, figures and qualifications. Test each relevant issue below, then write only the findings that materially affect credit, confidence or the decision. A paper can deserve credit for integration even when every component has a precedent.

| Check | How to test it | What to preserve in the review |
| --- | --- | --- |
| Technical increment | Identify the strongest existing capability shown in the supplied material. Isolate the new information, action, constraint or combination the work adds. | Describe what can now be done or understood under the same conditions. Distinguish measured improvement from priority over all prior work. |
| Strong simple alternative | Try a fixed policy, a simpler representation or a feasible combination of existing techniques. Check interfaces, information available at decision time, tuning budget, output contract and common overhead. | Explain why this alternative would discriminate between explanations. A comparison to a weaker baseline can still be valid. |
| Ablation coverage | Map the relevant switches, missing configurations and shared implementation. Inspect features disabled by resource limits. | State the precise conditional effect established by each contrast. Identify a missing comparison only if it can change the interpretation. |
| Mechanism | Try a competing explanation that preserves every reported observation. Check selection effects, workload mixtures and correlated changes. | Show its distinguishing prediction or a feasible example. Protect the measured result from an unsupported causal inference. |
| System reach | Trace one actual operation, including initial state, boundaries, output validity and completion. Check whether the components, workloads and denominators match the system claim. | Separate a verified local result from an extrapolation. Require a system measurement only when it bears on the actual claim. |
| Cost accounting | Draw up a ledger of shared, fixed, per-use, conditional and overlapping costs. Ask who pays and when. Verify what the comparison includes on each side. | Quantify how large an omitted cost would have to be to reverse a decision, where possible. Distinguish unclear inclusion from a proven omission. |
| Independent contribution | Remove the least certain mechanism or assumption in turn. Re-evaluate the best remaining result, its practical value and its nearest comparator. | Say whether the loss changes the headline claim, the recommendation, both or neither. |

**A feasible combined baseline.** If a method chooses a different technique for each stage, assess whether a baseline can use the same decomposition with available alternatives. Specify which stages and which common infrastructure would be held fixed. A per-case winner selected with hindsight is an optimistic bound unless the selector is feasible at decision time. Do not add unrelated best numbers or treat an untested combination as an observed result.

**Ablation example, invented.** Suppose a simulation takes 50 ticks by default, 46 with a scheduler and 34 with both scheduling and batching. These three observations establish a four-tick gain for scheduling alone and a twelve-tick gain from adding batching in its presence. They do not identify scheduling's contribution when batching is active. If batching alone would take 34 ticks, scheduling adds nothing there. If it would take 44 ticks, scheduling saves ten. Both are hypothetical. A batching-only run with the same work and resources resolves the ambiguity. If the only claim is the combined result, preserve it.

For two independent switches with objective Y, compare Y(1,1) − Y(0,1) with Y(1,0) − Y(0,0) when interaction matters. A sign change or different magnitude may be informative. Check metric direction and comparability first. A disabled prerequisite may make a missing cell meaningless. In that case choose a feasible replacement, bound the effect or state the narrower supported claim. Avoid demanding a full factorial sweep by default.

## 2. Follow one operation

Trace input, preparation, decision, fallback, output and outstanding work. Identify overlap, ownership of buffers, resource limits, reconfiguration, failures and repeated costs. Check that the reported objective includes the stages it claims. For a component claim, a component measurement may suffice.

| Area | High-value checks |
| --- | --- |
| Architecture and accelerators | Implementation level, technology, clock, precision, area, bandwidth, storage and power boundary. Separate projection, simulation, synthesis and measurement. |
| EDA | Design split, constraints, library, search budget, seeds, failed designs and whether figures describe placement, routing or sign-off. Check slack direction. |
| AI serving | Request mix, arrival process, warm-up, queueing, memory residency, first response, tail latency, goodput and quality at a shared operating point. |
| Storage and networking | Durability point, retry and loss semantics, burst length, carried work, recovery, steady state and drained state. |
| Edge systems | Power mode, thermal conditions, setup, peak live buffers, device vs host work, offline preparation, failover and amortization. |
| Analysis or theory | Definitions, quantified domain, assumptions and dependence between variables. A counterexample must satisfy all premises. |

Look for a lower-cost explanation. A matched fixed policy can test whether adaptation matters. Varying one assumption can expose a break-even point. Replacing only the proposed decision rule can separate its value from the rest of the implementation. Use a comparison only if the alternative is feasible under the same information, quality, hardware and time budgets.

## 3. Check the numbers

- **State the direction.** A drop from 48 to 36 seconds is a 25% time reduction and a 1.33× speedup. A success rate from 80% to 88% gains 8 percentage points or 10% relative.
- **Preserve the aggregation order.** Suppose two baseline times are 10 and 90 seconds and the new times are 5 and 81. The mean of the two reductions is 30%. The reduction in combined time is 14%. Both can be valid. Ask which quantity the authors report before calling a discrepancy an error.
- **Find the break-even point.** A one-time 35 ms setup and 8 ms saved per use yield the first positive net saving on use five, assuming no additional costs. Check whether five reuses occur before eviction.
- **Keep the joint operating point.** A peak rate at one setting and a minimum latency at another do not demonstrate both at once. Do not add overlapping phase times, independent memory peaks or separate tail percentiles as if they were joint measurements.
- **Respect precision.** Label plot readings as approximate, carry units, and allow for rounding. Without per-run data, avoid claims about significance, variance or outliers. A value reconstructed from a formula is a calculation, never an independent rerun.
- **Try to reconstruct the headline.** Match the unit of analysis, baseline selection, excluded runs, weighting and order of operations. If only grouped summaries are available, label any alternative calculation and explain whether the claim is contradicted or merely unverifiable. If a bound depends on equal denominators, disjoint components or a common workload, state those assumptions alongside it.

All numerical examples here are invented for instruction.

## 4. Try to disprove each criticism

Find the relevant author statement, then check captions, controls, limitations, appendices and replies, if supplied. Separate the empirical result from its proposed cause.

| Evidence status | Treatment |
| --- | --- |
| Supported | Withdraw the objection and credit the finding. |
| Contradicted | Verify version, units and conditions. Give the shortest reproducible conflict. |
| Insufficient | Name the remaining alternative and the minimum observation that distinguishes it. |
| Unavailable | Say which material was inaccessible. Avoid asserting that an experiment never happened. |
| Limited scope | Keep the supported subset. Object only to an explicit extension beyond it. |
| Outside scope | Drop the demand unless the missing condition is necessary for the stated objective. |

A clarification, a smaller claim or one additional table cell can be enough. If the evidence is weak on the paper's sole operational goal, a softer abstract alone may leave that goal untested.

## 5. Try a different explanation

Use this only when a mechanism or magnitude matters to the conclusion. A successful engineering design can remain useful with an unresolved explanation.

1. Translate the sentence into a testable condition. Does it claim an effect, a necessary condition, a share of a gain or a guarantee? Distinct claims can have different thresholds.
2. Hold the observations fixed. Preserve the actual comparator, chronology, resources, population, output quality and any controls already reported. Write down the missing quantity and its feasible range. Require integer counts where appropriate.
3. Look for a small **hypothetical** completion that preserves the evidence but changes the answer. Where useful, show a second feasible completion that supports the claim. Test the endpoints and equality. If no such contrast is established, do not invent a confounder. A tempting counterexample that breaks a premise must be dropped.
4. Separate what is forced, what is possible and what is impossible. If uncertainty is bounded, report the strongest remaining guarantee. Name the minimum extra observation that would distinguish the possibilities. Never label a constructed example as a measured run.

**Invented illustration.** A sorting device reports 60 correct decisions out of 100 before an update and 75 after, on the same 100 items. Both “15 corrected and none regressed” and “30 corrected and 15 regressed” fit the totals. Net improvement is established. A claim that no item regressed needs just the count that changed from correct to incorrect. An appendix giving that count already resolves the objection.

For comparisons under uncertainty, separate the information available when the decision is made from what is known afterward. Compare only eligible alternatives, handle ties exactly as specified and check that one deployable choice satisfies all simultaneous requirements. If the objective is missing, give conditional conclusions.

## 6. Calibrate the weight of each objection

An evidence status describes how well the point is known. Severity describes what would change if the point were accepted. Assess both. Ask which claim falls, whether fixing it could change the decision, and whether narrowing the wording preserves the promised value.

| Weight | Test | Where it belongs |
| --- | --- | --- |
| Critical / 核心缺陷 | The essential result fails, the sole claimed capability has no valid demonstration, or the sole premise for its value is contradicted. Narrowing would abandon the objective. | Lead with the direct conflict or indispensable missing evidence. Distinguish the two. Check for an independent contribution first. |
| Major / 重要不足 | A central claim about significance, the design rationale, attribution, comparison or use remains unsettled, or the framing materially misrepresents the supported contribution. | Name the affected decision, the surviving finding and the smallest decisive correction or test. |
| Minor / 次要问题 | Precision, wording or reproducibility can improve without moving the main decision. | Mention once, separately if helpful. Keep it out of the rejection rationale. |
| Optional / 可选建议 | The proposed work extends the stated scope or serves a different objective. | Omit unless requested. |

Do not mechanically convert labels into a score. A severe consequence with uncertain evidence still requires conditional wording. A definite arithmetic slip with no effect on the result can be minor. A repeatability check matters when variability could reverse the relevant comparison. A fixed deterministic exercise needs no generic demand for repeated runs.

**One cause, one objection.** If the same missing observation affects three sentences, explain its consequences together. If an author has narrowed a claim, reassess its remaining value before repeating an earlier demand. An empty list of major issues is a legitimate result.

## 7. Decide consistently

Technical validity and significance are separate judgments. Correct results of limited consequence can justify a negative recommendation when the review explains the applicable standard and the strongest surviving contribution. Give clear credit when the paper changes an important decision or belief. Assess whether the main story conveys that change faithfully. A stylistic preference alone carries no decision weight.

- Compare authorized works against the same decision criterion. Use neutral names when practical. Check whether changing presentation order alters the reasoning. A second pass by the same reviewer supplies no independent vote.
- Evaluate what remains if a disputed interpretation is removed. Give a gap weight in proportion to the claims it affects. Never add penalties just because the same issue appears in several sections.
- For revisions, align versions and cross-reference the original concern. A promise to measure, a new measurement and a narrowed claim have different implications. State what was resolved and whether the recommendation changes.
- Restrict novelty judgments to evidence actually examined. Without an authorized literature check, specify the comparison supported by the supplied paper and leave broader priority unresolved.
