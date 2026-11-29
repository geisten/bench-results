# Current CPU head-to-head: geist vs llama.cpp

Model: `gemma4-e4b-Q4_K_M.gguf` (`85a896a047553e842f25297ee5b031d64ff30147d9c4af17b1e4b394cd1fab87`)

geist `818f2c0509b2`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 284.89 ± 0.11 | 142.76 ± 0.06 | +99.56% | 36.92 ± 0.04 | 34.35 ± 0.01 | +7.49% |
| 256 | 290.97 ± 0.15 | 141.88 ± 0.17 | +105.09% | 36.37 ± 0.04 | 33.50 ± 0.01 | +8.55% |
| 512 | 289.03 ± 0.19 | 142.24 ± 0.26 | +103.20% | 35.26 ± 0.05 | 33.01 ± 0.03 | +6.80% |
| 1024 | 284.00 ± 0.15 | 137.26 ± 0.41 | +106.90% | 34.50 ± 0.04 | 32.32 ± 0.01 | +6.73% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
