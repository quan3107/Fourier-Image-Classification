# Projection diagnostics

The initial L4 screen evaluated 36 combinations per archived W48 checkpoint. Six ranks crossed two projection methods and three choices of normalization statistics. The calculations used only the 18,920 retained training images for the input-patch statistics. All comparisons used the fixed validation set. The three seeds refer to separate training runs on the same images.

| Projection | Ordinary errors, seeds 42 / 17 / 29 | Overall errors, seeds 42 / 17 / 29 | Total overall errors |
|---|---|---|---:|
| Archived W48 | 184 / 203 / 180 | 571 / 600 / 578 | 1,749 |
| Raw rank 44, exact refresh | 182 / 202 / 180 | 569 / 598 / 579 | 1,746 |
| Activation-weighted rank 42, relative refresh | 183 / 203 / 181 | 569 / 598 / 581 | 1,748 |
| Activation-weighted rank 44, exact refresh | 183 / 201 / 179 | 571 / 594 / 578 | 1,743 |

The exact refresh replaces the last batch-normalization mean and variance with the projected convolution's training-population moments. The relative refresh measures how projection changes those moments and adjusts the archived statistics accordingly. This preserves the offset introduced during training on augmented images. Activation weighting prioritizes directions in the kernel that real training patches excite. The raw projection gives all input directions equal weight.

These counts came from direct model calls. Both the saved model and the reduced notebook use a compiled TensorFlow function for prediction. This distinction matters for samples near a decision boundary. Folding and evaluating the archived rank-40 control changed 1, 1, and 2 labels, respectively, against the original unfused control. The unfused control reproduced its archived ordinary-error count on every seed. The final decision uses the actual compiled notebook paths and the predictions obtained after reloading.

The physically motivated confidence adjustment improved both calibrated losses. On the seed-42 activation-weighted rank-42 graph, it took 1.7042 ms for one image and 25.882 ms for 1,024 images. Archived W48 took 1.6664 and 25.557 ms in that comparison. A fixed Softplus output transform compresses differences among low scores while preserving the class order. It achieved the required calibration improvement with less computation. The seed-42 graph screen measured 182 ordinary errors and 570 overall errors for rank 42 with relative refresh and Softplus.

The 108 initial rows are recorded for [seed 42](screen_s42.json), [seed 17](screen_s17.json) and [seed 29](screen_s29.json). Additional evidence covers the [readout corrections](head_screen_s42.json), [structured channel pruning](prune_screen_s42.json), [compiled prediction and latency checks](spot_s42.json), and [fixed score transformations on archived predictions](archived_score_transforms.json).

The first complete from-scratch confirmation used rank 42, relative refresh and Softplus. It reached 566 ordinary errors and 1,749 overall errors, with lower calibrated losses and shorter latency at both batch sizes on every seed. Seed 29 lost one ordinary prediction and the total overall count tied W48. The [fresh confirmation](rank42_softplus/report.md) records all three paired comparisons and both notebook paths.

Pruning retained whole channels from the final convolution, allowing a single convolution to compute the selected responses. The 56-channel version reproduced the parent's training scores through a refitted output layer and gave 181 / 204 / 179 ordinary errors and 567 / 597 / 577 overall errors on the archived parents. It missed the seed-17 ordinary requirement by one image. With 52 channels, the corresponding counts were 180 / 207 / 178 and 569 / 599 / 577. The [follow-up screen](next_screen_s42.json) records the seed-42 comparisons, interleaved timings and seed-matched checks for the shortlisted recipes.
