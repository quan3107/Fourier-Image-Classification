# Three-seed verification for regional_conditional_support_xla

The student classified 11,861/13,500 validation predictions correctly (87.8593% mean accuracy) across three independent training seeds. Checks below the required thresholds included accuracy, mean accuracy, latency.

## 1. Accuracy and inference latency

Each seed used all 4,500 validation images, including 446 streak images. The ordinary gap is the accuracy difference between the 18,900 training and 4,054 validation images below the archived training-derived streak cutoff, in percentage points. Both latency columns give end-to-end median milliseconds with interleaved L4 measurements.

| Model | Seed | Parameters | Correct | Accuracy (%) | Ordinary errors | Streaks correct | Gap (pp) | N = 1 (ms) | N = 1,024 (ms) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| regional_conditional_support_xla | 42 | 166,434 | 3,958 | 87.9556 | 156 | 60 | 2.240 | 1.9064 | 28.511 |
| regional_conditional_support_xla | 17 | 166,434 | 3,948 | 87.7333 | 160 | 54 | 2.396 | 1.8443 | 27.544 |
| regional_conditional_support_xla | 29 | 166,434 | 3,955 | 87.8889 | 157 | 58 | 2.312 | 1.8655 | 28.403 |
| regional_morph_guided | 42 | 156,169 | 3,946 | 87.6889 | 158 | 50 | 2.633 | 1.5303 | 18.442 |
| regional_morph_guided | 17 | 156,169 | 3,945 | 87.6667 | 169 | 60 | 2.925 | 1.5257 | 18.455 |
| regional_morph_guided | 29 | 156,169 | 3,954 | 87.8667 | 158 | 58 | 2.659 | 1.5336 | 18.275 |
| polar_power | 42 | 165,673 | 3,951 | 87.8000 | 163 | 60 | 2.830 | 1.4220 | 17.712 |
| polar_power | 17 | 165,673 | 3,936 | 87.4667 | 166 | 48 | 2.793 | 1.3981 | 17.427 |
| polar_power | 29 | 165,673 | 3,949 | 87.7556 | 167 | 62 | 2.998 | 1.4130 | 17.592 |
| folded W48 | 42 | 318,473 | 3,929 | 87.3111 | 184 | 59 | 4.438 | 1.5008 | 26.496 |
| folded W48 | 17 | 318,473 | 3,900 | 86.6667 | 203 | 49 | 4.928 | 1.4712 | 26.151 |
| folded W48 | 29 | 318,473 | 3,922 | 87.1556 | 180 | 48 | 4.318 | 1.4841 | 26.101 |
| archived W48 | 42 | 318,953 | 3,929 | 87.3111 | 184 | 59 | 4.438 | 1.6970 | 26.683 |
| archived W48 | 17 | 318,953 | 3,900 | 86.6667 | 203 | 49 | 4.928 | 1.6921 | 26.530 |
| archived W48 | 29 | 318,953 | 3,922 | 87.1556 | 180 | 48 | 4.318 | 1.7412 | 26.562 |

## 2. Negative log likelihood

The student temperature comes from a matching replica evaluated on a held-out training fold. Control calibration values come from the archived comparison. Raw values use freshly loaded models.

| Model | Seed | Ordinary raw | Ordinary calibrated | Whole raw | Whole calibrated |
| --- | --- | --- | --- | --- | --- |
| regional_conditional_support_xla | 42 | 0.12494 | 0.12391 | 0.33095 | 0.33005 |
| regional_conditional_support_xla | 17 | 0.12642 | 0.12471 | 0.33223 | 0.33074 |
| regional_conditional_support_xla | 29 | 0.12590 | 0.12486 | 0.33168 | 0.33078 |
| regional_conditional_support_xla | Mean | 0.12575 | 0.12449 | 0.33162 | 0.33052 |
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
| regional_morph_guided | whole | 42 | +0.267 | -0.289 to +0.822 | 88 | 76 | 0.39043 |
| regional_morph_guided | ordinary | 42 | +0.049 | -0.345 to +0.444 | 35 | 33 | 0.9036 |
| polar_power | whole | 42 | +0.156 | -0.267 to +0.556 | 46 | 39 | 0.51543 |
| polar_power | ordinary | 42 | +0.173 | -0.222 to +0.567 | 35 | 28 | 0.44996 |
| folded W48 | whole | 42 | +0.644 | +0.022 to +1.244 | 118 | 89 | 0.051376 |
| folded W48 | ordinary | 42 | +0.691 | +0.197 to +1.184 | 65 | 37 | 0.0072062 |
| archived W48 | whole | 42 | +0.644 | +0.022 to +1.244 | 118 | 89 | 0.051376 |
| archived W48 | ordinary | 42 | +0.691 | +0.197 to +1.184 | 65 | 37 | 0.0072062 |
| regional_morph_guided | whole | 17 | +0.067 | -0.467 to +0.600 | 81 | 78 | 0.87404 |
| regional_morph_guided | ordinary | 17 | +0.222 | -0.148 to +0.567 | 33 | 24 | 0.28924 |
| polar_power | whole | 17 | +0.267 | -0.311 to +0.822 | 89 | 77 | 0.3933 |
| polar_power | ordinary | 17 | +0.148 | -0.271 to +0.543 | 39 | 33 | 0.556 |
| folded W48 | whole | 17 | +1.067 | +0.467 to +1.711 | 130 | 82 | 0.0011947 |
| folded W48 | ordinary | 17 | +1.061 | +0.518 to +1.579 | 82 | 39 | 0.00011547 |
| archived W48 | whole | 17 | +1.067 | +0.467 to +1.711 | 130 | 82 | 0.0011947 |
| archived W48 | ordinary | 17 | +1.061 | +0.518 to +1.579 | 82 | 39 | 0.00011547 |
| regional_morph_guided | whole | 29 | +0.022 | -0.378 to +0.422 | 42 | 41 | 1 |
| regional_morph_guided | ordinary | 29 | +0.025 | -0.370 to +0.419 | 32 | 31 | 1 |
| polar_power | whole | 29 | +0.133 | -0.267 to +0.534 | 48 | 42 | 0.59841 |
| polar_power | ordinary | 29 | +0.247 | -0.173 to +0.666 | 42 | 32 | 0.29541 |
| folded W48 | whole | 29 | +0.733 | +0.133 to +1.334 | 114 | 81 | 0.021689 |
| folded W48 | ordinary | 29 | +0.567 | +0.074 to +1.061 | 63 | 40 | 0.029682 |
| archived W48 | whole | 29 | +0.733 | +0.133 to +1.334 | 114 | 81 | 0.021689 |
| archived W48 | ordinary | 29 | +0.567 | +0.074 to +1.061 | 63 | 40 | 0.029682 |
| regional_morph_guided | whole | mean | +0.119 | -0.215 to +0.467 | — | — | — |
| regional_morph_guided | ordinary | mean | +0.099 | -0.164 to +0.354 | — | — | — |
| polar_power | whole | mean | +0.185 | -0.111 to +0.481 | — | — | — |
| polar_power | ordinary | mean | +0.189 | -0.074 to +0.444 | — | — | — |
| folded W48 | whole | mean | +0.815 | +0.326 to +1.304 | — | — | — |
| folded W48 | ordinary | mean | +0.773 | +0.411 to +1.143 | — | — | — |
| archived W48 | whole | mean | +0.815 | +0.326 to +1.304 | — | — | — |
| archived W48 | ordinary | mean | +0.773 | +0.411 to +1.143 | — | — | — |

## 4. Independent notebook verification

| Seed | Cells 1 → 3 (s) | Cells 2 → 3 (s) | Reload mismatches | Cross-path mismatches | Files |
| --- | --- | --- | --- | --- | --- |
| 42 | 450.325 | 14.272 | 0/4500 | 0/4500 | [Notebook](confirmations/regional_conditional_support_xla/regional_conditional_support_xla_s42.ipynb) · [Model](confirmations/regional_conditional_support_xla/regional_conditional_support_xla_s42.keras) · [Verification](confirmations/regional_conditional_support_xla/regional_conditional_support_xla_s42_confirmed.json) |
| 17 | 441.319 | 14.211 | 0/4500 | 0/4500 | [Notebook](confirmations/regional_conditional_support_xla/regional_conditional_support_xla_s17.ipynb) · [Model](confirmations/regional_conditional_support_xla/regional_conditional_support_xla_s17.keras) · [Verification](confirmations/regional_conditional_support_xla/regional_conditional_support_xla_s17_confirmed.json) |
| 29 | 451.305 | 14.258 | 0/4500 | 0/4500 | [Notebook](confirmations/regional_conditional_support_xla/regional_conditional_support_xla_s29.ipynb) · [Model](confirmations/regional_conditional_support_xla/regional_conditional_support_xla_s29.keras) · [Verification](confirmations/regional_conditional_support_xla/regional_conditional_support_xla_s29_confirmed.json) |

Frozen split SHA-256 `baad48c912822896d0ca2d8c4dc49c41087f2de8ed2e313ecfd5d89eb2c3f2ce`. [Full-precision results](regional_conditional_support_xla_comparison.json)
