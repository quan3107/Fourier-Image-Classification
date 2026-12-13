# Locked validation confirmation

**LOCKED_VALIDATION_GATE_FAILED**

All three full-data fits used the family and scripts recorded in [the lock](locked_finalist.json) with SHA-256 `8a16a9cbf9c3e1840116e5cd33b3d0a66647a6d47eba1f7a4f1b3c00d8d93237`. Test membership remained sealed. The three seeds share one validation set.

- Seed 42 missed ordinary accuracy, whole accuracy.
- Seed 17 missed ordinary accuracy, whole accuracy, expected whole, isolated cross path.
- Seed 29 passed every confirmation gate.

## Accuracy and calibration

| Seed | Ordinary correct | Whole observed | Whole expected | Expected at 10% streaks | Train–val gap (pp) |
|---:|---:|---:|---:|---:|---:|
| 42 | 3,947/4,058 (97.265%) | 88.778% | 88.802% | 88.649% | 0.658 |
| 17 | 3,945/4,058 (97.215%) | 88.733% | 88.758% | 88.605% | 0.739 |
| 29 | 3,953/4,058 (97.413%) | 88.911% | 88.936% | 88.782% | 0.447 |

Whole expected accuracy assigns each high-streak row 1/9 expected correctness. The 10% projection standardizes streak prevalence.

| Seed | NLL | Empirical ECE | ECE with expected streak correctness |
|---:|---:|---:|---:|
| 42 | 0.29054 / 0.29049 | 0.00322 / 0.00447 | 0.00297 / 0.00422 |
| 17 | 0.29237 / 0.29191 | 0.00444 / 0.00403 | 0.00440 / 0.00378 |
| 29 | 0.29079 / 0.29081 | 0.00452 / 0.00514 | 0.00427 / 0.00489 |

Calibration entries give the raw value followed by the value after applying the fixed training-OOF profile.

## Deployment on the NVIDIA L4

| Seed | Student (ms) | W48 (ms) | Cropped Hartley (ms) | Largest label disagreement count |
|---:|---:|---:|---:|---:|
| 42 | 1.914 / 24.486 | 2.773 / 29.555 | 2.371 / 29.179 | 0/4,500 |
| 17 | 1.731 / 24.117 | 2.578 / 27.414 | 2.007 / 26.440 | 1/4,500 |
| 29 | 1.700 / 24.073 | 2.584 / 27.545 | 2.107 / 27.483 | 0/4,500 |

Latency entries are interleaved end-to-end medians at batch sizes 1 and 1,024. The fresh kernel blocked the original dataset, split manifest and prepared archives while testing the packaged weights and notebook.

## Paired comparisons

| Seed | Reference | Rows | Gained / lost | Change (pp) | Group bootstrap 95% (pp) | Exact McNemar p |
|---:|---|---|---:|---:|---:|---:|
| 42 | W48 | all | 139 / 73 | +1.467 | [+0.844, +2.111] | 6.84e-06 |
| 42 | W48 | ordinary | 94 / 18 | +1.873 | [+1.380, +2.390] | 1.343e-13 |
| 42 | Cropped Hartley | all | 105 / 70 | +0.778 | [+0.222, +1.356] | 0.009963 |
| 42 | Cropped Hartley | ordinary | 61 / 14 | +1.158 | [+0.764, +1.577] | 3.808e-08 |
| 17 | W48 | all | 155 / 61 | +2.089 | [+1.444, +2.733] | 1.274e-10 |
| 17 | W48 | ordinary | 119 / 24 | +2.341 | [+1.799, +2.908] | 2.491e-16 |
| 17 | Cropped Hartley | all | 97 / 77 | +0.444 | [-0.111, +1.022] | 0.1495 |
| 17 | Cropped Hartley | ordinary | 49 / 23 | +0.641 | [+0.222, +1.060] | 0.002943 |
| 29 | W48 | all | 141 / 64 | +1.711 | [+1.111, +2.333] | 7.881e-08 |
| 29 | W48 | ordinary | 97 / 18 | +1.947 | [+1.429, +2.464] | 2.793e-14 |
| 29 | Cropped Hartley | all | 106 / 75 | +0.689 | [+0.111, +1.289] | 0.02548 |
| 29 | Cropped Hartley | ordinary | 61 / 20 | +1.010 | [+0.567, +1.454] | 5.656e-06 |

## Model files and evidence

- Seed 42 [model](corruption128_s42.keras), [prediction notebook](corruption128_s42_predict.ipynb), [metrics](corruption128_s42_validation_metrics.json), [isolated replay](corruption128_s42_fresh_validation_full.json) and [L4 timings](corruption128_s42_timing.json).
- Seed 17 [model](corruption128_s17.keras), [prediction notebook](corruption128_s17_predict.ipynb), [metrics](corruption128_s17_validation_metrics.json), [isolated replay](corruption128_s17_fresh_validation_full.json) and [L4 timings](corruption128_s17_timing.json).
- Seed 29 [model](corruption128_s29.keras), [prediction notebook](corruption128_s29_predict.ipynb), [metrics](corruption128_s29_validation_metrics.json), [isolated replay](corruption128_s29_fresh_validation_full.json) and [L4 timings](corruption128_s29_timing.json).
