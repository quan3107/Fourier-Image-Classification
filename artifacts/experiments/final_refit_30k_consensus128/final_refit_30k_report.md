# Full-dataset consensus128 refit

The submitted Seed 42 classifier has 169,846 trainable parameters. Its training pipeline used all 30,000 images. Source recovery verified 26,878 of 27,030 ordinary reconstructions by re-encoding their pixels. The uniform teacher and corruption gate also used the 2,970 high-streak rows.

The original refit took 887.28 seconds on an NVIDIA RTX PRO 6000 Blackwell Server Edition with 97,887 MiB of GPU memory. The ten training stages took 785.72 seconds. The rewrite uses the same training stages in one Python process. Models and arrays pass directly between stages. Network weights and training use float32 with TensorFloat-32 disabled. The Fourier integer-certification calculation retains the reference implementation’s float64 check for shortlisted candidates.

## Execution-only verification of the rewritten notebook

Two fresh Jupyter kernels on `p1-fast-final` each evaluated a copy of `student_dataset.npz` named `instructor_dataset.npz`. All accuracy figures below measure execution on training data. Each clean directory contained the notebook, the renamed evaluation copy, and the one additional input required by that route.

| Execution path | Additional input | First cell (s) | Cell 3 (s) | Correct / 30,000 | Accuracy |
| --- | --- | ---: | ---: | ---: | ---: |
| Cell 2 → 3 | Submitted .keras model | 3.76 | 19.86 | 26,810 | 89.3667% |
| Cell 1 → 3 | Student dataset | 851.83 | 15.45 | 26,815 | 89.3833% |

Cell 2 loaded the existing archive with `compile=False, safe_mode=True`. The student file was absent. Its batch predictions matched the archive’s original embedded implementation on all 30,000 rows. All 256 singleton predictions matched as well, including 128 ordinary and 128 high-streak rows. Every output entry for all 2,970 high-streak rows equalled `np.float32(1/9)` exactly. Across all rows, the maximum absolute difference between the two probability arrays was 2.1159649e-06.

Cell 1 trained from scratch with the model file absent and recovered the same 26,878 verified sources. Its execution-only accuracy differed from the saved-model path by +0.0167 percentage points. Both routes produced 169,846 float32 trainable parameters and one NumPy `<U1` prediction per image, with class order `a, b, c, d, e, f, g, h, k`.

The three code cells contain 2,267, 570 and 12 physical lines. Cell 2 contains 450 lines after excluding blanks, comments and docstrings. Its definitions implement the seven registered layers present in the archive and their required helpers. Training retains seven small sign anchors for the asymmetric classes and fits the orientation axes from verified training sources. Cell 3 and the academic honesty statement match the previous submission copy verbatim.

## Stage timings

| Stage | Submitted model (s) | Fresh Cell 1 (s) |
| --- | ---: | ---: |
| `source_recovery` | 100.50 | 87.5 |
| `elastic_source` | 52.06 | 50.3 |
| `stroke_teacher` | 101.31 | 101.6 |
| `pnp8` | 64.79 | 63.9 |
| `source_stage` | 248.71 | 247.5 |
| `periodic_polar` | 167.67 | 167.3 |
| `prototype_warm` | 22.76 | 21.2 |
| `measured_support` | 10.46 | 9.4 |
| `ink_evidence` | 3.38 | 2.0 |
| `uniform_teacher` | 75.88 | 74.5 |
| `sensor_student` | 38.69 | 15.4 |
| `consensus_packaging` | 1.03 | Included in the final stage |

Stage timers in the rewritten training cell measure the work after each seed and session reset. The full Cell 1 wall clock also includes imports, model setup and interstage cleanup.

## Environment and integrity

Both kernels used Python 3.13.16, TensorFlow 2.21.0, Keras 3.15.1, NumPy 2.4.6, SciPy 1.16.3, scikit-learn 1.6.1 and threadpoolctl 3.8.0.

After the cells and assertions completed, Colab logged an ignored output-stream cleanup exception while each kernel exited. Both receipts were written. At 23:20 ICT the allocated session reported `IDLE`, 0% GPU utilization, 0 MiB in use and zero GPU compute processes.

- Submitted model SHA-256 `f08a9767adeec1788db3f39a992ec28cc6f4f7736ad5ea42094b60e12ed35447`
- Rewritten notebook SHA-256 `71d81760aab133f450ac369e7778e1433283d001ded943272b2f8b32b81e8591`
- Embedded `assets/inference.py` SHA-256 `eba3438506f360309f1bd5ab6cedc3a26d8a18d278aa5b9ba3c96890a12d2104`
- Supplied dataset SHA-256 `e4770a89a3208a697ba6ac392b998d409b586e688a1dda833ee8d56f1df45ded`
- Original source bundle SHA-256 `3435a3f30550e3ce21e0e8223a63b17f95e4f20d0d728ea247c32f49f0f6a5f3`
- Locked finalist SHA-256 `c4f383307ac2186d817c31f2f444aeab4d0fc2301f69a956bf26121698fabc47`
