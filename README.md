# ForecastLab

Compare seasonal and rolling baselines with Ridge regression and XGBoost on daily data. Separate time windows keep model selection, interval calibration and final evaluation independent.

[Demo](https://yash-forecastlab.onrender.com/) · [Demo limits](docs/PUBLIC_DEMO.md) · [Evaluation](docs/EVALUATION.md)

## Run locally

Use Python 3.11 or 3.12. The demo uses SQLite and synthetic data.

```sh
python3 -m venv .venv
source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install -c requirements.lock -e '.[dev]'
forecastlab demo
forecastlab serve
```

Open [localhost:8000](http://127.0.0.1:8000). Compare holdout errors before trying inventory or capacity scenarios. For your own CSV, supply `date`, `series_id` and a nonnegative `value` for every day in each series.

[Methods](docs/METHODOLOGY.md) · [Architecture](docs/ARCHITECTURE.md) · [UCI data attribution and licences](THIRD_PARTY_NOTICES.md)
