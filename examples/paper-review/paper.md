# Pausing a disk scrub when reads queue up

**Synthetic teaching paper.** All measurements, claims and procedures in this file are fictional. 本文为独立虚构的教学样例。

## 1. Claim

On the replay below, a queue-aware policy cuts the 99th percentile of foreground read latency by 30% while maintaining the baseline's average rate of completed background checks over the full job.

## 2. Method

A background scrub checks 1,200 disk extents. The baseline starts a check whenever the scrub worker is free. The proposed policy pauses the worker when more than four foreground reads are queued. It resumes when the count falls to four or fewer.

Both methods replay the same 60 seconds of timestamped foreground requests from an identical initial device image. Every foreground request completes within the replay window. After those 60 seconds the scrub runs to completion with no new foreground requests. Job time includes that drain. Every method eventually checks all 1,200 extents.

## 3. Results

**Table 1.** Read p99 covers the same foreground requests. The third column counts checks complete at the end of the replay. Drain starts at 60 seconds.

| Policy | Read p99 | Checks by 60 s | Additional drain |
| --- | ---: | ---: | ---: |
| Always running | 20 ms | 1,200 | 0 s |
| Queue-aware | 14 ms | 900 | 15 s |

## Appendix A. A rate-matched control

A uniform cap of 15 checks per second completes 900 checks in the first 60 seconds. Removing the cap after replay allows the last 300 checks to finish in 15 seconds. This control has an 18 ms foreground read p99. Each policy was replayed once. The study makes no claim about other traces.
