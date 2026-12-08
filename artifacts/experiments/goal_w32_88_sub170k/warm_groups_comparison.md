# Three-seed validation comparison

The candidate, polar_power and both W48 controls share a fresh L4 timing session per seed. The attention_refined timings come from its archived comparison.

Each seed uses the same 4,054 ordinary and 446 streak images. Gap is ordinary training accuracy minus ordinary validation accuracy in percentage points. Negative log likelihood (NLL) measures how much probability the model assigns to the correct class. Lower values are better. The calibrated value scores each validation fold using a temperature fitted on the other four folds. Checkpoints return raw scores.

## 1. Errors and accuracy

| Seed | Model | Parameters | Ordinary errors | Whole errors | Streak accuracy | Whole accuracy | Gap (pp) |
|---:|---|---:|---:|---:|---:|---:|---:|
| 42 | warm_groups | 166,953 | 156 | 542 | 13.45% | 87.9556% | 2.562 |
| 42 | polar_power | 165,673 | 163 | 549 | 13.45% | 87.8000% | 2.830 |
| 42 | attention_refined | 189,161 | 149 | 531 | 14.35% | 88.2000% | 3.109 |
| 42 | folded W48 | 318,473 | 184 | 571 | 13.23% | 87.3111% | 4.438 |
| 42 | archived W48 | 318,953 | 184 | 571 | 13.23% | 87.3111% | 4.438 |
| 17 | warm_groups | 166,953 | 172 | 560 | 13.00% | 87.5556% | 2.978 |
| 17 | polar_power | 165,673 | 166 | 564 | 10.76% | 87.4667% | 2.793 |
| 17 | attention_refined | 189,161 | 173 | 562 | 12.78% | 87.5111% | 3.701 |
| 17 | folded W48 | 318,473 | 203 | 600 | 10.99% | 86.6667% | 4.928 |
| 17 | archived W48 | 318,953 | 203 | 600 | 10.99% | 86.6667% | 4.928 |
| 29 | warm_groups | 166,953 | 173 | 561 | 13.00% | 87.5333% | 3.029 |
| 29 | polar_power | 165,673 | 167 | 551 | 13.90% | 87.7556% | 2.998 |
| 29 | attention_refined | 189,161 | 168 | 563 | 11.43% | 87.4889% | 3.578 |
| 29 | folded W48 | 318,473 | 180 | 578 | 10.76% | 87.1556% | 4.318 |
| 29 | archived W48 | 318,953 | 180 | 578 | 10.76% | 87.1556% | 4.318 |

## 2. Calibration and inference

| Seed | Model | Ordinary raw / calibrated NLL | Whole raw / calibrated NLL | One image (ms) | 1,024 images (ms) |
|---:|---|---:|---:|---:|---:|
| 42 | warm_groups | 0.132607 / 0.125961 | 0.337203 / 0.331233 | 1.4064 | 17.699 |
| 42 | polar_power | 0.143681 / 0.131747 | 0.347228 / 0.336524 | 1.3844 | 17.608 |
| 42 | attention_refined | 0.131405 / 0.125854 | 0.336065 / 0.331084 | 1.6365 | 18.142 |
| 42 | folded W48 | 0.255240 / 0.185524 | 0.490611 / 0.456062 | 1.4437 | 25.674 |
| 42 | archived W48 | 0.255407 / 0.185542 | 0.490706 / 0.456045 | 1.6653 | 25.816 |
| 17 | warm_groups | 0.138030 / 0.131949 | 0.342349 / 0.336934 | 1.4332 | 17.940 |
| 17 | polar_power | 0.141141 / 0.130161 | 0.344685 / 0.334766 | 1.3857 | 17.577 |
| 17 | attention_refined | 0.138851 / 0.134068 | 0.343373 / 0.339196 | 1.6172 | 18.133 |
| 17 | folded W48 | 0.260202 / 0.195211 | 0.503312 / 0.473153 | 1.4432 | 25.612 |
| 17 | archived W48 | 0.260155 / 0.195179 | 0.503276 / 0.473128 | 1.6862 | 25.935 |
| 29 | warm_groups | 0.134180 / 0.128430 | 0.338669 / 0.333506 | 1.3857 | 18.227 |
| 29 | polar_power | 0.142285 / 0.131168 | 0.346002 / 0.336031 | 1.3553 | 17.853 |
| 29 | attention_refined | 0.135269 / 0.130645 | 0.339635 / 0.335495 | 1.6308 | 18.532 |
| 29 | folded W48 | 0.252289 / 0.192407 | 0.504470 / 0.479598 | 1.4050 | 25.842 |
| 29 | archived W48 | 0.252264 / 0.192404 | 0.504461 / 0.479605 | 1.6499 | 26.186 |

Archived Softplus W48 with cross-fitted temperature scaling scored 0.178338 ordinary NLL and 0.427814 whole-set NLL. Timing includes decoding the output labels. The 1,024-image request used eight batches of 128. Each model had ten warm-ups and three interleaved blocks of fifty timed requests per input size.

## 3. Paired comparisons

Positive differences favour warm_groups. Fixed and lost count changes in correctness on the same images. The two-sided exact McNemar test uses those discordant counts. The 95% intervals resample validation groups 4,000 times. For the joint interval we average the three seeds within each image before sampling. The validation set guided development, so the intervals omit selection uncertainty.

| Seed | Control | Subset | Fixed / lost | McNemar p | Difference (pp) | Grouped 95% interval (pp) |
|---|---|---|---:|---:|---:|---:|
| 42 | polar_power | ordinary | 32 / 25 | 0.42704 | +0.173 | [-0.197, +0.543] |
| 42 | polar_power | whole | 39 / 32 | 0.47669 | +0.156 | [-0.222, +0.511] |
| 42 | attention_refined | ordinary | 5 / 12 | 0.14346 | -0.173 | [-0.370, +0.025] |
| 42 | attention_refined | whole | 15 / 26 | 0.11728 | -0.244 | [-0.533, +0.044] |
| 42 | folded W48 | ordinary | 63 / 35 | 0.0060926 | +0.691 | [+0.197, +1.160] |
| 42 | folded W48 | whole | 119 / 90 | 0.052509 | +0.644 | [+0.022, +1.267] |
| 42 | archived W48 | ordinary | 63 / 35 | 0.0060926 | +0.691 | [+0.197, +1.160] |
| 42 | archived W48 | whole | 119 / 90 | 0.052509 | +0.644 | [+0.022, +1.267] |
| 17 | polar_power | ordinary | 29 / 35 | 0.53231 | -0.148 | [-0.543, +0.247] |
| 17 | polar_power | whole | 84 / 80 | 0.81487 | +0.089 | [-0.467, +0.622] |
| 17 | attention_refined | ordinary | 14 / 13 | 1 | +0.025 | [-0.222, +0.271] |
| 17 | attention_refined | whole | 25 / 23 | 0.88543 | +0.044 | [-0.267, +0.356] |
| 17 | folded W48 | ordinary | 76 / 45 | 0.0061508 | +0.765 | [+0.247, +1.308] |
| 17 | folded W48 | whole | 126 / 86 | 0.0072506 | +0.889 | [+0.267, +1.511] |
| 17 | archived W48 | ordinary | 76 / 45 | 0.0061508 | +0.765 | [+0.247, +1.308] |
| 17 | archived W48 | whole | 126 / 86 | 0.0072506 | +0.889 | [+0.267, +1.511] |
| 29 | polar_power | ordinary | 21 / 27 | 0.47088 | -0.148 | [-0.493, +0.173] |
| 29 | polar_power | whole | 23 / 33 | 0.22881 | -0.222 | [-0.556, +0.111] |
| 29 | attention_refined | ordinary | 10 / 15 | 0.42436 | -0.123 | [-0.370, +0.099] |
| 29 | attention_refined | whole | 63 / 61 | 0.92849 | +0.044 | [-0.444, +0.533] |
| 29 | folded W48 | ordinary | 58 / 51 | 0.5657 | +0.173 | [-0.321, +0.715] |
| 29 | folded W48 | whole | 108 / 91 | 0.25665 | +0.378 | [-0.244, +0.978] |
| 29 | archived W48 | ordinary | 58 / 51 | 0.5657 | +0.173 | [-0.321, +0.715] |
| 29 | archived W48 | whole | 108 / 91 | 0.25665 | +0.378 | [-0.244, +0.978] |
| mean | polar_power | ordinary | — | — | -0.041 | [-0.255, +0.164] |
| mean | polar_power | whole | — | — | +0.007 | [-0.244, +0.252] |
| mean | attention_refined | ordinary | — | — | -0.090 | [-0.222, +0.049] |
| mean | attention_refined | whole | — | — | -0.052 | [-0.289, +0.178] |
| mean | folded W48 | ordinary | — | — | +0.543 | [+0.189, +0.921] |
| mean | folded W48 | whole | — | — | +0.637 | [+0.141, +1.141] |
| mean | archived W48 | ordinary | — | — | +0.543 | [+0.189, +0.921] |
| mean | archived W48 | whole | — | — | +0.637 | [+0.141, +1.141] |

The grouped 95% interval for warm_groups whole-set accuracy is 86.73% to 88.60%.

## 4. Reduced-notebook verification

These measurements belong to warm_groups. The load path ran in a separate fresh process with access to the training file blocked. Each path used the same 4,500 validation images as a stand-in for the instructor file.

| Seed | Train and evaluate (s) | Load and evaluate (s) | Reload mismatches / 4,500 | Path mismatches / 4,500 |
|---:|---:|---:|---:|---:|
| 42 | 399.86 | 6.79 | 0 | 0 |
| 17 | 394.77 | 6.78 | 0 | 0 |
| 29 | 403.68 | 6.88 | 0 | 0 |
