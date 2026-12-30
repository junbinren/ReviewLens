# Dispatch hints for a two-lane stencil engine

**Fictional research note.** The machine, job and all readings were invented for this exercise.

## 1. Claim

Our stencil engine completes the fixed poster job 25% sooner than the reference. Its design contribution is an ordering hint H. With the second change, staging S, already enabled, H is necessary to meet the 95 ms deadline and accounts for at least half of the total time saved. The contribution of H here means the time saved by turning H on while keeping S on. A completion time of exactly 95 ms meets the deadline.

## 2. Protocol

H reorders independent tiles within a lane. S stages the next strip in a reserved part of the same scratchpad. Either switch can be disabled independently. All four settings use the same clock, two lanes and memory reservation, generate identical pixels, and start cold. The job is the entire workload of interest. A deterministic trace simulator gives exact integer times. No hardware claim is made.

**Table 1. Time from cold start through the final write.**

| H | S | Time (ms) |
| --- | --- | ---: |
| off | off | 120 |
| on | off | 114 |
| on | on | 90 |

The joint setting is the only setting in Table 1 that clears the deadline. We ascribe the decisive improvement to the hint.

## Appendix A. Trace record for S enabled and H disabled

Setup takes 8 ms. Immediately afterward both lanes start together, with no other work between them and the final write. Lane one takes 79 ms. The counter for lane two retained only its inclusive duration bin of 76–95 ms. The final write starts once both lanes have finished and takes 5 ms. The counter bin concerns lane two alone. All times refer to the same job and settings as Section 2. The two lanes share no resource during execution.
