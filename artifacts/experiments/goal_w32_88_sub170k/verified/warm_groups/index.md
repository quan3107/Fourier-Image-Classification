# warm_groups model and notebook pairs

Keep each checkpoint beside its matching three-code-cell notebook. The filenames match the load cell. The scores below use the common 4,500-image validation set.

| Seed | Checkpoint | Reduced notebook | Correct | Train → evaluate (s) | Load → evaluate (s) |
|---:|---|---|---:|---:|---:|
| 42 | [Model](seed_42/s1234567_project1_model.keras) | [Notebook](seed_42/s1234567_project1_reduced_notebook.ipynb) | 3,958 | 399.86 | 6.79 |
| 17 | [Model](seed_17/s1234567_project1_model.keras) | [Notebook](seed_17/s1234567_project1_reduced_notebook.ipynb) | 3,940 | 394.77 | 6.78 |
| 29 | [Model](seed_29/s1234567_project1_model.keras) | [Notebook](seed_29/s1234567_project1_reduced_notebook.ipynb) | 3,939 | 403.68 | 6.88 |

Each fresh load ran without the training dataset. Every seed reproduced all 4,500 labels on both paths. [File checksums](sha256.json)
