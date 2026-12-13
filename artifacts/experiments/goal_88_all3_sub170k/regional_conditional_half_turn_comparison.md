# Three-seed verification for regional_conditional_half_turn

The student classified 11,901/13,500 validation predictions correctly (88.1556% mean accuracy) across three independent training seeds. Checks below the required thresholds included latency.

## 1. Accuracy and inference latency

Each seed used all 4,500 validation images, including 446 streak images. The ordinary gap is the accuracy difference between the 18,900 training and 4,054 validation images below the archived training-derived streak cutoff, in percentage points. Both latency columns give end-to-end median milliseconds with interleaved L4 measurements.

| Model | Seed | Parameters | Correct | Accuracy (%) | Ordinary errors | Streaks correct | Gap (pp) | N = 1 (ms) | N = 1,024 (ms) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| regional_conditional_half_turn | 42 | 168,630 | 3,963 | 88.0667 | 151 | 60 | 2.211 | 1.4391 | 32.176 |
| regional_conditional_half_turn | 17 | 168,630 | 3,972 | 88.2667 | 136 | 54 | 1.879 | 1.5200 | 32.005 |
| regional_conditional_half_turn | 29 | 168,630 | 3,966 | 88.1333 | 146 | 58 | 2.157 | 1.5190 | 32.600 |
| regional_morph_guided | 42 | 156,169 | 3,946 | 87.6889 | 158 | 50 | 2.633 | 1.5378 | 17.894 |
| regional_morph_guided | 17 | 156,169 | 3,945 | 87.6667 | 169 | 60 | 2.925 | 1.5634 | 18.579 |
| regional_morph_guided | 29 | 156,169 | 3,954 | 87.8667 | 158 | 58 | 2.659 | 1.5753 | 18.247 |
| polar_power | 42 | 165,673 | 3,951 | 87.8000 | 163 | 60 | 2.830 | 1.4246 | 17.124 |
| polar_power | 17 | 165,673 | 3,936 | 87.4667 | 166 | 48 | 2.793 | 1.4266 | 17.468 |
| polar_power | 29 | 165,673 | 3,949 | 87.7556 | 167 | 62 | 2.998 | 1.4509 | 17.622 |
| folded W48 | 42 | 318,473 | 3,929 | 87.3111 | 184 | 59 | 4.438 | 1.4809 | 25.775 |
| folded W48 | 17 | 318,473 | 3,900 | 86.6667 | 203 | 49 | 4.928 | 1.4995 | 26.257 |
| folded W48 | 29 | 318,473 | 3,922 | 87.1556 | 180 | 48 | 4.318 | 1.4929 | 26.336 |
| archived W48 | 42 | 318,953 | 3,929 | 87.3111 | 184 | 59 | 4.438 | 1.7364 | 26.200 |
| archived W48 | 17 | 318,953 | 3,900 | 86.6667 | 203 | 49 | 4.928 | 1.7286 | 26.632 |
| archived W48 | 29 | 318,953 | 3,922 | 87.1556 | 180 | 48 | 4.318 | 1.7424 | 26.428 |

## 2. Negative log likelihood

The student temperature comes from a matching replica evaluated on a held-out training fold. Control calibration values come from the archived comparison. Raw values use freshly loaded models.

| Model | Seed | Ordinary raw | Ordinary calibrated | Whole raw | Whole calibrated |
| --- | --- | --- | --- | --- | --- |
| regional_conditional_half_turn | 42 | 0.11907 | 0.11708 | 0.32531 | 0.32354 |
| regional_conditional_half_turn | 17 | 0.11911 | 0.11649 | 0.32547 | 0.32317 |
| regional_conditional_half_turn | 29 | 0.12031 | 0.11888 | 0.32652 | 0.32526 |
| regional_conditional_half_turn | Mean | 0.11950 | 0.11748 | 0.32577 | 0.32399 |
| regional_morph_guided | 42 | 0.14198 | 0.12826 | 0.34582 | 0.33354 |
| regional_morph_guided | 17 | 0.14244 | 0.12775 | 0.34620 | 0.33305 |
| regional_morph_guided | 29 | 0.13964 | 0.12557 | 0.34336 | 0.33066 |
| regional_morph_guided | Mean | 0.14135 | 0.12719 | 0.34513 | 0.33242 |
| polar_power | 42 | 0.14368 | 0.13175 | 0.34723 | 0.33652 |
| polar_power | 17 | 0.14114 | 0.13016 | 0.34469 | 0.33477 |
| polar_power | 29 | 0.14228 | 0.13117 | 0.34600 | 0.33603 |
| polar_power | Mean | 0.14237 | 0.13103 | 0.34597 | 0.33577 |
| folded W48 | 42 | 0.25524 | 0.18552 | 0.49061 | 0.45606 |
| folded W48 | 17 | 0.26020 | 0.19521 | 0.50331 | 0.47315 |
| folded W48 | 29 | 0.25229 | 0.19241 | 0.50447 | 0.47960 |
| folded W48 | Mean | 0.25591 | 0.19105 | 0.49946 | 0.46960 |
| archived W48 | 42 | 0.25541 | 0.18554 | 0.49071 | 0.45604 |
| archived W48 | 17 | 0.26015 | 0.19518 | 0.50328 | 0.47313 |
| archived W48 | 29 | 0.25226 | 0.19240 | 0.50446 | 0.47961 |
| archived W48 | Mean | 0.25594 | 0.19104 | 0.49948 | 0.46959 |

## 3. Paired comparisons

Positive differences favor the student. Gained and lost count discordant images. Intervals use 4,000 grouped bootstrap replicates. Mean intervals keep all three seeds together for each image. The exact two-sided McNemar test uses the discordant pairs within each seed. These intervals condition on the selected architectures. Repeated model selection on the frozen validation set introduces additional uncertainty.

| Control | Subset | Seed | Difference (pp) | Grouped 95% interval (pp) | Gained | Lost | McNemar p |
| --- | --- | --- | --- | --- | --- | --- | --- |
| regional_morph_guided | whole | 42 | +0.378 | -0.178 to +0.933 | 94 | 77 | 0.22101 |
| regional_morph_guided | ordinary | 42 | +0.173 | -0.247 to +0.592 | 41 | 34 | 0.48868 |
| polar_power | whole | 42 | +0.267 | -0.156 to +0.689 | 52 | 40 | 0.25132 |
| polar_power | ordinary | 42 | +0.296 | -0.099 to +0.691 | 41 | 29 | 0.18822 |
| folded W48 | whole | 42 | +0.756 | +0.133 to +1.378 | 121 | 87 | 0.021903 |
| folded W48 | ordinary | 42 | +0.814 | +0.321 to +1.307 | 68 | 35 | 0.0014897 |
| archived W48 | whole | 42 | +0.756 | +0.133 to +1.378 | 121 | 87 | 0.021903 |
| archived W48 | ordinary | 42 | +0.814 | +0.321 to +1.307 | 68 | 35 | 0.0014897 |
| regional_morph_guided | whole | 17 | +0.600 | +0.044 to +1.156 | 97 | 70 | 0.043902 |
| regional_morph_guided | ordinary | 17 | +0.814 | +0.419 to +1.209 | 49 | 16 | 5.0848e-05 |
| polar_power | whole | 17 | +0.800 | +0.222 to +1.378 | 104 | 68 | 0.0074339 |
| polar_power | ordinary | 17 | +0.740 | +0.321 to +1.159 | 54 | 24 | 0.000901 |
| folded W48 | whole | 17 | +1.600 | +0.978 to +2.244 | 144 | 72 | 1.092e-06 |
| folded W48 | ordinary | 17 | +1.653 | +1.135 to +2.195 | 96 | 29 | 1.4293e-09 |
| archived W48 | whole | 17 | +1.600 | +0.978 to +2.244 | 144 | 72 | 1.092e-06 |
| archived W48 | ordinary | 17 | +1.653 | +1.135 to +2.195 | 96 | 29 | 1.4293e-09 |
| regional_morph_guided | whole | 29 | +0.267 | -0.156 to +0.689 | 52 | 40 | 0.25132 |
| regional_morph_guided | ordinary | 29 | +0.296 | -0.123 to +0.715 | 42 | 30 | 0.19451 |
| polar_power | whole | 29 | +0.378 | -0.044 to +0.800 | 56 | 39 | 0.10017 |
| polar_power | ordinary | 29 | +0.518 | +0.074 to +0.962 | 50 | 29 | 0.02382 |
| folded W48 | whole | 29 | +0.978 | +0.378 to +1.578 | 120 | 76 | 0.0020518 |
| folded W48 | ordinary | 29 | +0.839 | +0.345 to +1.332 | 69 | 35 | 0.0011086 |
| archived W48 | whole | 29 | +0.978 | +0.378 to +1.578 | 120 | 76 | 0.0020518 |
| archived W48 | ordinary | 29 | +0.839 | +0.345 to +1.332 | 69 | 35 | 0.0011086 |
| regional_morph_guided | whole | mean | +0.415 | +0.059 to +0.770 | — | — | — |
| regional_morph_guided | ordinary | mean | +0.428 | +0.148 to +0.707 | — | — | — |
| polar_power | whole | mean | +0.481 | +0.170 to +0.793 | — | — | — |
| polar_power | ordinary | mean | +0.518 | +0.247 to +0.806 | — | — | — |
| folded W48 | whole | mean | +1.111 | +0.629 to +1.607 | — | — | — |
| folded W48 | ordinary | mean | +1.102 | +0.740 to +1.472 | — | — | — |
| archived W48 | whole | mean | +1.111 | +0.629 to +1.607 | — | — | — |
| archived W48 | ordinary | mean | +1.102 | +0.740 to +1.472 | — | — | — |

## 4. Independent notebook verification

| Seed | Cells 1 → 3 (s) | Cells 2 → 3 (s) | Reload mismatches | Cross-path mismatches | Files |
| --- | --- | --- | --- | --- | --- |
| 42 | 479.258 | 19.618 | 0/4500 | 0/4500 | [Notebook](confirmations/regional_conditional_half_turn/regional_conditional_half_turn_s42.ipynb) · [Model](confirmations/regional_conditional_half_turn/regional_conditional_half_turn_s42.keras) · [Verification](confirmations/regional_conditional_half_turn/regional_conditional_half_turn_s42_confirmed.json) |
| 17 | 489.230 | 20.476 | 0/4500 | 0/4500 | [Notebook](confirmations/regional_conditional_half_turn/regional_conditional_half_turn_s17.ipynb) · [Model](confirmations/regional_conditional_half_turn/regional_conditional_half_turn_s17.keras) · [Verification](confirmations/regional_conditional_half_turn/regional_conditional_half_turn_s17_confirmed.json) |
| 29 | 488.877 | 19.769 | 0/4500 | 0/4500 | [Notebook](confirmations/regional_conditional_half_turn/regional_conditional_half_turn_s29.ipynb) · [Model](confirmations/regional_conditional_half_turn/regional_conditional_half_turn_s29.keras) · [Verification](confirmations/regional_conditional_half_turn/regional_conditional_half_turn_s29_confirmed.json) |

Frozen split SHA-256 `baad48c912822896d0ca2d8c4dc49c41087f2de8ed2e313ecfd5d89eb2c3f2ce`. [Full-precision results](regional_conditional_half_turn_comparison.json)
