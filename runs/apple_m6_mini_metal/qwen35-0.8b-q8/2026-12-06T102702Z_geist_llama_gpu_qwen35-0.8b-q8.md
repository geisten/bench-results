# Current GPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 6137.81 ± 51.06 | 5187.27 ± 27.99 | +18.32% | 162.85 ± 0.09 | 148.99 ± 0.18 | +9.31% |
| 256 | 7655.50 ± 21.17 | 6341.84 ± 13.18 | +20.71% | 162.68 ± 0.13 | 146.12 ± 0.44 | +11.33% |
| 512 | 7843.68 ± 12.12 | 6268.50 ± 16.85 | +25.13% | 162.05 ± 0.07 | 145.23 ± 0.12 | +11.58% |
| 1024 | 7829.76 ± 8.06 | 6291.28 ± 23.59 | +24.45% | 160.83 ± 0.07 | 142.67 ± 1.20 | +12.73% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
