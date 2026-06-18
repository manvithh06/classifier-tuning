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
| Logistic Regression | ~0.9959 | Strong linear baseline |
| Random Forest | ~0.9896 | Captures non-linearity |
| Gradient Boosting | ~0.9918 | Sequential error correction |
| **Tuned [Winner] ✅** | **~0.9960** | GridSearchCV optimised |


## Best Hyperparameters (Tuned Model)
