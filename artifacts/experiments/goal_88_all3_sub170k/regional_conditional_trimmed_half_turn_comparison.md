# Three-seed verification for regional_conditional_trimmed_half_turn

The student classified 11,904/13,500 validation predictions correctly (88.1778% mean accuracy) across three independent training seeds. All recorded acceptance checks passed.

## 1. Accuracy and inference latency

Each seed used all 4,500 validation images, including 446 streak images. The ordinary gap is the accuracy difference between the 18,900 training and 4,054 validation images below the archived training-derived streak cutoff, in percentage points. Both latency columns give end-to-end median milliseconds with interleaved L4 measurements.

| Model | Seed | Parameters | Correct | Accuracy (%) | Ordinary errors | Streaks correct | Gap (pp) | N = 1 (ms) | N = 1,024 (ms) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Cropped Hartley student | 42 | 168,630 | 3,961 | 88.0222 | 153 | 60 | 2.287 | 1.5295 | 23.858 |
| Cropped Hartley student | 17 | 168,630 | 3,973 | 88.2889 | 135 | 54 | 1.870 | 1.4497 | 23.320 |
| Cropped Hartley student | 29 | 168,630 | 3,970 | 88.2222 | 142 | 58 | 2.021 | 1.4513 | 24.337 |
| regional_morph_guided | 42 | 156,169 | 3,946 | 87.6889 | 158 | 50 | 2.633 | 1.6000 | 18.131 |
| regional_morph_guided | 17 | 156,169 | 3,945 | 87.6667 | 169 | 60 | 2.925 | 1.5339 | 18.517 |
| regional_morph_guided | 29 | 156,169 | 3,954 | 87.8667 | 158 | 58 | 2.659 | 1.5762 | 18.286 |
| polar_power | 42 | 165,673 | 3,951 | 87.8000 | 163 | 60 | 2.830 | 1.4377 | 17.398 |
| polar_power | 17 | 165,673 | 3,936 | 87.4667 | 166 | 48 | 2.793 | 1.4077 | 17.880 |
| polar_power | 29 | 165,673 | 3,949 | 87.7556 | 167 | 62 | 2.998 | 1.4591 | 17.554 |
| folded W48 | 42 | 318,473 | 3,929 | 87.3111 | 184 | 59 | 4.438 | 1.5031 | 25.134 |
| folded W48 | 17 | 318,473 | 3,900 | 86.6667 | 203 | 49 | 4.928 | 1.4675 | 25.723 |
| folded W48 | 29 | 318,473 | 3,922 | 87.1556 | 180 | 48 | 4.318 | 1.5161 | 25.308 |
| archived W48 | 42 | 318,953 | 3,929 | 87.3111 | 184 | 59 | 4.438 | 1.7429 | 25.519 |
| archived W48 | 17 | 318,953 | 3,900 | 86.6667 | 203 | 49 | 4.928 | 1.6910 | 25.745 |
| archived W48 | 29 | 318,953 | 3,922 | 87.1556 | 180 | 48 | 4.318 | 1.7422 | 25.804 |

## 2. Negative log likelihood

The student temperature comes from a matching replica evaluated on a held-out training fold. Control calibration values come from the archived comparison. Raw values use freshly loaded models.

| Model | Seed | Ordinary raw | Ordinary calibrated | Whole raw | Whole calibrated |
| --- | --- | --- | --- | --- | --- |
| Cropped Hartley student | 42 | 0.11821 | 0.11624 | 0.32456 | 0.32281 |
| Cropped Hartley student | 17 | 0.11912 | 0.11650 | 0.32547 | 0.32316 |
| Cropped Hartley student | 29 | 0.11977 | 0.11830 | 0.32602 | 0.32472 |
| Cropped Hartley student | Mean | 0.11903 | 0.11701 | 0.32535 | 0.32356 |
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
| regional_morph_guided | whole | 42 | +0.333 | -0.222 to +0.911 | 96 | 81 | 0.29264 |
| regional_morph_guided | ordinary | 42 | +0.123 | -0.321 to +0.543 | 43 | 38 | 0.65699 |
| polar_power | whole | 42 | +0.222 | -0.222 to +0.644 | 53 | 43 | 0.3584 |
| polar_power | ordinary | 42 | +0.247 | -0.173 to +0.666 | 42 | 32 | 0.29541 |
| folded W48 | whole | 42 | +0.711 | +0.089 to +1.333 | 122 | 90 | 0.033002 |
| folded W48 | ordinary | 42 | +0.765 | +0.271 to +1.283 | 69 | 38 | 0.0035293 |
| archived W48 | whole | 42 | +0.711 | +0.089 to +1.333 | 122 | 90 | 0.033002 |
| archived W48 | ordinary | 42 | +0.765 | +0.271 to +1.283 | 69 | 38 | 0.0035293 |
| regional_morph_guided | whole | 17 | +0.622 | +0.067 to +1.178 | 99 | 71 | 0.038064 |
| regional_morph_guided | ordinary | 17 | +0.839 | +0.444 to +1.258 | 51 | 17 | 4.4534e-05 |
| polar_power | whole | 17 | +0.822 | +0.244 to +1.401 | 107 | 70 | 0.0066457 |
| polar_power | ordinary | 17 | +0.765 | +0.321 to +1.209 | 57 | 26 | 0.00087755 |
| folded W48 | whole | 17 | +1.622 | +1.000 to +2.267 | 145 | 72 | 8.1203e-07 |
| folded W48 | ordinary | 17 | +1.677 | +1.135 to +2.220 | 97 | 29 | 9.2448e-10 |
| archived W48 | whole | 17 | +1.622 | +1.000 to +2.267 | 145 | 72 | 8.1203e-07 |
| archived W48 | ordinary | 17 | +1.677 | +1.135 to +2.220 | 97 | 29 | 9.2448e-10 |
| regional_morph_guided | whole | 29 | +0.356 | -0.067 to +0.800 | 56 | 40 | 0.12535 |
| regional_morph_guided | ordinary | 29 | +0.395 | -0.025 to +0.839 | 46 | 30 | 0.084646 |
| polar_power | whole | 29 | +0.467 | +0.044 to +0.911 | 60 | 39 | 0.043875 |
| polar_power | ordinary | 29 | +0.617 | +0.173 to +1.061 | 54 | 29 | 0.0080367 |
| folded W48 | whole | 29 | +1.067 | +0.444 to +1.689 | 123 | 75 | 0.00079446 |
| folded W48 | ordinary | 29 | +0.937 | +0.444 to +1.431 | 72 | 34 | 0.00028453 |
| archived W48 | whole | 29 | +1.067 | +0.444 to +1.689 | 123 | 75 | 0.00079446 |
| archived W48 | ordinary | 29 | +0.937 | +0.444 to +1.431 | 72 | 34 | 0.00028453 |
| regional_morph_guided | whole | mean | +0.437 | +0.081 to +0.807 | — | — | — |
| regional_morph_guided | ordinary | mean | +0.452 | +0.156 to +0.748 | — | — | — |
| polar_power | whole | mean | +0.504 | +0.185 to +0.822 | — | — | — |
| polar_power | ordinary | mean | +0.543 | +0.255 to +0.839 | — | — | — |
| folded W48 | whole | mean | +1.133 | +0.644 to +1.622 | — | — | — |
| folded W48 | ordinary | mean | +1.126 | +0.756 to +1.505 | — | — | — |
| archived W48 | whole | mean | +1.133 | +0.644 to +1.622 | — | — | — |
| archived W48 | ordinary | mean | +1.126 | +0.756 to +1.505 | — | — | — |

## 4. Independent notebook verification

| Seed | Cells 1 → 3 (s) | Cells 2 → 3 (s) | Reload mismatches | Cross-path mismatches | Files |
| --- | --- | --- | --- | --- | --- |
| 42 | 476.867 | 20.118 | 0/4500 | 0/4500 | [Notebook](confirmations/regional_conditional_trimmed_half_turn/regional_conditional_trimmed_half_turn_s42.ipynb) · [Model](confirmations/regional_conditional_trimmed_half_turn/regional_conditional_trimmed_half_turn_s42.keras) · [Verification](confirmations/regional_conditional_trimmed_half_turn/regional_conditional_trimmed_half_turn_s42_confirmed.json) |
| 17 | 479.667 | 20.052 | 0/4500 | 0/4500 | [Notebook](confirmations/regional_conditional_trimmed_half_turn/regional_conditional_trimmed_half_turn_s17.ipynb) · [Model](confirmations/regional_conditional_trimmed_half_turn/regional_conditional_trimmed_half_turn_s17.keras) · [Verification](confirmations/regional_conditional_trimmed_half_turn/regional_conditional_trimmed_half_turn_s17_confirmed.json) |
| 29 | 485.093 | 20.094 | 0/4500 | 0/4500 | [Notebook](confirmations/regional_conditional_trimmed_half_turn/regional_conditional_trimmed_half_turn_s29.ipynb) · [Model](confirmations/regional_conditional_trimmed_half_turn/regional_conditional_trimmed_half_turn_s29.keras) · [Verification](confirmations/regional_conditional_trimmed_half_turn/regional_conditional_trimmed_half_turn_s29_confirmed.json) |

Frozen split SHA-256 `baad48c912822896d0ca2d8c4dc49c41087f2de8ed2e313ecfd5d89eb2c3f2ce`. [Full-precision results](regional_conditional_trimmed_half_turn_comparison.json)
