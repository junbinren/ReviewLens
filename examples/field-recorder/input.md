# Selecting a recorder for a field session

All devices, specifications and logs in this exercise are fictional.

## Deployment contract

A team must commit to a recorder and one mode before a session starts. There are either 3 or 12 bursts. The count is revealed only after the session. Use the policy in Section 3. All modes provide the same fidelity. Intervals and energies below are exact on the required traces. A burst may be at most 6 ms. Setup happens before the first burst and counts toward energy only. At most 48 KiB may be live at any instant.

## 1. Bench sheet

| Mode | Setup energy (mJ) | Energy per burst (mJ) | Interval (ms) |
| --- | ---: | ---: | ---: |
| Iris | 6 | 8 | 5 |
| Reed | 27 | 5 | 6 |
| Loom | 42 | 3 | 4 |

A session has one setup. Each session incurs one compulsory refresh costing 12 mJ immediately before burst number 9, only in Reed, if that burst occurs. Refresh runs between bursts and does not lengthen the listed intervals. There are no other costs.

## 2. Memory map

Each mode has an 8 KiB controller resident throughout. The scratch areas below exclude it. Setup and capture do not overlap. The two capture areas are live together. Areas are private unless aliasing is explicitly stated. Refresh reuses the setup workspace with capture areas released.

| Mode | Setup scratch (KiB) | Capture input (KiB) | Capture output (KiB) |
| --- | ---: | ---: | ---: |
| Iris | 40 | 12 | 16 |
| Reed | 32 | 20 | 20 |
| Loom | 20 | 24 | 18 |

## 3. Selection policy

Only modes satisfying every hard constraint can enter the comparison. The regret of a mode on a burst count is its energy minus the lowest energy of an eligible mode on that count, allowing the comparator to know the count. Select one fixed mode with the smallest worst regret across both counts. Break any tie with the shorter interval.

A second site follows the same rule but has 50 KiB available. The first site's sales note says that the mode with the least energy on the 12-burst trace should always be selected at 48 KiB. Evaluate the note and both sites.
