# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `344d1084dd8f`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1644.47 ± 21.84 | 976.63 ± 8.24 | +68.38% | 81.59 ± 0.27 | 69.14 ± 0.51 | +18.00% |
| 256 | 1646.23 ± 24.73 | 1004.93 ± 10.14 | +63.82% | 81.34 ± 0.34 | 70.38 ± 0.26 | +15.57% |
| 512 | 1665.33 ± 9.45 | 1030.59 ± 3.85 | +61.59% | 81.13 ± 0.33 | 70.26 ± 0.26 | +15.47% |
| 1024 | 1662.35 ± 9.48 | 1022.66 ± 14.28 | +62.55% | 80.82 ± 0.24 | 69.50 ± 0.51 | +16.29% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
