# GOAL NOT ACHIEVED

The fixed attention_refined recipe achieved 87.7333% mean accuracy across three runs on the same 4,500 validation spectra. Ordinary and overall errors sum to 490 and 1656. The mean training–validation gap on ordinary spectra was 3.46 percentage points.

## 1. Fresh Colab L4 comparison

All methods used the same 4,054 ordinary and 446 streak validation examples. NLL is the negative log probability assigned to the true class. We report it directly from the checkpoint and after five-fold out-of-fold temperature calibration on validation, using the archived protocol. The raw checkpoint is deployable independently.

| Seed | Model | Parameters | Ordinary errors (accuracy) | All errors | Streak accuracy | Overall accuracy | Train ordinary | Gap (pp) | Ordinary NLL raw / calibrated | Overall NLL raw / calibrated | N=1 / N=1,024 (ms) |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---|---|---|
| 42 | candidate | 189,161 | 149 (96.325%) | 531 | 14.35% | 88.2000% | 99.43% | 3.11 | 0.131405 / 0.125854 | 0.336065 / 0.331084 | 1.6365 / 18.142 |
| 42 | W48 | 318,953 | 184 (95.461%) | 571 | 13.23% | 87.3111% | 99.90% | 4.44 | 0.255407 / 0.185542 | 0.490706 / 0.456045 | 1.7260 / 25.913 |
| 42 | folded | 318,473 | 184 (95.461%) | 571 | 13.23% | 87.3111% | 99.90% | 4.44 | 0.255240 / 0.185524 | 0.490611 / 0.456062 | 1.4822 / 25.673 |
| 42 | Prune48 | 192,617 | 180 (95.560%) | 567 | 13.23% | 87.4000% | 99.89% | 4.33 | 0.476941 / 0.171689 | 0.653994 / 0.410529 | 1.4947 / 25.118 |
| 17 | candidate | 189,161 | 173 (95.733%) | 562 | 12.78% | 87.5111% | 99.43% | 3.70 | 0.138851 / 0.134068 | 0.343373 / 0.339196 | 1.6172 / 18.133 |
| 17 | W48 | 318,953 | 203 (94.993%) | 600 | 10.99% | 86.6667% | 99.92% | 4.93 | 0.260155 / 0.195179 | 0.503276 / 0.473128 | 1.6886 / 26.090 |
| 17 | folded | 318,473 | 203 (94.993%) | 600 | 10.99% | 86.6667% | 99.92% | 4.93 | 0.260202 / 0.195211 | 0.503312 / 0.473153 | 1.4607 / 25.788 |
| 17 | Prune48 | 192,617 | 202 (95.017%) | 596 | 11.66% | 86.7556% | 99.90% | 4.89 | 0.483635 / 0.180597 | 0.662012 / 0.421424 | 1.4619 / 25.142 |
| 29 | candidate | 189,161 | 168 (95.856%) | 563 | 11.43% | 87.4889% | 99.43% | 3.58 | 0.135269 / 0.130645 | 0.339635 / 0.335495 | 1.6308 / 18.532 |
| 29 | W48 | 318,953 | 180 (95.560%) | 578 | 10.76% | 87.1556% | 99.88% | 4.32 | 0.252264 / 0.192404 | 0.504461 / 0.479605 | 1.6872 / 26.332 |
| 29 | folded | 318,473 | 180 (95.560%) | 578 | 10.76% | 87.1556% | 99.88% | 4.32 | 0.252289 / 0.192407 | 0.504470 / 0.479598 | 1.4529 / 25.893 |
| 29 | Prune48 | 192,617 | 177 (95.634%) | 577 | 10.31% | 87.1778% | 99.88% | 4.24 | 0.471693 / 0.174746 | 0.655073 / 0.430148 | 1.4710 / 25.442 |

For each size we warmed each model ten times and interleaved three blocks of fifty timed calls per model. Timings include input transfer, GPU execution, host transfer and string decoding. The larger request used eight batches of 128. Each seed had its own four-way comparison in the same session.

## 2. Paired uncertainty

We compared changes in correctness on the same images using exact two-sided McNemar tests and 4,000 paired bootstrap samples of image groups. Positive differences favour W32. The joint interval averages seeds within each sampled group. All comparisons use the validation set that guided development.

| Seed | Control | Subset | Fixed / lost | McNemar p | 95% difference interval (pp) |
|---:|---|---|---|---:|---|
| 42 | W48 | ordinary | 68 / 33 | 0.00064125 | [+0.370, +1.357] |
| 42 | W48 | overall | 125 / 85 | 0.0069757 | [+0.267, +1.533] |
| 42 | folded | ordinary | 68 / 33 | 0.00064125 | [+0.370, +1.357] |
| 42 | folded | overall | 125 / 85 | 0.0069757 | [+0.267, +1.533] |
| 42 | Prune48 | ordinary | 66 / 35 | 0.0026538 | [+0.271, +1.258] |
| 42 | Prune48 | overall | 124 / 88 | 0.016024 | [+0.178, +1.444] |
| 17 | W48 | ordinary | 74 / 44 | 0.00733 | [+0.222, +1.283] |
| 17 | W48 | overall | 125 / 87 | 0.010875 | [+0.222, +1.467] |
| 17 | folded | ordinary | 74 / 44 | 0.00733 | [+0.222, +1.283] |
| 17 | folded | overall | 125 / 87 | 0.010875 | [+0.222, +1.467] |
| 17 | Prune48 | ordinary | 72 / 43 | 0.0087351 | [+0.197, +1.258] |
| 17 | Prune48 | overall | 124 / 90 | 0.023855 | [+0.133, +1.378] |
| 29 | W48 | ordinary | 62 / 50 | 0.29859 | [-0.222, +0.839] |
| 29 | W48 | overall | 103 / 88 | 0.31105 | [-0.267, +0.933] |
| 29 | folded | ordinary | 62 / 50 | 0.29859 | [-0.222, +0.839] |
| 29 | folded | overall | 103 / 88 | 0.31105 | [-0.267, +0.933] |
| 29 | Prune48 | ordinary | 61 / 52 | 0.45185 | [-0.296, +0.740] |
| 29 | Prune48 | overall | 103 / 89 | 0.34817 | [-0.311, +0.889] |
| All | W48 | ordinary | — | — | [+0.271, +1.003] |
| All | W48 | overall | — | — | [+0.259, +1.133] |
| All | folded | ordinary | — | — | [+0.271, +1.003] |
| All | folded | overall | — | — | [+0.259, +1.133] |
| All | Prune48 | ordinary | — | — | [+0.197, +0.929] |
| All | Prune48 | overall | — | — | [+0.185, +1.067] |

## 3. Reproducibility

| Seed | Train cells (s) | Load cells (s) | Label mismatches | Notebook | Model |
|---:|---:|---:|---:|---|---|
| 42 | 463.56 | 6.79 | 0/4,500 | [Three cells](seed_42/s1234567_project1_reduced_notebook.ipynb) | [Checkpoint](seed_42/s1234567_project1_model.keras) |
| 17 | 467.71 | 6.80 | 0/4,500 | [Three cells](seed_17/s1234567_project1_reduced_notebook.ipynb) | [Checkpoint](seed_17/s1234567_project1_model.keras) |
| 29 | 453.73 | 6.78 | 0/4,500 | [Three cells](seed_29/s1234567_project1_reduced_notebook.ipynb) | [Checkpoint](seed_29/s1234567_project1_model.keras) |

The two paths ran in separate processes. The load directory contained the checkpoint and the validation-only instructor-format stand-in, and its process guarded against opening the student dataset. The run used Python 3.13.16, Keras 3.13.2 and TensorFlow 2.21.0 with float32 and deterministic operations. The example student ID comes from the specification. Instructor performance remains unmeasured.

The grouped 95% bootstrap interval for the three-seed mean overall accuracy is 86.81% to 88.62%. It reflects resampling of validation images and does not include model-selection uncertainty.

## 4. Calibration control

Mean W32 ordinary raw and calibrated NLL were 0.135175 and 0.130189. The corresponding overall values were 0.339691 and 0.335258. Applying Softplus and cross-fitted temperature scaling to archived W48 gave 0.178338 ordinary and 0.427814 overall.
