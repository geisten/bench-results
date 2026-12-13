# Current GPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `344d1084dd8f`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 5215.56 ± 24.01 | 2279.08 ± 3.92 | +128.84% | 89.55 ± 0.04 | 85.47 ± 0.08 | +4.77% |
| 256 | 6921.91 ± 27.81 | 2880.53 ± 3.68 | +140.30% | 89.29 ± 0.04 | 85.24 ± 0.06 | +4.74% |
| 512 | 7678.81 ± 5.18 | 2826.99 ± 2.68 | +171.62% | 88.56 ± 0.07 | 84.65 ± 0.20 | +4.62% |
| 1024 | 7950.53 ± 7.32 | 2780.16 ± 1.67 | +185.97% | 88.02 ± 0.07 | 83.60 ± 0.35 | +5.28% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
