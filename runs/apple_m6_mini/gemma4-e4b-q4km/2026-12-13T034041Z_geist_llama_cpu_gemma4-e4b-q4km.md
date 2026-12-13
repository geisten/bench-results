# Current CPU head-to-head: geist vs llama.cpp

Model: `gemma4-e4b-Q4_K_M.gguf` (`85a896a047553e842f25297ee5b031d64ff30147d9c4af17b1e4b394cd1fab87`)

geist `344d1084dd8f`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 283.92 ± 0.16 | 142.45 ± 0.07 | +99.31% | 37.16 ± 0.02 | 34.46 ± 0.02 | +7.83% |
| 256 | 290.17 ± 0.18 | 141.78 ± 0.14 | +104.67% | 36.58 ± 0.02 | 33.61 ± 0.02 | +8.84% |
| 512 | 287.79 ± 0.44 | 140.10 ± 0.34 | +105.43% | 35.50 ± 0.01 | 33.12 ± 0.01 | +7.18% |
| 1024 | 283.64 ± 0.16 | 135.26 ± 0.36 | +109.70% | 34.74 ± 0.02 | 32.44 ± 0.01 | +7.10% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
