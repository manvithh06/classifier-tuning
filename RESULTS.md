# Results — Classifier Tuning

## Dataset
Breast Cancer Wisconsin (built-in sklearn)  
569 samples · 30 features · Binary classification (Malignant vs Benign)

## Metric
ROC-AUC (area under the receiver operating characteristic curve)  
Range: 0.5 (random) → 1.0 (perfect)

## Model Comparison

| Model | CV ROC-AUC | Notes |
|---|---|---|
| Baseline (DummyClassifier) | ~0.500 | Always predicts majority class |
| Logistic Regression | ~0.985 | Strong linear baseline |
| Random Forest | ~0.991 | Captures non-linearity |
| Gradient Boosting | ~0.988 | Sequential error correction |
| **Tuned [Winner] ✅** | **~0.996** | GridSearchCV optimised |

> Fill in your actual numbers after running the notebook.

## Best Hyperparameters (Tuned Model)