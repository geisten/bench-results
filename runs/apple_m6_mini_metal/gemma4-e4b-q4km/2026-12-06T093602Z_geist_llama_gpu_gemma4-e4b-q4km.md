# Current GPU head-to-head: geist vs llama.cpp

Model: `gemma4-e4b-Q4_K_M.gguf` (`85a896a047553e842f25297ee5b031d64ff30147d9c4af17b1e4b394cd1fab87`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1915.45 ± 4.45 | 1299.14 ± 1.91 | +47.44% | 45.38 ± 0.01 | 44.54 ± 0.04 | +1.87% |
| 256 | 2342.30 ± 4.53 | 1410.18 ± 1.99 | +66.10% | 45.24 ± 0.02 | 44.28 ± 0.05 | +2.16% |
| 512 | 2444.30 ± 1.79 | 1393.22 ± 1.09 | +75.44% | 44.89 ± 0.01 | 44.00 ± 0.13 | +2.03% |
| 1024 | 2475.89 ± 1.11 | 1381.07 ± 1.11 | +79.27% | 44.69 ± 0.01 | 43.75 ± 0.09 | +2.15% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
