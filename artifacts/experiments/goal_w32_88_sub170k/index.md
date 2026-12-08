# W32 single-model validation experiment

**GOAL NOT ACHIEVED.** The highest verified three-seed accuracy under 170,000 parameters was 87.7407% for `regional_morph_guided`, with 11,845 correct predictions out of 13,500. It fell 35 predictions short of 88.00% and took longer than folded W48 on single images. The fastest finalist, `warm_groups`, beat both W48 controls at both input sizes on every seed and fell 43 predictions short. Both met the ordinary train–validation gap and probability-score requirements. Neither beat `polar_power` on both error counts on every seed. [Highest-accuracy checkpoints and notebooks](verified/regional_morph_guided/index.md) · [Latency-qualified checkpoints and notebooks](verified/warm_groups/index.md) · [Results for all screens](screening.md)

The retry obtained an NVIDIA L4 on its fourth allocation request on 30 November 2026 at 13:11:20 ICT. The first three requests returned HTTP 503. The earlier allocation window recorded 12 HTTP 503 responses. The 84,851,218-byte dataset arrived in 18 chunks of at most 4,800,000 bytes. Both the dataset and the split manifest matched their local SHA-256 checksums. [Runtime and transfer evidence](runtime.json) · [Retry log](allocation_retry.json) · [Earlier allocation log](allocation.json)

The archived reference `polar_power` classified 11,836 of 13,500 seed–image pairs correctly (87.6741%), 44 fewer than the 88.00% threshold. The same 4,500 images appear in each seed. Its 165,673 trainable parameters and 2.87369 percentage-point mean ordinary training–validation gap provide the comparison point. [Verified seed-matched checkpoints and notebooks](../goal_w32_moonshot/comparison.md)

## 1. Where the 44 errors could come from

Of 4,054 ordinary images, the three baseline seeds classified 3,838 correctly every time. They missed 56 images once, 40 twice and 120 three times. Those last 120 images account for 360 of the 496 ordinary errors (72.6%). Within the 120, all three runs chose the same wrong label on 72 images. These included 27 swaps between f and k, nine between f and g, and four between c and e. The true label ranked second under the mean predicted probabilities on 57 of the 120. The median probability assigned to the true class was 10.15%. This identifies a recurring classification difficulty. The available labels do not establish its physical cause. [Validation-score diagnosis](diagnosis.json)

The seed-42 Cartesian teacher, which reads the original square pixel grid, correctly classified 17 of the 120 shared misses. Across all ordinary images it recovered 40 polar errors and lost 50 cases that the polar model classified correctly. Averaging its raw class scores with `polar_power` recovered 27 and lost 23 relative to `polar_power`, yielding 3,956/4,500 overall (87.9111%). The archived result above 88% used a different polar teacher. An equal score average of `native_power` and `polar_live` yielded 3,964/4,500 (88.0889%), including 150 ordinary errors. That observation motivated a training-only teacher pair. [Archived ensemble record](../goal_w32_moonshot/teacher_ensemble.json)

## 2. Candidate models and training

Both students use the 32-filter stem, read all five radial rows in the final feature map and add a 9 × 9 crop centered on the zero-frequency pixel. The crop preserves the original central samples that the polar transformation interpolates. Omitting the final row in the previous pooling operation did not erase all outer-frequency information because the preceding convolutional filters overlap adjacent rows.

The **156,169-parameter student** projects the 96 feature channels to 32 and learns eight weighted spatial summaries. Each summary starts at a different radial and angular position and can use every position in the final map. The **165,065-parameter student** averages two overlapping three-row windows at each of two angular positions. Both replace the previous 384-to-112 dense readout and feed the pooled and central features to a 96-unit hidden layer.

With the auxiliary decoder attached, the two student training graphs have 159,097 and 167,993 trainable parameters, respectively. Trained teachers are separate training-only models.

Six fixed training recipes cover fresh spectral deformations and wedge attenuation, auxiliary reconstruction of source density, two initial reconstructions with stroke-width variation, and training-only guidance from one or two teachers. Distillation uses a teacher's probabilities on the exact deformed and mixed batch presented to the student. The Cartesian and polar teachers train from scratch on the same training membership. The student averages the final seven weight states. All 18 seed-specific notebooks compile and validate against the notebook schema. Synthetic CPU checks cover graph construction, finite loss, forward equivalence and loading in a fresh process. Each check used 11 synthetic inputs and took zero optimizer steps. [Preflight evidence](preflight.json) · [Student graph and training implementation](../../../work/goal_w32_88_sub170k/student.py) · [Fixed recipes and notebook generator](../../../work/goal_w32_88_sub170k/notebooks.py)

## 3. Evidence and limits

The archived three-seed comparison includes `polar_power`, `attention_refined`, folded W48 and archived W48. It records ordinary and whole-set errors, streak and whole-set accuracy, train–validation gaps, raw and calibrated likelihoods, inference latency, exact paired McNemar tests, grouped 95% bootstrap intervals and notebook verification timings. A single learned temperature calibrates probabilities for scoring only. The validation set guided model selection and the intervals omit this source of uncertainty. [Comparison tables](comparison.md) · [Machine-readable records](comparison.json)

I independently loaded the three archived `polar_power` checkpoints in fresh CPU processes with the student file blocked. Compared with the recorded L4 predictions, the CPU reproduced 4,499, 4,500 and 4,498 labels on seeds 42, 17 and 29. All three differing cases had less than 0.009 between the two leading L4 scores. The archived same-L4 training and reload paths agreed on all 4,500 labels for every seed. [Cross-hardware check and checkpoint hashes](archived_reload_cpu.json)

The training-membership checksum matched the frozen manifest. The experiment accessed only training and validation memberships. The held-out test membership and private instructor data were never used. All fresh runs used Keras 3.13.2 with TensorFlow 2.21.0 on the same NVIDIA L4. [Fresh results and measurement protocol](screening.md)

The work adapts the project's archived spectral preprocessing, source reconstruction, augmentation, training and validation protocols. The prior experiment records the methodological sources. AI assistance contributed to implementation, analysis and drafting. [Source experiment and references](../goal_w32_moonshot/index.md)

## 4. What changed in the L4 experiments

The six prepared recipes scored between 3,931 and 3,948 correct on seed 42, compared with 3,951 for `polar_power`. Both two-teacher students assigned better probabilities than the reference on this seed while making more ordinary classification errors. Halving the teacher-loss weight in the learned-region model recovered one whole-set prediction. Stroke-width variation recovered three ordinary predictions over the reference on seed 42 and eight on seed 17. Its three-seed mean reached 87.7259%, but its 2.943-point gap exceeded the limit. [Fresh results](screening.md)

### 4.1 Reusing the trained polar representation

We trained the original Cartesian and polar teachers from scratch with the same seed. The student started from the polar teacher's four spatial averages and learned a weighted readout using the teachers' mean class scores on original and deformed training images. Sharing a separate set of spatial weights within each of eight groups of twelve feature channels added 1,280 parameters to the polar model. The inference path uses one 166,953-parameter W32. [Readout implementation](../../../work/goal_w32_88_sub170k/warm_pool.py)

The cached seed-42 control reproduced all 4,500 fresh shared-pooling predictions. Allowing the eight channel groups to learn independently reduced ordinary errors from 157 to 156 at the same whole-set count. On seed 17 it reduced ordinary errors from 176 to 172. Input-dependent pooling made 159 ordinary errors on seed 42. A separate correction trained ten additional hidden units with guidance from the Cartesian teacher and folded them into the two existing dense layers. It made 160 ordinary and 557 whole-set errors. [Cached pooling measurements](cached_pool_s42.json) · [Ten-unit correction](cached_residual_s42.json) · [Correction implementation](../../../work/goal_w32_88_sub170k/residual_head.py)

The input-dependent readout gained five whole-set predictions over `polar_power` in the cached seed-42 screen. In a fresh seed-17 run it tied the reference at 564 whole-set errors and made 176 ordinary errors, ten more than the reference. That seed ruled out the required improvement on every seed. [Fresh seed-17 result](warm_content_s17_results.json)

### 4.2 Grouped pooling across three seeds

`warm_groups` classified 11,837 of 13,500 correctly. It gained seven whole-set predictions over `polar_power` on seed 42 and four on seed 17, then lost ten on seed 29. It made 501 ordinary errors compared with 496 for the reference. A gain of six streak predictions left a net gain of one overall. The paired 95% interval for the accuracy difference was −0.244 to +0.252 percentage points. These data support similar whole-set accuracy. [Paired comparison and seed-level evidence](warm_groups_comparison.md)

The mean ordinary gap was 2.8566 points. Mean raw and calibrated NLL reached 0.13494 and 0.12878 on ordinary images, and 0.33941 and 0.33389 overall. The candidate beat both W48 controls at both input sizes on every seed. Its median time ranged from 1.3857 to 1.4332 ms for one image and from 17.699 to 18.227 ms for 1,024. The smallest single-image advantage over folded W48 was 0.0100 ms. Fresh train-and-evaluate paths took 394.77–403.68 seconds. All three reloads and both notebook paths agreed on all 4,500 predictions per seed. [Acceptance checks](warm_groups_acceptance.json) · [Verified models and notebooks](verified/warm_groups/index.md)

### 4.3 Adding a native-image teacher to stroke-width variation

The unguided stroke-width model improved ordinary errors on the first two seeds but exceeded the mean gap limit across all three. We kept its 156,169-parameter architecture, two source reconstructions, auxiliary decoder and 125-epoch schedule. A Cartesian teacher trained from scratch supplied softened class probabilities at a distillation weight of 0.26. This raised the three-seed correct count from 11,843 to 11,845 and reduced the ordinary gap from 2.9431 to 2.7392 points. The larger change was in probability quality. Whole-set raw and calibrated NLL fell from 0.34866 and 0.33683 to 0.34513 and 0.33242. [All recipe results](screening.md)

Against `polar_power`, the guided model made 11 fewer ordinary errors and two more streak errors. Its whole-set counts were 3,946, 3,945 and 3,954 in seed order 42, 17 and 29. It lost five whole-set predictions on seed 42 and made three more ordinary errors on seed 17. The paired three-seed accuracy difference was +0.067 points, with a grouped 95% interval of −0.222 to +0.356 points. The nine-prediction gain leaves considerable uncertainty about its advantage on new images. [Paired results](regional_morph_guided_comparison.md)

All three fresh notebook runs completed training and evaluation in 444.64–449.38 seconds. The independent load paths took 6.98–7.09 seconds and reproduced all 4,500 labels on each seed. At 1,024 images, the guided model took 18.203–18.578 ms and beat both W48 controls on all three seeds. At one image it beat archived W48 on every seed but took 0.0419–0.0819 ms longer than folded W48. [Acceptance checks](regional_morph_guided_acceptance.json) · [Verified models and notebooks](verified/regional_morph_guided/index.md)

### 4.4 How the seed-42 rankings changed

![Whole-set validation accuracy for fresh seed-42 screens and complete three-seed comparisons](validation_accuracy.png)

The dashed line marks 88.00%. In the lower panel, circles show individual seeds and diamonds show their mean. Grouped pooling reached 87.96% on seed 42, then averaged 87.68% across all three seeds. The guided stroke-width model ranked lower on seed 42 and finished with the highest three-seed mean. Each seed used the same 4,500 images, so these comparisons measure variation across training runs on one validation set. [Counts and probability scores](screening.md) · [Independent checks against downloaded predictions](download_verification.json)
