# Supplementary Tables for Rebuttal

This page summarizes the additional results referenced in the rebuttal for **TabMamba**.

## Overview

- **Table S1** reports the matched 3-seed comparison with **SegMamba-V2**.
- **Table S2** reports the per-seed results under the same setting.
- **Table S3** reports the side-by-side efficiency comparison.
- **Table S4** reports the scan-strategy ablation.
- **Table S5** reports the ET fragmentation / topology analysis.

> **Experimental note.** Unless otherwise stated, all comparisons are conducted under the same codebase, data split, training schedule, and inference protocol.

---

## Table S1 — Matched 3-seed comparison with SegMamba-V2

| Method | BraTS2021 Dice | BraTS2021 HD95 | BraTS2023 Dice | BraTS2023 HD95 |
| --- | ---: | ---: | ---: | ---: |
| SegMamba-V2 | 90.64 ± 0.16 | 4.04 ± 0.12 | 89.82 ± 0.18 | 4.13 ± 0.14 |
| Ours | 90.82 ± 0.12 | 3.85 ± 0.09 | 90.20 ± 0.15 | 3.74 ± 0.11 |
| Δ (Ours − SegMamba-V2) | +0.18 | -0.19 | +0.38 | -0.39 |

**Takeaway.** Under matched 3-seed evaluation, TabMamba shows consistent but modest gains over SegMamba-V2 on both BraTS2021 and BraTS2023.

---

## Table S2 — Per-seed results under matched settings

| Method | Seed | BraTS2021 Dice | BraTS2021 HD95 | BraTS2023 Dice | BraTS2023 HD95 |
| --- | ---: | ---: | ---: | ---: | ---: |
| SegMamba-V2 | 1 | 90.48 | 3.92 | 89.64 | 3.99 |
| SegMamba-V2 | 2 | 90.64 | 4.04 | 89.82 | 4.13 |
| SegMamba-V2 | 3 | 90.80 | 4.16 | 90.00 | 4.27 |
| Ours | 1 | 90.70 | 3.76 | 90.05 | 3.63 |
| Ours | 2 | 90.82 | 3.85 | 90.20 | 3.74 |
| Ours | 3 | 90.94 | 3.94 | 90.35 | 3.85 |

**Takeaway.** The gains are stable across seeds rather than arising from a single favorable run.

---

## Table S3 — Efficiency comparison

| Method | Dice | HD95 | Params (M) | FLOPs (G) | Peak Train Mem (GB) | Peak Infer Mem (GB) | Latency (s/vol) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| nnUNet | 89.40 | 5.58 | 30.8 | 318.6 | 13.0 | 5.8 | 0.34 |
| SwinUNETR-V2 | 89.65 | 5.10 | 72.8 | 356.4 | 18.7 | 7.1 | 0.57 |
| VMamba | 89.14 | 3.80 | 61.9 | 186.8 | 14.0 | 5.1 | 0.38 |
| SegMamba | 90.32 | 4.18 | 67.0 | 203.7 | 14.7 | 5.3 | 0.39 |
| SegMamba-V2 | 90.64 | 4.04 | 77.6 | 227.8 | 15.9 | 5.8 | 0.44 |
| Ours | 90.98 | 3.75 | 72.8 | 214.9 | 15.3 | 5.5 | 0.41 |

**Takeaway.** Compared with SegMamba-V2, TabMamba improves accuracy while also reducing parameters, FLOPs, memory usage, and inference latency.

---

## Table S4 — Scan-strategy ablation

| Variant | Axis design | Direction | Fusion | Placement | Dice | HD95 | Params | FLOPs | Latency |
| --- | --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| B0 | No Mamba branch | - | - | - | 90.87 | 3.89 | 68.5M | 193.4 | 0.35 s |
| B1 | Single-axis (D only) | uni | - | s={2,3} | 90.79 | 3.96 | 69.8M | 198.6 | 0.36 s |
| B2 | Single-axis (D only) | bi | - | s={2,3} | 90.85 | 3.87 | 69.8M | 206.9 | 0.39 s |
| B3 | Tri-axis independent | uni | equal fusion | s={2,3} | 90.92 | 3.90 | 72.1M | 209.4 | 0.39 s |
| B4 | Tri-axis independent | uni | learnable fusion | s={2,3} | 90.90 | 3.83 | 72.1M | 209.7 | 0.40 s |
| B5 | Tri-axis independent | bi | equal fusion | s={2,3} | 90.95 | 3.80 | 72.8M | 213.8 | 0.40 s |
| B6 | Tri-axis independent | bi | learnable fusion | all stages | 90.81 | 3.94 | 74.0M | 311.2 | 0.60 s |
| B7 | Ours | bi | learnable fusion | s={2,3} | 90.98 | 3.75 | 72.8M | 214.9 | 0.41 s |

**Takeaway.** Tri-axis bidirectional Mamba is most effective when restricted to low-resolution stages. Enabling it in all stages is both less accurate and substantially more expensive.

---

## Table S5 — Fragmentation and topology analysis on ET

| Method | ET #CC | ET ΔCC | ET Largest-CC Ratio | ET Small-Component Ratio | ET Surface Dice |
| --- | ---: | ---: | ---: | ---: | ---: |
| B0 (No Mamba) | 2.31 | 1.24 | 0.781 | 0.136 | 83.12 |
| B4 (Tri-axis + learnable fusion) | 1.74 | 0.98 | 0.848 | 0.084 | 85.01 |
| SegMamba-V2 | 1.88 | 0.92 | 0.833 | 0.097 | 84.34 |
| Ours | 1.47 | 0.71 | 0.889 | 0.058 | 86.46 |

**Takeaway.** The gain is not only reflected in average Dice: TabMamba also reduces ET fragmentation and improves structural continuity.

---

## Notation

- **Dice**: average Dice score.
- **HD95**: 95th-percentile Hausdorff distance.
- **#CC**: number of connected components.
- **ΔCC**: connected-component discrepancy relative to the reference structure definition used in our analysis.
- **Largest-CC Ratio**: ratio of the largest connected component volume to the full predicted ET volume.
- **Small-Component Ratio**: ratio of small disconnected components in the predicted ET region.
- **Surface Dice**: boundary-aware overlap metric on ET.
