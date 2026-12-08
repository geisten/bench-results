# Current GPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 5213.74 ± 21.27 | 2277.52 ± 5.02 | +128.92% | 89.36 ± 0.03 | 85.05 ± 0.07 | +5.06% |
| 256 | 6914.43 ± 26.62 | 2877.91 ± 2.17 | +140.26% | 89.08 ± 0.03 | 84.80 ± 0.06 | +5.05% |
| 512 | 7668.57 ± 7.70 | 2824.32 ± 1.57 | +171.52% | 88.33 ± 0.03 | 84.38 ± 0.08 | +4.68% |
| 1024 | 7946.27 ± 5.00 | 2776.87 ± 1.81 | +186.16% | 87.82 ± 0.04 | 83.43 ± 0.16 | +5.26% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
