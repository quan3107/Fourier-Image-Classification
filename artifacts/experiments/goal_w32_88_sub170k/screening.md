# L4 screening results

Each training seed uses the same 4,500 validation images, including 4,054 ordinary images and 446 streak images. The gap subtracts ordinary validation accuracy from ordinary training accuracy. Negative log likelihood (NLL) measures the probability assigned to the true class. Lower values are better. Each calibrated score uses a temperature learned on the other four validation folds.

## 1. Fresh notebook runs

### 1.1 Classification errors

| Recipe | Seed | Parameters | Correct / 4,500 | Whole accuracy | Ordinary errors | Streak errors | Gap (pp) |
|---|---:|---:|---:|---:|---:|---:|---:|
| [overlap_native](overlap_native_s42_results.json) | 42 | 165,065 | 3,941 | 87.5778% | 169 | 390 | 2.317 |
| [overlap_pair](overlap_pair_s42_results.json) | 42 | 165,065 | 3,931 | 87.3556% | 169 | 400 | 2.211 |
| [overlap_self](overlap_self_s42_results.json) | 42 | 165,065 | 3,942 | 87.6000% | 170 | 388 | 2.215 |
| [polar_morph_pool](polar_morph_pool_s42_results.json) | 42 | 165,833 | 3,949 | 87.7556% | 168 | 383 | 3.128 |
| [regional_inverse](regional_inverse_s42_results.json) | 42 | 156,169 | 3,948 | 87.7333% | 166 | 386 | 3.068 |
| [regional_light_pair](regional_light_pair_s42_results.json) | 42 | 156,169 | 3,934 | 87.4222% | 167 | 399 | 2.765 |
| [regional_morph_guided](regional_morph_guided_s42_results.json) | 42 | 156,169 | 3,946 | 87.6889% | 158 | 396 | 2.633 |
| [regional_morph_guided](regional_morph_guided_s17_results.json) | 17 | 156,169 | 3,945 | 87.6667% | 169 | 386 | 2.925 |
| [regional_morph_guided](regional_morph_guided_s29_results.json) | 29 | 156,169 | 3,954 | 87.8667% | 158 | 388 | 2.659 |
| [regional_morph](regional_morph_s42_results.json) | 42 | 156,169 | 3,943 | 87.6222% | 160 | 397 | 2.978 |
| [regional_morph](regional_morph_s17_results.json) | 17 | 156,169 | 3,957 | 87.9333% | 158 | 385 | 2.844 |
| [regional_morph](regional_morph_s29_results.json) | 29 | 156,169 | 3,943 | 87.6222% | 168 | 389 | 3.006 |
| [regional_pair](regional_pair_s42_results.json) | 42 | 156,169 | 3,933 | 87.4000% | 168 | 399 | 2.493 |
| [warm_content](warm_content_s17_results.json) | 17 | 166,057 | 3,936 | 87.4667% | 176 | 388 | 3.061 |
| [warm_groups](warm_groups_s42_results.json) | 42 | 166,953 | 3,958 | 87.9556% | 156 | 386 | 2.562 |
| [warm_groups](warm_groups_s17_results.json) | 17 | 166,953 | 3,940 | 87.5556% | 172 | 388 | 2.978 |
| [warm_groups](warm_groups_s29_results.json) | 29 | 166,953 | 3,939 | 87.5333% | 173 | 388 | 3.029 |
| [warm_pool](warm_pool_s42_results.json) | 42 | 165,833 | 3,958 | 87.9556% | 157 | 385 | 2.598 |
| [warm_pool](warm_pool_s17_results.json) | 17 | 165,833 | 3,937 | 87.4889% | 176 | 387 | 3.119 |

### 1.2 Probability scores and notebook timings

| Recipe | Seed | Ordinary raw / calibrated NLL | Whole raw / calibrated NLL | Train → evaluate (s) | Load → evaluate (s) |
|---|---:|---:|---:|---:|---:|
| overlap_native | 42 | 0.13997 / 0.12810 | 0.34406 / 0.33344 | 391.62 | 6.86 |
| overlap_pair | 42 | 0.14048 / 0.12514 | 0.34425 / 0.33043 | 524.10 | 6.90 |
| overlap_self | 42 | 0.14161 / 0.12912 | 0.34543 / 0.33423 | 473.52 | 6.86 |
| polar_morph_pool | 42 | 0.14492 / 0.13137 | 0.34819 / 0.33598 | 272.36 | 6.82 |
| regional_inverse | 42 | 0.14316 / 0.12964 | 0.34719 / 0.33522 | 250.28 | 6.81 |
| regional_light_pair | 42 | 0.14281 / 0.12821 | 0.34640 / 0.33328 | 560.64 | 7.02 |
| regional_morph_guided | 42 | 0.14198 / 0.12826 | 0.34582 / 0.33354 | 446.30 | 6.98 |
| regional_morph_guided | 17 | 0.14244 / 0.12775 | 0.34620 / 0.33305 | 444.64 | 7.09 |
| regional_morph_guided | 29 | 0.13964 / 0.12557 | 0.34336 / 0.33066 | 449.38 | 6.99 |
| regional_morph | 42 | 0.14403 / 0.13018 | 0.34792 / 0.33563 | 284.08 | 6.91 |
| regional_morph | 17 | 0.14218 / 0.12878 | 0.34618 / 0.33427 | 282.03 | 6.93 |
| regional_morph | 29 | 0.14874 / 0.13614 | 0.35187 / 0.34059 | 278.98 | 7.09 |
| regional_pair | 42 | 0.14044 / 0.12526 | 0.34447 / 0.33088 | 560.20 | 6.90 |
| warm_content | 17 | 0.13853 / 0.13255 | 0.34281 / 0.33749 | 390.62 | 7.00 |
| warm_groups | 42 | 0.13261 / 0.12596 | 0.33720 / 0.33123 | 399.86 | 6.79 |
| warm_groups | 17 | 0.13803 / 0.13195 | 0.34235 / 0.33693 | 394.77 | 6.78 |
| warm_groups | 29 | 0.13418 / 0.12843 | 0.33867 / 0.33351 | 403.68 | 6.88 |
| warm_pool | 42 | 0.13256 / 0.12595 | 0.33717 / 0.33124 | 400.71 | 6.95 |
| warm_pool | 17 | 0.13848 / 0.13248 | 0.34277 / 0.33743 | 389.60 | 6.97 |

Across these 19 recipe–seed runs, the saved checkpoints had 0 reload label differences and the two notebook paths had 0 label differences on 4,500 images per run. The load paths ran in fresh processes with the training file unavailable. The train and load times include the evaluation cell. Keras used the float32 policy with deterministic TensorFlow operations. As in the archived controls, the L4 allowed TensorFloat-32 internally.

## 2. Interleaved seed-42 latency

All checkpoints below shared one L4. Each model received ten warm-ups, followed by three blocks of fifty timed calls per input size. Times include label decoding. The larger request used eight batches of 128 images.

| Model | One image (median ms) | 1,024 images (median ms) |
|---|---:|---:|
| regional_inverse | 1.5965 | 18.541 |
| regional_morph | 1.5816 | 18.484 |
| overlap_pair | 1.5749 | 18.365 |
| regional_pair | 1.5991 | 18.511 |
| overlap_native | 1.5143 | 18.337 |
| overlap_self | 1.5208 | 18.421 |
| regional_light_pair | 1.5622 | 18.452 |
| warm_pool | 1.4705 | 17.922 |
| cached_warm_groups | 1.4607 | 18.118 |
| cached_warm_content | 1.4745 | 18.227 |
| W48 | 1.6911 | 26.236 |
| folded | 1.4787 | 25.938 |
| polar_power | 1.4602 | 17.668 |

## 3. Cached teacher comparison

These seed-42 screens retrained the readout using the same two archived teachers and training membership. The shared-weight readout reproduced the fresh screen on all 4,500 predictions. Only fresh notebook runs contribute to three-seed acceptance. [Cached teacher measurements](cached_pool_s42.json)

| Spatial weights | Parameters | Whole errors | Ordinary errors | Gap (pp) |
|---|---:|---:|---:|---:|
| shared | 165,833 | 542 | 157 | 2.598 |
| groups | 166,953 | 542 | 156 | 2.562 |
| content | 166,057 | 544 | 159 | 2.668 |
| residual | 169,613 | 557 | 160 | 2.724 |

## 4. Complete three-seed comparisons

Every entry uses all three seeds. The accuracy denominator counts 13,500 seed–image predictions on the same 4,500 validation images. The W48, attention_refined and polar_power rows use their archived measurements.

| Model | Parameters | Correct / 13,500 | Accuracy | Ordinary errors | Gap (pp) | Ordinary raw / calibrated NLL | Whole raw / calibrated NLL |
|---|---:|---:|---:|---:|---:|---:|---:|
| regional_morph_guided | 156,169 | 11,845 | 87.7407% | 485 | 2.7392 | 0.14135 / 0.12719 | 0.34513 / 0.33242 |
| attention_refined | 189,161 | 11,844 | 87.7333% | 490 | 3.4628 | 0.13518 / 0.13019 | 0.33969 / 0.33526 |
| regional_morph | 156,169 | 11,843 | 87.7259% | 486 | 2.9431 | 0.14498 / 0.13170 | 0.34866 / 0.33683 |
| warm_groups | 166,953 | 11,837 | 87.6815% | 501 | 2.8566 | 0.13494 / 0.12878 | 0.33941 / 0.33389 |
| polar_power | 165,673 | 11,836 | 87.6741% | 496 | 2.8737 | 0.14237 / 0.13103 | 0.34597 / 0.33577 |
| folded W48 | 318,473 | 11,751 | 87.0444% | 567 | 4.5615 | 0.25591 / 0.19105 | 0.49946 / 0.46960 |
| archived W48 | 318,953 | 11,751 | 87.0444% | 567 | 4.5615 | 0.25594 / 0.19104 | 0.49948 / 0.46959 |
