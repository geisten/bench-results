# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 992.18 ± 1.04 | 925.91 ± 1.26 | +7.16% | 142.13 ± 0.17 | 134.07 ± 0.36 | +6.01% |
| 256 | 985.71 ± 0.64 | 902.61 ± 3.65 | +9.21% | 141.37 ± 0.09 | 132.08 ± 0.36 | +7.03% |
| 512 | 971.85 ± 0.78 | 875.82 ± 8.46 | +10.97% | 139.05 ± 0.15 | 131.21 ± 0.14 | +5.97% |
| 1024 | 939.85 ± 0.62 | 856.65 ± 6.98 | +9.71% | 134.16 ± 0.30 | 129.16 ± 0.22 | +3.87% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
