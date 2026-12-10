# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1692.68 ± 26.58 | 981.75 ± 6.05 | +72.41% | 81.14 ± 0.31 | 69.16 ± 0.48 | +17.33% |
| 256 | 1720.18 ± 14.57 | 1006.57 ± 12.12 | +70.90% | 81.26 ± 0.19 | 69.35 ± 1.07 | +17.18% |
| 512 | 1725.05 ± 6.24 | 1033.92 ± 3.29 | +66.84% | 81.08 ± 0.15 | 69.17 ± 1.02 | +17.22% |
| 1024 | 1721.34 ± 3.75 | 1019.88 ± 7.76 | +68.78% | 80.88 ± 0.13 | 69.25 ± 0.77 | +16.80% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
