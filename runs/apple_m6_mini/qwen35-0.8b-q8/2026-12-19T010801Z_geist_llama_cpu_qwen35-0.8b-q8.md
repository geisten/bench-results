# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `299026f6d526`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 998.50 ± 1.25 | 921.25 ± 2.53 | +8.39% | 146.84 ± 0.32 | 135.92 ± 0.08 | +8.04% |
| 256 | 993.06 ± 0.84 | 902.39 ± 5.55 | +10.05% | 145.38 ± 0.27 | 133.94 ± 0.05 | +8.55% |
| 512 | 979.53 ± 0.49 | 890.20 ± 2.31 | +10.03% | 142.75 ± 0.32 | 132.77 ± 0.19 | +7.52% |
| 1024 | 946.48 ± 0.75 | 864.07 ± 1.51 | +9.54% | 137.61 ± 0.22 | 130.69 ± 0.08 | +5.29% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
