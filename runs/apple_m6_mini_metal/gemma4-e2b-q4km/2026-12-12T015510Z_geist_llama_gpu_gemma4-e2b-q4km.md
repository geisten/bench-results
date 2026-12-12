# Current GPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `344d1084dd8f`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 5187.23 ± 9.58 | 2270.73 ± 5.78 | +128.44% | 88.57 ± 0.02 | 84.24 ± 0.07 | +5.13% |
| 256 | 6898.22 ± 16.21 | 2873.83 ± 2.54 | +140.04% | 88.30 ± 0.04 | 83.92 ± 0.13 | +5.22% |
| 512 | 7643.16 ± 8.45 | 2824.38 ± 1.78 | +170.61% | 87.61 ± 0.03 | 83.37 ± 0.08 | +5.08% |
| 1024 | 7916.81 ± 8.82 | 2772.03 ± 1.95 | +185.60% | 87.09 ± 0.05 | 82.58 ± 0.08 | +5.47% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
