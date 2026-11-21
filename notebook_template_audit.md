# Notebook template audit: COSC3007 Project 1

Audit date: 16 November 2026. Scope: the existing experimental notebook scaffold and the methodology it should support. This is an implementation brief, not an experimental report or a claim of submission readiness.

## 1. Verdict, authority, and limits

**Keep the scaffold. Its overall sequence is sound; strengthen the decision rules, evidence requirements, and submission verification before filling it in.** Most central topics already have useful prompts. The main omissions are an explicit prediction/submission contract, a concrete duplicate-aware split policy, bounded model-selection and uncertainty procedures, a final-training policy, and a report/export plan. The absence of trained models, learning curves, and numerical comparisons is expected in this unfinished template, not evidence that a completed experiment was conducted incorrectly.

The [project specification](project1_instructions.md), particularly §§3–6 and §8, governs submission. The [rubric](rubrics.md) sets the three grading priorities: performance (P, 50 points), efficiency/design (E, 30), and scientific reasoning/communication (S, 20). HD in P and E also depends on top-20% eligibility among valid submissions. Neither this audit nor excellent local validation can establish that rank. The project instructions additionally require all model training in Google Colab.

Throughout this audit:

- **Required** means explicitly required by the assignment specification or project instructions. Rubric evidence is identified separately where it goes beyond the literal specification.
- **Recommended** means a research-informed, task-specific implementation choice supporting the rubric; it is not an extra submission rule.
- **Optional** means useful only if the data, results, time, and page budget justify it.

Eleven primary papers were read beyond their abstracts, using substantive methods, discussion, or methodological sections identified in §8. These papers include empirical studies, engineering experience reports, and a methodological position paper. They do not jointly define a universal formal industry standard. MLPerf is a particular benchmark with its own rules, not a requirement to install its harness here. Industrial lessons are scaled down to assertions, a small run ledger, controlled comparisons, and fresh-session checks. A feature store, serving service, continuous deployment, drift dashboard, and production canary are unnecessary for this assignment. [Hidden Technical Debt, §§5–6](https://papers.nips.cc/paper_files/paper/2015/file/86df7dcfd896fcaf2674f757a2463eba-Paper.pdf); [ML Test Score, §§II–IV](https://storage.googleapis.com/gweb-research2023-media/pubtools/4156.pdf).

### What was actually inspected

Read `AGENTS.md`, `project1_instructions.md`, `rubrics.md`, every cell of `project1_explorations.ipynb`, and `project_log.md`. Cell references below are **zero-based JSON indices counting both Markdown and code**, not execution numbers. The notebook has 22 cells: 13 Markdown and 9 code. All nine code cells have null execution counts; eight are empty, and only cell 5 contains implementation. There are **zero saved outputs and zero attachments**. Metadata identifies a Python notebook and Colab provenance but supplies no executed environment record.

The log records earlier dataset observations and counts; this audit did not independently reload the dataset, inspect its actual images, find duplicates, train a model, measure latency, or verify any model artifact. No finished learning curves, image grids, error panels, or report PDF exist in this notebook to evaluate. This was a content/protocol audit. No completed PDF visual QA is claimed; empty experimental outputs did not need rendering. Research was read for its methodological prose, not to reproduce numerical figure/table findings.

### Existing strengths worth preserving

- Cells 0–2 establish the objective, Colab/TensorFlow constraint, three comparison dimensions, and provenance/seeding/run-ID expectations.
- Cell 5 loads the archive with `allow_pickle=False`, uses the correct keys, and checks training-array shape and dtype. It avoids an unnecessary data conversion pipeline.
- Cells 6 and 8 already ask for data-quality inspection, grouping, fixed mapping, train-only learned preprocessing, and training-only augmentation.
- Cells 10 and 12 already request an interpretable baseline, theoretical justification, controlled changes, learning curves, and consequential seed repeats.
- Cells 14–18 already distinguish partitions, request errors and efficiency evidence, specify unusually good timing controls, and require save/reload comparison.
- Cells 20–21 make room for limitations and acknowledgements. The architectural decision log can remain a compact record of choices and sources; implementation and execution evidence belong in the notebook.

## 2. Prioritized gaps anchored to the current cells

“Prompt gap” below means an absent or insufficiently explicit instruction. “Pending evidence” means the prompt already exists but its implementation/output is intentionally unfinished.

| Priority and location | What is present; what needs adding | Assignment/rubric connection |
|---|---|---|
| **P0: cell 0, title; cell 21, Sources** | Honesty statement is deferred to a reminder at the end. Add the exact prescribed statement at the beginning, followed by student identification, objective, and later the actual final result summary. This is an actual missing submission element, not a training failure. | Required §6; S. |
| **P0: cell 1, Objective; cells 18–19, Model verification** | Private grading is mentioned, but the complete deliverable/interface contract is not embedded in the prompts. Add `.keras`, exactly three reduced code cells, both independent fresh-kernel paths, unchanged Cell 3, same-directory filenames, no training-data access in Cell 2, arbitrary instructor sample count, string output, and no evaluation-time fitting. Add a compact acceptance matrix. | Required §§3, 5, 8; P/S and validity. |
| **P0: cells 6–9, Dataset inspection / Validation protocol** | Duplicates and grouping are already mentioned. Missing: how groups are constructed, treatment of cross-label duplicates, group-disjoint assertions, immutable split identity, and what may be inspected before splitting. Specify these before model comparison. Code cells 7/9 are pending implementation. | Required split/leakage explanation §4; P/S. |
| **P0: cells 8–9 and 12–13, Validation protocol / Controlled experiments** | Same-split comparisons and repeats are present. Missing: tuning budget, checkpoint rule, seed list, comparison decision rule, validation reuse caveat, and any optional locked local audit partition. Do not call the tuning set an independent final test. | Required validation/model-selection explanation §4; P/S. |
| **P0: cells 16–19, Model selection / Model verification** | Selected run/checkpoint are prompted. Missing: whether the submitted artifact retains the development holdout or is refitted on more data, how final epochs are chosen, and how Cell 1 reconstructs the final data/cleaning recipe without auxiliary submitted files. | Required consistency and comparable retraining §§3, 8; P/E/S. |
| **P1: cells 4–5, Dataset loading** | Loading works structurally on paper, not yet by execution. Cell 5 does not check allowed label values, finiteness, or range; cell 6 correctly assigns these to the next stage. Add those checks there or to a shared validator. Cell 4 describes a Drive folder that differs from the log's newer storage arrangement; reconcile the full notebook's convenience instructions when implementing. Reduced submission paths must remain local and automatic. | Required data inspection, reproducibility, paths §§3–5; S. |
| **P1: cells 2–3, Reproducible setup** | Most provenance prompts are already good. Add actual TensorFlow backend confirmation, precision/JIT settings where relevant, package/runtime snapshot, original-array identities, split/group IDs, and a single explicit configuration object. Empty cell 3 is pending evidence, not a missing setup section. | Required seeds/versions/execution details §4; P/E/S. |
| **P1: cells 10–11, Baseline model** | Architecture, activations, loss, optimizer, regularization, counts, and curves are already requested. Missing specificity: fair tuning allowance and a concise layer/output-shape/parameter table. Explain sparse labels versus loss/logits convention. No architecture should be inferred from a repository name. | Required architecture/methodology/baseline §4; P/E/S. |
| **P1: cells 12–13, Controlled experiments** | The hypothesis/reference/controls prompt is strong. Add explicit small experiment families, success criteria, a results schema, and attribution limits for interacting changes. This is refinement, not a missing ablation section. | Required comparisons and evidence-based selection §4; E/S rubric evidence. |
| **P1: cells 14–15, Evaluation** | Confusion counts, per-class results, and mistakes are already requested. Add sampling rules for displayed errors, original image IDs, explicit “suspected label” status, no automatic relabeling, and denominators for any slices. Add uncertainty summaries to meaningful comparisons. | Required error analysis §4; P/S. |
| **P1: cells 16–17, Model selection** | Timing controls are substantially present. Add trainable-versus-total counting definitions, distinct batch latency/throughput/single-image measurements, a measurement budget, and a clear label for warm steady-state versus load time. Report measured speed, not a speed claim inferred from parameter count. | Required efficiency and hardware/procedure §4; E. |
| **P1: cells 18–19, Model verification** | Save/reload and mapping checks exist as prompts. Add custom-object independence, learned preprocessing packaged in the model, state-immutability checks, batch-size/length cases, and an execution-only smoke-test warning. A new fresh model run is a different check from deserializing identical weights. | Required §§3, 8; P/S. |
| **P2: cells 20–21, Reflection / Sources; whole notebook** | Add a research-question → result → decision summary, precise AI/source disclosure, and an explicit 30-A4-page export budget with later rendered-page inspection. Sources currently lean toward implementation guidance; connect methodological claims to selected primary papers. | Required report form, reflection, sources §§3–6; S. |

Research basis for the priorities: split contamination and overly selective evaluation are treated directly in [Kapoor and Narayanan's leakage taxonomy](https://pmc.ncbi.nlm.nih.gov/articles/PMC10499856/); the distinction between tuning and performance estimation follows [Cawley and Talbot, §§4.4–5.1](https://www.jmlr.org/papers/volume11/cawley10a/cawley10a.pdf). Reporting choices and uncertainty should be explicit rather than merely implied by available code, as discussed in [Pineau et al., §5](https://www.jmlr.org/papers/volume22/20-303/20-303.pdf).

## 3. Proposed ordered full-notebook sections and cells

Retain the existing headings where useful. The following are ordered **cell blocks**, not a requirement for this exact number of full-notebook cells. Each block can have one short Markdown explanation, one or more cohesive code cells, then a short interpretation of the real outputs. The full notebook has no three-code-cell restriction; that restriction applies only to the reduced submission notebook. Do not fill result tables with hypothetical numbers.

| Order / current location | Prose and code to include | Real evidence to retain in the exported notebook | Status |
|---|---|---|---|
| 1. Front matter and objective / 0–1 | Prescribed declaration; task, input, labels, constraints; brief final approach once chosen; distinguish local estimates from private grading. | Final model/run identifier and concise actual headline metrics, added after experiments. | Required; summary presentation recommended. |
| 2. Evaluation and submission contract / new block after 1 | Specify `predict_fn`, mapping, three deliverables, paths, evaluation restrictions; define primary accuracy and efficiency measurements. | A small contract/check matrix, initially “not run.” | Required behavior; matrix recommended. |
| 3. Reproducible setup / 2–3 | Environment capture, backend assertion, seeds, configuration and run-record helpers. Explain known determinism limits. | Actual versions, hardware, dataset hash, run and split identifiers. Avoid a full package-dump printout. | Required provenance; structured records recommended. |
| 4. Load and validate original data / 4–5 | Local archive load; schema/range/finite/label assertions; stable original row IDs. Keep Colab convenience access separate from submission paths. | Shapes, dtypes, extrema, finite-value result, label vocabulary and counts. | Required inspection; fail-fast assertions recommended. |
| 5. Structural data audit and split construction / 6–9, reordered | Detect exact duplicates; inspect bounded near-duplicate candidates; explain group policy; construct fixed partitions and mapping. | Group sizes/conflicts and split counts; disjointness checks; compact duplicate-pair panel only if found. | Required split/leakage explanation; exact/near-duplicate workflow recommended. |
| 6. Training-partition visual inspection and preprocessing / expand 6–9 | Class examples, suspected artifacts, preprocessing rationale; separately define augmentation/cleaning experiments. | Labelled image grid with IDs; class-count table; representative transformations if used; quality decisions with uncertainty. | Required examples/quality/preprocessing; particular plots recommended. |
| 7. Baseline architecture and training methodology / 10–11 | Simple Keras model; loss/label consistency; optimizer, schedule, activations, regularization, checkpoint policy; optional tiny-fit diagnostic in Colab. | Layer/shape/count table; real training/validation accuracy and loss curves; baseline metrics. | Required architecture, methodology, baseline/curves; diagnostic optional. |
| 8. Focused experiment design / 12–13, before runs | Research questions, small candidate grid, controls, tuning budget, seed and stopping plan. Implement a common runner. | Planned comparison table with reference and single intended change; subsequent outcomes clearly distinguished. | Required systematic comparisons; explicit precommitment recommended. |
| 9. Experiment outcomes and repeated comparisons / 12–13, after runs | Aggregate saved run records and histories. Explain what changed, why it may matter, and what remains uncertain. | Main comparison table; selected learning curves; per-seed points/differences and descriptive spread; meaningful failed trials. | Required experiments/results; consequential repeats are rubric-aligned recommendations. |
| 10. Efficiency measurements and provisional selection / 16–17 moved before detailed final analysis | Common benchmark; compute trainable and total counts; describe decision trade-offs and uncertainty. | Accuracy/parameters/latency table and, if useful, a Pareto scatter plot with units and run IDs. | Required efficiency discussion/timing method; particular table/plot recommended. |
| 11. Error analysis and optional robustness / 14–15 | Analyze fixed candidates on their labelled development partition. Separate genuine model errors, ambiguities, and suspected labels. | One confusion matrix; per-class supports/recall; small error panel with IDs, truth, prediction, confidence and selection rule. | Required errors; robustness and calibration plots optional. |
| 12. Final choice and configuration freeze / expand 16–19 | Final rationale, exact config/checkpoint, data policy, mapping, selected epoch rule; if error analysis caused a change, record another development run before freezing. | Final recipe table and artifact provenance; local audit result only if a lockbox was reserved and still untouched. | Required consistency; explicit freeze recommended. |
| 13. Serialization and reduced-notebook checks / 18–19 | `.keras` save/load; two independent fresh-session runs; interface, no-fitting and mapping checks. | Check matrix with date/environment/artifact ID and observed outcomes; smoke-test status separated from validation accuracy. | Required fresh paths and checklist; extra interface cases recommended. |
| 14. Reflection / 20 | Answer research questions using evidence, discuss limitations and worthwhile next experiments. | A concise findings/limitations summary; no speculative instructor rank. | Required. |
| 15. Sources, acknowledgements, export QA / 21 plus final block | Relevant method/code citations and actual AI-use disclosure; export full notebook to A4 PDF. | Final page count and visual-check record after rendering; exactly three upload filenames. | Required. |

The motivation for connecting empirical changes to specific explanations comes from [Lipton and Steinhardt, §§3.1–3.2, 5.1](https://arxiv.org/pdf/1807.03341). This block structure is an adaptation for this assignment, not that paper's prescribed notebook layout.

## 4. Practical validation, data, and experiment protocol

The numerical budgets below are proposed starting points. None is mandated by a paper or the assignment. Adjust before launching comparisons if duplicate structure, Colab resources, or initial convergence evidence makes them inappropriate; document any later changes.

### 4.1 Data identity and duplicate-aware splitting

1. Preserve the original arrays and original row IDs. Record archive SHA-256 and, preferably, hashes of canonical uncompressed arrays: repackaging an identical NPZ can change the archive hash. Verify 30,000 training rows, image shape/dtype, finite values, `[0,1]` range, label shape, and exactly the allowed vocabulary. Do not silently clip or replace corrupt values to make a check pass.
2. Before splitting, use **image content without labels in the hash** to find exact duplicates; confirm equality for matching hashes. Label-dependent hashes would miss identical images carrying conflicting labels. Report duplicate rows, group count, largest group, and groups containing more than one assigned label. Keep conflicts recorded as uncertainty rather than resolving them by majority vote.
3. If inspection suggests near-duplicates, retrieve a bounded candidate list using fixed pixel/downsampled descriptors and a declared similarity rule; visually inspect candidate pairs and difference images. Do not group every visually similar member of a class. Tiny pattern images can legitimately resemble one another. Record the method, threshold, reviewed-pair count, and limits of coverage. Avoid a dense 30,000 × 30,000 all-pairs matrix; use chunking or nearest-neighbor retrieval. Learned duplicate descriptors are unnecessary here; a classifier trained on all labels before the split would undermine the separation being established.
4. Form groups from confirmed shared-image relationships, including transitive connections; inspect unexpectedly large connected groups. Assign **whole groups** to partitions, approximately preserving class proportions. Use the actual mixed-label composition of conflict groups when checking balance. Group independence takes precedence over an exact percentage. With no detected relatedness, each row can be its own group; state that undetected relationships may remain.
5. **Default:** one fixed, approximately 80/20 train/development-validation split (nominally 24,000/6,000 before grouping). That is proportionate to the assignment's private final evaluation and avoids expensive nested cross-validation. Use validation for tuning and checkpoint choice and call its scores selection-conditioned estimates.
6. **Optional alternative, chosen before tuning:** approximately 70/15/15 train/validation/local audit. Only use the last partition after freezing the recipe; do not retune after seeing it while continuing to call it untouched. This offers a local check on selection optimism at the cost of training examples and wider estimation uncertainty. It is not required, and it is never the instructor test set.
7. Save the original row IDs, group IDs, labels/counts by partition, algorithm and version, seeds, and split-manifest hash in experiment records. Assert disjoint indices, disjoint groups, full intended coverage, and nonzero class representation. Reuse this exact manifest across candidates. A later change in grouping or split is a new protocol version requiring baseline/candidate re-evaluation.

Structural whole-dataset checks, duplicate discovery, and labels used for stratification are permitted protocol construction, not learned preprocessing. Keep label-driven cleaning, augmentation choices, and model-oriented image inspection within training data once partitions are fixed. If a local audit set is reserved, do not browse its difficult images while developing the model. The required representative-image grid can use the training partition.

Near-duplicate contamination is demonstrated in an image-classification setting by [Barz and Denzler, §§3.1–3.2](https://arxiv.org/pdf/1902.00423). Their CIFAR work motivates inspection but does not prove duplicates exist here or validate a threshold for these images. Their use of replacement images from an external collection must **not** be copied: this assignment forbids external training/validation datasets. Group construction above is a conservative project-specific adaptation.

### 4.2 Mapping, preprocessing, augmentation, and cleaning

Freeze the output order explicitly as `['a','b','c','d','e','f','g','h','k']`, with integer classes 0–8. Use the same order for targets, output columns, plots, decoding, and both reduced-notebook paths. Never reconstruct it from the instructor labels, and never rely on set iteration order.

The supplied pixels are already floats in `[0,1]`; the baseline should not divide by 255 again. Add a channel dimension consistently if the network expects `(N,32,32,1)`. Compare extra normalization only if motivated. Fit any means/variances, thresholds derived from data, class weights, resampling policy, or feature-selection rule on training data only. Apply fixed inference transformations to validation unchanged. If using learned normalization, place its learned state inside the saved model; Keras `Normalization.adapt()` stores its statistics as layer weights. [Keras Normalization API](https://keras.io/api/layers/preprocessing_layers/numerical/normalization/).

Training augmentation is an experiment, not an automatic improvement. Labels are names for pattern classes; the file does not establish which rotations, reflections, translations, crops, or contrast changes preserve them. Inspect examples before selecting transformations, show before/after training images, and start with at most one plausible mild family. Apply stochastic augmentation only while training. Avoid changing validation images for the primary score; optional transformed-image stress results must be separately labelled.

Default to retaining suspect examples. A confidently wrong model prediction is not proof of a wrong label. Keep an issue ledger with original ID, original label, evidence, suspected issue, uncertainty, and action. If justified, compare a documented **training-only** exclusion/weighting policy with the unchanged-data baseline on the same untouched validation rows. Never improve reported accuracy by silently deleting or relabeling hard validation cases. Any corrected-label or filtered-slice analysis is secondary and must retain the original-label full-partition result and counts. Out-of-fold training predictions can help triage if needed, but cost extra fits and are optional.

Data-quality work deserves explicit evidence and informed judgment; the interview findings in [Sambasivan et al., §§3–5](https://storage.googleapis.com/gweb-research2023-media/pubtools/5936.pdf) support that emphasis, not a claim that automatic cleaning improves this dataset. The boundary between training transformations and evaluation follows the [leakage taxonomy, L1.2–L1.4 and L3](https://pmc.ncbi.nlm.nih.gov/articles/PMC10499856/).

### 4.3 Fair baseline and focused ablations

Use one small conventional CNN as the serious baseline: a few convolution/nonlinearity/downsampling stages and a compact classifier producing nine scores. The exact widths, pooling and head are hypotheses to test, not established optima. A majority-class predictor is a useful trivial reference; a Keras linear softmax model is an optional diagnostic, not a replacement for the deep-learning solution. A Fourier or spectral architecture is not required by the specification or by a repository name.

Before the main runs, specify the loss/output pairing, optimizer and learning rate, batch size, epoch cap, schedule, regularization, checkpoint monitor, patience, tie-breaking, and weight restoration. For integer targets, sparse categorical cross-entropy is a natural baseline; keep `from_logits` consistent with whether the head already applies softmax. Explain the theory relevant to the components actually chosen and cite their original sources when writing the report. The pipeline papers in this audit do not establish the best optimizer or architecture for this dataset.

Use one common runner with an explicit config and fresh model initialization. A practical screening budget is **4–6 configurations**, for example:

| Question | Comparison | What must stay controlled |
|---|---|---|
| How much capacity is needed? | Baseline versus a narrower network. | Data, preprocessing, loss, training budget and checkpoint rule. |
| Is the classifier head wasteful? | Compact pooling head versus a modest flatten/dense head, if structurally meaningful. | Trunk, optimizer and data policy; report the resulting count change. |
| Does a plausible invariance help? | Current reference with/without one augmentation family. | Architecture, schedule and training examples. |
| Does a specific regularizer help? | One supported regularization change versus the same reference. | Other settings and selection rule. |
| Is a data intervention justified? | Training-only documented intervention versus unchanged training data. | Validation membership and labels, model recipe. Only run if actual audit evidence warrants it. |

These are alternatives for a small plan, not an instruction to run every row or every combination. Allow the baseline a small declared tuning allowance, such as the same short learning-rate search available to its competitors. Distinguish a fixed-recipe ablation from a separately tuned best-model comparison; the latter cannot attribute all gains to architecture. Equal epoch caps are not equal compute, so also log actual epochs, wall time, and budget differences.

Preserve all screened configurations in a compact table, including failures that changed a decision. Show curves for the baseline, selected model, and a meaningful failure or ablation rather than every run. If two changes interact, one-factor comparisons only establish their effect in the chosen reference context; a targeted 2 × 2 comparison is optional. [Lipton and Steinhardt, §3.2](https://arxiv.org/pdf/1807.03341) motivate isolating empirical gains while explicitly recognizing that ablations alone are neither necessary nor sufficient for full understanding.

Suggested run-record fields: `run_id`, parent/reference, question, dataset/split hash, cleaning/preprocessing version, architecture and training config, split/train seeds, environment/hardware, checkpoint rule and selected epoch, training/validation metrics, trainable/total parameters, training time, benchmark reference, artifact/history locations, and decision. Keep experiment artifacts for working provenance, but submit only the three specified files.

### 4.4 Consequential repeats and honest uncertainty

After screening, repeat the **baseline and strongest challenger** across three prespecified training seeds; add the efficiency finalist only if it changes the decision. For example, use 17, 29, and 43 on the unchanged split. Reuse seed roles and comparison conditions consistently; a matching integer seed across different architectures does not make their random computations identical. Include initial runs if they match the protocol. This usually adds four runs for a two-model comparison, rather than repeating every weak candidate.

Report each seed's validation accuracy, mean, sample standard deviation, range, and paired accuracy differences. Three seeds are a modest variability check, not a universal sample-size standard or a strong significance guarantee. If the observed difference is small or reverses across seeds, say the evidence is inconclusive and use measured simplicity/efficiency as a defensible tie-breaker. Do not select the luckiest seed and present its score as expected recipe performance. Declare the submitted run-selection rule, for example a fixed designated seed of the selected configuration.

Separate two questions:

- **Training variability:** how the fixed recipe behaves across initialization, data order, and augmentation randomness on the same split.
- **Evaluation-sample uncertainty:** how sensitive the score/difference is to the finite evaluation examples. A paired bootstrap of prediction correctness can be used; resample independent groups together when duplicates/related samples remain. Report whether it is conditional on these fitted models and this chosen split. It does not cover tuning bias, all training randomness, or an unknown instructor distribution.

Do not average the seed standard deviation and bootstrap interval into a single unexplained error bar. Avoid a binomial interval treating repeated views of the same source as independent. If small differences matter and resources permit, compare frozen recipes on an additional prespecified grouped split (within development data if a local audit set exists). Keep each manifest immutable; do not select whichever split gives the preferred ranking. This is sensitivity evidence, not an unbiased evaluation of the entire adaptive search.

[Bouthillier et al., §§2, 3.1, 5 and Appendix C](https://proceedings.mlsys.org/paper_files/paper/2021/file/0184b0cd3cfb185989f858a1d9f5c1eb-Paper.pdf) distinguish multiple sources of benchmark variance and advocate broader randomization. Fixed-split seed repeats here deliberately cover less than their full proposal. [Cawley and Talbot, §5](https://www.jmlr.org/papers/volume11/cawley10a/cawley10a.pdf) explain why performance estimation must account for model selection: repeatedly consulting validation still conditions the result, even if a confidence interval is shown.

### 4.5 Evaluation and error analysis

Primary predictive metric: classification accuracy against original supplied labels on the stated partition. Add confusion counts, per-class support and recall; precision/F1 may help diagnosis but should not replace assignment accuracy. Keep the nine-class order constant and define matrix axes. An overall score can hide a poorly performing class; this is the relevant small-scale application of [ML Test Score's Model 6 slice checks](https://storage.googleapis.com/gweb-research2023-media/pubtools/4156.pdf).

Use a reproducible display rule: a small seeded sample of mistakes plus examples from the largest confusion pairs and a few high-confidence errors. Show original ID, supplied label, prediction, and confidence; include correct examples if they clarify a failure mode. Distinguish visual resemblance, model failure, and suspected annotation issues. Do not imply that a selected gallery estimates label-noise prevalence. If the panel motivates a change, it has become development evidence and must be logged as such.

Optional: evaluate one justified mild transformation or naturally defined image-quality slice, retaining unmodified accuracy and subgroup support. If slice thresholds are data-derived, choose them on training data. [D'Amour et al., §§2.2, 2.4, 4–5 and 9](https://jmlr.org/papers/volume23/20-1335/20-1335.pdf) show that similar in-distribution scores need not imply similar behavior under stress. Their findings justify focused checks, not a claim that synthetic corruption scores predict the private instructor score. Do not download external benchmark datasets for these checks.

## 5. Efficiency, final freeze, and evaluation contracts

### 5.1 Meaningful parameter and timing measurements

For every serious candidate, report **trainable parameter count**, total model parameter count, and optionally saved-file size. Count scalar entries in `model.trainable_weights`; total model weights also include non-trainable state. Optimizer slots and archive metadata can affect file size without being model parameters. Frozen pretrained weights, if ever used, still require storage and computation even though they are not trainable. Fewer trainable parameters do not by themselves demonstrate lower latency.

Use one benchmark harness and actual Colab hardware for comparisons. Record CPU/GPU model, Python/TensorFlow/Keras versions, precision policy, eager/graph/JIT setting, input shape, public input count, internal prediction batch size, and timing boundaries. GPU allocations can vary between Colab sessions, so do not compare raw times across different hardware as if the model caused the difference. [Colab resource-limit FAQ](https://research.google.com/colaboratory/faq.html).

Proposed benchmark design:

1. Load the selected checkpoint once, outside the warm steady-state timing. Prepare one fixed representative in-memory input set. Benchmark inference with training disabled and no gradients.
2. Warm each candidate with approximately 10 calls, checking that tracing/initialization is complete. Then collect about 50 timed calls in each of three blocks; use `time.perf_counter`, identical inputs and call boundaries, and alternate candidate order between blocks where practical. Increase the work per measurement if timer overhead dominates. These counts are a starting budget, not MLPerf compliance.
3. **Primary end-to-end measurement:** time the actual `predict_fn` from host NumPy images to the returned NumPy string array. Include required preprocessing, host/device movement, prediction batching and label decoding. Exclude NPZ disk loading and model loading; report those separately only if measured. Because the return value must be available on the host, finish its materialization before stopping the timer. For lower-level TensorFlow timing, explicitly materialize the output tensor(s), e.g. `.numpy()`, inside the timed boundary rather than timing only dispatch.
4. Measure a single-image call and an offline batch workload separately, for example N=1 and N=1,024 with a declared internal batch size such as 128. Report milliseconds per call/batch and images/second for the latter. Batch elapsed time divided by N is amortized time per image, **not** single-image latency. Exercise a non-multiple batch length in correctness checks.
5. Report median and IQR across calls/blocks, and retain the raw timing record. Label any tail percentile as descriptive of this small local sample. Report cold load/first-call measurements separately if included. Verify timed predictions match the accuracy-evaluated artifact.
6. If a model-only timing is useful, present it as a separate measurement with explicit placement/transfer boundaries. Never compare one model's bare forward pass with another's full `predict_fn`.

[MLPerf Inference, §§III.B–C and IV.A–B](https://arxiv.org/pdf/1911.02549) motivates distinguishing quality constraints, workload scenarios, and system boundaries. The proposed small Colab harness is not MLPerf, does not follow its official submission rules, and cannot establish instructor-side latency rank. TensorFlow distinguishes tracing from subsequent graph execution; warm-up and stable input signatures should account for that. [TensorFlow `tf.function` guide](https://www.tensorflow.org/guide/function#controlling_retracing).

Choose a model from the observed accuracy/size/time trade-off rather than inventing a weighted score absent from the rubric. A Pareto plot is optional; the comparison table is essential evidence. Small, uncertain accuracy differences do not justify unsupported superiority claims.

### 5.2 Freeze the final recipe before packaging

Write one final configuration record: architecture/layers and sizes; label mapping; preprocessing state/policy; augmentation; training-data inclusion rule; optimizer/loss/schedule; batch size; seed; stopping/checkpoint policy; selected run and epoch; environment; and the exact saved-artifact identity. Generate the reduced recipe from that record rather than independently retyping settings. [Hidden Technical Debt, §6](https://papers.nips.cc/paper_files/paper/2015/file/86df7dcfd896fcaf2674f757a2463eba-Paper.pdf) motivates explicit, inspectable configuration.

**Recommended simple finalization:** retain the documented development split, train the chosen configuration under its fixed checkpoint rule, and submit that checkpoint. This gives the final artifact an actual held-out validation measurement, still conditioned on selection. Cell 1 can repeat the same recipe and reconstruct its split from the supplied data.

**Optional refit:** after selecting the recipe, train on more or all student data using a frozen epoch/schedule rule derived from prior development runs. Document exactly which rows and preprocessing-fit population are now used. Earlier validation scores then describe the development recipe/checkpoints, not independent performance of weights subsequently trained on those validation rows. If all 30,000 rows are used, there is no remaining independent local sample for that final artifact. Never tune the refit using instructor data. Do not present training-set accuracy as generalization evidence.

Working split manifests and issue ledgers are useful, but extra files are not among the three submissions. Cell 1 must reconstruct final splits/cleaning deterministically from `student_dataset.npz`, or embed the necessary stable IDs/rules in its code; Cell 2 must require neither the dataset nor a manifest. If manual decisions are retained, document and encode them reproducibly rather than relying on notebook memory.

### 5.3 Required reduced notebook and recommended checks

The following acceptance table belongs in the full notebook's verification section. Its entries remain **not run** until the stated checks actually execute. The reduced notebook contains only the prescribed Markdown front matter/short headings and exactly three code cells, with methodological discussion left in the report.

| Check | Required behavior / suggested evidence |
|---|---|
| Reduced Cell 1 | All imports, definitions, local training-data loading, final preprocessing and Keras/TensorFlow training; assigns `model`; defines the required prediction function. All training, including verification retraining, runs in Colab. |
| Reduced Cell 2 | All independent imports and definitions; loads `<student_id>_project1_model.keras` into `model`; defines the same prediction function. No access to student data, prior cell variables, sidecar scaler, or interactive Drive mount. |
| Reduced Cell 3 | Loads `instructor_dataset.npz` in the notebook directory, uses `predict_fn(images)`, and reports accuracy against its labels. Identical code in both paths; no fit, adapt, tuning, or label-map discovery. Do not assert that instructor N equals 30,000. |
| Prediction interface | `predict_fn(X32x32: np.ndarray) -> np.ndarray`; input `(N,32,32)` float32 in `[0,1]`; output `(N,)` NumPy strings from the nine fixed labels; input order preserved. Check N=1, a normal batch, and a non-multiple of internal batch size. Empty-array handling is a useful optional robustness check. |
| Model packaging | Learned preprocessing parameters and trained weights reside inside `.keras`. Deterministic wrapper transformations and the fixed mapping are independently defined in Cells 1 and 2. Prefer built-in serializable layers; custom definitions/registration must also be available in Cell 2. |
| Mapping correctness | Encode/decode all nine labels and verify output-column interpretation explicitly. Matching accuracy alone does not establish correct mapping. The sequence ends in `h,k`, not `h,i`. |
| Save/reload parity | On a fixed diagnostic input set, compare pre-save and fresh-load scores using a declared numerical tolerance and compare decoded labels. Record any disagreements rather than declaring equivalence from one aggregate metric. |
| Inference-only state | Use inference mode; compare model/preprocessing variables before and after repeated predictions, including non-trainable moving statistics. Confirm repeated calls do not fit, update, or apply random training augmentation. |
| Fresh path A | New kernel/session and clean directory containing only the reduced notebook, model, and execution-test `instructor_dataset.npz`: run Cell 2 → 3, with `student_dataset.npz` absent. Record completion and output contract. |
| Fresh path B | Separate new Colab kernel/session: run Cell 1 → 3 using student data and the execution-test file. Cell 2 is not run. Record comparable retraining behavior on the documented validation protocol before relying on the Cell 3 smoke result. Exact retrained weights are not required. |
| Filenames/dependencies | Files in the notebook's directory; no manual path editing or instructor package setup. If lightweight installation/downloads are necessary, each relevant independent cell handles them automatically and the report documents them. Prefer standard Colab dependencies. |
| Submission consistency | Saved artifact, reduced Cell 1 config, prediction mapping, and final report measurements describe the same approach. Submit exactly the named `.keras`, reduced `.ipynb`, and report `.pdf`; no datasets/ZIP. |

For the local Cell 3 execution check, the assignment explicitly instructs copying `student_dataset.npz` to the filename `instructor_dataset.npz`. Label that run **execution-only smoke test**: its accuracy is not independent validation, since it includes training data. Do not overwrite an actual instructor file or manufacture private-test results. [Specification §8](project1_instructions.md#8-final-submission-checklist).

Serialization preserves model state but does not embed arbitrary Python custom-object implementations; the independently runnable load cell must supply them. [Keras saving/custom-object guide](https://keras.io/guides/serialization_and_saving/). Seed-setting and deterministic TensorFlow operations can improve repeatability, but guarantees depend on hardware/software and operations; report settings and observed variation rather than promising identical training on every Colab session. [TensorFlow determinism API](https://www.tensorflow.org/api_docs/python/tf/config/experimental/enable_op_determinism).

## 6. Report budget and minimal implementation order

Target **27 A4 pages**, leaving three pages for export reflow. The 30-page maximum includes title, declaration, references, code, figures, and any appendix. This is a planning allocation, not a measured report length.

| Content | Target pages |
|---|---:|
| Front matter, honesty statement, objective and final approach | 1 |
| Environment/provenance and dataset inspection | 3 |
| Duplicate policy, validation and preprocessing | 3 |
| Baseline/final architecture and training theory | 4 |
| Controlled experiments, selected curves and uncertainty | 6 |
| Evaluation and error analysis | 3 |
| Efficiency and final selection | 2 |
| Packaging, fresh-session verification and reproducibility | 2 |
| Reflection/limitations | 1 |
| Sources and acknowledgements | 2 |
| **Planned content** | **27** |
| **Available reserve** | **3** |

Keep reusable code concise and explain it adjacent to the evidence it produces. Suppress repetitive epoch logs; retain meaningful histories, configuration, compact outputs, and interpretation. Consolidate comparisons instead of reproducing one full table per run. Allocate roughly one representative class grid, one quality/duplicate panel if warranted, two or three curve panels, one confusion matrix, one error gallery, and an optional efficiency plot. Use readable class labels, units, supports, legends, and captions.

Export an early populated notebook to A4 to calibrate actual pagination; rendered length can differ sharply from notebook length. Before submission, inspect rendered pages for clipped code/tables, tiny axes, blank pages, image resolution, and page breaks. This audit has not performed that future visual check. The prescribed PDF must remain an export of the full experimental notebook, not a separately authored replacement report.

Minimal priority order:

1. **Before any training:** insert declaration and contract prompts; implement schema checks, explicit mapping, duplicate grouping, fixed splits, and provenance/config records.
2. **First Colab milestone:** execute a simple baseline end to end, retain real curves and metrics, and prove basic `.keras` load/predict behavior before launching comparisons.
3. **Core scientific evidence:** run a bounded set of hypothesis-driven comparisons; repeat baseline/finalist across prespecified seeds; populate the main results table and concise interpretations.
4. **Decision evidence:** inspect errors and suspects responsibly, benchmark serious candidates under identical conditions, and choose/freeze the final recipe and data policy.
5. **Submission verification:** create the exactly-three-code-cell reduced notebook; execute both fresh-session paths; verify mapping, preprocessing, save/load parity, inference-only behavior, and comparable retraining.
6. **Communication:** finish sources/disclosure and limitations; export, inspect rendered A4 pages, fix layout, and verify the three filenames and ≤30-page limit.

Do not add a large search service, exhaustive cross-validation, ensembles, transfer learning, automatic relabeling, or custom spectral operators merely to look advanced. Each can be considered if a measured bottleneck and fair comparison justify its cost. Exceptionally well-optimized conventional design is explicitly compatible with the efficiency rubric.

## 7. Source and AI-assistance disclosure for the eventual report

Place the exact required statement at the beginning of the report and reduced notebook:

> I declare that this submission is my own work. I have acknowledged all sources of code, pretrained models, and other materials, and disclosed any use of AI tools in accordance with the course requirements.

Suggested factual acknowledgement for this audit, to adapt and extend to actual subsequent use:

> AI assistance was used to locate and synthesize primary literature, audit the experimental-notebook scaffold, and propose validation, experiment, and verification procedures. This audit did not run model training or generate experimental results. The project log separately records AI assistance with dataset packaging, upload, and documentation. Further AI-assisted code or writing should be identified where used, following course requirements.

Do not assert that the student independently verified a source, experiment, or implementation until that has actually happened. Cite copied/adapted code at its point of use, cite relevant methodological claims, and identify any pretrained weights separately. This audit's literature list is not a requirement to cite all eleven papers in a 30-page report; use the papers that actually support the final decisions.

## 8. Primary-source reading record

The entries below identify actual substantive text read, not just landing-page abstracts. Section references apply to the linked version; “selected passages” is deliberate where the entire section was not read. No claim is made to have read every page, mathematical derivation, appendix, or cited reference in every paper. Author lists use “et al.” for long lists. Original archives are supplied where that was the version read.

| ID | Paper, authors, year, venue/archive and primary text | Sections/passages actually read | Supported takeaway and application; limits |
|---|---|---|---|
| R1 | **Hidden Technical Debt in Machine Learning Systems** — D. Sculley, Gary Holt, Daniel Golovin, Eugene Davydov, Todd Phillips, Dietmar Ebner, Vinay Chaudhary, Michael Young, Jean-François Crespo, Dan Dennison; NeurIPS 2015. [Proceedings PDF](https://papers.nips.cc/paper_files/paper/2015/file/86df7dcfd896fcaf2674f757a2463eba-Paper.pdf) | §2; selected §3 dependency passages; §5 glue code, pipeline jungles, dead experimental paths; §6 configuration debt. | Data/configuration dependencies create maintenance risk. Use explicit configs and a small coherent runner; avoid unnecessary notebook branches. Engineering experience, not proof that production infrastructure is needed here. |
| R2 | **The ML Test Score: A Rubric for ML Production Readiness and Technical Debt Reduction** — Eric Breck, Shanqing Cai, Eric Nielsen, Michael Salib, D. Sculley; IEEE Big Data 2017. [Author-hosted PDF](https://storage.googleapis.com/gweb-research2023-media/pubtools/4156.pdf) | §I scope; §II Data 1/7; §III Model 5/6; §IV Infra 1–4 and 6; §V Monitor 2/3. | Data-schema, baseline, slice, integration, and training/inference consistency tests inform compact notebook assertions and contract checks. The Google production-readiness score is not this assignment's rubric. The earlier 2016 workshop text was encountered but is not counted as a separate paper. |
| R3 | **“Everyone wants to do the model work, not the data work”: Data Cascades in High-Stakes AI** — Nithya Sambasivan, Shivani Kapania, Hannah Highfill, Diana Akong, Praveen Paritosh, Lora Aroyo; ACM CHI 2021. [Author-hosted PDF](https://storage.googleapis.com/gweb-research2023-media/pubtools/5936.pdf) | §3 methodology/limitations; §4.1; selected §4.3 physical-world/domain-expertise passages; opening §5 discussion. | Interviews document downstream consequences of undervalued data work. Motivate early quality inspection and a decision ledger. High-stakes qualitative evidence does not estimate label-noise prevalence or cleaning gains in this assignment. |
| R4 | **Leakage and the reproducibility crisis in machine-learning-based science** — Sayash Kapoor, Arvind Narayanan; *Patterns* 4, 100804, 2023. [Full article](https://pmc.ncbi.nlm.nih.gov/articles/PMC10499856/), [author/public-funder PDF](https://par.nsf.gov/servlets/purl/10513990) | “Toward a solution: A taxonomy of data leakage,” L1–L3; model-info-sheet justification/limitations; main-article pp. 4–6 passages. | Preprocessing contamination, duplicates, dependence and evaluation selection threaten claims. Translate into explicit split/transform boundaries; a completed checklist alone does not demonstrate correctness. |
| R5 | **Do We Train on Test Data? Purging CIFAR of Near-Duplicates** — Björn Barz, Joachim Denzler; arXiv:1902.00423v2, 2020 update of 2019 preprint. [Primary archive PDF](https://arxiv.org/pdf/1902.00423) | Introduction; §§3.1–3.2 candidate mining/manual annotation; §3.3 prose; §4 replacement procedure and opening §5. | Exact hashes can miss near-duplicate contamination; similarity candidates need judgment. Use conservative groups and document limits. No CIFAR data, external replacements, or reported numerical effect sizes are transferred to this project. |
| R6 | **On Over-fitting in Model Selection and Subsequent Selection Bias in Performance Evaluation** — Gavin C. Cawley, Nicola L. C. Talbot; JMLR 11:2079–2107, 2010. [Journal PDF](https://www.jmlr.org/papers/volume11/cawley10a/cawley10a.pdf) | §§4.4, 5 opening, 5.1 protocol description, and §6 conclusions. | Selection can overfit a finite evaluation criterion; assessment must account for selection. Label development scores appropriately; optional untouched local audit. Does not mandate nested CV for this coursework. |
| R7 | **Accounting for Variance in Machine Learning Benchmarks** — Xavier Bouthillier et al.; MLSys 2021. [Proceedings PDF](https://proceedings.mlsys.org/paper_files/paper/2021/file/0184b0cd3cfb185989f858a1d9f5c1eb-Paper.pdf) | Selected §2 pipeline/variance formulation and §2.2 setup; §3.1; §5 recommendations; Appendix C.1–C.2 randomization/pairing passages. | Sampling, optimization and hyperparameter search vary; repeated/pairwise comparisons have limits. Motivate consequential seed repeats and explicit uncertainty scope. The proposed three-seed budget is this audit's compromise, not their prescribed test. |
| R8 | **Improving Reproducibility in Machine Learning Research (A Report from the NeurIPS 2019 Reproducibility Program)** — Joelle Pineau, Philippe Vincent-Lamarre, Koustuv Sinha, Vincent Larivière, Alina Beygelzimer, Florence d'Alché-Buc, Emily Fox, Hugo Larochelle; JMLR 22(164), 2021. [Journal PDF](https://www.jmlr.org/papers/volume22/20-303/20-303.pdf) | §5 prose on checklist implementation, experiment descriptions, metrics, central tendency/variation, error bars, and interpretation limits. | Specify how results were obtained and what error bars mean. Apply to concise evidence records/captions. No causal claim that checklist completion improves grades or model accuracy. |
| R9 | **Underspecification Presents Challenges for Credibility in Modern Machine Learning** — Alexander D'Amour et al.; JMLR 23(226), 2022. [Journal PDF](https://jmlr.org/papers/volume23/20-1335/20-1335.pdf) | §§2.1–2.2; opening §2.4 and stratified evaluation; §4 setup/random-seed strategy; §5 computer-vision setup; §9 opening implications. | Validation-equivalent models may behave differently under stress. Motivate optional relevant slices/stability checks; no guarantee about private-test distribution or superiority of any architecture. |
| R10 | **Troubling Trends in Machine Learning Scholarship** — Zachary C. Lipton, Jacob Steinhardt; arXiv:1807.03341v2, 2018. [Primary archive PDF](https://arxiv.org/pdf/1807.03341) | §§3.1–3.2 and 5.1. | Separate speculation from evidence and isolate sources of empirical gains. Apply to fair baselines, focused ablations and cautious explanations. A methodological position paper, not an experimental proof of a universal workflow. |
| R11 | **MLPerf Inference Benchmark** — Vijay Janapa Reddi et al.; ISCA 2020, arXiv:1911.02549. [Primary archive PDF](https://arxiv.org/pdf/1911.02549) | §III.B quality targets; §III.C single-stream/offline scenarios; §IV opening, selected IV.A system boundaries and IV.B load-generator/warm-up/completion passages. | Performance needs stated workload, quality and timing boundaries. Adapt to a modest `predict_fn` benchmark. Do not call local timings MLPerf-compliant or borrow its specific quality thresholds as assignment rules. |

### Official documentation used separately from research evidence

| Source | Material inspected and implementation use |
|---|---|
| [Keras saving and serialization](https://keras.io/guides/serialization_and_saving/) | Custom-object serialization/registration and save/load comparison examples; independently sufficient Cell 2. |
| [Keras Normalization](https://keras.io/api/layers/preprocessing_layers/numerical/normalization/) | `adapt`, stored mean/variance, axes and supplied-statistics behavior; package learned transforms. |
| [TensorFlow determinism](https://www.tensorflow.org/api_docs/python/tf/config/experimental/enable_op_determinism) | Seed setup, determinism requirements, software/hardware limitations and performance cost; document settings honestly. |
| [TensorFlow `tf.function`](https://www.tensorflow.org/guide/function#controlling_retracing) | Tracing versus graph execution and input-signature/retracing guidance; stabilize benchmarking. |
| [Colab FAQ](https://research.google.com/colaboratory/faq.html) | Resource limits and changing GPU availability; record actual measurement environment. |

Research limits: this was a targeted methodological reading, not an exhaustive systematic review, architecture search, or independent replication of published results. Eleven distinct primary papers were read in substantive selected sections; official documentation and the workshop precursor are not counted toward eleven. No architecture-specific optimizer/regularizer survey, dataset visual audit, empirical performance assessment, or PDF-layout verification was performed. These remain future work tied to the actual implementation and evidence.
