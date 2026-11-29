# Current GPU head-to-head: geist vs llama.cpp

Model: `gemma4-e4b-Q4_K_M.gguf` (`85a896a047553e842f25297ee5b031d64ff30147d9c4af17b1e4b394cd1fab87`)

geist `818f2c0509b2`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1908.95 ± 11.22 | 1298.86 ± 1.85 | +46.97% | 45.24 ± 0.04 | 44.36 ± 0.02 | +1.98% |
| 256 | 2338.51 ± 4.59 | 1410.40 ± 1.16 | +65.80% | 45.13 ± 0.02 | 44.15 ± 0.05 | +2.23% |
| 512 | 2443.80 ± 1.97 | 1393.30 ± 0.88 | +75.40% | 44.77 ± 0.02 | 43.97 ± 0.04 | +1.82% |
| 1024 | 2475.36 ± 1.54 | 1381.47 ± 1.44 | +79.18% | 44.58 ± 0.02 | 43.67 ± 0.06 | +2.09% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
