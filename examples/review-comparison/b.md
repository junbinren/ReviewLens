# Design B · Streaming line inspection

Synthetic design. The target conveyor controller requires an interval of at most **4 ms** and at most **64 KiB** of peak working memory in a single mode. The test trace, required output, clock, device and measurement boundaries match Design A.

**Table B.** The sole mode has a worst-case interval on this trace of 3.8 ms after warm-up. Peak working memory is 60 KiB including all live buffers.

No bound for unseen traces is claimed.
