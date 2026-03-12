# XGBoost Prediction API

Simple Flask API that serves XGBoost-based forecasts for suspected cholera cases.

This `backend/` folder mirrors the API used by the main `cholera-dashboard/api` directory so that
you can run or deploy the backend separately from the React frontend.

## Quick Start

1. **Install dependencies**:

```bash
pip install -r requirements.txt
```

2. **Start the API**:

```bash
python xgboost_predict.py
```

Or use the batch file:

```bash
start_api.bat
```

By default the API listens on `http://localhost:5001`.

## Endpoints

- `GET /health` – Check API and model status
- `POST /api/lstm/predict` – Single-step prediction for a given date, region, and district
- `POST /api/lstm/forecast` – Multi-step forecast (e.g. 14‑day horizon)

The JSON body is expected to include fields such as `date`, `region`, `district`, and
`historicalSuspected` (an array of past suspected case counts) which the frontend sends.

## Model

The API loads a pre-trained XGBoost model from `xgboost_model.joblib`. The loader searches common
locations (this folder, the `cholera-dashboard` root, and the project root) so the model file can
live alongside either the split `backend/` folder or the original `cholera-dashboard/api` layout.

## Data

At runtime the API does **not** read CSV files or connect to a database. All context it needs
(historical suspected cases, location, and date) is provided by the frontend in the request body.

## Features

- ✅ XGBoost model loaded once and reused across requests
- ✅ Health endpoint to verify model availability and path
- ✅ Single and multi-step forecasting endpoints
- ✅ Defensive handling of missing/invalid input and extreme predictions
