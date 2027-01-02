# Swarm Intelligence-Based Feature Selection for Customer Churn Prediction

A comparative study of four binary swarm optimizers (PSO, WOA, GWO, HHO) used as wrapper feature selectors with XGBoost.

## Method
- Stratified 60:20:20 train/validation/test split, one-hot encoding
- Population 8, 10 iterations, seeds 42, 123, 202
- Fitness = validation ROC-AUC − 0.01 × (selected features / total features)

## Datasets
Download the CSV files and place them in `data/raw/`.
- [IBM Telco Customer Churn](https://github.com/IBM/telco-customer-churn-on-icp4d)
- [Bank Churn Modelling](https://www.kaggle.com/datasets/shrutimechlearn/churn-modelling)

## How to run
```
pip install -r requirements.txt
jupyter notebook
```
Open the notebooks in `notebooks/` and use Restart & Run All.

## Results (mean ± standard deviation, three runs; % except features)

### IBM Telco
| Model | Accuracy | Precision | Recall | F1 | ROC-AUC | Bal. Acc. | Features |
|---|---|---|---|---|---|---|---|
| Baseline | 79.54 ± 1.05 | 64.46 ± 2.56 | 51.07 ± 2.02 | 56.98 ± 2.21 | 84.22 ± 1.28 | 70.44 ± 1.34 | 45.00 ± 0.00 |
| PSO | 79.42 ± 1.22 | 64.16 ± 3.30 | 51.07 ± 1.23 | 56.86 ± 2.02 | 84.33 ± 1.13 | 70.37 ± 1.21 | 22.67 ± 2.08 |
| WOA | 79.42 ± 1.05 | 63.96 ± 2.86 | 51.60 ± 0.96 | 57.11 ± 1.69 | 83.93 ± 0.95 | 70.54 ± 1.01 | 26.67 ± 2.89 |
| GWO | 79.49 ± 1.21 | 64.54 ± 3.36 | 50.62 ± 1.47 | 56.73 ± 2.08 | 83.94 ± 0.93 | 70.27 ± 1.23 | 29.33 ± 2.31 |
| HHO | 79.91 ± 1.43 | 65.38 ± 3.55 | 51.78 ± 2.33 | 57.79 ± 2.83 | 84.18 ± 1.21 | 70.93 ± 1.71 | 26.00 ± 6.08 |

### Bank Churn
| Model | Accuracy | Precision | Recall | F1 | ROC-AUC | Bal. Acc. | Features |
|---|---|---|---|---|---|---|---|
| Baseline | 86.08 ± 0.64 | 76.04 ± 2.58 | 46.24 ± 2.11 | 57.50 ± 2.19 | 86.11 ± 0.63 | 71.25 ± 1.16 | 13.00 ± 0.00 |
| PSO | 85.75 ± 0.54 | 74.72 ± 2.39 | 45.42 ± 1.74 | 56.48 ± 1.76 | 86.19 ± 0.70 | 70.74 ± 0.94 | 7.00 ± 1.00 |
| WOA | 85.95 ± 0.43 | 75.29 ± 1.14 | 46.16 ± 2.17 | 57.21 ± 1.84 | 86.33 ± 0.57 | 71.14 ± 1.06 | 9.00 ± 1.00 |
| GWO | 85.93 ± 0.69 | 75.22 ± 3.01 | 46.15 ± 1.69 | 57.20 ± 2.09 | 86.23 ± 0.61 | 71.13 ± 1.05 | 8.67 ± 1.15 |
| HHO | 85.90 ± 0.60 | 75.15 ± 2.50 | 45.99 ± 1.66 | 57.05 ± 1.86 | 86.05 ± 0.33 | 71.05 ± 0.97 | 8.33 ± 0.58 |

Differences between methods are small and were not tested for statistical significance.

## Team 066
Yaazhini S, Janani K, Janagiraman M — Artificial Intelligence and Data Science, Saveetha Engineering College
