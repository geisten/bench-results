# Current GPU head-to-head: geist vs llama.cpp

Model: `Ternary-Bonsai-2-27B-PQ2_0.gguf` (`3907dc1658db1f78a9826bf8d5bcb8dc65db0d466388937af57f2294fae62ec1`)

geist `818f2c0509b2`; llama.cpp `adfffbe41b2c`.

Host profile `apple_m1max_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M1 Max, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M1 Max (8 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 160.88 ± 0.19 | 141.87 ± 0.07 | +13.40% | 21.70 ± 0.04 | 21.10 ± 0.02 | +2.81% |
| 256 | 166.05 ± 0.09 | 146.83 ± 0.82 | +13.09% | 21.68 ± 0.04 | 20.87 ± 0.26 | +3.87% |
| 512 | 162.26 ± 0.04 | 126.86 ± 13.85 | +27.90% | 21.49 ± 0.11 | 19.03 ± 1.69 | +12.93% |
| 1024 | 161.67 ± 0.06 | 115.47 ± 1.22 | +40.01% | 21.32 ± 0.07 | 17.10 ± 0.25 | +24.65% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
