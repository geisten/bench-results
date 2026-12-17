# Current GPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `f684c76f66b1`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 5190.17 ± 19.49 | 2265.99 ± 3.34 | +129.05% | 88.83 ± 0.07 | 84.56 ± 0.16 | +5.05% |
| 256 | 6912.10 ± 12.15 | 2876.36 ± 4.14 | +140.31% | 88.54 ± 0.03 | 84.22 ± 0.17 | +5.14% |
| 512 | 7650.53 ± 7.43 | 2822.66 ± 2.25 | +171.04% | 87.81 ± 0.08 | 83.60 ± 0.22 | +5.03% |
| 1024 | 7926.37 ± 4.39 | 2774.41 ± 2.95 | +185.70% | 87.35 ± 0.04 | 82.84 ± 0.16 | +5.45% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
