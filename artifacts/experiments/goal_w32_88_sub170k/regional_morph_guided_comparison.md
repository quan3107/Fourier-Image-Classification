# Three-seed validation comparison

The candidate, polar_power and both W48 controls share a fresh L4 timing session per seed. The attention_refined timings come from its archived comparison.

Each seed uses the same 4,054 ordinary and 446 streak images. Gap is ordinary training accuracy minus ordinary validation accuracy in percentage points. Negative log likelihood (NLL) measures how much probability the model assigns to the correct class. Lower values are better. The calibrated value scores each validation fold using a temperature fitted on the other four folds. Checkpoints return raw scores.

## 1. Errors and accuracy

| Seed | Model | Parameters | Ordinary errors | Whole errors | Streak accuracy | Whole accuracy | Gap (pp) |
|---:|---|---:|---:|---:|---:|---:|---:|
| 42 | regional_morph_guided | 156,169 | 158 | 554 | 11.21% | 87.6889% | 2.633 |
| 42 | polar_power | 165,673 | 163 | 549 | 13.45% | 87.8000% | 2.830 |
| 42 | attention_refined | 189,161 | 149 | 531 | 14.35% | 88.2000% | 3.109 |
| 42 | folded W48 | 318,473 | 184 | 571 | 13.23% | 87.3111% | 4.438 |
| 42 | archived W48 | 318,953 | 184 | 571 | 13.23% | 87.3111% | 4.438 |
| 17 | regional_morph_guided | 156,169 | 169 | 555 | 13.45% | 87.6667% | 2.925 |
| 17 | polar_power | 165,673 | 166 | 564 | 10.76% | 87.4667% | 2.793 |
| 17 | attention_refined | 189,161 | 173 | 562 | 12.78% | 87.5111% | 3.701 |
| 17 | folded W48 | 318,473 | 203 | 600 | 10.99% | 86.6667% | 4.928 |
| 17 | archived W48 | 318,953 | 203 | 600 | 10.99% | 86.6667% | 4.928 |
| 29 | regional_morph_guided | 156,169 | 158 | 546 | 13.00% | 87.8667% | 2.659 |
| 29 | polar_power | 165,673 | 167 | 551 | 13.90% | 87.7556% | 2.998 |
| 29 | attention_refined | 189,161 | 168 | 563 | 11.43% | 87.4889% | 3.578 |
| 29 | folded W48 | 318,473 | 180 | 578 | 10.76% | 87.1556% | 4.318 |
| 29 | archived W48 | 318,953 | 180 | 578 | 10.76% | 87.1556% | 4.318 |

## 2. Calibration and inference

| Seed | Model | Ordinary raw / calibrated NLL | Whole raw / calibrated NLL | One image (ms) | 1,024 images (ms) |
|---:|---|---:|---:|---:|---:|
| 42 | regional_morph_guided | 0.141981 / 0.128264 | 0.345823 / 0.333544 | 1.5707 | 18.578 |
| 42 | polar_power | 0.143681 / 0.131747 | 0.347228 / 0.336524 | 1.4423 | 18.035 |
| 42 | attention_refined | 0.131405 / 0.125854 | 0.336065 / 0.331084 | 1.6365 | 18.142 |
| 42 | folded W48 | 0.255240 / 0.185524 | 0.490611 / 0.456062 | 1.4888 | 25.911 |
| 42 | archived W48 | 0.255407 / 0.185542 | 0.490706 / 0.456045 | 1.7204 | 26.018 |
| 17 | regional_morph_guided | 0.142440 / 0.127751 | 0.346201 / 0.333049 | 1.5352 | 18.482 |
| 17 | polar_power | 0.141141 / 0.130161 | 0.344685 / 0.334766 | 1.4035 | 17.843 |
| 17 | attention_refined | 0.138851 / 0.134068 | 0.343373 / 0.339196 | 1.6172 | 18.133 |
| 17 | folded W48 | 0.260202 / 0.195211 | 0.503312 / 0.473153 | 1.4647 | 26.160 |
| 17 | archived W48 | 0.260155 / 0.195179 | 0.503276 / 0.473128 | 1.7005 | 26.236 |
| 29 | regional_morph_guided | 0.139636 / 0.125569 | 0.343359 / 0.330656 | 1.4842 | 18.203 |
| 29 | polar_power | 0.142285 / 0.131168 | 0.346002 / 0.336031 | 1.3809 | 17.376 |
| 29 | attention_refined | 0.135269 / 0.130645 | 0.339635 / 0.335495 | 1.6308 | 18.532 |
| 29 | folded W48 | 0.252289 / 0.192407 | 0.504470 / 0.479598 | 1.4423 | 25.573 |
| 29 | archived W48 | 0.252264 / 0.192404 | 0.504461 / 0.479605 | 1.6695 | 25.758 |

Archived Softplus W48 with cross-fitted temperature scaling scored 0.178338 ordinary NLL and 0.427814 whole-set NLL. Timing includes decoding the output labels. The 1,024-image request used eight batches of 128. Each model had ten warm-ups and three interleaved blocks of fifty timed requests per input size.

## 3. Paired comparisons

Positive differences favour regional_morph_guided. Fixed and lost count changes in correctness on the same images. The two-sided exact McNemar test uses those discordant counts. The 95% intervals resample validation groups 4,000 times. For the joint interval we average the three seeds within each image before sampling. The validation set guided development, so the intervals omit selection uncertainty.

| Seed | Control | Subset | Fixed / lost | McNemar p | Difference (pp) | Grouped 95% interval (pp) |
|---|---|---|---:|---:|---:|---:|
| 42 | polar_power | ordinary | 35 / 30 | 0.62014 | +0.123 | [-0.247, +0.518] |
| 42 | polar_power | whole | 79 / 84 | 0.75416 | -0.111 | [-0.667, +0.444] |
| 42 | attention_refined | ordinary | 29 / 38 | 0.32843 | -0.222 | [-0.617, +0.173] |
| 42 | attention_refined | whole | 70 / 93 | 0.084543 | -0.511 | [-1.067, +0.044] |
| 42 | folded W48 | ordinary | 60 / 34 | 0.0095478 | +0.641 | [+0.173, +1.110] |
| 42 | folded W48 | whole | 101 / 84 | 0.23938 | +0.378 | [-0.200, +0.956] |
| 42 | archived W48 | ordinary | 60 / 34 | 0.0095478 | +0.641 | [+0.173, +1.110] |
| 42 | archived W48 | whole | 101 / 84 | 0.23938 | +0.378 | [-0.200, +0.956] |
| 17 | polar_power | ordinary | 33 / 36 | 0.80995 | -0.074 | [-0.493, +0.321] |
| 17 | polar_power | whole | 88 / 79 | 0.53601 | +0.200 | [-0.378, +0.756] |
| 17 | attention_refined | ordinary | 37 / 33 | 0.7202 | +0.099 | [-0.321, +0.494] |
| 17 | attention_refined | whole | 87 / 80 | 0.64257 | +0.156 | [-0.400, +0.711] |
| 17 | folded W48 | ordinary | 74 / 40 | 0.0018667 | +0.839 | [+0.345, +1.357] |
| 17 | folded W48 | whole | 126 / 81 | 0.0021502 | +1.000 | [+0.378, +1.600] |
| 17 | archived W48 | ordinary | 74 / 40 | 0.0018667 | +0.839 | [+0.345, +1.357] |
| 17 | archived W48 | whole | 126 / 81 | 0.0021502 | +1.000 | [+0.378, +1.600] |
| 29 | polar_power | ordinary | 35 / 26 | 0.30568 | +0.222 | [-0.173, +0.592] |
| 29 | polar_power | whole | 42 / 37 | 0.65296 | +0.111 | [-0.289, +0.511] |
| 29 | attention_refined | ordinary | 41 / 31 | 0.28878 | +0.247 | [-0.148, +0.641] |
| 29 | attention_refined | whole | 96 / 79 | 0.22637 | +0.378 | [-0.178, +0.956] |
| 29 | folded W48 | ordinary | 61 / 39 | 0.0352 | +0.543 | [+0.074, +1.011] |
| 29 | folded W48 | whole | 112 / 80 | 0.025016 | +0.711 | [+0.111, +1.311] |
| 29 | archived W48 | ordinary | 61 / 39 | 0.0352 | +0.543 | [+0.074, +1.011] |
| 29 | archived W48 | whole | 112 / 80 | 0.025016 | +0.711 | [+0.111, +1.311] |
| mean | polar_power | ordinary | — | — | +0.090 | [-0.132, +0.312] |
| mean | polar_power | whole | — | — | +0.067 | [-0.222, +0.356] |
| mean | attention_refined | ordinary | — | — | +0.041 | [-0.206, +0.304] |
| mean | attention_refined | whole | — | — | +0.007 | [-0.304, +0.311] |
| mean | folded W48 | ordinary | — | — | +0.674 | [+0.321, +1.028] |
| mean | folded W48 | whole | — | — | +0.696 | [+0.281, +1.104] |
| mean | archived W48 | ordinary | — | — | +0.674 | [+0.321, +1.028] |
| mean | archived W48 | whole | — | — | +0.696 | [+0.281, +1.104] |

The grouped 95% interval for regional_morph_guided whole-set accuracy is 86.83% to 88.62%.

## 4. Reduced-notebook verification

These measurements belong to regional_morph_guided. The load path ran in a separate fresh process with access to the training file blocked. Each path used the same 4,500 validation images as a stand-in for the instructor file.

| Seed | Train and evaluate (s) | Load and evaluate (s) | Reload mismatches / 4,500 | Path mismatches / 4,500 |
|---:|---:|---:|---:|---:|
| 42 | 446.30 | 6.98 | 0 | 0 |
| 17 | 444.64 | 7.09 | 0 | 0 |
| 29 | 449.38 | 6.99 | 0 | 0 |
