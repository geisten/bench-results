# Current CPU head-to-head: geist vs llama.cpp

Model: `bitnet_b1_58-large-TQ2_0.gguf` (`281aafb18a9f4a3124c10a1d8683e2296f0cfe8a2944da0a5667d17488a951bb`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 2549.89 ± 78.95 | 1362.37 ± 1.63 | +87.17% | 321.85 ± 3.45 | 244.65 ± 4.48 | +31.55% |
| 256 | 2483.94 ± 30.76 | 1392.26 ± 10.78 | +78.41% | 308.25 ± 5.80 | 210.26 ± 4.70 | +46.61% |
| 512 | 2309.35 ± 51.32 | 1367.30 ± 4.65 | +68.90% | 274.28 ± 2.05 | 185.10 ± 1.66 | +48.18% |
| 1024 | 2062.82 ± 21.58 | 1319.56 ± 2.47 | +56.33% | 219.59 ± 3.88 | 143.34 ± 0.87 | +53.19% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
