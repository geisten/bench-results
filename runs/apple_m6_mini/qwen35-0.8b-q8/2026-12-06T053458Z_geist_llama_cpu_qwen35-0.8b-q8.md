# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 996.12 ± 0.51 | 924.20 ± 3.51 | +7.78% | 144.14 ± 0.09 | 134.27 ± 0.17 | +7.35% |
| 256 | 989.72 ± 0.47 | 902.62 ± 5.97 | +9.65% | 142.78 ± 0.45 | 132.26 ± 0.33 | +7.96% |
| 512 | 976.07 ± 0.42 | 882.49 ± 6.80 | +10.60% | 140.77 ± 0.11 | 131.17 ± 0.19 | +7.32% |
| 1024 | 943.58 ± 1.31 | 853.99 ± 7.78 | +10.49% | 135.67 ± 0.05 | 129.15 ± 0.20 | +5.05% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
