# Current GPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `ba497de157ee`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 5169.11 ± 29.70 | 2271.86 ± 4.20 | +127.53% | 88.82 ± 0.06 | 84.65 ± 0.05 | +4.92% |
| 256 | 6871.55 ± 35.33 | 2877.54 ± 1.12 | +138.80% | 88.51 ± 0.06 | 84.24 ± 0.12 | +5.07% |
| 512 | 7617.41 ± 34.83 | 2824.25 ± 3.28 | +169.71% | 87.35 ± 0.49 | 83.73 ± 0.10 | +4.31% |
| 1024 | 7896.82 ± 20.36 | 2771.84 ± 1.65 | +184.89% | 87.30 ± 0.10 | 82.95 ± 0.08 | +5.25% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
