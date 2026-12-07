# Water Quality Prediction and Analysis
VOIS AICTE Batch 2 (2026–2027) – Major Project

Predicts water potability (0 = not potable, 1 = potable) from 9 chemical/physical measurements using Logistic Regression, Decision Tree and Random Forest (scikit-learn pipelines with median imputation + scaling, no data leakage).

## Files
- `Water_Quality_Prediction.ipynb` – full documented notebook (outputs included)
- `water_potability.csv` – dataset (3,276 rows)
- `models/` – saved pipelines (`.joblib`) and `model_comparison.csv`
- `figs/` – charts

## Run
```
pip install pandas numpy matplotlib seaborn scikit-learn joblib jupyter
jupyter notebook Water_Quality_Prediction.ipynb
```

## Results (test set, potable = positive class)
| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| Logistic Regression | 0.524 | 0.415 | 0.531 | 0.466 | 0.547 |
| Decision Tree | 0.627 | 0.552 | 0.227 | 0.321 | 0.588 |
| Random Forest | 0.649 | 0.569 | 0.418 | 0.482 | 0.660 |

## Limitations
Features are only weakly related to the label, so models are only modestly better than the 61% majority baseline. Predictions are **not** a substitute for laboratory water testing.
