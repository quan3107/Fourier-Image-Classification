# regional_morph_guided model and notebook pairs

Keep each checkpoint beside its matching three-code-cell notebook. The filenames match the load cell. The scores below use the common 4,500-image validation set.

| Seed | Checkpoint | Reduced notebook | Correct | Train → evaluate (s) | Load → evaluate (s) |
|---:|---|---|---:|---:|---:|
| 42 | [Model](seed_42/s1234567_project1_model.keras) | [Notebook](seed_42/s1234567_project1_reduced_notebook.ipynb) | 3,946 | 446.30 | 6.98 |
| 17 | [Model](seed_17/s1234567_project1_model.keras) | [Notebook](seed_17/s1234567_project1_reduced_notebook.ipynb) | 3,945 | 444.64 | 7.09 |
| 29 | [Model](seed_29/s1234567_project1_model.keras) | [Notebook](seed_29/s1234567_project1_reduced_notebook.ipynb) | 3,954 | 449.38 | 6.99 |

Each fresh load ran without the training dataset. Every seed reproduced all 4,500 labels on both paths. [File checksums](sha256.json)
