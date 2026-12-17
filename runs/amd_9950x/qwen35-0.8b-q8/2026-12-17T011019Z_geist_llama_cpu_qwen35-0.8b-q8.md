# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `f684c76f66b1`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1628.84 ± 37.69 | 984.63 ± 12.66 | +65.43% | 80.20 ± 0.61 | 68.76 ± 0.23 | +16.63% |
| 256 | 1651.41 ± 23.01 | 1011.48 ± 19.57 | +63.27% | 79.67 ± 0.46 | 68.85 ± 0.62 | +15.71% |
| 512 | 1659.29 ± 8.88 | 1001.75 ± 43.47 | +65.64% | 80.55 ± 0.51 | 68.29 ± 0.34 | +17.94% |
| 1024 | 1657.13 ± 5.20 | 969.30 ± 13.60 | +70.96% | 79.71 ± 0.42 | 67.75 ± 0.14 | +17.64% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
