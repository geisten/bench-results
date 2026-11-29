# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `818f2c0509b2`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 986.17 ± 0.86 | 922.52 ± 3.28 | +6.90% | 142.67 ± 0.09 | 133.56 ± 0.22 | +6.83% |
| 256 | 980.07 ± 0.98 | 907.69 ± 7.11 | +7.97% | 141.59 ± 0.18 | 131.57 ± 0.22 | +7.62% |
| 512 | 966.64 ± 0.92 | 882.15 ± 5.26 | +9.58% | 139.31 ± 0.19 | 130.49 ± 0.19 | +6.76% |
| 1024 | 935.45 ± 0.73 | 856.35 ± 7.87 | +9.24% | 134.47 ± 0.09 | 128.62 ± 0.21 | +4.54% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
