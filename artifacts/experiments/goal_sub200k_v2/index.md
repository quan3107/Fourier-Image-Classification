# GOAL ACHIEVED

The model with 48 final convolution channels and a refitted classifier beat archived W48 on every required measure in fresh Colab NVIDIA L4 runs for seeds 42, 17 and 29. It uses **192,617 trainable parameters**, down from 318,953. Across the three runs, ordinary errors fell from **567 to 559**, overall errors from **1,749 to 1,740**, and overall accuracy rose from **87.0444% to 87.1111%**. Every seed improved on both error counts.

Mean five-fold calibrated negative log-likelihood fell from 0.191042 to **0.175677** on ordinary images and from 0.469593 to **0.420700** overall. The compact model also improved on W48 given the same Softplus score transformation. Its uncalibrated losses were higher. The measured latency beat archived W48 at both input sizes on every seed. Folded W48 had shorter single-image latency on seeds 17 and 29.

Each independent training path finished within 245 seconds. The saved-model and training paths returned identical labels for all 4,500 validation images on every seed. The selection and comparisons used the same validation set, and the paired 95% accuracy intervals include zero. Instructor-set performance remains unmeasured. We terminated the L4 after collecting the verified bundles. Colab reported zero active sessions.

## Verified artifacts

- [Full results](prune48_discriminant/report.md) include paired error counts and McNemar tests, grouped bootstrap intervals, latency against both controls, notebook times and version information. The [acceptance record](prune48_discriminant/acceptance.json) checks every threshold. The [method](method.md) explains how training-only channel selection and classifier fitting work.
- The primary seed-42 bundle contains the [Keras checkpoint](prune48_discriminant/seed_42/s1234567_project1_model.keras) and [reduced notebook](prune48_discriminant/seed_42/s1234567_project1_reduced_notebook.ipynb). The report links the equivalent files for [seed 17](prune48_discriminant/seed_17/) and [seed 29](prune48_discriminant/seed_29/). The filenames use the specification's example ID. The [SHA-256 manifest](prune48_discriminant/bundle_sha256.json) identifies every model and notebook.
- The fresh validation scores for the compact model and seed-matched W48 are in [seed 42](prune48_discriminant/comparison_s42.npz), [seed 17](prune48_discriminant/comparison_s17.npz), and [seed 29](prune48_discriminant/comparison_s29.npz). The [implementation](../../../work/goal_sub200k_v2/README.md) describes reproduction and verification.

## Experiment sequence

We first tested the six requested ranks, two projection methods and three batch-normalization choices on each archived parent. The [projection diagnostics](projection_diagnostics.md) distinguish direct calls from compiled predictions. An initial [three-seed rank-42 confirmation](rank42_softplus/report.md) missed the ordinary seed rule and tied the overall error count. A [wider parent trained with gentle ASAM](wide_asam/parent_screen.json) missed the seed-42 error gate.

The [55-variant pruning screen](prune_refine.json) identified the fixed 48-channel recipe. It was the shortlisted configuration that reduced both error counts on every archived seed. We then trained each model from scratch and reloaded it in separate processes. A [partial trial of an auxiliary central classifier](central_screen_partial.json) ended before confirmation to keep the L4 benchmarks isolated. Experiment implementation and reporting received AI assistance.
