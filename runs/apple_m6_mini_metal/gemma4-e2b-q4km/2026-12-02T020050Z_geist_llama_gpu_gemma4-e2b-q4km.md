# Current GPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 5175.89 ± 47.89 | 2248.82 ± 13.64 | +130.16% | 89.24 ± 0.04 | 85.07 ± 0.10 | +4.90% |
| 256 | 6873.87 ± 38.49 | 2855.26 ± 4.56 | +140.74% | 88.96 ± 0.04 | 84.78 ± 0.08 | +4.93% |
| 512 | 7626.37 ± 8.62 | 2801.05 ± 1.79 | +172.27% | 88.24 ± 0.03 | 84.32 ± 0.08 | +4.65% |
| 1024 | 7885.48 ± 9.11 | 2756.10 ± 1.16 | +186.11% | 87.71 ± 0.03 | 83.41 ± 0.15 | +5.16% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
