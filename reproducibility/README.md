# Reproducing PQID Figure 4 and Table 14

This notebook accompanies *A License-Filtered and Process-Audited Instruction Dataset for Quantum Programming*. The [PQID data deposit](https://doi.org/10.5281/zenodo.23955640) contains the released training, validation and test partitions.

From this directory, install the dependencies and open the notebook. The study used Python 3.13.5. Select the kernel for the environment where the dependencies were installed and choose **Run All Cells**.

```sh
python -m pip install -r requirements.txt
python -m jupyterlab PQID_Figure4_Table14.ipynb
```

## Figure 4

The notebook writes `output/figure4.svg` at manuscript placement size, plus the original scientific plot in `output/figure4_source.svg`. The source layout used Arial and the publication lettering uses Calibri. Font substitution on other systems can change label spacing. Panel a plots ten k-means assignments for 91,719 seed families. Panel b plots HDBSCAN assignments at the same coordinates, including 58,911 unassigned families. Panel c uses six recorded repository-held-out review curves. Panel d uses the held-out 1,399-case confusion matrix. The notebook redraws the results from saved fitted outputs. Supplementary Notes T–X describe fitting and validation.

## Table 14

The notebook writes `output/table14.csv` with eight selections for the primary and declared-permissive profiles. The compressed lookup expands to the exact journal file *Supplementary Data 1*. It contains 71,479 public source lineages. The selection rules identify the eight checks, the contrastive domains and the reference counts used for verification. Supplementary Note L describes the matching criteria.

## Inputs

| File in `data/` | Contents |
| --- | --- |
| `figure4_clusters.npz` | Two topic PCA coordinates per family, with k-means and HDBSCAN labels in the same row order |
| `figure4_summary.json` | Projected variance, stable topic group IDs, review curves and confusion counts |
| `readiness.csv.gz` | Supplementary Data 1, compressed without changing the underlying CSV |
| `readiness_rules.json` | Check order, matching domains, selection definitions and validation totals |

`checksums.json` records the SHA-256 digests checked at notebook startup. The replay requires no network once the files and dependencies are present.
