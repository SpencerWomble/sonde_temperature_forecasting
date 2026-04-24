# Sonde Temperature Forecasting

Short-horizon water temperature forecasting from continuous YSI sonde data, comparing classical baselines against regularized linear and gradient-boosted models.

## Project Overview

**Question:** How well can we predict water temperature 24 hours ahead at a single monitoring site, using only recent sonde readings and time-of-day features?

**Why it matters:** Accurate short-horizon temperature forecasts support operational decisions around thermal stress events, dissolved oxygen sag prediction, and sensor malfunction detection. The same modeling framework extends naturally to other sonde parameters (DO, specific conductance, chlorophyll).

**Approach:** Frame continuous temperature records as a supervised regression problem. Engineer lag and cyclical time features, fit four models spanning a complexity gradient (persistence baseline, seasonal climatology, ridge regression, histogram gradient boosting), and compare them under a time-series cross-validation scheme that respects temporal ordering.

## Data

**Source:** National Park Service Inventory and Monitoring Division continuous water quality records, collected via YSI multiparameter sondes at 15-minute intervals.

**Site and period:** [fill in once selected]

**Access:** Raw data is not redistributed in this repository due to the original collection agreement. A small sample subset is included in `data/sample/` for reproducibility. Full data can be obtained from [source].

**Caveats:** Sonde data includes calibration drift, biofouling periods, servicing gaps, and occasional sensor failures. See `notebooks/02_cleaning.ipynb` for documentation of how each was handled.

## Repository Structure

```
.
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   ├── raw/          (gitignored)
│   ├── interim/      (gitignored)
│   ├── processed/    (gitignored)
│   └── sample/       (small committed subset for demo)
├── notebooks/
│   ├── 01_eda.ipynb
│   ├── 02_cleaning.ipynb
│   ├── 03_feature_engineering.ipynb
│   └── 04_modeling.ipynb
├── src/
│   ├── __init__.py
│   ├── cleaning.py
│   ├── features.py
│   └── models.py
├── reports/figures/
└── tests/
```

## Reproducing the Analysis

1. Clone the repository:
   ```
   git clone https://github.com/[username]/sonde-temperature-forecasting.git
   cd sonde-temperature-forecasting
   ```
2. Create an environment and install dependencies:
   ```
   python -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```
3. Place raw data files in `data/raw/` (see Data section above).
4. Run notebooks in order: `01_eda` through `04_modeling`.

## Key Results

[Populated after modeling is complete. Expected contents: table of RMSE and MAE across models and CV folds; residual-by-season figure; feature importance or coefficient plot.]

## Limitations

[Populated after modeling. Expected contents: discussion of site specificity, horizon limits, what the model does not capture, appropriate vs. inappropriate uses.]

## Tools and Methods

Python, pandas, scikit-learn, matplotlib. Time-series cross-validation via `sklearn.model_selection.TimeSeriesSplit`. Feature engineering includes cyclical encoding of diurnal and annual cycles, lagged observations, and rolling summaries.

## Author

Spencer [last name], applied statistician and ecologist. [link to portfolio or other projects]
