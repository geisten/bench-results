# Current GPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 8832.82 ± 122.30 | 8195.12 ± 485.86 | +7.78% | 328.10 ± 2.10 | 308.35 ± 3.40 | +6.40% |
| 256 | 11963.76 ± 69.00 | 11357.10 ± 236.35 | +5.34% | 329.13 ± 0.44 | 282.32 ± 2.75 | +16.58% |
| 512 | 15227.69 ± 53.84 | 12083.75 ± 16.30 | +26.02% | 327.91 ± 3.18 | 283.36 ± 2.38 | +15.72% |
| 1024 | 15017.42 ± 8.81 | 11854.00 ± 24.10 | +26.69% | 328.08 ± 1.35 | 282.53 ± 2.52 | +16.12% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
