# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 999.67 ± 0.65 | 922.33 ± 2.75 | +8.39% | 144.84 ± 0.18 | 134.53 ± 0.27 | +7.66% |
| 256 | 993.20 ± 0.82 | 902.21 ± 7.01 | +10.09% | 143.69 ± 0.19 | 132.29 ± 0.28 | +8.62% |
| 512 | 979.15 ± 0.52 | 879.75 ± 5.56 | +11.30% | 141.17 ± 0.11 | 131.31 ± 0.12 | +7.51% |
| 1024 | 945.24 ± 0.91 | 853.39 ± 5.22 | +10.76% | 136.16 ± 0.24 | 129.06 ± 0.25 | +5.50% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
