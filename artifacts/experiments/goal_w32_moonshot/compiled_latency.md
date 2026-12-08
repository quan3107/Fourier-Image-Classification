# L4 compiler comparison

All four models received TensorFlow XLA compilation with identical input ordering, warm-up, interleaved timing blocks, batch size, transfers and label decoding. Each count compares compiled output with the scores used for reporting. For original screening models these scores came from ordinary TensorFlow. Deployment bundles ending in `_xla` use compiled scores. Their seed-level records separately report changes between execution modes and independent checkpoint reload checks.

| Configuration | Seed | Model | Compiled N=1 (ms) | Compiled N=1,024 (ms) | Changes from scored labels / 4,500 |
|---|---:|---|---:|---:|---:|
| attention_consensus | 17 | candidate | 1.2003 | 14.647 | 1 |
| attention_consensus | 17 | W48 | 1.2374 | 21.316 | 0 |
| attention_consensus | 17 | folded | 1.2050 | 19.959 | 0 |
| attention_consensus | 17 | Prune48 | 1.1796 | 19.507 | 0 |
| attention_consensus | 29 | candidate | 1.3069 | 14.594 | 1 |
| attention_consensus | 29 | W48 | 1.2994 | 21.581 | 0 |
| attention_consensus | 29 | folded | 1.2607 | 20.128 | 0 |
| attention_consensus | 29 | Prune48 | 1.1951 | 19.421 | 0 |
| attention_consensus | 42 | candidate | 1.2498 | 14.750 | 1 |
| attention_consensus | 42 | W48 | 1.3092 | 21.503 | 0 |
| attention_consensus | 42 | folded | 1.2423 | 20.198 | 0 |
| attention_consensus | 42 | Prune48 | 1.2763 | 19.571 | 0 |
| attention_refined | 17 | candidate | 1.3270 | 14.934 | 1 |
| attention_refined | 17 | W48 | 1.3612 | 21.376 | 0 |
| attention_refined | 17 | folded | 1.3114 | 20.137 | 0 |
| attention_refined | 17 | Prune48 | 1.3093 | 19.610 | 0 |
| attention_refined (constant weights) | 17 | candidate | 1.2186 | 14.583 | 1 |
| attention_refined (constant weights) | 17 | W48 | 1.2352 | 20.922 | 0 |
| attention_refined (constant weights) | 17 | folded | 1.2052 | 19.955 | 0 |
| attention_refined (constant weights) | 17 | Prune48 | 1.1958 | 19.303 | 0 |
| attention_refined | 29 | candidate | 1.1917 | 14.730 | 0 |
| attention_refined | 29 | W48 | 1.2245 | 21.372 | 0 |
| attention_refined | 29 | folded | 1.1835 | 20.022 | 0 |
| attention_refined | 29 | Prune48 | 1.1710 | 19.548 | 0 |
| attention_refined (constant weights) | 29 | candidate | 1.2204 | 14.406 | 0 |
| attention_refined (constant weights) | 29 | W48 | 1.2269 | 20.736 | 0 |
| attention_refined (constant weights) | 29 | folded | 1.2335 | 19.715 | 0 |
| attention_refined (constant weights) | 29 | Prune48 | 1.2152 | 19.244 | 0 |
| attention_refined | 42 | candidate | 1.2016 | 14.413 | 0 |
| attention_refined | 42 | W48 | 1.2770 | 21.215 | 0 |
| attention_refined | 42 | folded | 1.2339 | 19.906 | 0 |
| attention_refined | 42 | Prune48 | 1.2156 | 19.234 | 0 |
| attention_refined (constant weights) | 42 | candidate | 1.2005 | 14.189 | 0 |
| attention_refined (constant weights) | 42 | W48 | 1.2189 | 20.877 | 0 |
| attention_refined (constant weights) | 42 | folded | 1.2407 | 19.544 | 0 |
| attention_refined (constant weights) | 42 | Prune48 | 1.2310 | 18.909 | 0 |
| attention | 17 | candidate | 1.3094 | 15.968 | 0 |
| attention | 17 | W48 | 1.3650 | 23.166 | 0 |
| attention | 17 | folded | 1.3474 | 21.225 | 0 |
| attention | 17 | Prune48 | 1.3720 | 20.999 | 0 |
| attention | 29 | candidate | 1.2739 | 14.997 | 0 |
| attention | 29 | W48 | 1.3098 | 21.859 | 0 |
| attention | 29 | folded | 1.2778 | 20.356 | 0 |
| attention | 29 | Prune48 | 1.2523 | 19.822 | 0 |
| attention | 42 | candidate | 1.3319 | 14.957 | 0 |
| attention | 42 | W48 | 1.3719 | 21.863 | 0 |
| attention | 42 | folded | 1.3472 | 20.344 | 0 |
| attention | 42 | Prune48 | 1.3513 | 19.789 | 0 |
| attention_xla | 17 | candidate | 1.2499 | 15.001 | 0 |
| attention_xla | 17 | W48 | 1.3024 | 21.813 | 0 |
| attention_xla | 17 | folded | 1.2599 | 20.638 | 0 |
| attention_xla | 17 | Prune48 | 1.2577 | 19.850 | 0 |
| attention_xla | 29 | candidate | 1.3656 | 14.776 | 0 |
| attention_xla | 29 | W48 | 1.3975 | 21.434 | 0 |
| attention_xla | 29 | folded | 1.3087 | 20.376 | 0 |
| attention_xla | 29 | Prune48 | 1.2937 | 19.676 | 0 |
| attention_xla | 42 | candidate | 1.2647 | 15.263 | 0 |
| attention_xla | 42 | W48 | 1.3113 | 22.365 | 0 |
| attention_xla | 42 | folded | 1.2696 | 20.781 | 0 |
| attention_xla | 42 | Prune48 | 1.2644 | 19.932 | 0 |
| fusion_polar_feature | 17 | candidate | 1.2390 | 14.605 | 0 |
| fusion_polar_feature | 17 | W48 | 1.2911 | 21.907 | 0 |
| fusion_polar_feature | 17 | folded | 1.2822 | 20.457 | 0 |
| fusion_polar_feature | 17 | Prune48 | 1.2687 | 19.674 | 0 |
| fusion_polar_feature | 29 | candidate | 1.1814 | 14.905 | 0 |
| fusion_polar_feature | 29 | W48 | 1.2623 | 21.525 | 0 |
| fusion_polar_feature | 29 | folded | 1.2299 | 20.338 | 0 |
| fusion_polar_feature | 29 | Prune48 | 1.2175 | 19.933 | 0 |
| fusion_polar_feature | 42 | candidate | 1.1635 | 14.622 | 0 |
| fusion_polar_feature | 42 | W48 | 1.2443 | 21.675 | 0 |
| fusion_polar_feature | 42 | folded | 1.2325 | 20.037 | 0 |
| fusion_polar_feature | 42 | Prune48 | 1.2344 | 19.777 | 0 |
