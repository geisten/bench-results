# Current GPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `f684c76f66b1`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 5172.79 ± 28.14 | 2269.57 ± 3.07 | +127.92% | 88.94 ± 0.07 | 84.88 ± 0.04 | +4.79% |
| 256 | 6892.20 ± 24.85 | 2877.41 ± 2.18 | +139.53% | 88.71 ± 0.01 | 84.49 ± 0.07 | +4.99% |
| 512 | 7648.81 ± 10.01 | 2824.49 ± 1.39 | +170.80% | 87.96 ± 0.03 | 83.78 ± 0.21 | +4.99% |
| 1024 | 7926.25 ± 5.99 | 2772.68 ± 1.70 | +185.87% | 87.45 ± 0.02 | 82.97 ± 0.21 | +5.41% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
