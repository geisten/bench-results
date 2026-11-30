# Current GPU head-to-head: geist vs llama.cpp

Model: `Ternary-Bonsai-2-27B-PQ2_0.gguf` (`3907dc1658db1f78a9826bf8d5bcb8dc65db0d466388937af57f2294fae62ec1`)

geist `82099357204d`; llama.cpp `adfffbe41b2c`.

Host profile `apple_m1max_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M1 Max, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M1 Max (8 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 160.84 ± 0.40 | 141.93 ± 0.03 | +13.32% | 21.74 ± 0.15 | 21.13 ± 0.05 | +2.85% |
| 256 | 165.93 ± 0.29 | 147.52 ± 0.08 | +12.48% | 21.74 ± 0.16 | 20.69 ± 0.43 | +5.06% |
| 512 | 162.23 ± 0.05 | 127.47 ± 12.89 | +27.27% | 21.42 ± 0.13 | 18.98 ± 1.66 | +12.85% |
| 1024 | 161.68 ± 0.05 | 115.19 ± 1.00 | +40.36% | 21.32 ± 0.09 | 17.16 ± 0.13 | +24.21% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
