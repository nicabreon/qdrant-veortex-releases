# Veortex 1.20.3 TQ4 Explicit-Batch Subset: `active_only` Regression Re-check (7 December 2026)

Campaign: `tq4-h2h-20261207t041102z` | Measured: **`9/9` accepted** (`veortex_query` only) | Exported: `2026-12-07T05:11:30.537175+00:00`

- **Purpose:** check whether the v1.20.2 `veortex_query` TQ4 batch regression on the 90% active filter persists on the v1.20.3 base.
- **Profile:** `TQ4` (`rescore=True`, `oversampling=4.0`, `QDRANT_VEORTEX_TQ_QUERY_BYTES=1`, `truth_mode=f32_exact`), 3 shared vCPUs/node, zero pinning; same cluster, dataset and overlay procedure as the [v1.20.2 TQ4 batch matrix](tq4-query-gallery-batch-v1202-20261204.md).
- **Binary:** Veortex `1.20.3` (`12173d1b46677c3b0acd9b9662a96f50485f7c07e3614df1201f3f371b8fc0c7`); Native `qdrant/qdrant:v1.20.3` (`bd63a546369c35508c70a39dac8af8ccf2c02002fa487d8b544e525b7ba45a30`) was used only for the TQ conversion and was not measured in this subset.
- **Accuracy:** `3/3 × 1,024` exact FP32 Top-10 (`f32_recall_at_10 = 1.0`).
- **Run status note:** All 9 planned cells were measured and accepted. The harness then failed its end-of-run cell-count assertion (hard-coded 210 instead of the selected subset), so receipt.json was not finalised; the assertion is fixed in the harness. Post-run checks found no leftover containers, volumes or scratch.
- **Curated artifacts:** [JSON](tq4-query-batch-subset-v1203-20261207.json) | [CSV](tq4-query-batch-subset-v1203-20261207.csv)

| Category | Batch / C | Veortex 1.20.3 `query-split`: HTTP / q/s; p95 / p99 ms | Veortex 1.20.2 `query-split` | Delta q/s |
|---|---|---:|---:|---:|
| **No filter / no payload** | B16 / C4 | 44.33 HTTP / **709.31** q/s; 97.99 / 106.89 | 644.36 q/s; p99 120.70 | `+10.08%` |
| **No filter / no payload** | B64 / C6 | 28.48 HTTP / **1,823.01** q/s; 348.42 / 496.61 | 1,317.63 q/s; p99 550.93 | `+38.36%` |
| **No filter / no payload** | B128 / C6 | 17.13 HTTP / **2,192.37** q/s; 428.02 / 492.49 | 2,045.43 q/s; p99 521.48 | `+7.18%` |
| **Active ~90% / no payload** | B16 / C4 | 37.68 HTTP / **602.82** q/s; 114.68 / 119.12 | 318.85 q/s; p99 209.91 | `+89.06%` |
| **Active ~90% / no payload** | B64 / C6 | 29.43 HTTP / **1,883.47** q/s; 277.63 / 341.18 | 915.40 q/s; p99 685.02 | `+105.75%` |
| **Active ~90% / no payload** | B128 / C6 | 15.62 HTTP / **1,999.20** q/s; 485.93 / 529.51 | 1,110.40 q/s; p99 988.68 | `+80.04%` |
| **Active ~90% + payload** | B16 / C4 | 35.78 HTTP / **572.47** q/s; 120.96 / 137.07 | 318.91 q/s; p99 235.32 | `+79.51%` |
| **Active ~90% + payload** | B64 / C6 | 26.29 HTTP / **1,682.67** q/s; 302.65 / 340.13 | 860.88 q/s; p99 708.34 | `+95.46%` |
| **Active ~90% + payload** | B128 / C6 | 13.89 HTTP / **1,778.04** q/s; 536.77 / 584.50 | 924.78 q/s; p99 1,206.44 | `+92.27%` |
