# Current GPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 5192.80 ± 16.06 | 2262.30 ± 5.37 | +129.54% | 88.85 ± 0.03 | 84.49 ± 0.10 | +5.16% |
| 256 | 6906.88 ± 15.59 | 2873.31 ± 2.84 | +140.38% | 88.53 ± 0.06 | 84.02 ± 0.30 | +5.36% |
| 512 | 7649.95 ± 7.65 | 2822.94 ± 1.72 | +170.99% | 87.81 ± 0.04 | 83.63 ± 0.14 | +5.00% |
| 1024 | 7924.93 ± 9.39 | 2774.89 ± 2.14 | +185.59% | 87.31 ± 0.06 | 82.88 ± 0.16 | +5.34% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
