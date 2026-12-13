# Three-seed verification for regional_exact

The student classified 11,849/13,500 validation predictions correctly (87.7704% mean accuracy) across three independent training seeds. Checks below the required thresholds included accuracy, mean accuracy, gap.

## 1. Accuracy and inference latency

Each seed used all 4,500 validation images, including 446 streak images. The ordinary gap is the accuracy difference between the 18,900 training and 4,054 validation images below the archived training-derived streak cutoff, in percentage points. Both latency columns give end-to-end median milliseconds with interleaved L4 measurements.

| Model | Seed | Parameters | Correct | Accuracy (%) | Ordinary errors | Streaks correct | Gap (pp) | N = 1 (ms) | N = 1,024 (ms) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| regional_exact | 42 | 156,169 | 3,956 | 87.9111 | 158 | 60 | 2.776 | 1.5123 | 18.387 |
| regional_exact | 17 | 156,169 | 3,941 | 87.5778 | 167 | 54 | 3.008 | 1.5344 | 18.369 |
| regional_exact | 29 | 156,169 | 3,952 | 87.8222 | 161 | 59 | 2.940 | 1.5300 | 18.468 |
| regional_morph_guided | 42 | 156,169 | 3,946 | 87.6889 | 158 | 50 | 2.633 | 1.5030 | 18.246 |
| regional_morph_guided | 17 | 156,169 | 3,945 | 87.6667 | 169 | 60 | 2.925 | 1.5302 | 18.397 |
| regional_morph_guided | 29 | 156,169 | 3,954 | 87.8667 | 158 | 58 | 2.659 | 1.5143 | 18.431 |
| polar_power | 42 | 165,673 | 3,951 | 87.8000 | 163 | 60 | 2.830 | 1.3738 | 17.408 |
| polar_power | 17 | 165,673 | 3,936 | 87.4667 | 166 | 48 | 2.793 | 1.3925 | 17.644 |
| polar_power | 29 | 165,673 | 3,949 | 87.7556 | 167 | 62 | 2.998 | 1.4044 | 17.700 |
| folded W48 | 42 | 318,473 | 3,929 | 87.3111 | 184 | 59 | 4.438 | 1.4570 | 25.507 |
| folded W48 | 17 | 318,473 | 3,900 | 86.6667 | 203 | 49 | 4.928 | 1.4695 | 25.815 |
| folded W48 | 29 | 318,473 | 3,922 | 87.1556 | 180 | 48 | 4.318 | 1.4702 | 25.586 |
| archived W48 | 42 | 318,953 | 3,929 | 87.3111 | 184 | 59 | 4.438 | 1.6846 | 25.951 |
| archived W48 | 17 | 318,953 | 3,900 | 86.6667 | 203 | 49 | 4.928 | 1.6856 | 26.109 |
| archived W48 | 29 | 318,953 | 3,922 | 87.1556 | 180 | 48 | 4.318 | 1.7016 | 25.994 |

## 2. Negative log likelihood

The student temperature comes from a matching replica evaluated on a held-out training fold. Control calibration values come from the archived comparison. Raw values use freshly loaded models.

| Model | Seed | Ordinary raw | Ordinary calibrated | Whole raw | Whole calibrated |
| --- | --- | --- | --- | --- | --- |
| regional_exact | 42 | 0.12664 | 0.12505 | 0.33213 | 0.33072 |
| regional_exact | 17 | 0.12971 | 0.12801 | 0.33493 | 0.33343 |
| regional_exact | 29 | 0.12834 | 0.12733 | 0.33365 | 0.33276 |
| regional_exact | Mean | 0.12823 | 0.12680 | 0.33357 | 0.33230 |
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
| regional_morph_guided | whole | 42 | +0.222 | -0.333 to +0.822 | 91 | 81 | 0.49267 |
| regional_morph_guided | ordinary | 42 | +0.000 | -0.419 to +0.444 | 38 | 38 | 1 |
| polar_power | whole | 42 | +0.111 | -0.311 to +0.533 | 47 | 42 | 0.67181 |
| polar_power | ordinary | 42 | +0.123 | -0.296 to +0.518 | 36 | 31 | 0.62541 |
| folded W48 | whole | 42 | +0.600 | -0.044 to +1.244 | 124 | 97 | 0.080065 |
| folded W48 | ordinary | 42 | +0.641 | +0.123 to +1.184 | 71 | 45 | 0.019879 |
| archived W48 | whole | 42 | +0.600 | -0.044 to +1.244 | 124 | 97 | 0.080065 |
| archived W48 | ordinary | 42 | +0.641 | +0.123 to +1.184 | 71 | 45 | 0.019879 |
| regional_morph_guided | whole | 17 | -0.089 | -0.644 to +0.467 | 84 | 88 | 0.81915 |
| regional_morph_guided | ordinary | 17 | +0.049 | -0.370 to +0.445 | 36 | 34 | 0.90497 |
| polar_power | whole | 17 | +0.111 | -0.422 to +0.667 | 83 | 78 | 0.75269 |
| polar_power | ordinary | 17 | -0.025 | -0.419 to +0.370 | 33 | 34 | 1 |
| folded W48 | whole | 17 | +0.911 | +0.311 to +1.533 | 127 | 86 | 0.0059992 |
| folded W48 | ordinary | 17 | +0.888 | +0.370 to +1.431 | 79 | 43 | 0.0014281 |
| archived W48 | whole | 17 | +0.911 | +0.311 to +1.533 | 127 | 86 | 0.0059992 |
| archived W48 | ordinary | 17 | +0.888 | +0.370 to +1.431 | 79 | 43 | 0.0014281 |
| regional_morph_guided | whole | 29 | -0.044 | -0.489 to +0.378 | 51 | 53 | 0.92195 |
| regional_morph_guided | ordinary | 29 | -0.074 | -0.518 to +0.370 | 40 | 43 | 0.8264 |
| polar_power | whole | 29 | +0.067 | -0.333 to +0.489 | 50 | 47 | 0.83921 |
| polar_power | ordinary | 29 | +0.148 | -0.296 to +0.592 | 43 | 37 | 0.57643 |
| folded W48 | whole | 29 | +0.667 | +0.044 to +1.289 | 120 | 90 | 0.045114 |
| folded W48 | ordinary | 29 | +0.469 | -0.049 to +1.011 | 68 | 49 | 0.095673 |
| archived W48 | whole | 29 | +0.667 | +0.044 to +1.289 | 120 | 90 | 0.045114 |
| archived W48 | ordinary | 29 | +0.469 | -0.049 to +1.011 | 68 | 49 | 0.095673 |
| regional_morph_guided | whole | mean | +0.030 | -0.319 to +0.378 | — | — | — |
| regional_morph_guided | ordinary | mean | -0.008 | -0.296 to +0.271 | — | — | — |
| polar_power | whole | mean | +0.096 | -0.193 to +0.385 | — | — | — |
| polar_power | ordinary | mean | +0.082 | -0.173 to +0.345 | — | — | — |
| folded W48 | whole | mean | +0.726 | +0.230 to +1.215 | — | — | — |
| folded W48 | ordinary | mean | +0.666 | +0.280 to +1.061 | — | — | — |
| archived W48 | whole | mean | +0.726 | +0.230 to +1.215 | — | — | — |
| archived W48 | ordinary | mean | +0.666 | +0.280 to +1.061 | — | — | — |

## 4. Independent notebook verification

| Seed | Cells 1 → 3 (s) | Cells 2 → 3 (s) | Reload mismatches | Cross-path mismatches | Files |
| --- | --- | --- | --- | --- | --- |
| 42 | 369.551 | 7.135 | 0/4500 | 0/4500 | [Notebook](confirmations/regional_exact/regional_exact_s42.ipynb) · [Model](confirmations/regional_exact/regional_exact_s42.keras) · [Verification](confirmations/regional_exact/regional_exact_s42_confirmed.json) |
| 17 | 378.472 | 7.142 | 0/4500 | 0/4500 | [Notebook](confirmations/regional_exact/regional_exact_s17.ipynb) · [Model](confirmations/regional_exact/regional_exact_s17.keras) · [Verification](confirmations/regional_exact/regional_exact_s17_confirmed.json) |
| 29 | 377.322 | 7.178 | 0/4500 | 0/4500 | [Notebook](confirmations/regional_exact/regional_exact_s29.ipynb) · [Model](confirmations/regional_exact/regional_exact_s29.keras) · [Verification](confirmations/regional_exact/regional_exact_s29_confirmed.json) |

Frozen split SHA-256 `baad48c912822896d0ca2d8c4dc49c41087f2de8ed2e313ecfd5d89eb2c3f2ce`. [Full-precision results](regional_exact_comparison.json)
