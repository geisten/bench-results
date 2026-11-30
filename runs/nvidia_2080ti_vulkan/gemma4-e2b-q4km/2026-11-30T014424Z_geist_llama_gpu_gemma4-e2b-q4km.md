# Current GPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 5779.71 ± 173.79 | 3820.73 ± 10.23 | +51.27% | 163.41 ± 0.98 | 174.26 ± 0.24 | -6.22% |
| 256 | 9857.17 ± 99.23 | 4672.68 ± 18.44 | +110.95% | 163.33 ± 0.44 | 166.01 ± 1.39 | -1.62% |
| 512 | 14328.51 ± 136.43 | 5136.07 ± 19.00 | +178.98% | 163.16 ± 0.55 | 164.74 ± 0.99 | -0.96% |
| 1024 | 14783.37 ± 70.67 | 4589.93 ± 26.25 | +222.08% | 162.41 ± 0.45 | 163.19 ± 1.74 | -0.48% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
