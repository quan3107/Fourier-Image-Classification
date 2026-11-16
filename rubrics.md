# COSC3007 Project 1 Rubric

**Goal: aim for High Distinction (HD) across all three criteria.** Canvas awards 100 points for this project, which contributes 30% of the course grade. Model Performance accounts for 50 points, Model Efficiency and Design for 30, and Scientific Reasoning and Communication for 20. [Canvas rubric](https://rmit.instructure.com/courses/178478/assignments/1296739) · [Project specification](project1_instructions.md)

For the first two criteria, Canvas requires a top-20% rank among valid submissions for HD eligibility and a top-40% rank for DI eligibility. The quality of the work also determines the mark. CR, PA, and NN have no fixed ranking quota. The project specification calls for classification accuracy on the instructor dataset. The efficiency rubric primarily uses trainable parameter count and inference time. Local experiments provide evidence about expected performance and efficiency. The instructor’s dataset and the other valid submissions determine the actual ranking. [Canvas rubric](https://rmit.instructure.com/courses/178478/assignments/1296739) · [Project specification, sections 2–3](project1_instructions.md#2-files-you-will-receive)

## Model Performance · 50 points

- **HD (>40 to 50).** Top-20% eligibility. Outstanding predictive performance, reliable and reproducible evaluation, effective optimization, strong generalization, and consistent performance under the specified evaluation conditions.
- **DI (>35 to 40).** Top-40% eligibility. Strong predictions and good generalization, supported by reliable evaluation, appropriate model selection, and tuning. Some limitations or opportunities for improvement remain.
- **CR (>30 to 35).** Satisfactory performance against relevant baselines and project objectives. Training and evaluation produce reasonable, verifiable results, with limitations in optimization, prediction quality, or generalization.
- **PA (>25 to 30).** A functioning model with measurable performance that only marginally meets expectations. Limited optimization and weaknesses in accuracy, consistency, or generalization.
- **NN (>0 to 25).** Inadequate or unverifiable results. Training failure, invalid predictions, poor performance, or evaluation flaws undermine confidence in the reported result.

### Evidence to aim for HD

- Document the training and validation split, random seeds, class distribution, and leakage controls. Fit any learned preprocessing using training data only. Use consistent validation data and metrics when comparing candidates.
- Compare a baseline and the strongest candidates using validation accuracy and learning curves. Explain how each meaningful change affected the result. Where practical, repeat the most consequential comparison across seeds to assess consistency.
- Inspect misclassifications and suspect labels. A confusion matrix, per-class results, and representative images can show where the model generalizes well and where it struggles. Document any data-cleaning decisions and their effect on the comparison.
- Check that the saved model’s predictions use the correct label mapping. Verify that reloading it preserves its predictions on a fixed sample and that the final training recipe produces comparable performance. Label validation results and any execution-only smoke tests clearly. [Project specification, sections 2–4](project1_instructions.md#2-files-you-will-receive)

## Model Efficiency and Design · 30 points

- **HD (>24 to 30).** Top-20% efficiency eligibility. Outstanding computational efficiency with competitive accuracy. The architecture is innovative or exceptionally well optimized, with justified component choices and systematic evidence of refinement and trade-offs.
- **DI (>21 to 24).** Top-40% efficiency eligibility. Strong efficiency and good predictive performance, with a well-structured architecture, clear design justification, and meaningful optimization. Minor weaknesses may remain.
- **CR (>18 to 21).** Reasonable parameter count and inference time for the task and baselines. The architecture is functional and uses established components correctly, with limited justification, experimentation, or optimization.
- **PA (>15 to 18).** Basic architectural functionality and efficiency. The model may be needlessly complex, expensive, or poorly matched to the task, with little evidence of experimentation or trade-off analysis.
- **NN (>0 to 15).** Inadequate or unverifiable efficiency or design. The architecture may be incomplete or unsuitable, or the parameter counts and timing may be invalid or unverifiable.

### Evidence to aim for HD

- Justify the architecture in relation to single-channel 32×32 images. Use focused comparisons to show the effect of decisions such as network width, convolution type, downsampling, or the classifier head.
- Compare validation accuracy, **trainable parameter count**, and inference time for the baseline and serious candidates. Explain what the final design gains and what it gives up on those measurements.
- Use the same benchmark procedure across candidates. Record hardware, software, input shape, batch size, warm-up, timed repetitions, and timing boundaries. State whether reported times include preprocessing and label decoding, and use consistent units.
- Report the final model’s measurements for the configuration documented in the report and packaged in the submitted `.keras` file. [Project specification, sections 3–4](project1_instructions.md#3-submission-guidelines)

## Scientific Reasoning and Communication · 20 points

- **HD (>16 to 20).** Exceptionally organized notebook with clear explanations and readable, appropriately commented code. Meaningful comparisons convincingly justify design and experimental choices. Results are critically analyzed, limitations are discussed, and reproducible documentation, figures, and tables are professionally presented.
- **DI (>14 to 16).** Well-organized notebook with clear explanations and code. Evidence supports major choices, results are interpreted soundly, and the documentation supports reproduction with minor weaknesses.
- **CR (>12 to 14).** Understandable notebook and adequately explained choices. Comparisons may be limited and the analysis is basic. The essential workflow can be reproduced.
- **PA (>10 to 12).** Basic organization with incomplete explanations, limited evidence, minimal interpretation, and weak conclusions. Reproduction requires substantial additional work.
- **NN (>0 to 10).** Incomplete or difficult-to-follow notebook, unsupported choices, missing or unreliable results, or documentation that prevents understanding or reproduction.

### Evidence to aim for HD

- Use the full experimental notebook to connect each research question to a comparison, result, and decision. Cover the objective, data inspection, split and preprocessing, architecture, training methodology, experiments, evaluation, reflection, and sources. Export that notebook as the report.
- Explain how the loss, optimizer, activations, and regularization suit the task. Use an ablation, alternative approach, or hyperparameter comparison where it helps justify a choice. Discuss failed or inconclusive trials when they influenced the final design.
- Present readable learning curves, comparison tables, and representative errors. Label axes and units, explain what each figure shows, and discuss limitations grounded in the results. Verify the exported PDF is legible and fits within 30 A4 pages.
- Record seeds, Python and package versions, hardware, and execution details. Cite external code, pretrained weights, and other sources. Include the prescribed academic honesty statement at the start of the report and reduced notebook, and disclose AI use as required by the course. [Project specification, sections 4–6](project1_instructions.md#4-report-requirements)

## Submission verification

- Match the final configuration across the saved model, reduced notebook, and report. Use Keras with the TensorFlow backend and follow the specification’s data and dependency rules.
- Verify the three-code-cell notebook from separate fresh kernels using **Cell 2 → 3** and **Cell 1 → 3**. Cell 2 must load independently of the training data. Cell 3 must evaluate the instructor-format dataset without fitting or tuning, and both paths must use the same `predict_fn` interface and class mapping.
- Treat a renamed copy of the student dataset as an execution check only. Report independent validation results from the documented split.
- Check the three required filenames and upload only the `.keras` model, reduced `.ipynb`, and report `.pdf`. [Project specification, sections 3, 5, and 8](project1_instructions.md#8-final-submission-checklist)
