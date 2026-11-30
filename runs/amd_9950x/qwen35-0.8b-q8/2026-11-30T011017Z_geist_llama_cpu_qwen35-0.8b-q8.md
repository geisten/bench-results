# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1676.16 ± 16.28 | 983.15 ± 5.60 | +70.49% | 81.14 ± 1.01 | 68.08 ± 0.86 | +19.19% |
| 256 | 1698.58 ± 26.99 | 1010.60 ± 16.68 | +68.08% | 80.64 ± 0.77 | 69.84 ± 0.25 | +15.46% |
| 512 | 1728.43 ± 11.67 | 1022.16 ± 21.27 | +69.10% | 81.16 ± 0.70 | 69.21 ± 0.88 | +17.27% |
| 1024 | 1704.67 ± 11.61 | 1015.79 ± 18.07 | +67.82% | 80.69 ± 0.42 | 68.39 ± 1.31 | +17.99% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
