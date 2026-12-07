# Native Qdrant 1.20.2 vs Veortex query/gallery — TQ4 B=1 Matrix (Qdrant 1.20.2 base, 4 December 2026)

Campaign: `tq4-h2h-20261204t095653z` | Status: **`COMPLETED`** (`135/135` accepted B1 cells) | Exported: `2026-12-07T01:54:38.315492+00:00`

- **Profile:** `TQ4` (`rescore=True`, `oversampling=4.0`, `QDRANT_VEORTEX_TQ_QUERY_BYTES=1`, `truth_mode=f32_exact`, 3 shared vCPUs/node, zero pinning)
- **Curated artifacts:** [JSON](tq4-query-gallery-v1202-20261204.json) | [CSV](tq4-query-gallery-v1202-20261204.csv)
- Each cell shows **`HTTP req/s; p95 / p99 ms`** (`pending` = not measured; `rejected` = cell failed its gate; zero interpolation).

## Accuracy & Oracle Gates (1,024 Queries / Category)

| Arm | Category | Round | Parity Passed | Exact FP32 Recall@10 |
|---|---|---|---:|---:|
| `native_1202` | No filter / no payload | b1 | 1024/1024 (fail=0) | 1.000000 |
| `native_1202` | Payload only | b1 | 1024/1024 (fail=0) | 1.000000 |
| `native_1202` | Active filter / no payload (90%) | b1 | 1024/1024 (fail=0) | 1.000000 |
| `native_1202` | Active filter + payload (90%) | b1 | 1024/1024 (fail=0) | 1.000000 |
| `native_1202` | Active + position + exclusion / payload (~9%) | b1 | 1024/1024 (fail=0) | 1.000000 |
| `veortex_query` | No filter / no payload | b1 | 1024/1024 (fail=0) | 1.000000 |
| `veortex_query` | Payload only | b1 | 1024/1024 (fail=0) | 1.000000 |
| `veortex_query` | Active filter / no payload (90%) | b1 | 1024/1024 (fail=0) | 1.000000 |
| `veortex_query` | Active filter + payload (90%) | b1 | 1024/1024 (fail=0) | 1.000000 |
| `veortex_query` | Active + position + exclusion / payload (~9%) | b1 | 1024/1024 (fail=0) | 1.000000 |
| `veortex_gallery` | No filter / no payload | b1 | 1024/1024 (fail=0) | 1.000000 |
| `veortex_gallery` | Payload only | b1 | 1024/1024 (fail=0) | 1.000000 |
| `veortex_gallery` | Active filter / no payload (90%) | b1 | 1024/1024 (fail=0) | 1.000000 |
| `veortex_gallery` | Active filter + payload (90%) | b1 | 1024/1024 (fail=0) | 1.000000 |
| `veortex_gallery` | Active + position + exclusion / payload (~9%) | b1 | 1024/1024 (fail=0) | 1.000000 |
| `native_1202` | No filter / no payload | batch_gt_1 | 1024/1024 (fail=0) | 1.000000 |
| `native_1202` | Payload only | batch_gt_1 | 1024/1024 (fail=0) | 1.000000 |
| `native_1202` | Active filter / no payload (90%) | batch_gt_1 | 1024/1024 (fail=0) | 1.000000 |
| `native_1202` | Active filter + payload (90%) | batch_gt_1 | 1024/1024 (fail=0) | 1.000000 |
| `native_1202` | Active + position + exclusion / payload (~9%) | batch_gt_1 | 1024/1024 (fail=0) | 1.000000 |
| `veortex_query` | No filter / no payload | batch_gt_1 | 1024/1024 (fail=0) | 1.000000 |
| `veortex_query` | Payload only | batch_gt_1 | 1024/1024 (fail=0) | 1.000000 |
| `veortex_query` | Active filter / no payload (90%) | batch_gt_1 | 1024/1024 (fail=0) | 1.000000 |
| `veortex_query` | Active filter + payload (90%) | batch_gt_1 | 1024/1024 (fail=0) | 1.000000 |
| `veortex_query` | Active + position + exclusion / payload (~9%) | batch_gt_1 | 1024/1024 (fail=0) | 1.000000 |
| `veortex_gallery` | No filter / no payload | batch_gt_1 | 1024/1024 (fail=0) | 1.000000 |
| `veortex_gallery` | Payload only | batch_gt_1 | 1024/1024 (fail=0) | 1.000000 |
| `veortex_gallery` | Active filter / no payload (90%) | batch_gt_1 | 1024/1024 (fail=0) | 1.000000 |
| `veortex_gallery` | Active filter + payload (90%) | batch_gt_1 | 1024/1024 (fail=0) | 1.000000 |
| `veortex_gallery` | Active + position + exclusion / payload (~9%) | batch_gt_1 | 1024/1024 (fail=0) | 1.000000 |

### No filter / no payload

| Concurrency | Native 1.20.2 (`native_1202`) | Veortex `query-split` | Veortex `gallery-split` |
|---|---:|---:|---:|
| C1 | 27.29; 39.56 / 47.71 | 16.18; 66.36 / 77.04 | 21.50; 48.96 / 49.94 |
| C4 | 86.13; 57.47 / 61.52 | 61.12; 70.95 / 78.91 | 79.78; 53.46 / 55.71 |
| C16 | 85.86; 221.45 / 288.50 | 232.24; 75.81 / 80.56 | 287.82; 59.92 / 62.76 |
| C32 | 85.69; 486.25 / 583.93 | 414.73; 83.88 / 94.96 | 475.16; 72.19 / 76.42 |
| C64 | 84.46; 857.82 / 1,015.42 | 678.76; 102.72 / 113.77 | 729.25; 94.18 / 99.85 |
| C128 | 82.58; 1,894.90 / 2,155.06 | 1,124.47; 132.23 / 169.63 | 937.92; 148.57 / 155.28 |
| C256 | 81.15; 3,623.42 / 4,201.92 | 1,348.05; 233.54 / 256.01 | 1,194.10; 232.41 / 242.41 |
| C384 | 77.22; 5,329.04 / 6,736.14 | 1,600.11; 344.93 / 384.04 | 1,363.38; 394.88 / 413.65 |
| C512 | 78.38; 7,569.81 / 12,426.04 | 1,700.32; 411.58 / 452.53 | 1,427.47; 424.47 / 440.39 |

### Payload only

| Concurrency | Native 1.20.2 (`native_1202`) | Veortex `query-split` | Veortex `gallery-split` |
|---|---:|---:|---:|
| C1 | 26.50; 40.77 / 48.39 | 16.38; 64.93 / 71.54 | 22.10; 47.13 / 48.44 |
| C4 | 79.81; 69.47 / 73.82 | 61.13; 71.04 / 87.57 | 75.94; 64.99 / 69.89 |
| C16 | 80.25; 239.64 / 292.81 | 232.58; 74.85 / 80.75 | 259.19; 79.84 / 86.71 |
| C32 | 80.36; 450.81 / 537.30 | 407.94; 85.80 / 95.78 | 319.18; 113.67 / 118.98 |
| C64 | 79.24; 915.63 / 1,046.07 | 677.12; 103.62 / 109.86 | 479.71; 144.80 / 148.55 |
| C128 | 77.20; 1,846.00 / 2,038.52 | 1,130.43; 141.57 / 169.36 | 754.82; 202.39 / 212.17 |
| C256 | 77.80; 4,134.73 / 5,050.93 | 1,297.57; 253.31 / 276.73 | 1,135.95; 244.30 / 252.62 |
| C384 | 77.19; 5,961.61 / 6,119.39 | 1,460.20; 398.36 / 457.35 | 1,264.11; 410.90 / 438.42 |
| C512 | 76.74; 7,282.99 / 7,873.51 | 1,528.17; 493.73 / 545.63 | 1,342.42; 451.38 / 466.18 |

### Active filter / no payload (90%)

| Concurrency | Native 1.20.2 (`native_1202`) | Veortex `query-split` | Veortex `gallery-split` |
|---|---:|---:|---:|
| C1 | 20.51; 55.58 / 63.60 | 14.19; 74.06 / 79.78 | 17.85; 58.85 / 62.34 |
| C4 | 66.53; 79.58 / 87.16 | 52.39; 81.38 / 100.56 | 67.75; 61.99 / 66.27 |
| C16 | 66.06; 319.53 / 370.52 | 197.29; 87.04 / 104.22 | 245.44; 69.29 / 73.00 |
| C32 | 65.62; 620.06 / 776.79 | 365.96; 93.62 / 99.38 | 437.00; 78.72 / 82.04 |
| C64 | 65.27; 1,353.84 / 1,525.13 | 667.29; 104.03 / 112.01 | 712.46; 96.08 / 101.09 |
| C128 | 66.10; 2,367.74 / 2,683.36 | 1,108.46; 135.58 / 157.08 | 938.22; 147.82 / 154.73 |
| C256 | 65.43; 4,142.74 / 5,047.54 | 1,309.62; 245.98 / 261.94 | 1,164.91; 233.32 / 239.91 |
| C384 | 65.18; 6,633.93 / 7,706.61 | 1,538.58; 363.49 / 399.99 | 1,282.44; 426.54 / 488.59 |
| C512 | 63.79; 8,644.54 / 10,310.31 | 1,622.44; 442.05 / 495.31 | 855.88; 784.83 / 813.55 |

### Active filter + payload (90%)

| Concurrency | Native 1.20.2 (`native_1202`) | Veortex `query-split` | Veortex `gallery-split` |
|---|---:|---:|---:|
| C1 | 21.19; 51.09 / 56.04 | 14.05; 75.65 / 86.97 | 13.10; 83.28 / 90.04 |
| C4 | 64.88; 82.68 / 88.52 | 51.73; 83.64 / 100.43 | 61.32; 76.90 / 87.08 |
| C16 | 67.45; 282.61 / 357.88 | 197.28; 88.60 / 105.97 | 230.82; 74.86 / 79.20 |
| C32 | 68.25; 523.82 / 674.63 | 364.24; 97.26 / 112.40 | 435.96; 78.52 / 81.57 |
| C64 | 67.94; 1,098.87 / 1,323.92 | 661.71; 104.49 / 109.57 | 703.01; 100.11 / 105.13 |
| C128 | 66.56; 2,222.51 / 2,610.84 | 1,109.99; 137.12 / 155.14 | 855.46; 178.30 / 192.16 |
| C256 | 67.03; 4,049.10 / 5,494.90 | 1,267.84; 262.64 / 281.82 | 1,064.89; 277.14 / 285.92 |
| C384 | 66.06; 5,966.15 / 6,164.95 | 1,402.72; 427.79 / 484.00 | 790.55; 738.10 / 787.23 |
| C512 | 65.35; 11,260.40 / 12,171.07 | 1,455.91; 501.49 / 575.52 | 822.77; 844.41 / 872.59 |

### Active + position + exclusion / payload (~9%)

| Concurrency | Native 1.20.2 (`native_1202`) | Veortex `query-split` | Veortex `gallery-split` |
|---|---:|---:|---:|
| C1 | 78.92; 13.98 / 14.50 | 49.36; 21.95 / 23.87 | 28.72; 37.87 / 41.80 |
| C4 | 280.85; 18.42 / 20.31 | 189.95; 23.33 / 26.04 | 115.59; 39.64 / 42.73 |
| C16 | 331.82; 63.78 / 77.66 | 717.14; 25.56 / 27.74 | 489.06; 38.07 / 39.99 |
| C32 | 309.03; 123.81 / 149.14 | 1,410.34; 29.64 / 32.63 | 896.62; 41.07 / 43.90 |
| C64 | 319.39; 226.70 / 256.76 | 2,611.40; 31.06 / 36.80 | 1,323.12; 53.88 / 58.56 |
| C128 | 327.40; 428.41 / 481.24 | 2,661.74; 72.54 / 86.56 | 2,113.66; 77.52 / 90.59 |
| C256 | 320.64; 864.22 / 928.87 | 2,742.24; 139.59 / 165.86 | 2,395.89; 153.04 / 173.42 |
| C384 | 324.76; 1,298.37 / 2,118.22 | 2,714.37; 207.89 / 244.07 | 2,469.51; 216.44 / 249.10 |
| C512 | 334.64; 1,638.50 / 2,521.02 | 2,714.60; 273.78 / 324.10 | 2,413.62; 293.26 / 338.44 |
