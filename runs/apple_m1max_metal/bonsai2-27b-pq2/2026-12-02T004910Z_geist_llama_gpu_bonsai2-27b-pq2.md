# Current GPU head-to-head: geist vs llama.cpp

Model: `Ternary-Bonsai-2-27B-PQ2_0.gguf` (`3907dc1658db1f78a9826bf8d5bcb8dc65db0d466388937af57f2294fae62ec1`)

geist `82099357204d`; llama.cpp `adfffbe41b2c`.

Host profile `apple_m1max_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M1 Max, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M1 Max (8 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 161.05 ± 0.31 | 141.89 ± 0.05 | +13.50% | 21.74 ± 0.18 | 21.20 ± 0.09 | +2.50% |
| 256 | 166.15 ± 0.20 | 147.17 ± 0.46 | +12.89% | 21.64 ± 0.07 | 20.84 ± 0.40 | +3.81% |
| 512 | 162.33 ± 0.13 | 125.06 ± 11.22 | +29.80% | 21.41 ± 0.25 | 19.29 ± 1.88 | +10.94% |
| 1024 | 161.73 ± 0.05 | 111.45 ± 2.07 | +45.12% | 21.32 ± 0.12 | 16.57 ± 0.31 | +28.67% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
