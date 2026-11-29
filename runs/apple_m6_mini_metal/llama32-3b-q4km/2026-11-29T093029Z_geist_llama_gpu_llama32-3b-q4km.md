# Current GPU head-to-head: geist vs llama.cpp

Model: `llama-3.2-3b-Q4_K_M.gguf` (`6c1a2b41161032677be168d354123594c0e6e67d2b9227c84f296ad037c728ff`)

geist `818f2c0509b2`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 2029.12 ± 1.62 | 2086.67 ± 3.99 | -2.76% | 70.80 ± 0.02 | 69.34 ± 0.06 | +2.11% |
| 256 | 2281.41 ± 5.46 | 2212.90 ± 1.81 | +3.10% | 70.29 ± 0.02 | 68.91 ± 0.08 | +2.00% |
| 512 | 2274.06 ± 1.92 | 2128.36 ± 1.51 | +6.85% | 69.35 ± 0.03 | 67.98 ± 0.03 | +2.02% |
| 1024 | 2211.63 ± 1.41 | 2081.66 ± 1.50 | +6.24% | 67.43 ± 0.02 | 66.36 ± 0.02 | +1.61% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
