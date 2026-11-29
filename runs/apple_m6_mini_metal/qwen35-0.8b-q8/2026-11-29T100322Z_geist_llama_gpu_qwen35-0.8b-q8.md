# Current GPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `818f2c0509b2`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 6128.52 ± 32.11 | 5199.68 ± 27.52 | +17.86% | 162.80 ± 0.12 | 149.53 ± 0.52 | +8.88% |
| 256 | 7632.00 ± 11.83 | 6375.45 ± 10.22 | +19.71% | 162.57 ± 0.19 | 146.14 ± 0.46 | +11.24% |
| 512 | 7825.52 ± 5.86 | 6268.09 ± 14.75 | +24.85% | 161.96 ± 0.15 | 145.82 ± 0.22 | +11.07% |
| 1024 | 7819.72 ± 4.03 | 6352.51 ± 21.95 | +23.10% | 160.72 ± 0.10 | 144.26 ± 0.61 | +11.41% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
