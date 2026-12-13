# Current GPU head-to-head: geist vs llama.cpp

Model: `llama-3.2-3b-Q4_K_M.gguf` (`6c1a2b41161032677be168d354123594c0e6e67d2b9227c84f296ad037c728ff`)

geist `344d1084dd8f`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 2048.38 ± 3.37 | 2095.70 ± 1.96 | -2.26% | 71.71 ± 0.07 | 70.13 ± 0.09 | +2.25% |
| 256 | 2294.33 ± 1.93 | 2226.36 ± 3.37 | +3.05% | 71.16 ± 0.03 | 69.80 ± 0.07 | +1.95% |
| 512 | 2286.69 ± 1.01 | 2141.64 ± 4.27 | +6.77% | 70.17 ± 0.10 | 68.78 ± 0.08 | +2.02% |
| 1024 | 2224.60 ± 2.20 | 2096.61 ± 1.06 | +6.10% | 68.31 ± 0.10 | 67.16 ± 0.02 | +1.72% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
