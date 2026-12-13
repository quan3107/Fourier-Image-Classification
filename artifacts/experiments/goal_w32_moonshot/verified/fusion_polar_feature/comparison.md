# GOAL NOT ACHIEVED

The fixed fusion_polar_feature recipe achieved 87.5185% mean accuracy across three runs on the same 4,500 validation spectra. Ordinary and overall errors sum to 504 and 1685. The mean training–validation gap on ordinary spectra was 3.06 percentage points.

## 1. Fresh Colab L4 comparison

All methods used the same 4,054 ordinary and 446 streak validation examples. NLL is the negative log probability assigned to the true class. We report it directly from the checkpoint and after five-fold out-of-fold temperature calibration on validation, using the archived protocol. The raw checkpoint is deployable independently.

| Seed | Model | Parameters | Ordinary errors | All errors | Streak accuracy | Overall accuracy | Train ordinary | Gap (pp) | Ordinary NLL raw / calibrated | Overall NLL raw / calibrated | N=1 / N=1,024 (ms) |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---|---|---|
| 42 | candidate | 194,977 | 157 | 546 | 12.78% | 87.8667% | 98.92% | 2.79 | 0.135007 / 0.125914 | 0.339508 / 0.331397 | 1.5893 / 19.081 |
| 42 | W48 | 318,953 | 184 | 571 | 13.23% | 87.3111% | 99.90% | 4.44 | 0.255407 / 0.185542 | 0.490706 / 0.456045 | 1.7546 / 27.956 |
| 42 | folded | 318,473 | 184 | 571 | 13.23% | 87.3111% | 99.90% | 4.44 | 0.255240 / 0.185524 | 0.490611 / 0.456062 | 1.5582 / 27.157 |
| 42 | Prune48 | 192,617 | 180 | 567 | 13.23% | 87.4000% | 99.89% | 4.33 | 0.476941 / 0.171689 | 0.653994 / 0.410529 | 1.5649 / 26.305 |
| 17 | candidate | 194,977 | 175 | 569 | 11.66% | 87.3556% | 98.89% | 3.21 | 0.140858 / 0.132828 | 0.344996 / 0.337875 | 1.5474 / 18.617 |
| 17 | W48 | 318,953 | 203 | 600 | 10.99% | 86.6667% | 99.92% | 4.93 | 0.260155 / 0.195179 | 0.503276 / 0.473128 | 1.7317 / 26.826 |
| 17 | folded | 318,473 | 203 | 600 | 10.99% | 86.6667% | 99.92% | 4.93 | 0.260202 / 0.195211 | 0.503312 / 0.473153 | 1.5383 / 26.381 |
| 17 | Prune48 | 192,617 | 202 | 596 | 11.66% | 86.7556% | 99.90% | 4.89 | 0.483635 / 0.180597 | 0.662012 / 0.421424 | 1.5302 / 25.563 |
| 29 | candidate | 194,977 | 172 | 570 | 10.76% | 87.3333% | 98.94% | 3.18 | 0.138535 / 0.130779 | 0.343228 / 0.336422 | 1.5163 / 17.953 |
| 29 | W48 | 318,953 | 180 | 578 | 10.76% | 87.1556% | 99.88% | 4.32 | 0.252264 / 0.192404 | 0.504461 / 0.479605 | 1.7268 / 26.324 |
| 29 | folded | 318,473 | 180 | 578 | 10.76% | 87.1556% | 99.88% | 4.32 | 0.252289 / 0.192407 | 0.504470 / 0.479598 | 1.5005 / 26.082 |
| 29 | Prune48 | 192,617 | 177 | 577 | 10.31% | 87.1778% | 99.88% | 4.24 | 0.471693 / 0.174746 | 0.655073 / 0.430148 | 1.4990 / 25.352 |

For each size we warmed each model ten times and interleaved three blocks of fifty timed calls per model. Timings include input transfer, GPU execution, host transfer and string decoding. The larger request used eight batches of 128. Each seed had its own four-way comparison in the same session.

## 2. Paired uncertainty

We compared changes in correctness on the same images using exact two-sided McNemar tests and 4,000 paired bootstrap samples of image groups. Positive differences favour W32. The joint interval averages seeds within each sampled group. All comparisons use the validation set that guided development.

| Seed | Control | Subset | Fixed / lost | McNemar p | 95% difference interval (pp) |
|---:|---|---|---|---:|---|
| 42 | W48 | ordinary | 65 / 38 | 0.010063 | [+0.173, +1.159] |
| 42 | W48 | overall | 116 / 91 | 0.095055 | [-0.067, +1.200] |
| 42 | folded | ordinary | 65 / 38 | 0.010063 | [+0.173, +1.159] |
| 42 | folded | overall | 116 / 91 | 0.095055 | [-0.067, +1.200] |
| 42 | Prune48 | ordinary | 62 / 39 | 0.028089 | [+0.074, +1.036] |
| 42 | Prune48 | overall | 112 / 91 | 0.16023 | [-0.156, +1.111] |
| 17 | W48 | ordinary | 71 / 43 | 0.011119 | [+0.197, +1.233] |
| 17 | W48 | overall | 113 / 82 | 0.031422 | [+0.089, +1.289] |
| 17 | folded | ordinary | 71 / 43 | 0.011119 | [+0.197, +1.233] |
| 17 | folded | overall | 113 / 82 | 0.031422 | [+0.089, +1.289] |
| 17 | Prune48 | ordinary | 72 / 45 | 0.015864 | [+0.148, +1.209] |
| 17 | Prune48 | overall | 115 / 88 | 0.067761 | [-0.044, +1.200] |
| 29 | W48 | ordinary | 57 / 49 | 0.49675 | [-0.321, +0.715] |
| 29 | W48 | overall | 98 / 90 | 0.6098 | [-0.422, +0.778] |
| 29 | folded | ordinary | 57 / 49 | 0.49675 | [-0.321, +0.715] |
| 29 | folded | overall | 98 / 90 | 0.6098 | [-0.422, +0.778] |
| 29 | Prune48 | ordinary | 55 / 50 | 0.69647 | [-0.370, +0.641] |
| 29 | Prune48 | overall | 96 / 89 | 0.65924 | [-0.422, +0.756] |
| All | W48 | ordinary | — | — | [+0.173, +0.896] |
| All | W48 | overall | — | — | [+0.066, +0.889] |
| All | folded | ordinary | — | — | [+0.173, +0.896] |
| All | folded | overall | — | — | [+0.066, +0.889] |
| All | Prune48 | ordinary | — | — | [+0.107, +0.822] |
| All | Prune48 | overall | — | — | [+0.000, +0.815] |

## 3. Reproducibility

| Seed | Train cells (s) | Load cells (s) | Label mismatches | Notebook | Model |
|---:|---:|---:|---:|---|---|
| 42 | 408.34 | 7.33 | 0/4,500 | [Three cells](seed_42/s1234567_project1_reduced_notebook.ipynb) | [Checkpoint](seed_42/s1234567_project1_model.keras) |
| 17 | 424.02 | 6.81 | 0/4,500 | [Three cells](seed_17/s1234567_project1_reduced_notebook.ipynb) | [Checkpoint](seed_17/s1234567_project1_model.keras) |
| 29 | 421.11 | 6.74 | 0/4,500 | [Three cells](seed_29/s1234567_project1_reduced_notebook.ipynb) | [Checkpoint](seed_29/s1234567_project1_model.keras) |

The two paths ran in separate processes. The load directory contained the checkpoint and the validation-only instructor-format stand-in, and its process guarded against opening the student dataset. The run used Python 3.13.16, Keras 3.13.2 and TensorFlow 2.21.0 with float32 and deterministic operations. The example student ID comes from the specification. Instructor performance remains unmeasured.

The grouped 95% bootstrap interval for the three-seed mean overall accuracy is 86.59% to 88.41%. It reflects resampling of validation images and does not include model-selection uncertainty.

## 4. Calibration control

Mean W32 ordinary raw and calibrated NLL were 0.138133 and 0.129841. The corresponding overall values were 0.342577 and 0.335231. Applying Softplus and cross-fitted temperature scaling to archived W48 gave 0.178338 ordinary and 0.427814 overall.
