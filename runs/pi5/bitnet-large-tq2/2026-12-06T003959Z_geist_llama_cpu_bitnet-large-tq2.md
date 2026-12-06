# Current CPU head-to-head: geist vs llama.cpp

Model: `bitnet_b1_58-large-TQ2_0.gguf` (`281aafb18a9f4a3124c10a1d8683e2296f0cfe8a2944da0a5667d17488a951bb`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `pi5`: 4-thread prefill, 3-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Cortex-A76 (unavailable physical cores), Linux 6.18.33+rpt-rpi-2712.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 153.31 ± 0.17 | 103.02 ± 0.40 | +48.82% | 45.36 ± 0.08 | 41.63 ± 0.05 | +8.96% |
| 256 | 145.66 ± 0.63 | 100.57 ± 0.10 | +44.83% | 40.50 ± 0.07 | 31.33 ± 0.02 | +29.27% |
| 512 | 130.30 ± 0.22 | 96.15 ± 0.15 | +35.51% | 32.99 ± 0.10 | 25.65 ± 0.04 | +28.64% |
| 1024 | 86.26 ± 0.08 | 89.83 ± 0.09 | -3.98% | 22.55 ± 0.76 | 18.05 ± 0.05 | +24.88% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
