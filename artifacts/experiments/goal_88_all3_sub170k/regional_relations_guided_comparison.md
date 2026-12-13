# Three-seed verification for regional_relations_guided

The student classified 11,835/13,500 validation predictions correctly (87.6667% mean accuracy) across three independent training seeds. Checks below the required thresholds included accuracy, mean accuracy.

## 1. Accuracy and inference latency

Each seed used all 4,500 validation images, including 446 streak images. The ordinary gap is the accuracy difference between the 18,900 training and 4,054 validation images below the archived training-derived streak cutoff, in percentage points. Both latency columns give end-to-end median milliseconds with interleaved L4 measurements.

| Model | Seed | Parameters | Correct | Accuracy (%) | Ordinary errors | Streaks correct | Gap (pp) | N = 1 (ms) | N = 1,024 (ms) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| regional_relations_guided | 42 | 156,169 | 3,956 | 87.9111 | 156 | 58 | 2.430 | 1.5343 | 18.230 |
| regional_relations_guided | 17 | 156,169 | 3,939 | 87.5333 | 162 | 47 | 2.467 | 1.5096 | 18.177 |
| regional_relations_guided | 29 | 156,169 | 3,940 | 87.5556 | 158 | 44 | 2.543 | 1.5549 | 18.249 |
| regional_morph_guided | 42 | 156,169 | 3,946 | 87.6889 | 158 | 50 | 2.633 | 1.5188 | 18.163 |
| regional_morph_guided | 17 | 156,169 | 3,945 | 87.6667 | 169 | 60 | 2.925 | 1.5453 | 18.251 |
| regional_morph_guided | 29 | 156,169 | 3,954 | 87.8667 | 158 | 58 | 2.659 | 1.5389 | 18.292 |
| polar_power | 42 | 165,673 | 3,951 | 87.8000 | 163 | 60 | 2.830 | 1.3920 | 17.285 |
| polar_power | 17 | 165,673 | 3,936 | 87.4667 | 166 | 48 | 2.793 | 1.4843 | 17.327 |
| polar_power | 29 | 165,673 | 3,949 | 87.7556 | 167 | 62 | 2.998 | 1.4717 | 17.456 |
| folded W48 | 42 | 318,473 | 3,929 | 87.3111 | 184 | 59 | 4.438 | 1.4644 | 25.305 |
| folded W48 | 17 | 318,473 | 3,900 | 86.6667 | 203 | 49 | 4.928 | 1.5153 | 25.616 |
| folded W48 | 29 | 318,473 | 3,922 | 87.1556 | 180 | 48 | 4.318 | 1.5441 | 25.530 |
| archived W48 | 42 | 318,953 | 3,929 | 87.3111 | 184 | 59 | 4.438 | 1.6835 | 25.808 |
| archived W48 | 17 | 318,953 | 3,900 | 86.6667 | 203 | 49 | 4.928 | 1.7145 | 25.965 |
| archived W48 | 29 | 318,953 | 3,922 | 87.1556 | 180 | 48 | 4.318 | 1.7140 | 25.969 |

## 2. Negative log likelihood

The student temperature comes from a matching replica evaluated on a held-out training fold. Control calibration values come from the archived comparison. Raw values use freshly loaded models.

| Model | Seed | Ordinary raw | Ordinary calibrated | Whole raw | Whole calibrated |
| --- | --- | --- | --- | --- | --- |
| regional_relations_guided | 42 | 0.12104 | 0.11774 | 0.32677 | 0.32380 |
| regional_relations_guided | 17 | 0.12444 | 0.12121 | 0.32991 | 0.32701 |
| regional_relations_guided | 29 | 0.12463 | 0.12107 | 0.33010 | 0.32691 |
| regional_relations_guided | Mean | 0.12337 | 0.12001 | 0.32893 | 0.32591 |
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
| regional_morph_guided | whole | 42 | +0.222 | -0.356 to +0.822 | 94 | 84 | 0.50005 |
| regional_morph_guided | ordinary | 42 | +0.049 | -0.370 to +0.469 | 40 | 38 | 0.90995 |
| polar_power | whole | 42 | +0.111 | -0.467 to +0.711 | 95 | 90 | 0.76879 |
| polar_power | ordinary | 42 | +0.173 | -0.247 to +0.592 | 41 | 34 | 0.48868 |
| folded W48 | whole | 42 | +0.600 | -0.022 to +1.201 | 113 | 86 | 0.065045 |
| folded W48 | ordinary | 42 | +0.691 | +0.173 to +1.209 | 70 | 42 | 0.010409 |
| archived W48 | whole | 42 | +0.600 | -0.022 to +1.201 | 113 | 86 | 0.065045 |
| archived W48 | ordinary | 42 | +0.691 | +0.173 to +1.209 | 70 | 42 | 0.010409 |
| regional_morph_guided | whole | 17 | -0.133 | -0.689 to +0.423 | 85 | 91 | 0.70637 |
| regional_morph_guided | ordinary | 17 | +0.173 | -0.247 to +0.592 | 41 | 34 | 0.48868 |
| polar_power | whole | 17 | +0.067 | -0.511 to +0.667 | 87 | 84 | 0.8785 |
| polar_power | ordinary | 17 | +0.099 | -0.321 to +0.543 | 43 | 39 | 0.74065 |
| folded W48 | whole | 17 | +0.867 | +0.267 to +1.467 | 124 | 85 | 0.0084192 |
| folded W48 | ordinary | 17 | +1.011 | +0.493 to +1.579 | 83 | 42 | 0.00030982 |
| archived W48 | whole | 17 | +0.867 | +0.267 to +1.467 | 124 | 85 | 0.0084192 |
| archived W48 | ordinary | 17 | +1.011 | +0.493 to +1.579 | 83 | 42 | 0.00030982 |
| regional_morph_guided | whole | 29 | -0.311 | -0.867 to +0.223 | 73 | 87 | 0.30406 |
| regional_morph_guided | ordinary | 29 | +0.000 | -0.444 to +0.419 | 37 | 37 | 1 |
| polar_power | whole | 29 | -0.200 | -0.733 to +0.356 | 76 | 85 | 0.52851 |
| polar_power | ordinary | 29 | +0.222 | -0.197 to +0.641 | 41 | 32 | 0.34918 |
| folded W48 | whole | 29 | +0.400 | -0.178 to +0.978 | 99 | 81 | 0.20499 |
| folded W48 | ordinary | 29 | +0.543 | +0.025 to +1.061 | 68 | 46 | 0.048725 |
| archived W48 | whole | 29 | +0.400 | -0.178 to +0.978 | 99 | 81 | 0.20499 |
| archived W48 | ordinary | 29 | +0.543 | +0.025 to +1.061 | 68 | 46 | 0.048725 |
| regional_morph_guided | whole | mean | -0.074 | -0.407 to +0.259 | — | — | — |
| regional_morph_guided | ordinary | mean | +0.074 | -0.197 to +0.337 | — | — | — |
| polar_power | whole | mean | -0.007 | -0.356 to +0.348 | — | — | — |
| polar_power | ordinary | mean | +0.164 | -0.107 to +0.428 | — | — | — |
| folded W48 | whole | mean | +0.622 | +0.207 to +1.052 | — | — | — |
| folded W48 | ordinary | mean | +0.748 | +0.362 to +1.135 | — | — | — |
| archived W48 | whole | mean | +0.622 | +0.207 to +1.052 | — | — | — |
| archived W48 | ordinary | mean | +0.748 | +0.362 to +1.135 | — | — | — |

## 4. Independent notebook verification

| Seed | Cells 1 → 3 (s) | Cells 2 → 3 (s) | Reload mismatches | Cross-path mismatches | Files |
| --- | --- | --- | --- | --- | --- |
| 42 | 871.622 | 6.988 | 0/4500 | 0/4500 | [Notebook](confirmations/regional_relations_guided/regional_relations_guided_s42.ipynb) · [Model](confirmations/regional_relations_guided/regional_relations_guided_s42.keras) · [Verification](confirmations/regional_relations_guided/regional_relations_guided_s42_confirmed.json) |
| 17 | 860.186 | 6.901 | 0/4500 | 0/4500 | [Notebook](confirmations/regional_relations_guided/regional_relations_guided_s17.ipynb) · [Model](confirmations/regional_relations_guided/regional_relations_guided_s17.keras) · [Verification](confirmations/regional_relations_guided/regional_relations_guided_s17_confirmed.json) |
| 29 | 874.995 | 6.845 | 0/4500 | 0/4500 | [Notebook](confirmations/regional_relations_guided/regional_relations_guided_s29.ipynb) · [Model](confirmations/regional_relations_guided/regional_relations_guided_s29.keras) · [Verification](confirmations/regional_relations_guided/regional_relations_guided_s29_confirmed.json) |

Frozen split SHA-256 `baad48c912822896d0ca2d8c4dc49c41087f2de8ed2e313ecfd5d89eb2c3f2ce`. [Full-precision results](regional_relations_guided_comparison.json)
