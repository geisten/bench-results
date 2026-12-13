# Current GPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-4b-q4_0.gguf` (`298fcb5fe7a77ccc79745ae24751560c5ac56874caff4bb39b1f2055bd72b8bb`)

geist `344d1084dd8f`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 2000.68 ± 9.07 | 2687.59 ± 5.46 | -25.56% | 131.73 ± 0.07 | 124.65 ± 0.62 | +5.68% |
| 256 | 3007.41 ± 8.20 | 3366.45 ± 8.35 | -10.67% | 131.45 ± 0.07 | 125.11 ± 0.64 | +5.07% |
| 512 | 3509.88 ± 5.44 | 3359.01 ± 3.78 | +4.49% | 131.07 ± 0.09 | 124.88 ± 0.53 | +4.96% |
| 1024 | 3469.52 ± 2.95 | 3316.18 ± 8.17 | +4.62% | 130.07 ± 0.08 | 122.99 ± 0.34 | +5.76% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
