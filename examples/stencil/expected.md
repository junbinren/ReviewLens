# Reference judgment · Stencil engine

All data and hypothetical completions are fictional. A different recommendation is defensible if it preserves the verified result and the unresolved attribution.

### Summary

Two independent changes reduce the simulated completion time from 120 to 90 ms on one fixed job. The authors attribute the decisive role to the ordering hint.

### Strengths

The paper states its timing boundary and uses the same resources and output across settings.

### Weaknesses

**Major.** The missing exact time for staging alone leaves both statements about the hint unresolved.

### Main Discussion of Paper

I would keep the joint speed result. The trace even guarantees some benefit from the hint with staging enabled. Its size determines whether the paper can credit the hint with crossing the deadline.

#### Strengths

**Measured gain.** Table 1 establishes a 25% reduction under the specified simulator. The 6 ms saved without staging does not determine the effect with staging.

#### Weaknesses

**Remaining attribution.** In Appendix A, let x be lane two's duration. With staging alone, T = 8 + max(79, x) + 5 lies between 92 and 108 ms. The hint saves 2–18 ms against that setting. It is necessary for the deadline only when T > 95 and supplies at least half the 30 ms total saving only when T ≥ 105. For example, hypothetical lane times of 79 and 95 ms give T = 92 and 108 respectively. Both fit the log and support opposite answers. The missing exact finish time would settle both claims.

### Recommendation

Limit the attribution to the supported range or supply the staging-only time. The joint finding survives.

### Score

No scale supplied.

### Confidence

High for the bounds under the stated assumptions. No independent run.

---

**中文核对要点**

实测组合收益、条件增量和过线必要性是三个不同判断。两项归因共用一个缺口，只计一次。补充一项精确时间或收窄主张即可。若 T 在 96–104 ms，提示对达标必要，但节省不足一半。T 恰为 95 时已达标，恰为 105 时刚好贡献一半。
