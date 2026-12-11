# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `ba497de157ee`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1000.00 ± 0.69 | 930.75 ± 2.18 | +7.44% | 147.48 ± 0.06 | 135.98 ± 0.09 | +8.46% |
| 256 | 994.18 ± 0.59 | 911.55 ± 4.68 | +9.07% | 146.24 ± 0.13 | 134.04 ± 0.16 | +9.10% |
| 512 | 980.35 ± 0.25 | 892.91 ± 1.29 | +9.79% | 143.39 ± 0.14 | 132.91 ± 0.07 | +7.88% |
| 1024 | 947.91 ± 0.69 | 868.15 ± 1.00 | +9.19% | 138.35 ± 0.12 | 130.77 ± 0.07 | +5.80% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
