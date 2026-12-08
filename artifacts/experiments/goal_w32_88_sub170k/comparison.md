# Three-seed validation comparison

These are archived measurements. The W48 timing rows come from the polar_power comparison. The attention_refined timings come from its separate L4 comparison.

Each seed uses the same 4,054 ordinary and 446 streak images. Gap is ordinary training accuracy minus ordinary validation accuracy in percentage points. Negative log likelihood (NLL) measures how much probability the model assigns to the correct class. Lower values are better. The calibrated value scores each validation fold using a temperature fitted on the other four folds. Checkpoints return raw scores.

## 1. Errors and accuracy

| Seed | Model | Parameters | Ordinary errors | Whole errors | Streak accuracy | Whole accuracy | Gap (pp) |
|---:|---|---:|---:|---:|---:|---:|---:|
| 42 | polar_power | 165,673 | 163 | 549 | 13.45% | 87.8000% | 2.830 |
| 42 | attention_refined | 189,161 | 149 | 531 | 14.35% | 88.2000% | 3.109 |
| 42 | folded W48 | 318,473 | 184 | 571 | 13.23% | 87.3111% | 4.438 |
| 42 | archived W48 | 318,953 | 184 | 571 | 13.23% | 87.3111% | 4.438 |
| 17 | polar_power | 165,673 | 166 | 564 | 10.76% | 87.4667% | 2.793 |
| 17 | attention_refined | 189,161 | 173 | 562 | 12.78% | 87.5111% | 3.701 |
| 17 | folded W48 | 318,473 | 203 | 600 | 10.99% | 86.6667% | 4.928 |
| 17 | archived W48 | 318,953 | 203 | 600 | 10.99% | 86.6667% | 4.928 |
| 29 | polar_power | 165,673 | 167 | 551 | 13.90% | 87.7556% | 2.998 |
| 29 | attention_refined | 189,161 | 168 | 563 | 11.43% | 87.4889% | 3.578 |
| 29 | folded W48 | 318,473 | 180 | 578 | 10.76% | 87.1556% | 4.318 |
| 29 | archived W48 | 318,953 | 180 | 578 | 10.76% | 87.1556% | 4.318 |

## 2. Calibration and inference

| Seed | Model | Ordinary raw / calibrated NLL | Whole raw / calibrated NLL | One image (ms) | 1,024 images (ms) |
|---:|---|---:|---:|---:|---:|
| 42 | polar_power | 0.143681 / 0.131747 | 0.347228 / 0.336524 | 1.4768 | 18.252 |
| 42 | attention_refined | 0.131405 / 0.125854 | 0.336065 / 0.331084 | 1.6365 | 18.142 |
| 42 | folded W48 | 0.255240 / 0.185524 | 0.490611 / 0.456062 | 1.5295 | 26.348 |
| 42 | archived W48 | 0.255407 / 0.185542 | 0.490706 / 0.456045 | 1.7804 | 26.661 |
| 17 | polar_power | 0.141141 / 0.130161 | 0.344685 / 0.334766 | 1.4338 | 18.359 |
| 17 | attention_refined | 0.138851 / 0.134068 | 0.343373 / 0.339196 | 1.6172 | 18.133 |
| 17 | folded W48 | 0.260202 / 0.195211 | 0.503312 / 0.473153 | 1.5033 | 26.646 |
| 17 | archived W48 | 0.260155 / 0.195179 | 0.503276 / 0.473128 | 1.7432 | 27.132 |
| 29 | polar_power | 0.142285 / 0.131168 | 0.346002 / 0.336031 | 1.5691 | 18.183 |
| 29 | attention_refined | 0.135269 / 0.130645 | 0.339635 / 0.335495 | 1.6308 | 18.532 |
| 29 | folded W48 | 0.252289 / 0.192407 | 0.504470 / 0.479598 | 1.6268 | 26.294 |
| 29 | archived W48 | 0.252264 / 0.192404 | 0.504461 / 0.479605 | 1.8108 | 26.828 |

Archived Softplus W48 with cross-fitted temperature scaling scored 0.178338 ordinary NLL and 0.427814 whole-set NLL. Timing includes decoding the output labels. The 1,024-image request used eight batches of 128. Each model had ten warm-ups and three interleaved blocks of fifty timed requests per input size.

## 3. Paired comparisons

Positive differences favour polar_power. Fixed and lost count changes in correctness on the same images. The two-sided exact McNemar test uses those discordant counts. The 95% intervals resample validation groups 4,000 times. For the joint interval we average the three seeds within each image before sampling. The validation set guided development, so the intervals omit selection uncertainty.

| Seed | Control | Subset | Fixed / lost | McNemar p | Difference (pp) | Grouped 95% interval (pp) |
|---|---|---|---:|---:|---:|---:|
| 42 | attention_refined | ordinary | 27 / 41 | 0.11425 | -0.345 | [-0.740, +0.050] |
| 42 | attention_refined | whole | 38 / 56 | 0.078976 | -0.400 | [-0.822, +0.022] |
| 42 | folded W48 | ordinary | 64 / 43 | 0.052668 | +0.518 | [+0.000, +1.036] |
| 42 | folded W48 | whole | 118 / 96 | 0.15097 | +0.489 | [-0.133, +1.134] |
| 42 | archived W48 | ordinary | 64 / 43 | 0.052668 | +0.518 | [+0.000, +1.036] |
| 42 | archived W48 | whole | 118 / 96 | 0.15097 | +0.489 | [-0.133, +1.134] |
| 17 | attention_refined | ordinary | 35 / 28 | 0.44996 | +0.173 | [-0.197, +0.567] |
| 17 | attention_refined | whole | 80 / 82 | 0.93741 | -0.044 | [-0.600, +0.511] |
| 17 | folded W48 | ordinary | 68 / 31 | 0.00025535 | +0.913 | [+0.444, +1.406] |
| 17 | folded W48 | whole | 100 / 64 | 0.0061035 | +0.800 | [+0.244, +1.356] |
| 17 | archived W48 | ordinary | 68 / 31 | 0.00025535 | +0.913 | [+0.444, +1.406] |
| 17 | archived W48 | whole | 100 / 64 | 0.0061035 | +0.800 | [+0.244, +1.356] |
| 29 | attention_refined | ordinary | 28 / 27 | 1 | +0.025 | [-0.345, +0.370] |
| 29 | attention_refined | whole | 85 / 73 | 0.38157 | +0.267 | [-0.267, +0.822] |
| 29 | folded W48 | ordinary | 57 / 44 | 0.2323 | +0.321 | [-0.148, +0.814] |
| 29 | folded W48 | whole | 109 / 82 | 0.059648 | +0.600 | [+0.000, +1.200] |
| 29 | archived W48 | ordinary | 57 / 44 | 0.2323 | +0.321 | [-0.148, +0.814] |
| 29 | archived W48 | whole | 109 / 82 | 0.059648 | +0.600 | [+0.000, +1.200] |
| mean | attention_refined | ordinary | — | — | -0.049 | [-0.280, +0.189] |
| mean | attention_refined | whole | — | — | -0.059 | [-0.333, +0.215] |
| mean | folded W48 | ordinary | — | — | +0.584 | [+0.247, +0.937] |
| mean | folded W48 | whole | — | — | +0.630 | [+0.200, +1.059] |
| mean | archived W48 | ordinary | — | — | +0.584 | [+0.247, +0.937] |
| mean | archived W48 | whole | — | — | +0.630 | [+0.200, +1.059] |

The grouped 95% interval for polar_power whole-set accuracy is 86.74% to 88.56%.

## 4. Reduced-notebook verification

These measurements belong to polar_power. The load path ran in a separate fresh process with access to the training file blocked. Each path used the same 4,500 validation images as a stand-in for the instructor file.

| Seed | Train and evaluate (s) | Load and evaluate (s) | Reload mismatches / 4,500 | Path mismatches / 4,500 |
|---:|---:|---:|---:|---:|
| 42 | 222.22 | 7.26 | 0 | 0 |
| 17 | 216.80 | 6.84 | 0 | 0 |
| 29 | 216.58 | 6.76 | 0 | 0 |
