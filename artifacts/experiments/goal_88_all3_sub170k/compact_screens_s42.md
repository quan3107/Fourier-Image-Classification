# Compact student screening on seed 42

Each row covers 4,500 frozen validation images, including 446 streaks. A qualifying count starts at 3,961. The gap is ordinary training accuracy minus ordinary validation accuracy in percentage points. Fit time excludes reconstruction and any teacher training. Probability losses use the raw class scores.

| Student | Parameters | Correct | Ordinary errors | Streaks correct | Gap (pp) | Ordinary NLL | Whole NLL | Fit (s) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [regional_conditional_half_turn](regional_conditional_half_turn_s42.json) | 168,630 | 3,963 | 151 | 60 | 2.211 | 0.11907 | 0.32531 | 275.74 |
| [regional_conditional_trimmed_half_turn](regional_conditional_trimmed_half_turn_s42.json) | 168,630 | 3,961 | 153 | 60 | 2.287 | 0.11821 | 0.32456 | 276.25 |
| [regional_conditional_support_xla](regional_conditional_support_xla_s42.json) | 166,434 | 3,958 | 156 | 60 | 2.240 | 0.12494 | 0.33095 | 240.76 |
| [regional_relations_guided](regional_relations_guided_s42.json) | 156,169 | 3,956 | 156 | 58 | 2.430 | 0.12104 | 0.32677 | 251.15 |
| [regional_conditional_support_xla_guided](regional_conditional_support_xla_guided_s42.json) | 166,434 | 3,956 | 158 | 60 | 2.210 | 0.12564 | 0.33157 | 268.33 |
| [regional_exact](regional_exact_s42.json) | 156,169 | 3,956 | 158 | 60 | 2.776 | 0.12664 | 0.33213 | 177.30 |
| [regional_conditional_balanced_half_turn](regional_conditional_balanced_half_turn_s42.json) | 165,826 | 3,954 | 149 | 49 | 2.130 | 0.12194 | 0.32792 | 283.55 |
| [regional_conditional_hartley_half_turn](regional_conditional_hartley_half_turn_s42.json) | 165,826 | 3,954 | 149 | 49 | 2.146 | 0.12107 | 0.32716 | 282.70 |
| [regional_conditional_pyramid](regional_conditional_pyramid_s42.json) | 166,434 | 3,954 | 160 | 60 | 2.307 | 0.12436 | 0.33060 | 242.21 |
| [polar_compressed_guided](polar_compressed_guided_s42.json) | 156,105 | 3,952 | 156 | 54 | 3.150 | 0.13058 | 0.33573 | 493.82 |
| [regional_conditional](regional_conditional_s42.json) | 166,434 | 3,950 | 164 | 60 | 2.432 | 0.12839 | 0.33414 | 240.99 |
| [regional_directional_relations_guided](regional_directional_relations_guided_s42.json) | 156,169 | 3,949 | 160 | 55 | 2.598 | 0.12570 | 0.33104 | 547.08 |
| [regional_specialist_guided](regional_specialist_guided_s42.json) | 167,770 | 3,949 | 165 | 60 | 3.250 | 0.13072 | 0.33599 | 196.45 |
| [regional_minimum_phase](regional_minimum_phase_s42.json) | 160,265 | 3,948 | 153 | 47 | 2.726 | 0.12878 | 0.33420 | 172.38 |
| [regional_branches](regional_branches_s42.json) | 156,169 | 3,947 | 165 | 58 | 3.007 | 0.12995 | 0.33494 | 321.17 |
| [regional_power_guided](regional_power_guided_s42.json) | 156,169 | 3,947 | 165 | 58 | 2.578 | 0.12906 | 0.33410 | 549.41 |
| [regional_exact_gce_guided](regional_exact_gce_guided_s42.json) | 156,169 | 3,947 | 166 | 59 | 2.735 | 0.12580 | 0.33130 | 554.08 |
| [regional_profile_relations_guided](regional_profile_relations_guided_s42.json) | 160,265 | 3,946 | 151 | 43 | 2.391 | 0.12273 | 0.32847 | 256.22 |
| [regional_shared_mix](regional_shared_mix_s42.json) | 156,169 | 3,945 | 158 | 49 | 2.913 | 0.12855 | 0.33400 | 236.83 |
| [regional_specialist_axes_guided](regional_specialist_axes_guided_s42.json) | 169,562 | 3,945 | 169 | 60 | 3.375 | 0.13151 | 0.33664 | 209.88 |
| [regional_cross_guided](regional_cross_guided_s42.json) | 156,169 | 3,944 | 156 | 46 | 2.345 | 0.12618 | 0.33170 | 254.45 |
| [regional_angular_pairs_cubic](regional_angular_pairs_cubic_s42.json) | 165,385 | 3,944 | 160 | 50 | 2.957 | 0.12870 | 0.33339 | 206.34 |
| [regional_specialist](regional_specialist_s42.json) | 167,770 | 3,943 | 171 | 60 | 3.583 | 0.14434 | 0.34848 | 192.21 |
| [source_parity](source_parity_s42.json) | 149,238 | 3,943 | 176 | 65 | 2.654 | 0.13462 | 0.33938 | 225.45 |
| [regional_extent](regional_extent_s42.json) | 156,169 | 3,942 | 162 | 50 | 3.038 | 0.13352 | 0.33822 | 293.32 |
| [regional_complement_relations_guided](regional_complement_relations_guided_s42.json) | 168,389 | 3,942 | 167 | 55 | 2.633 | 0.12711 | 0.33237 | 259.20 |
| [regional_mean_teacher](regional_mean_teacher_s42.json) | 156,169 | 3,942 | 168 | 56 | 2.483 | 0.12262 | 0.32857 | 200.52 |
| [regional_statistics](regional_statistics_s42.json) | 156,169 | 3,942 | 168 | 56 | 3.123 | 0.12273 | 0.32851 | 201.91 |
| [dual_guided](dual_guided_s42.json) | 96,025 | 3,941 | 161 | 48 | 2.860 | 0.12938 | 0.33487 | 1293.42 |
| [regional_challenge_guided](regional_challenge_guided_s42.json) | 156,169 | 3,940 | 154 | 40 | 2.280 | 0.12110 | 0.32736 | 454.64 |
| [regional_source_guided](regional_source_guided_s42.json) | 156,169 | 3,940 | 164 | 50 | 2.633 | 0.12660 | 0.33194 | 251.18 |
| [regional_profile_cross_guided](regional_profile_cross_guided_s42.json) | 160,265 | 3,939 | 158 | 43 | 2.522 | 0.12726 | 0.33247 | 238.35 |
| [regional_complement](regional_complement_s42.json) | 168,389 | 3,939 | 174 | 59 | 3.160 | 0.13060 | 0.33556 | 167.99 |
| [regional_extent_statistics](regional_extent_statistics_s42.json) | 156,169 | 3,938 | 169 | 53 | 3.248 | 0.13541 | 0.33992 | 377.05 |
| [regional_bispectrum](regional_bispectrum_s42.json) | 156,169 | 3,937 | 159 | 42 | 2.837 | 0.12857 | 0.33421 | 180.07 |
| [regional_angular_pairs](regional_angular_pairs_s42.json) | 165,385 | 3,937 | 164 | 47 | 3.019 | 0.12734 | 0.33290 | 180.70 |
| [regional_shared](regional_shared_s42.json) | 156,169 | 3,936 | 160 | 42 | 2.836 | 0.13209 | 0.33725 | 230.55 |
| [unrolled_physical_guided](unrolled_physical_guided_s42.json) | 132,699 | 3,936 | 170 | 52 | 3.029 | 0.13103 | 0.33610 | 1378.45 |
| [regional_directional](regional_directional_s42.json) | 156,169 | 3,935 | 167 | 48 | 3.167 | 0.13001 | 0.33550 | 469.47 |
| [regional_power](regional_power_s42.json) | 156,169 | 3,935 | 168 | 49 | 2.774 | 0.13905 | 0.34343 | 181.04 |
| [regional_cepstrum](regional_cepstrum_s42.json) | 160,265 | 3,933 | 171 | 50 | 3.096 | 0.13112 | 0.33648 | 173.62 |
| [regional_sam](regional_sam_s42.json) | 156,169 | 3,931 | 169 | 46 | 2.592 | 0.12543 | 0.33130 | 261.39 |
| [regional_exact_cubic](regional_exact_cubic_s42.json) | 156,169 | 3,931 | 172 | 49 | 3.253 | 0.12896 | 0.33420 | 196.41 |
| [regional_exact_guided](regional_exact_guided_s42.json) | 156,169 | 3,930 | 169 | 45 | 2.941 | 0.13258 | 0.33741 | 557.35 |
| [dual](dual_s42.json) | 96,025 | 3,929 | 166 | 41 | 3.391 | 0.13467 | 0.33925 | 938.78 |
| [feedback8_guided](feedback8_guided_s42.json) | 123,327 | 3,928 | 187 | 61 | 2.925 | 0.13914 | 0.34301 | 542.02 |
| [regional_transport](regional_transport_s42.json) | 156,169 | 3,926 | 169 | 41 | 2.857 | 0.12718 | 0.33273 | 177.46 |
| [unrolled_guided](unrolled_guided_s42.json) | 132,505 | 3,925 | 173 | 44 | 3.077 | 0.13444 | 0.33919 | 1465.44 |
| [regional_low_phase](regional_low_phase_s42.json) | 156,169 | 3,924 | 170 | 40 | 3.146 | 0.12575 | 0.33162 | 183.10 |
| [source_feature_guided](source_feature_guided_s42.json) | 141,869 | 3,922 | 183 | 51 | 2.509 | 0.14390 | 0.34778 | 511.68 |
| [regional_transport_strong](regional_transport_strong_s42.json) | 156,169 | 3,917 | 180 | 43 | 3.017 | 0.13147 | 0.33652 | 178.62 |
| [unrolled](unrolled_s42.json) | 132,505 | 3,915 | 176 | 37 | 3.500 | 0.13353 | 0.33832 | 1017.65 |
| [fast_factor_guided](fast_factor_guided_s42.json) | 141,869 | 3,913 | 189 | 48 | 2.800 | 0.14357 | 0.34755 | 572.64 |
| [polar_stagefit_guided](polar_stagefit_guided_s42.json) | 158,257 | 3,897 | 201 | 44 | 3.593 | 0.15526 | 0.35782 | 274.99 |
| [polar_attention](polar_attention_s42.json) | 135,441 | 3,896 | 201 | 43 | 2.604 | 0.15330 | 0.35620 | 181.09 |

## Paired comparisons with the leading screen

The largest whole-set count belongs to `regional_conditional_half_turn_s42`. Gained and lost count images on which this student and the control differ in correctness. The 95% intervals resample image groups 4,000 times. The two-sided McNemar probabilities condition on the discordant pairs. Selection across multiple screens adds uncertainty.

| Control | Images | Gained | Lost | Difference (pp) | Grouped 95% interval (pp) | McNemar p |
| --- | --- | --- | --- | --- | --- | --- |
| Regional morphology | whole | 94 | 77 | +0.378 | -0.178 to +0.933 | 0.22101 |
| Regional morphology | ordinary | 41 | 34 | +0.173 | -0.247 to +0.592 | 0.48868 |
| Polar power | whole | 52 | 40 | +0.267 | -0.156 to +0.689 | 0.25132 |
| Polar power | ordinary | 41 | 29 | +0.296 | -0.099 to +0.691 | 0.18822 |
| Folded W48 | whole | 121 | 87 | +0.756 | +0.133 to +1.378 | 0.021903 |
| Folded W48 | ordinary | 68 | 35 | +0.814 | +0.321 to +1.307 | 0.0014897 |
| Archived W48 | whole | 121 | 87 | +0.756 | +0.133 to +1.378 | 0.021903 |
| Archived W48 | ordinary | 68 | 35 | +0.814 | +0.321 to +1.307 | 0.0014897 |

The independent notebook, calibrated probability and same-session latency checks apply to three-seed finalists. [Full-precision screening measurements](compact_screens_s42.json)
