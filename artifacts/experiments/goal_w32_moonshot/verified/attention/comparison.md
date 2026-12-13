# GOAL NOT ACHIEVED

The fixed attention recipe achieved 87.6741% mean accuracy across three runs on the same 4,500 validation spectra. Ordinary and overall errors sum to 490 and 1664. The mean training–validation gap on ordinary spectra was 3.31 percentage points.

## 1. Fresh Colab L4 comparison

All methods used the same 4,054 ordinary and 446 streak validation examples. NLL is the negative log probability assigned to the true class. We report it directly from the checkpoint and after five-fold out-of-fold temperature calibration on validation, using the archived protocol. The raw checkpoint is deployable independently.

| Seed | Model | Parameters | Ordinary errors (accuracy) | All errors | Streak accuracy | Overall accuracy | Train ordinary | Gap (pp) | Ordinary NLL raw / calibrated | Overall NLL raw / calibrated | N=1 / N=1,024 (ms) |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---|---|---|
| 42 | candidate | 189,161 | 153 (96.226%) | 534 | 14.57% | 88.1333% | 99.26% | 3.04 | 0.131770 / 0.126168 | 0.336497 / 0.331489 | 1.6836 / 18.645 |
| 42 | W48 | 318,953 | 184 (95.461%) | 571 | 13.23% | 87.3111% | 99.90% | 4.44 | 0.255407 / 0.185542 | 0.490706 / 0.456045 | 1.7371 / 26.333 |
| 42 | folded | 318,473 | 184 (95.461%) | 571 | 13.23% | 87.3111% | 99.90% | 4.44 | 0.255240 / 0.185524 | 0.490611 / 0.456062 | 1.4956 / 26.095 |
| 42 | Prune48 | 192,617 | 180 (95.560%) | 567 | 13.23% | 87.4000% | 99.89% | 4.33 | 0.476941 / 0.171689 | 0.653994 / 0.410529 | 1.5003 / 25.484 |
| 17 | candidate | 189,161 | 166 (95.905%) | 562 | 11.21% | 87.5111% | 99.26% | 3.36 | 0.138307 / 0.133618 | 0.342953 / 0.338862 | 1.6872 / 19.438 |
| 17 | W48 | 318,953 | 203 (94.993%) | 600 | 10.99% | 86.6667% | 99.92% | 4.93 | 0.260155 / 0.195179 | 0.503276 / 0.473128 | 1.7625 / 27.925 |
| 17 | folded | 318,473 | 203 (94.993%) | 600 | 10.99% | 86.6667% | 99.92% | 4.93 | 0.260202 / 0.195211 | 0.503312 / 0.473153 | 1.5222 / 27.251 |
| 17 | Prune48 | 192,617 | 202 (95.017%) | 596 | 11.66% | 86.7556% | 99.90% | 4.89 | 0.483635 / 0.180597 | 0.662012 / 0.421424 | 1.5467 / 26.492 |
| 29 | candidate | 189,161 | 171 (95.782%) | 568 | 10.99% | 87.3778% | 99.32% | 3.54 | 0.135685 / 0.131322 | 0.340184 / 0.336310 | 1.7300 / 18.857 |
| 29 | W48 | 318,953 | 180 (95.560%) | 578 | 10.76% | 87.1556% | 99.88% | 4.32 | 0.252264 / 0.192404 | 0.504461 / 0.479605 | 1.8203 / 26.820 |
| 29 | folded | 318,473 | 180 (95.560%) | 578 | 10.76% | 87.1556% | 99.88% | 4.32 | 0.252289 / 0.192407 | 0.504470 / 0.479598 | 1.5442 / 26.384 |
| 29 | Prune48 | 192,617 | 177 (95.634%) | 577 | 10.31% | 87.1778% | 99.88% | 4.24 | 0.471693 / 0.174746 | 0.655073 / 0.430148 | 1.5668 / 25.807 |

For each size we warmed each model ten times and interleaved three blocks of fifty timed calls per model. Timings include input transfer, GPU execution, host transfer and string decoding. The larger request used eight batches of 128. Each seed had its own four-way comparison in the same session.

## 2. Paired uncertainty

We compared changes in correctness on the same images using exact two-sided McNemar tests and 4,000 paired bootstrap samples of image groups. Positive differences favour W32. The joint interval averages seeds within each sampled group. All comparisons use the validation set that guided development.

| Seed | Control | Subset | Fixed / lost | McNemar p | 95% difference interval (pp) |
|---:|---|---|---|---:|---|
| 42 | W48 | ordinary | 66 / 35 | 0.0026538 | [+0.271, +1.258] |
| 42 | W48 | overall | 123 / 86 | 0.012582 | [+0.200, +1.467] |
| 42 | folded | ordinary | 66 / 35 | 0.0026538 | [+0.271, +1.258] |
| 42 | folded | overall | 123 / 86 | 0.012582 | [+0.200, +1.467] |
| 42 | Prune48 | ordinary | 63 / 36 | 0.0086336 | [+0.173, +1.135] |
| 42 | Prune48 | overall | 121 / 88 | 0.026626 | [+0.111, +1.356] |
| 17 | W48 | ordinary | 80 / 43 | 0.0010844 | [+0.395, +1.480] |
| 17 | W48 | overall | 124 / 86 | 0.010501 | [+0.222, +1.467] |
| 17 | folded | ordinary | 80 / 43 | 0.0010844 | [+0.395, +1.480] |
| 17 | folded | overall | 124 / 86 | 0.010501 | [+0.222, +1.467] |
| 17 | Prune48 | ordinary | 78 / 42 | 0.0012993 | [+0.370, +1.431] |
| 17 | Prune48 | overall | 123 / 89 | 0.023198 | [+0.133, +1.378] |
| 29 | W48 | ordinary | 58 / 49 | 0.43944 | [-0.296, +0.740] |
| 29 | W48 | overall | 98 / 88 | 0.50942 | [-0.356, +0.822] |
| 29 | folded | ordinary | 58 / 49 | 0.43944 | [-0.296, +0.740] |
| 29 | folded | overall | 98 / 88 | 0.50942 | [-0.356, +0.822] |
| 29 | Prune48 | ordinary | 56 / 50 | 0.62743 | [-0.345, +0.666] |
| 29 | Prune48 | overall | 97 / 88 | 0.55653 | [-0.378, +0.778] |
| All | W48 | ordinary | — | — | [+0.288, +1.003] |
| All | W48 | overall | — | — | [+0.192, +1.081] |
| All | folded | ordinary | — | — | [+0.288, +1.003] |
| All | folded | overall | — | — | [+0.192, +1.081] |
| All | Prune48 | ordinary | — | — | [+0.214, +0.937] |
| All | Prune48 | overall | — | — | [+0.133, +1.000] |

## 3. Reproducibility

| Seed | Train cells (s) | Load cells (s) | Label mismatches | Notebook | Model |
|---:|---:|---:|---:|---|---|
| 42 | 421.28 | 7.10 | 0/4,500 | [Three cells](seed_42/s1234567_project1_reduced_notebook.ipynb) | [Checkpoint](seed_42/s1234567_project1_model.keras) |
| 17 | 418.17 | 7.18 | 0/4,500 | [Three cells](seed_17/s1234567_project1_reduced_notebook.ipynb) | [Checkpoint](seed_17/s1234567_project1_model.keras) |
| 29 | 428.37 | 7.10 | 0/4,500 | [Three cells](seed_29/s1234567_project1_reduced_notebook.ipynb) | [Checkpoint](seed_29/s1234567_project1_model.keras) |

The two paths ran in separate processes. The load directory contained the checkpoint and the validation-only instructor-format stand-in, and its process guarded against opening the student dataset. The run used Python 3.13.16, Keras 3.13.2 and TensorFlow 2.21.0 with float32 and deterministic operations. The example student ID comes from the specification. Instructor performance remains unmeasured.

The grouped 95% bootstrap interval for the three-seed mean overall accuracy is 86.76% to 88.56%. It reflects resampling of validation images and does not include model-selection uncertainty.

## 4. Calibration control

Mean W32 ordinary raw and calibrated NLL were 0.135254 and 0.130369. The corresponding overall values were 0.339878 and 0.335554. Applying Softplus and cross-fitted temperature scaling to archived W48 gave 0.178338 ordinary and 0.427814 overall.
