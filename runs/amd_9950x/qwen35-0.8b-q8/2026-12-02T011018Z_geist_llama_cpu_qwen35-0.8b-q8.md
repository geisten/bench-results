# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1675.84 ± 26.80 | 975.24 ± 11.37 | +71.84% | 80.89 ± 0.71 | 68.51 ± 0.40 | +18.07% |
| 256 | 1706.63 ± 11.00 | 1017.26 ± 16.24 | +67.77% | 80.29 ± 0.53 | 68.97 ± 0.53 | +16.41% |
| 512 | 1707.62 ± 22.74 | 1019.89 ± 10.17 | +67.43% | 80.58 ± 0.45 | 67.66 ± 0.70 | +19.10% |
| 1024 | 1710.56 ± 19.04 | 1016.54 ± 14.17 | +68.27% | 80.01 ± 0.53 | 66.96 ± 0.74 | +19.49% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
