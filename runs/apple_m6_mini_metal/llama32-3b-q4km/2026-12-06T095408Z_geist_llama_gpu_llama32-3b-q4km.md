# Current GPU head-to-head: geist vs llama.cpp

Model: `llama-3.2-3b-Q4_K_M.gguf` (`6c1a2b41161032677be168d354123594c0e6e67d2b9227c84f296ad037c728ff`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 2010.22 ± 4.43 | 2072.53 ± 7.18 | -3.01% | 69.99 ± 0.06 | 67.82 ± 0.07 | +3.19% |
| 256 | 2277.68 ± 4.85 | 2204.88 ± 6.94 | +3.30% | 69.52 ± 0.11 | 67.37 ± 0.12 | +3.19% |
| 512 | 2268.89 ± 2.31 | 2126.86 ± 5.13 | +6.68% | 68.54 ± 0.06 | 66.43 ± 0.16 | +3.18% |
| 1024 | 2206.52 ± 2.07 | 2082.47 ± 1.48 | +5.96% | 66.67 ± 0.06 | 64.94 ± 0.07 | +2.66% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
