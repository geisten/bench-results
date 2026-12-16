# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `f684c76f66b1`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1634.47 ± 17.35 | 982.83 ± 16.28 | +66.30% | 81.78 ± 0.27 | 68.65 ± 0.50 | +19.12% |
| 256 | 1659.81 ± 34.05 | 1018.51 ± 21.70 | +62.96% | 81.63 ± 0.24 | 69.55 ± 1.03 | +17.37% |
| 512 | 1661.65 ± 13.37 | 1027.82 ± 19.81 | +61.67% | 81.37 ± 0.25 | 68.65 ± 0.38 | +18.52% |
| 1024 | 1654.30 ± 5.23 | 1024.73 ± 15.17 | +61.44% | 81.10 ± 0.28 | 68.52 ± 0.46 | +18.36% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
