# ITS8080 Energy Data Science – HEMS semester project (dataset 253246)

Home energy management system: data cleaning, demand forecasting (baselines, AR/ARMA/ARX, gradient boosting) and MILP battery scheduling for one household.

## Contents
- `HEMS_253246.ipynb` – the complete analysis for Tasks 1–11; runs top to bottom and writes all figures to `figures/` and all tables to `results/`
- `data/` – `253246_training.csv`, `253246_forecast.csv`, `253246_optimization.csv`
- `requirements.txt` – fixed package versions
- `figures/`, `results/` – outputs of the last run (`results/summary.json` holds every number quoted in the report)

## Run
```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace HEMS_253246.ipynb
```
Runtime about 1 minute. Random seed 42; gradient boosting with early stopping off. Results of gradient boosting may differ slightly with other scikit-learn versions.

Units: demand and PV in kW (hourly mean power), price in EUR/kWh, irradiance in W/m², time in UTC.
