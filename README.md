# ml_metrics_handbook

A practical set of **Jupyter notebooks** demonstrating 25+ ML metrics for **classification**, **regression**, **clustering**, and **ranking/recommendation**. Each metric includes:
- How it’s calculated (formula + intuition)
- When to use it (pros/cons)
- A scikit-learn / NumPy implementation
- A small example with at least one helpful plot

## Structure
```
ml_metrics_handbook/
├─ README.md
├─ requirements.txt
└─ notebooks/
   ├─ 01_classification_metrics.ipynb
   ├─ 02_regression_metrics.ipynb
   ├─ 03_clustering_metrics.ipynb
   └─ 04_ranking_recommendation_metrics.ipynb
```

## Setup
```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```