# MedMirror

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24682558.svg)](https://doi.org/10.5281/zenodo.24682558)

Code for the paper **"Data quality problems in a medical image classification benchmark and their effect on
accuracy"** by Md Abdullah Turag Sarkar, Abdullah An Nafi and Shahriar Fahim.

We examined all 18 MedMNIST datasets for data quality problems, measured how selected problems relate to the
accuracy of trained models, and built MedMNIST-Clean, a version of the 2D datasets with selected images removed.

## Notebooks

| Notebook | What it does | Hardware | Time |
|---|---|---|---|
| `1_data_checks.ipynb` | Data checks E1-E8, and a repeat of the copy checks at 128 x 128 (E9) | CPU | about 1 hour |
| `2_training_effects.ipynb` | Training experiments T1-T4 (ResNet-18, five seeds) | one T4 GPU | about 4 hours |
| `3_medmnist_clean.ipynb` | MedMNIST-Clean: cleaning, check, ResNet-18 and ResNet-50 benchmark | one T4 GPU | about 8-10 hours |

Each notebook is self-contained: it downloads the official MedMNIST files, checks them by MD5, runs the
analysis and saves its figures and tables. Every notebook has a `QUICK` setting for a short test run.

| Paper | Notebook | Output |
|---|---|---|
| Files changed between releases 2.1 and 3.0 | 1 | `E1_*` |
| Identical images | 1 | `E2_*` |
| Near-identical images | 1 | `E3_*` |
| Constant prediction | 1 | `E4_*` |
| Left and right organs | 1 | `E5_*` |
| Class distributions | 1 | `E6_*` |
| Split differences | 1 | `E7_*` |
| Blank images | 1 | `E8_*` |
| Checks at 128 x 128 | 1 | `E9_*` |
| Leakage, flips, validation-test gap, changed test set | 2 | `T1_*`, `T2_*`, `T3_*` |
| MedMNIST-Clean and benchmark | 3 | `removed_images.csv`, `clean_*`, `benchmark_*` |

## How to run

**On Kaggle.** Import a notebook, set Internet **On**, and choose the accelerator (CPU for notebook 1, GPU T4
for notebooks 2 and 3). Then use *Save Version → Save & Run All*. Notebooks 2 and 3 stop before Kaggle's
12-hour limit; add the output of the stopped run as input and run again to continue.

**On your own computer.**

```bash
pip install -r requirements.txt
jupyter notebook notebooks/
```

## Data

All data are the public MedMNIST files on Zenodo: release 2.1 (doi:10.5281/zenodo.6496656), the release behind
the published MedMNIST v2 results, and the current release 3.0 (doi:10.5281/zenodo.10519652). This repository
contains no images. The lists of affected images give the split and the position of each image in the official
files (zero-based), and notebook 3 rebuilds MedMNIST-Clean from the official files.

## Citation

Paper: citation will be added after publication. Code and results:

```
Sarkar, M. A. T. (2026). turagsarkar/MedMirror: MedMirror v1.0. Zenodo.
https://doi.org/10.5281/zenodo.24682558
```

## License

Code: MIT License. The MedMNIST data keep their own licenses; see https://medmnist.com.
