# Reference review · Full review

Synthetic example. This is one defensible judgment. Alternative recommendations must account for both the rate-matched control and the drain.

### Summary

The paper pauses a disk scrub when the foreground queue exceeds four reads. On one trace, read p99 falls from 20 to 14 ms. All policies eventually finish the same work. The queue-aware policy takes another 15 seconds to do so.

### Strengths

1. The replay holds foreground arrivals and the initial device image fixed.
2. The capped control helps distinguish scheduling from simply doing less work during the replay.

### Weaknesses

1. The claim of preserved full-job scrub rate conflicts with the completion times in Table 1.

### Main Discussion of Paper

I find the comparison in Appendix A more informative than the headline comparison. The scheduler retains a latency advantage when the amount of work and the drain time are matched. I would keep that result and revise the claim about preserving the original scrub rate.

#### Strengths

1. **The read population is comparable.** Section 2 fixes the timestamped trace, and every read completes before the drain. The latency measurement therefore includes the same requests in every policy.
2. **Appendix A isolates a useful effect on this trace.** The cap and queue-aware policy each finish 900 checks by 60 seconds and drain in another 15. The p99 falls from 18 to 14 ms at this matched workload, a reduction of about 22.2%. This control addresses the concern that all the improvement comes from reducing scrub work during replay.

#### Weaknesses

1. **Completing an equal number of checks does not establish an equal completion rate.** Table 1 gives 1,200 / 60 = 20 checks/s for the baseline and 1,200 / 75 = 16 checks/s for the proposed policy. The observed rate is 20% lower. The paper could report the trade-off and lead with Appendix A. Retaining the original claim would require the latency comparison at 20 completed checks/s over the full job.

### Recommendation

Revise the central claim. The matched control is worth retaining.

### Score

No numerical rubric supplied.

### Confidence

High for the arithmetic and the stated trace. Each policy ran once. No rerun or external comparison was performed.

---

**中文核对要点**

正文的 30% 延迟降幅成立。完整任务的后台速率从每秒 20 次降到 16 次，下降 20%。附录已提供等工作量、等完成时间的对照，此时读延迟仍降低约 22.2%。应保留这一发现，撤回“缺少等工作量对照”的批评。
