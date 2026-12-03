# Current CPU head-to-head: geist vs llama.cpp

Model: `bitnet_b1_58-large-TQ2_0.gguf` (`281aafb18a9f4a3124c10a1d8683e2296f0cfe8a2944da0a5667d17488a951bb`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 2520.57 ± 61.01 | 1358.68 ± 3.40 | +85.52% | 325.03 ± 4.39 | 244.10 ± 3.38 | +33.15% |
| 256 | 2432.63 ± 82.85 | 1398.74 ± 8.84 | +73.91% | 306.99 ± 3.43 | 211.68 ± 3.22 | +45.03% |
| 512 | 2335.64 ± 21.56 | 1372.05 ± 4.22 | +70.23% | 273.29 ± 5.99 | 184.32 ± 1.43 | +48.27% |
| 1024 | 2079.03 ± 10.91 | 1325.00 ± 3.96 | +56.91% | 217.37 ± 4.16 | 143.58 ± 1.87 | +51.40% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
