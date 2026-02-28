# Downlink Throughput Prediction (ML x Communication Engineering)

## Project Overview
This project studies mobile-network downlink throughput prediction with a regression pipeline that combines communication-domain features and machine learning interpretability.

## Research Focus
- Build a standardized preprocessing workflow for noisy, heterogeneous wireless-measurement data.
- Construct communication-mechanism-guided features from radio quality, scheduling/resource, mobility, weather, and traffic factors.
- Train and compare LightGBM, XGBoost, and CatBoost with Bayesian optimization + 5-fold cross validation.
- Use SHAP for global and local interpretability.

## Main Result
- Best model: **LightGBM**
- RMSE: **9,833,234.84**
- MAE: **6,172,476.44**
- MAPE: **17.48%**
- R²: **0.9477**

## Repository Structure
- `baselineNew.ipynb`: end-to-end experiment notebook
- `utils/`: preprocessing, optimization, and visualization helpers
- `paper_figs/`: selected paper-style result figures
- `requirements.txt`: runtime dependencies

## Quick Start
```bash
pip install -r requirements.txt
jupyter notebook baselineNew.ipynb
```

## Notes
- Raw dataset is not included in this repository by default.
- Add your local training data file before re-running the full notebook.
