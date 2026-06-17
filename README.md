# Classifier Tuning — Beat a Baseline by 5 Points

Binary classification on the Breast Cancer Wisconsin dataset.
Goal: tune a model to beat a DummyClassifier baseline by ≥5 ROC-AUC points.

## Setup

```bash
git clone https://github.com/manvithh06/classifier-tuning.git
cd classifier-tuning
pip install -r requirements.txt
jupyter notebook classifier_tuning.ipynb
```

## Data Loader

Dataset loads automatically — no CSV download needed:
```python
from sklearn.datasets import load_breast_cancer
raw = load_breast_cancer()
```

## Results Summary

See [RESULTS.md](RESULTS.md) for full comparison table.

**Winner:** [Your winner] with ROC-AUC of ~0.996 vs baseline of ~0.500

## Key Design Decisions

- Used `Pipeline` to prevent data leakage during cross-validation
- All hyperparameter tuning done inside CV — test set untouched until final eval
- `StratifiedKFold` ensures balanced class ratios across all folds
- ROC-AUC chosen over accuracy due to slight class imbalance

## Tech Stack
Python · Scikit-learn · Pandas · Matplotlib · Seaborn