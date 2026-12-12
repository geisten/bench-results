# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `344d1084dd8f`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1646.01 ± 20.37 | 985.22 ± 9.10 | +67.07% | 81.96 ± 0.28 | 71.34 ± 0.57 | +14.89% |
| 256 | 1658.72 ± 9.58 | 1019.09 ± 10.37 | +62.77% | 81.93 ± 0.26 | 71.77 ± 0.20 | +14.16% |
| 512 | 1661.51 ± 13.77 | 1026.91 ± 11.28 | +61.80% | 81.51 ± 0.27 | 71.09 ± 0.46 | +14.66% |
| 1024 | 1668.48 ± 6.01 | 1018.55 ± 11.59 | +63.81% | 81.89 ± 0.12 | 70.41 ± 0.99 | +16.31% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
