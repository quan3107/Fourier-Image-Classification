# Adaptive Two-Path Fourier Image Classification

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776ab.svg)](https://www.python.org/)
[![Keras 3](https://img.shields.io/badge/Keras%203-TensorFlow-d00000.svg)](https://keras.io/)
[![Parameters](https://img.shields.io/badge/Trainable%20Params-169.8K-0d9488.svg)](#architecture)
[![Holdout Accuracy](https://img.shields.io/badge/Locked%20Holdout-87.76%25%20%2896.55%25%20Clean%29-0d9488.svg)](#benchmark-results)

A compact, self-contained Keras/TensorFlow deep learning system (**`consensus128`**) for 9-class classification of noisy `32×32` frequency-domain images (`30,000` samples, including ~10% unrecoverable corrupted streaks). Pairing an always-on polar spectral backbone with selective phase-based reconstruction on uncertain inputs, `consensus128` outperforms a larger 319K-parameter CNN by **+1.77 pp** overall (**+2.41 pp** on clean images) with **46.8% fewer parameters** and **1.48 ms** single-image GPU latency.

[Benchmark Results](#benchmark-results) · [Architecture](#architecture) · [Calibration & Reliability](#calibration--reliability) · [Quick Start](#quick-start) · [Repository Structure](#repository-structure)

---

## Benchmark Results

Evaluated on a locked `4,500`-image holdout (`4,052` ordinary + `448` high-streak corrupted images) across three random seeds (`42`, `17`, `29`) on matched NVIDIA L4 hardware, with leakage-free grouped splits:

| Model | Trainable Params | Overall Acc | Clean (Ordinary) Acc | Calibrated NLL | L4 Latency (`N=1` / `N=1024`) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `M0_baseline` (Cartesian CNN) | 79.3K | 83.09% | 91.29% | 1.0048 *(raw)* | — |
| `Prune48 + LDA` | 192.6K | 85.98% | 94.31% | 0.6774 *(raw)* | — |
| `W48 Stage 7g` (Tapered Cartesian CNN) | 319.0K | 85.99% | 94.14% | 0.5266 *(raw)* | 2.21 ms / 24.81 ms |
| `W32 polar_power` | 165.7K | 86.38% | 94.94% | 0.3727 *(raw)* | — |
| `Cropped Hartley Student` | 168.6K | 86.94% | 95.58% | 0.3535 *(raw)* | 1.77 ms / 24.83 ms |
| **`consensus128` (Final Submission)** | **169.8K** | **87.76%** | **96.55%** | **0.3122** | **1.48 ms / 22.31 ms** |

### Key Gains of `consensus128`

- **Statistically significant accuracy lift:** `+1.770 pp` overall (`+2.410 pp` ordinary, `p <= 1.5e-14`) over `W48 Stage 7g`, and `+0.822 pp` overall (`+1.160 pp` ordinary, `p <= 1.3e-5`) over `Cropped Hartley` (10,000 grouped bootstrap resamples & exact two-sided McNemar test).
- **60.4% fewer 180° ambiguity swaps:** Reduced pooled `f <-> k` rotation confusions from `222` (`W48`) and `169` (`Cropped Hartley`) down to `88`.
- **Faster despite adaptive second-pass routing:** Beats both `W48` and `Cropped Hartley` in same-session interleaved L4 throughput (`1.485 ms` single-sample, `22.310 ms` per 1,024-image batch).
- **Exact reload reproducibility:** `0 / 30,000` batched and `0 / 256` singleton prediction mismatches after reloading the saved `.keras` artifact (`max abs diff = 2.12e-6`).

---

## Architecture

`consensus128` (`169,846` trainable / `171,830` total parameters, `1.23 MiB` saved model) uses an **adaptive two-path design** with all preprocessing and calibration baked directly into custom Keras layers:

![consensus128 Layer-by-Layer Architecture](artifacts/final_freeze/figures/fig_consensus128_arch.png)

- **Path A — Always-On Fast Spectral Reader (`78,669` trainable params):** Converts each `32×32` spectrum into periodic-polar views with a `±10` halo and raw `11×11` DC bypass. Clear inputs and unrecoverable high-streak corruptions exit immediately via the `UniformStreak` guard (`0` params) and `CorruptionGate` (`593` params).
- **Path B — Selective Phase Reconstruction & Consensus (`90,584` trainable params):** Triggered only for uncertain ordinary samples (`64`-step HIO/ER) or `f/k`-ambiguous cases (`128`-step HIO/ER). `BeamRecovery` (`26,461` params) reconstructs spatial structure, a `Twin 0°/180° Bottleneck ResNet` (`60,798` params) scores both orientations symmetrically, `Consensus Fusion` blends spectral and spatial evidence, and `ScannerExpert` (`3,325` params) resolves `180°` pose and `f/k` odds.

An interactive browser version of the architecture diagram is included in [`consensus128-architecture.html`](consensus128-architecture.html).

---

## Calibration & Reliability

Model selection used strictly **4-fold grouped cross-validation** (`96.91%` ordinary out-of-fold accuracy, `0.3040` calibrated NLL, `0.00166` empirical ECE) to prevent near-duplicate source leakage across splits. On the locked holdout refit, `consensus128` achieves `0.0077` mean empirical ECE (`0.00625` pooled) while outputting exact `1/9` uniform probabilities (`0.111`) on unrecoverable corrupted streaks (`2,970 / 2,970` verified on the full 30,000-image dataset).

![Calibration and Reliability Across OOF, Validation, and Locked Holdout](artifacts/final_freeze/figures/fig_consensus128_calibration.png)

---

## Quick Start

### Prerequisites

- **Python 3.10+** (GPU recommended for training from scratch; CPU or GPU for evaluation)
- Core dependencies:

```bash
pip install tensorflow keras numpy scipy scikit-learn threadpoolctl jupyter
```

> **Dataset note:** Raw `.npz` files (`student_dataset.npz` and `instructor_dataset.npz`, shape `(N, 32, 32)`, `float32` in `[0, 1]`, string labels in `{a, b, c, d, e, f, g, h, k}`) are excluded via `.gitignore` and must be placed in the repository root before running evaluation or retraining.

### Running the Submission Notebook

[`s4193655_project1_reduced_notebook.ipynb`](s4193655_project1_reduced_notebook.ipynb) contains exactly three independent code cells supporting two fresh-kernel paths:

1. **Evaluate the pretrained `.keras` model (recommended — no training data required):**
   - Place `instructor_dataset.npz` in the repo root alongside [`s4193655_project1_model.keras`](s4193655_project1_model.keras).
   - Start a fresh kernel and run **Cell 2 (Load the Saved Model)** → **Cell 3 (Predict and Evaluate)**.
2. **Reproduce training from scratch:**
   - Place `student_dataset.npz` and `instructor_dataset.npz` in the repo root.
   - Start a fresh kernel and run **Cell 1 (Define and Train)** → **Cell 3 (Predict and Evaluate)**.

Both paths expose the same deterministic inference contract:

```python
predictions = predict_fn(X32x32)  # input: (N, 32, 32) float32 in [0, 1] -> output: (N,) Unicode labels
```

---

## Repository Structure

```text
.
├── s4193655_project1_model.keras              # Final self-contained trained consensus128 model (1.23 MiB)
├── s4193655_project1_reduced_notebook.ipynb   # Clean 3-cell submission notebook (train / load / evaluate)
├── s4193655_project1_report.pdf               # Full 30-page technical report (53 IEEE references)
├── project1_explorations.ipynb                # Full experimental notebook across all research stages
├── project_log.md                             # Chronological decision log, ablations, and verified metrics
├── project1_instructions.md                   # Problem specification and evaluation contract
├── consensus128-architecture.html             # Interactive architecture diagram
├── fourier-classification-journey.html        # Interactive research progression visual
└── artifacts/
    ├── data_audit/                            # Leakage, duplicate, and corruption forensics
    ├── training_eda/                          # Exploratory spectral and class distribution plots
    ├── experiments/                           # Stage-by-stage experiment logs, JSONs, and curves
    └── final_freeze/figures/                  # Publication-ready architecture, Pareto, latency & ECE plots
```

---

## Report & Visual Explainers

- **Technical Report:** [`s4193655_project1_report.pdf`](s4193655_project1_report.pdf) — full methodology, grouped-split firewall, ablation studies, error budget waterfall, and statistical tests.
- **Interactive Diagrams:** Open [`consensus128-architecture.html`](consensus128-architecture.html) or [`fourier-classification-journey.html`](fourier-classification-journey.html) locally in any browser for interactive walkthroughs of the model and research trajectory.
- **Experiment Audit Trail:** [`project_log.md`](project_log.md) documents every architectural hypothesis, paired statistical test, and stopping rule leading to `consensus128`.
