# Design A · Buffered line inspection

Synthetic design. A conveyor controller requires one inspected line every **4 ms or less**, with at most **64 KiB** of working memory. Both limits must hold in the same mode. All modes produce the same required output on a shared test trace. Both designs use the same clock and device. The intervals below are measured worst-case intervals on this trace after warm-up, and memory includes all live buffers.

**Table A.** The modes cannot switch during operation.

| Mode | Interval | Peak working memory |
| --- | ---: | ---: |
| Compact | 5.0 ms | 40 KiB |
| Wide | 2.5 ms | 80 KiB |

The design summary advertises a 2.5 ms minimum interval and a 40 KiB minimum footprint across its modes.
