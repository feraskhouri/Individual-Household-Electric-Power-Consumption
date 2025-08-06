# Energy Consumption Forecasting & Uncertainty Quantification

**Python version:** Tested with **Python 3.10.14** (3.10–3.11 recommended)  
**Main file:** `energy.ipynb`

This project forecasts minute-level household electricity consumption and quantifies
uncertainty. It implements three complementary models inside a single notebook:

- Random Forest (point forecast)  
- XGBoost (point forecast)  
- Quantile XGBoost (probabilistic; q10/q50/q90 → 80% prediction interval)

Evaluation uses a **chronological hold-out** (train on past → test on future) and
compares against a **naïve persistence** baseline (`y_t ≈ y_{t-1}`). We report RMSE,
MAE, R² for point models; and **coverage (PICP)** and **mean prediction interval width (MPIW)**
for the probabilistic model.

---

## 1) Setup

Create and activate a fresh virtual environment, then install dependencies:

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

> If you don’t have Jupyter, it’s included in `requirements.txt`.

---

## 2) Data

**Dataset**: Individual Household Electric Power Consumption (UCI Repository)  
URL: https://archive.ics.uci.edu/dataset/235/individual+household+electric+power+consumption

**Expected location (not committed to git):**
```
data/raw/household_power_consumption.txt
```

Place the raw file there before running the notebook. If you use a different path,
update the path variable at the top of the notebook.

---

## 3) How to run the notebook

Option A – interactive:
1. Start Jupyter:
   ```bash
   jupyter notebook
   ```
2. Open `energy1.ipynb`.
3. Run all cells **in order**. The notebook:
   - Loads and cleans the data (minute frequency).
   - Creates time/calendar, lag, and rolling features.
   - Trains **Random Forest** and **XGBoost** point models.
   - Trains **Quantile XGBoost** at q=0.10/0.50/0.90.
   - Evaluates point metrics (RMSE/MAE/R²) and probabilistic metrics (PICP/MPIW).
   - Saves figures to `figures/` (if the directory exists).

Option B – headless (non-interactive) execution:
```bash
jupyter nbconvert --to notebook --execute energy.ipynb --output executed.ipynb
# (optional) also export to HTML for viewing:
jupyter nbconvert --to html executed.ipynb --output executed.html
```

> If you need a plain Python script, you can export the notebook:
```bash
jupyter nbconvert --to script energy.ipynb --output run_pipeline.py
# Then run:
python run_pipeline.py
```
(You may need to remove notebook-only magics like `%matplotlib inline`.)

---

## 4) Reproducibility & Modeling Notes

- **Chronological split**: train on earlier period, test on a strictly later period (no shuffling).  
- **Leakage prevention**: all rolling statistics are **shifted by one step** (`.shift(1)`), and exogenous
  electrical signals that are contemporaneous with the target are **lagged** for a *t+1* forecast.  
- **Minute-level windows**: **Daily = 1440**, **Weekly = 10080** (lags and rolling features).  
- **Cross-validation**: forward-chaining / blocked time-series CV only.  
- **Metrics**: point models report **RMSE**, **MAE**, **R²**; probabilistic model reports **PICP** (80% interval)
  and **MPIW**; optionally **pinball loss** for q∈{0.1,0.5,0.9}.

---

## 5) Expected Outputs

- Console metrics for all models (point + probabilistic).  
- `figures/` (if enabled): time-series overlays, predicted-vs-true, residual plots, and prediction-interval plots.  
- (Optional) `models/`: serialized models if enabled in the notebook.  
- (Optional) `data/processed/`: intermediate artifacts created by the notebook.

---

## 6) Troubleshooting

- If **xgboost** fails to install, upgrade build tools and retry:
  ```bash
  python -m pip install --upgrade pip setuptools wheel
  pip install xgboost==2.0.3
  ```
- If figures don’t save, ensure the `figures/` directory exists or modify the path in the notebook.  
- If results differ, confirm the raw data path and that your environment matches `requirements.txt`.

---

## 7) File List (submission)

- `energy.ipynb` — main notebook (data prep, modeling, evaluation).  
- `requirements.txt` — Python package versions used.  
- `README.md` — this document with environment and run instructions.  
- *(Optional but recommended)*: Export `energy.ipynb` to `run_pipeline.py` with `nbconvert` for a pure-Python script.

---

**Author:** Feras Khouri  
**Contact:** khouryferas74@gmail.com
# Individual-Household-Electric-Power-Consumption
