# Current GPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-4b-q4_0.gguf` (`298fcb5fe7a77ccc79745ae24751560c5ac56874caff4bb39b1f2055bd72b8bb`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1996.34 ± 7.78 | 2686.41 ± 4.83 | -25.69% | 131.77 ± 0.11 | 124.25 ± 0.29 | +6.05% |
| 256 | 3005.88 ± 5.13 | 3374.82 ± 6.25 | -10.93% | 131.51 ± 0.04 | 124.84 ± 0.73 | +5.35% |
| 512 | 3509.31 ± 4.68 | 3358.65 ± 6.07 | +4.49% | 131.15 ± 0.05 | 124.09 ± 0.67 | +5.69% |
| 1024 | 3466.97 ± 5.96 | 3316.50 ± 7.12 | +4.54% | 130.17 ± 0.17 | 121.83 ± 0.22 | +6.84% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
