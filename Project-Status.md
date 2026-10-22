# Project Status

Last updated: 2026-10-22.

**Status key:** Not Started · In Progress · Review (PR open, awaiting merge) · Completed · Blocked

## Research Questions

| # | Question | Status | Notes |
|---|---|---|---|
| RQ1 | How effectively can Isolation Forest and LOF identify fraud in IEEE-CIS without using labels during training? | In Progress | Isolation Forest baseline done (Task 3/4). LOF baseline in progress (Task 5). |
| RQ2 | How does detection quality (precision-recall AUC, ROC AUC, precision at a fixed review budget) compare between the two methods? | In Progress | Metrics computed for Isolation Forest. LOF metrics being built. Side-by-side comparison not written up yet. |
| RQ3 | How do computational cost and sensitivity to preprocessing/contamination assumptions compare between the two methods? | In Progress | Isolation Forest parameter sweeps done (Task 4). LOF runtime benchmarked (brute-force distance cost is the known bottleneck). No consolidated comparison yet. |

## Tasks

| Task | Topic | Status | Notes |
|---|---|---|---|
| 1 | Foundations | Completed | Live on the site. |
| 2 | Original Isolation Forest paper | Completed | Live on the site. |
| 3 | IEEE-CIS exploration + baseline Isolation Forest | Completed | Live on the site. |
| 4 | Fine-tuning Isolation Forest | In Progress | Joyce, Milly, Olivia merged ([#13](https://github.com/Nafisatibrahim/Unsupervised-fraud-detection-the-outliers/pull/13), [#12](https://github.com/Nafisatibrahim/Unsupervised-fraud-detection-the-outliers/pull/12), [#15](https://github.com/Nafisatibrahim/Unsupervised-fraud-detection-the-outliers/pull/15)). Brooke not submitted yet. |
| 5 | Local Outlier Factor | In Progress | Reading assigned, baseline implementation underway. |
