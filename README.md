# Neural Spike-Rate Decoding (Baseline Study)

A compact, reproducible portfolio project demonstrating binary decoding of simulated neural population spike counts, paired with sanity checks (majority baseline + label permutation) and condition-wise firing-rate visualization.

## Overview
- **Goal:** Distinguish two experimental conditions from trial-level spike counts across 20 simulated neurons using a linear decoder.
- **Data:** Synthetic Poisson spike counts (`100` trials per class, `20` neurons). In Class 1, the first `10` neurons (`0–9`) have a planted `1.45×` firing-rate increase relative to baseline; neurons `10–19` remain unchanged.
- **Model:** L2-regularized Logistic Regression evaluated with 5-fold `StratifiedKFold` cross-validation.
- **Validation checks:** Compared against a majority-class `DummyClassifier` and a label-shuffled null test (verifying accuracy collapses toward ~`0.50`).

## Results Summary

| Model / Check | 5-Fold CV Accuracy |
| :--- | :--- |
| Dummy (majority class) | `0.500 +/- 0.000` |
| Label-shuffled Logistic Regression | `0.530 +/- 0.029` |
| Logistic Regression (spike counts) | `0.965 +/- 0.020` |

- **Neuron 0 mean count difference (Class 1 − Class 0):** `+5.24` spikes/trial
- **Key takeaway:** Under 5-fold stratified CV, logistic regression reaches `0.965 +/- 0.020` versus `0.500` for the majority baseline and `0.530 +/- 0.029` under label shuffling. That gap reflects the planted `1.45×` rate shift across neurons `0–9`, not real-world decoding difficulty.

## Quickstart
```bash
git clone [https://github.com/ajay-s-ram/neural-spike-rate-decoding.git](https://github.com/ajay-s-ram/neural-spike-rate-decoding.git)
cd neural-spike-rate-decoding
pip install -r requirements.txt
jupyter notebook 01_spike_rate_and_decoder.ipynb
