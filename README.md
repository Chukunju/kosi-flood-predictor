<div align="center">

# 🌊 Kosi Flood Risk Predictor

### Machine-learning early-warning aid for the "Sorrow of Bihar"

Estimates flood-risk escalation **24 hours, 3 days and 5 days ahead** at five CWC gauge stations, served through a FastAPI backend and a live dashboard.

[![Python](https://img.shields.io/badge/Python-3.13-blue?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Deployed](https://img.shields.io/badge/Status-Live-success)](https://kosi-flood-predictor.fastapicloud.dev)

**[🚀 Live Demo](https://kosi-flood-predictor.fastapicloud.dev)** · **[📘 API Docs](https://kosi-flood-predictor.fastapicloud.dev/docs)**

</div>

---

## 🎯 Why this project

The Kosi River, called the **"Sorrow of Bihar"**, is one of India's most flood-prone rivers and displaces thousands of people in most monsoons.

Official gauge dashboards (for example CWC's flood forecast site) show the **current** water level and whether it has crossed warning or danger thresholds. This project adds a **forward-looking estimate**: from each station's recent water-level history, it predicts the risk class 1 to 5 days ahead and reports an **escalation score**, a number between 0 and 1 for how likely risk is to get worse than it is now.

**What it is:** a research prototype and an early-warning *aid*.
**What it is not:** a replacement for official alerts. See [Results](#-results) for how well it works, including where it falls short.

| | Typical gauge dashboard | This project |
|---|---|---|
| Shows | Current level vs. fixed thresholds | Predicted risk class at +24h / +3d / +5d |
| Output | One reading per station | Class probabilities and an escalation score per horizon |
| Sensitivity | Fixed thresholds | Adjustable alert threshold (`?sensitivity=` or `?threshold=`) |
| Access | Web portal, manual lookup | REST API (JSON) plus dashboard |

---

## 📊 Results

Evaluated on the deployed feature set. Temporal split: train before 2024, validation 2024, **test 2025-01 → 2026-09 (12,510 readings)**. Data is resampled to a 6-hour grid. The live models are refit on all data after this evaluation.

### Overall accuracy vs. a "no change" baseline

| Horizon | Model accuracy | "No change" baseline | Model warning F1 | Baseline warning F1 |
|:---|:---:|:---:|:---:|:---:|
| 24 hours | 0.960 | 0.959 | 0.880 | 0.875 |
| 3 days | 0.921 | 0.923 | 0.773 | 0.763 |
| 5 days | 0.904 | 0.911 | 0.731 | 0.727 |

Flood-risk states are highly persistent, so a "risk stays the same" baseline matches the model on overall accuracy. **The model's value is in escalation alerts**, not in overall accuracy.

### Escalation alerts (risk gets worse than it is now)

An alert fires when the escalation score is at or above the threshold. Lower thresholds catch more escalations but raise more false alarms.

| Horizon | Real escalations | Setting | Recall | Precision |
|:---|:---:|:---|:---:|:---:|
| 24 hours | 263 | `balanced` (0.5) | 0.34 | 0.47 |
| 24 hours | 263 | `sensitive` (0.2) | 0.64 | 0.26 |
| 3 days | 516 | `balanced` (0.5) | 0.36 | 0.47 |
| 3 days | 516 | `sensitive` (0.2) | 0.65 | 0.24 |
| 5 days | 611 | `balanced` (0.5) | 0.34 | 0.42 |
| 5 days | 611 | `sensitive` (0.2) | 0.76 | 0.23 |

Escalations are rare (2–5% of readings), so a precision of 0.23–0.26 is roughly 5–12x better than random alerting, but most alerts at the sensitive setting are still false alarms. Counts are per 6-hour reading, not per flood event. The escalation score is not a calibrated probability.

<details>
<summary><b>⚠️ Known limitations</b></summary>
<br>

- **Does not beat a "no change" baseline on overall accuracy.** Its value is in escalation alerts: about one in three escalations at the default setting, roughly two in three at `sensitive`, at the false-alarm rates shown above.
- **Stations already at danger level** get no escalation alert, since nothing is worse than danger. The API returns a note for these.
- **Weak cross-river generalization** (research experiment). Trained on the four Kosi mainstem stations and tested on Jainagar (Kamla river), warning F1 was 0.31 at 24h and 0.04 at 5 days. The test is thin (45 warning and 4 danger rows), so it is indicative rather than conclusive.
- **Upstream-station features gave no measurable gain** (research experiment): warning F1 changed by less than 0.01 at 3 and 5 days.
- **No rainfall inputs yet.** Forecasts rely on water-level history alone.
- **Minor data gaps:** about 0.35% of readings are followed by a gap longer than 6 hours, so a small share of "N steps ahead" labels are slightly off.

</details>

---

## 🏗️ How it works

```mermaid
flowchart LR
    A[CWC gauge readings] --> B[Resample to 6h grid]
    B --> C[Feature engineering]
    C --> D1[24h model]
    C --> D2[3-day model]
    C --> D3[5-day model]
    D1 --> E[FastAPI backend]
    D2 --> E
    D3 --> E
    E --> F[Dashboard]
    E --> G[REST API]
```

Inputs per station, computed from the latest 20 readings:

- **Trend features:** `wse_change_1/4/12/19step` (rate of rise or fall), `wse_rolling_std_4/20` (volatility)
- **Position features:** `dist_to_warning_boundary`, `dist_to_danger_boundary` (metres to each threshold)
- **Station identity** (one-hot encoded)

Three class-balanced Random Forest classifiers are trained, one per horizon. The **escalation score** is the total predicted probability of a risk class worse than the station's current class.

---

## ✨ Features

| | |
|---|---|
| 🔮 **Multi-horizon forecasts** | Separate models for 24h, 3-day and 5-day |
| 📍 **5 stations** | Birpur · Basua · Baltara · Kursela (Kosi) and Jainagar (Kamla) |
| 🎚️ **Escalation score and alerts** | Adjustable sensitivity per request |
| 🖥️ **Dashboard** | Station cards and 20-reading history charts |
| ⚡ **REST API** | JSON endpoints with Swagger docs |
| ☁️ **Cloud deployed** | Live on FastAPI Cloud |

---

## 🔌 API

Base URL: `https://kosi-flood-predictor.fastapicloud.dev`

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/` | Redirects to the dashboard |
| `GET` | `/dashboard/` | Interactive web dashboard |
| `GET` | `/stations/current` | Latest forecasts for all stations |
| `GET` | `/stations/{station}/history` | Last 20 readings plus danger, warning and HFL levels |
| `POST` | `/predict` | Custom prediction from your own 20 readings |
| `GET` | `/docs` | Swagger documentation |

### Alert sensitivity

`/stations/current` and `/predict` accept:

| Parameter | Values | Meaning |
|---|---|---|
| `sensitivity` | `balanced` (0.5), `sensitive` (0.2) | Preset alert threshold. Overrides `threshold`. |
| `threshold` | 0.0 – 1.0 | Custom: alert when the escalation score is at or above this value. Default 0.5. |

Each horizon in the response includes:

```json
"24h": {
  "predicted_risk": "normal",
  "confidence": 0.641,
  "escalation_probability": 0.359,
  "escalation_alert": true,
  "threshold_used": 0.2
}
```

`escalation_probability` is an uncalibrated score. Stations already at danger level return `0.0` and a `note` field instead.

Example: `GET /stations/current?sensitivity=sensitive`

---

## 📂 Project Structure

```
kosi-flood-predictor/
├── backend/
│   ├── main.py              # FastAPI app: API, features, predictions
│   ├── __init__.py
│   └── static/dashboard.html
├── models/                  # Trained models, feature lists, column schemas
├── data/processed/resampled_stations.parquet
├── notebook/                # Exploration, preprocessing, retrain_models.py
├── pyproject.toml
└── README.md
```

---

## 🚀 Run Locally

```bash
git clone https://github.com/Chukunju/kosi-flood-predictor.git
cd kosi-flood-predictor

python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate

pip install "fastapi[standard]" scikit-learn joblib numpy pandas pyarrow
uvicorn backend.main:app --reload
```

Dashboard: http://127.0.0.1:8000/ · API docs: http://127.0.0.1:8000/docs

To retrain the models: `cd notebook && python retrain_models.py`

> Use the pinned versions in `pyproject.toml`; pickled models can break across scikit-learn versions.

## ☁️ Deployment

```bash
fastapi login
fastapi deploy
```

## 🧰 Tech Stack

Python 3.13 · scikit-learn · joblib · pandas · NumPy · pyarrow · FastAPI · Uvicorn · Pydantic · HTML/CSS/JS · FastAPI Cloud

---

## 🗺️ Roadmap

- [x] Train models for 24h, 3-day and 5-day horizons
- [x] REST API with probability outputs
- [x] Interactive dashboard
- [x] Cloud deployment
- [x] Compare against a "no change" baseline
- [x] Escalation score with adjustable alert sensitivity
- [x] Validation-based threshold evaluation (train / 2024 validation / 2025+ test)
- [x] Upstream-station features (tested, no meaningful gain)
- [x] Cross-river generalization test (Kosi → Kamla; weak)
- [ ] Rainfall features (IMD gridded data)
- [ ] Event-level evaluation (hit rate per flood event, not per reading)
- [ ] Dashboard display of escalation alerts
- [ ] Live data ingestion from gauge stations
- [ ] SMS / email alerts when risk level rises
- [ ] Model performance monitoring

---

## ⚠️ Disclaimer

This is an educational / research project. Forecasts are statistical estimates and must not be used as the sole basis for evacuation or safety decisions. **Always follow official warnings from the Central Water Commission (CWC) and local disaster management authorities.**

---

<div align="center">

**Priyanshu Prakash** · [@Chukunju](https://github.com/Chukunju)

If you found this useful, please consider giving it a ⭐

*Built for flood-prone communities of the Kosi basin*

</div>
