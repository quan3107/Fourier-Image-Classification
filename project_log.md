# COSC3007 Project 1 Decision and Experiment Log

Use this log to capture what we tried, what the evidence showed, and why we made each decision. Link to the notebook cell, output, or figure that supports an entry so it can be traced when writing the report. [Report requirements](project1_instructions.md#4-report-requirements) · [Rubric](rubrics.md)

## 2026-11-12 · Assignment and dataset review

### Decisions

- **Aim for HD across all three rubric criteria.** Track validation accuracy, trainable parameter count, and inference time when comparing models. Record the reasoning and evidence behind the final choice in the experimental notebook. [Rubric](rubrics.md)
- **Load `student_dataset.npz` directly in the notebook.** The archive contains `images.npy` and `labels.npy`, exposed as `images` and `labels` through `np.load`. `images[i]` is the 32×32 image paired with `labels[i]`. This follows the submission notebook’s expected input file. [Dataset](student_dataset.npz) · [Submission guidelines](project1_instructions.md#3-submission-guidelines)

### Verified observations

- Inspected the NumPy array headers and values in the archive. `images` has shape `(30000, 32, 32)` and dtype `float32`. The observed pixel range is `[0.0, 1.0]`. Each image has one grayscale channel.
- `labels` has shape `(30000,)` and contains nine one-character class labels. Counts are `a` 3,334, `b` 3,366, `c` 3,446, `d` 3,309, `e` 3,066, `f` 3,331, `g` 3,492, `h` 3,293, and `k` 3,363. [Dataset](student_dataset.npz)

### Open questions

- **Data quality.** What do representative images from each class look like? Are there duplicates, irrelevant images, or suspected mislabels? The specification flags possible label noise. The checks above cover array structure and counts. [Project specification](project1_instructions.md#1-overview)
- **Validation.** What split and seed will support fair comparisons? Check whether duplicate images affect how the split should be constructed. Reserve the instructor dataset for evaluation under the assignment protocol. [Project specification](project1_instructions.md#2-files-you-will-receive)
- **Baseline.** Which initial model will serve as the comparison point, and how will we measure its inference time? Architecture, preprocessing, and model selection are pending. [Rubric](rubrics.md)

## Template for future entries

Copy the relevant fields for each exploration or experiment. Include failed or inconclusive trials when they inform a decision.

```markdown
### YYYY-MM-DD · Short title

- Question or hypothesis
- Setup and comparison, including what changed and what stayed fixed
- Reproduction details, including notebook or command, split, seed, and relevant config
- Observations or metrics, including validation accuracy, trainable parameters, and inference time where relevant
- Evidence links, such as a learning curve, confusion matrix, sample images, or run output
- Interpretation, limitations, and decision or follow-up
- Report section and sources to cite, including any tool use to disclose
```

For timing results, record the hardware, software, batch size, warm-up, repetitions, and what the timing includes. Keep local validation results identifiable by their split. [Report requirements](project1_instructions.md#4-report-requirements)
