# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1003.80 ± 0.64 | 922.35 ± 2.03 | +8.83% | 146.69 ± 0.12 | 134.87 ± 0.18 | +8.76% |
| 256 | 996.24 ± 1.50 | 906.34 ± 4.40 | +9.92% | 145.14 ± 0.19 | 132.87 ± 0.30 | +9.23% |
| 512 | 982.37 ± 0.57 | 877.67 ± 2.94 | +11.93% | 142.42 ± 0.28 | 131.77 ± 0.17 | +8.09% |
| 1024 | 949.02 ± 0.94 | 857.69 ± 4.50 | +10.65% | 137.53 ± 0.13 | 129.50 ± 0.26 | +6.20% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
