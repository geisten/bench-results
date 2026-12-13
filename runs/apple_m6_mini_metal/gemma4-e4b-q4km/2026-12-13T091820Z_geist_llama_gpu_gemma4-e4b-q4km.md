# Current GPU head-to-head: geist vs llama.cpp

Model: `gemma4-e4b-Q4_K_M.gguf` (`85a896a047553e842f25297ee5b031d64ff30147d9c4af17b1e4b394cd1fab87`)

geist `344d1084dd8f`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1941.47 ± 6.01 | 1312.51 ± 0.83 | +47.92% | 45.89 ± 0.01 | 45.08 ± 0.03 | +1.79% |
| 256 | 2360.89 ± 2.67 | 1421.42 ± 1.11 | +66.09% | 45.74 ± 0.03 | 44.87 ± 0.02 | +1.95% |
| 512 | 2461.89 ± 2.28 | 1402.44 ± 0.57 | +75.54% | 45.40 ± 0.01 | 44.68 ± 0.04 | +1.63% |
| 1024 | 2492.10 ± 2.98 | 1390.83 ± 1.11 | +79.18% | 45.21 ± 0.02 | 44.35 ± 0.06 | +1.93% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
