# Reproduction of the SPA Model-Selection Experiment

Jainithin — July 2026. Reproduction of experiments from Sun & Braatz, *Smart process analytics for predictive modeling*, Comput. Chem. Eng. 144 (2021) 107134, using this repository (SPA v1.5.0) unmodified except for one dependency tweak (see below).

**Codebase note:** the paper's original code is [vickysun5/SmartProcessAnalytics](https://github.com/vickysun5/SmartProcessAnalytics); this repository is the Braatz-group fork maintained by Pedro Seber since 2022. The experiment here follows the paper's design but uses the fork's LCEN algorithm (the successor to the paper's ALVEN) via `Examples/SPA_paper_comparison.py`, which exists only in this fork. In other words: the published experiment, rerun on the group's current codebase.

## 1. Noise-vs-error comparison (main experiment)

Reruns the paper's model-selection experiment via the authors' script:

```
cd Examples
python SPA_paper_comparison.py -n 2
```

Setup (all from the script, unchanged): true function y = x + 0.5x² + 0.1x³ + 0.05x⁴; 30 training / 1,000 test points; Gaussian noise variance swept 0→250 in steps of 10; four strategies (degree fixed at 4, fixed at 2, CV over 1–10, CV over {2,4}), all fit with LCEN + 3-fold CV; median normalized test MSE across repeats.

**Note:** this run used 2 outer repeats (pipeline verification); the paper used 3,000. Curves are correspondingly jagged but qualitatively match the published figure — free CV spikes where noise misleads degree selection (e.g., σ² = 10), while restricting the candidate set tracks the lower envelope.

Outputs: `figures/` (median MSE plot, zoomed version, interquartile plot, degree-selection heatmap).

## 2. End-to-end SPA runs on paper case studies

Combined-cycle power plant (CCPP) data, 80/20 split (`data_splits/`):

```
import SPA
SPA.main_SPA('CCPP_train.csv', test_data='CCPP_test.csv', cv_method='KFold', model_name=['RF'])   # and ['SVM']
```

| Model | Test RMSE | Notes |
|---|---|---|
| RF | 3.45 | consistent with paper's nonlinear-ML-beats-PLS result |
| SVM | 3.89 | |

Also ran LCEN on the Concrete dataset and OLS on Kepler's third-law data as sanity checks. Full hyperparameters and predictions for every run are in `results/` (JSON; same content as SPA's pickle outputs but human-readable). Console logs in `logs/`.

## Environment

Python 3.13, macOS. Dependencies per `setup.py`, with one change: `ace-cream` commented out (build issues; not needed for these runs).

## Contents

- `figures/` — plots from the comparison run
- `results/` — SPA output JSONs (model, hyperparameters, train/val/test MSE, predictions)
- `logs/` — console logs for the CCPP RF/SVM runs
- `data_splits/` — train/test splits used for CCPP and Concrete
