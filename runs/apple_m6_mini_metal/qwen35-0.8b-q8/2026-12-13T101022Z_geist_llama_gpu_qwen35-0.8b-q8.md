# Current GPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `344d1084dd8f`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 6284.68 ± 23.64 | 5283.66 ± 9.41 | +18.95% | 164.61 ± 0.10 | 152.09 ± 0.30 | +8.24% |
| 256 | 7718.28 ± 30.03 | 6470.50 ± 7.40 | +19.28% | 164.37 ± 0.11 | 147.92 ± 0.27 | +11.12% |
| 512 | 7903.19 ± 7.38 | 6274.32 ± 82.60 | +25.96% | 163.71 ± 0.07 | 147.22 ± 0.18 | +11.20% |
| 1024 | 7896.60 ± 9.82 | 6343.59 ± 72.75 | +24.48% | 162.44 ± 0.10 | 145.69 ± 0.51 | +11.50% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
