# Native Qdrant 1.20.2 vs Veortex query/gallery — TQ2 B=1 Matrix (Qdrant 1.20.2 base, 4 December 2026)

Campaign: `tq2-h2h-20261204t133043z` | Status: **`FAILED`** (`52/135` accepted B1 cells) | Exported: `2026-12-07T01:54:38.461620+00:00`

- **Profile:** `TQ2` (`rescore=True`, `oversampling=176.7`, `QDRANT_VEORTEX_TQ_QUERY_BYTES=1`, `truth_mode=f32_exact`, 3 shared vCPUs/node, zero pinning)
- **Curated artifacts:** [JSON](tq2-query-gallery-v1202-20261204.json) | [CSV](tq2-query-gallery-v1202-20261204.csv)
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

### No filter / no payload

| Concurrency | Native 1.20.2 (`native_1202`) | Veortex `query-split` | Veortex `gallery-split` |
|---|---:|---:|---:|
| C1 | 28.28; 48.42 / 49.78 | 13.42; 85.19 / 87.24 | pending |
| C4 | 76.72; 70.41 / 79.49 | 50.96; 91.89 / 98.73 | pending |
| C16 | 69.17; 287.43 / 332.76 | 252.03; 92.05 / 95.66 | pending |
| C32 | 62.78; 571.94 / 689.71 | 457.36; 99.70 / 103.78 | pending |
| C64 | 64.28; 1,125.95 / 1,554.76 | 709.61; 103.97 / 121.86 | pending |
| C128 | 61.61; 2,264.14 / 2,426.40 | 737.96; 199.11 / 214.87 | pending |
| C256 | 62.92; 4,741.82 / 5,332.96 | 822.07; 351.87 / 372.12 | pending |
| C384 | 63.06; 10,304.09 / 10,528.89 | rejected: 167,717 HTTP 429 (708.67 ok req/s) | pending |
| C512 | 65.45; 8,706.45 / 8,906.36 | pending | pending |

### Payload only

| Concurrency | Native 1.20.2 (`native_1202`) | Veortex `query-split` | Veortex `gallery-split` |
|---|---:|---:|---:|
| C1 | 22.72; 50.16 / 51.67 | pending | pending |
| C4 | 82.82; 68.58 / 79.57 | pending | pending |
| C16 | 80.17; 246.30 / 301.82 | pending | pending |
| C32 | 77.36; 508.70 / 560.03 | pending | pending |
| C64 | 82.97; 895.04 / 1,159.33 | pending | pending |
| C128 | 83.50; 1,839.21 / 2,696.54 | pending | pending |
| C256 | 84.01; 4,019.03 / 5,160.35 | pending | pending |
| C384 | 83.91; 6,179.15 / 6,491.30 | pending | pending |
| C512 | 75.06; 8,691.03 / 8,915.31 | pending | pending |

### Active filter / no payload (90%)

| Concurrency | Native 1.20.2 (`native_1202`) | Veortex `query-split` | Veortex `gallery-split` |
|---|---:|---:|---:|
| C1 | 13.97; 74.89 / 76.26 | pending | pending |
| C4 | 43.69; 114.86 / 126.41 | pending | pending |
| C16 | 44.68; 407.12 / 490.99 | pending | pending |
| C32 | 45.79; 779.43 / 844.39 | pending | pending |
| C64 | 46.39; 1,538.30 / 2,177.81 | pending | pending |
| C128 | 57.47; 2,955.12 / 3,957.38 | pending | pending |
| C256 | 43.08; 8,953.24 / 10,701.33 | pending | pending |
| C384 | 58.26; 7,924.12 / 9,085.55 | pending | pending |
| C512 | 45.63; 13,631.93 / 14,660.82 | pending | pending |

### Active filter + payload (90%)

| Concurrency | Native 1.20.2 (`native_1202`) | Veortex `query-split` | Veortex `gallery-split` |
|---|---:|---:|---:|
| C1 | 13.91; 75.58 / 84.13 | pending | pending |
| C4 | 43.13; 117.88 / 127.50 | pending | pending |
| C16 | 43.15; 439.80 / 522.83 | pending | pending |
| C32 | 42.97; 828.77 / 1,151.68 | pending | pending |
| C64 | 42.62; 1,816.99 / 2,330.83 | pending | pending |
| C128 | 42.43; 3,440.89 / 3,779.06 | pending | pending |
| C256 | 41.43; 8,441.95 / 11,260.27 | pending | pending |
| C384 | 42.16; 13,336.82 / 20,412.34 | pending | pending |
| C512 | 40.83; 13,129.25 / 15,115.66 | pending | pending |

### Active + position + exclusion / payload (~9%)

| Concurrency | Native 1.20.2 (`native_1202`) | Veortex `query-split` | Veortex `gallery-split` |
|---|---:|---:|---:|
| C1 | 45.69; 23.78 / 24.37 | pending | pending |
| C4 | 145.83; 35.14 / 37.90 | pending | pending |
| C16 | 146.84; 134.73 / 171.82 | pending | pending |
| C32 | 148.57; 259.13 / 332.37 | pending | pending |
| C64 | 147.79; 470.17 / 522.15 | pending | pending |
| C128 | 151.30; 942.55 / 1,340.72 | pending | pending |
| C256 | 163.05; 1,819.24 / 2,543.67 | pending | pending |
| C384 | 169.43; 2,685.40 / 3,592.77 | pending | pending |
| C512 | 146.90; 3,762.57 / 6,400.49 | pending | pending |
