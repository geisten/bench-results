# Current CPU head-to-head: geist vs llama.cpp

Model: `gemma4-e4b-Q4_K_M.gguf` (`85a896a047553e842f25297ee5b031d64ff30147d9c4af17b1e4b394cd1fab87`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 284.56 ± 0.26 | 142.59 ± 0.07 | +99.56% | 36.93 ± 0.06 | 34.34 ± 0.01 | +7.54% |
| 256 | 290.88 ± 0.17 | 141.86 ± 0.19 | +105.05% | 36.41 ± 0.06 | 33.49 ± 0.02 | +8.73% |
| 512 | 289.04 ± 0.30 | 141.75 ± 0.43 | +103.90% | 35.40 ± 0.01 | 33.01 ± 0.01 | +7.26% |
| 1024 | 283.98 ± 0.30 | 137.11 ± 0.27 | +107.12% | 34.64 ± 0.03 | 32.33 ± 0.01 | +7.15% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
