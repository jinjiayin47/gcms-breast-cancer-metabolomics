# GC-MS Metabolomics of Invasive Ductal Carcinoma of the Breast

An end-to-end Python pipeline that turns raw GC-MS tissue data into candidate metabolic biomarkers. It separates **normal (NT)**, **benign (BT)** and **malignant (MT, invasive ductal carcinoma)** breast tissue.

This is a team project from the M2 Data Science programme at Institut Polytechnique de Paris (Télécom SudParis). We reproduced and extended the tissue analysis of:

> More T.H. *et al.* (2018). *Metabolomic alterations in invasive ductal carcinoma of breast: A comprehensive metabolomic study using tissue and serum samples.* Oncotarget 9(2): 2678–2696.

## Data

- **Source:** public MetaboLights study [MTBLS552](https://www.ebi.ac.uk/metabolights/MTBLS552)
- **Samples:** 72 tissue samples, 24 per group (NT / BT / MT), TMS-derivatised
- **Format used here:** one CSV per sample, with retention time (rows, about 8,900 scans) × m/z 50–550 (501 columns)
- **Spectral library:** [MassBank of North America (MoNA)](https://mona.fiehnlab.ucdavis.edu/) GC-MS spectra export (`.msp`)

The raw data (about 5 GB) is **not** stored in this repository. See [`data/README.md`](data/README.md) for where to put the files.

## Pipeline

```
raw GC-MS (72 × RT × m/z)
  │  01  Savitzky-Golay smoothing + SNIP baseline correction
  │  02  Peak detection on the TIC (scipy find_peaks), area integration, apex spectra
  │  03  Retention-time alignment across samples (10 s window, feature kept if in ≥ 20 % of samples)
  │  04  Half-minimum imputation of missing values
  │  05  Sum normalisation + cube-root transformation  →  72 × 262 feature matrix
  │  06  PLS-DA + permutation test, ANOVA / t-tests with FDR, VIP, fold change, AUC, HCA
  │  07  Putative metabolite identification (matchms cosine similarity vs. MoNA)
  ▼
candidate biomarkers
```

| Step | Notebook | Main output |
|---|---|---|
| 1 | [`01_denoise_baseline.ipynb`](notebooks/01_denoise_baseline.ipynb) | cleaned RT × m/z matrices |
| 2 | [`02_peak_detection.ipynb`](notebooks/02_peak_detection.ipynb) | peak list per sample, `all_apex_spectra.pkl` |
| 3 | [`03_peak_alignment.ipynb`](notebooks/03_peak_alignment.ipynb) | aligned feature matrix (48 % missing) |
| 4 | [`04_missing_value_imputation.ipynb`](notebooks/04_missing_value_imputation.ipynb) | complete matrix |
| 5 | [`05_normalisation_cube_root.ipynb`](notebooks/05_normalisation_cube_root.ipynb) | final 72 × 262 matrix, PCA check |
| 6 | [`06_statistical_analysis.ipynb`](notebooks/06_statistical_analysis.ipynb) | significant and progressive features, figures |
| 7 | [`07_metabolite_identification.ipynb`](notebooks/07_metabolite_identification.ipynb) | putative metabolite table |

## Main results

- **Group separation:** PLS-DA separates the three groups clearly (R² ≈ 0.77, cross-validated Q² ≈ 0.71). Over 200 label permutations, Q² never rose above about 0.05, so the separation is not an overfitting artefact.
- **Significant features:** 143 of 262 features pass the paper's criteria (VIP ≥ 1.2, p < 0.05, FDR < 0.05, |FC| ≥ 1.4) for MT vs NT or MT vs BT. That is 108 features for MT vs NT and 89 for MT vs BT.
- **Progressive trend:** 104 significant features change monotonically NT → BT → MT. 102 of them decrease and 2 increase.
- **Identification:** 139 significant features have a putative MoNA match after cleaning. 64 of these have a cosine score ≥ 0.8.

| PLS-DA score plot | Permutation test |
|---|---|
| ![PLS-DA](figures/06_plsda_score_plot.png) | ![Permutation test](figures/06_permutation_test.png) |

| Volcano plot (MT vs NT) | HCA heatmap |
|---|---|
| ![Volcano](figures/06_volcano_plot.png) | ![HCA](figures/06_hca_heatmap.png) |

![Top features: box plots and ROC curves](figures/06_boxplot_roc_top4.png)

Result tables are in [`results/`](results/).

### Limitations

- Identifications are **putative**: they rest on spectral similarity only, with no confirmation against standards or retention index. Many matches need manual checking, and some library hits are not plausible endogenous metabolites.
- AUC values are computed on the same 72 samples used for feature selection, so they are optimistic. A held-out set would be needed to estimate real diagnostic performance.
- We used standard PLS-DA rather than the paper's OPLS-DA.

## How to run

```bash
pip install -r requirements.txt
cd notebooks
jupyter notebook
```

Put the data as described in [`data/README.md`](data/README.md), then run the notebooks in order (01 → 07). All paths are relative to `notebooks/`. Intermediate files are written to `output/`, which git ignores.

## Team

DOAN Duc Khiem, Haiman HU, Zhaofeng WANG, **Jinjia YIN**, Sevil KHOJASTEH

**My contribution (Jinjia YIN):** I worked across the whole project: preprocessing of the raw GC-MS signals (Steps 1–5), the statistical modelling (Step 6), and the interpretation of the results.
