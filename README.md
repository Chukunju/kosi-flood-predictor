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

Official gauge dashboards (for example CWC's flood forecast site) show the **current** water level and whether it has crossed warning or danger thresholds. This project adds a **forward-looking estimate**: from each station's recent water-level history, it predicts the risk class 1 to 5 days ahead and gives a probability for each class.

**What it is:** a research prototype and an early-warning *aid*.
**What it is not:** a replacement for official alerts. See [Results](#-results) for exactly how well it works, including where it falls short.

| | Typical gauge dashboard | This project |
|---|---|---|
| Shows | Current level vs. fixed thresholds | Predicted risk class at +24h / +3d / +5d |
| Output | One reading per station | Class probabilities per horizon |
| Access | Web portal, manual lookup | REST API (JSON) plus dashboard |

---

## 📊 Results

Trained on **48,677 readings** across 5 stations (2020-01-01 → 2026-09-23), resampled to a uniform 6-hour grid. Temporal split: **2020–2024 train / 2025–2026 test** (36,067 / 12,510 rows).

### Overall performance vs. a "no change" baseline

| Horizon | Model accuracy | "No change" baseline | Model warning F1 | Baseline warning F1 |
|:---|:---:|:---:|:---:|:---:|
| 24 hours | 0.957 | 0.959 | 0.874 | 0.875 |
| 3 days | 0.921 | 0.923 | 0.775 | 0.763 |
| 5 days | 0.904 | 0.911 | 0.729 | 0.727 |

Flood-risk states are highly persistent, so a trivial baseline that predicts "risk stays the same" scores about as well on overall accuracy. **Accuracy alone does not show this model's value.**

### Where the model adds value: predicting escalations

The cases that matter are those where risk gets *worse* than it is now. The "no change" baseline catches none of them by construction.

| Horizon | Real escalations | Caught | Recall | False alarms | Precision |
|:---|:---:|:---:|:---:|:---:|:---:|
| 24 hours | 263 | 96 | 0.37 | 121 | 0.44 |
| 3 days | 516 | 180 | 0.35 | 205 | 0.47 |
| 5 days | 611 | 186 | 0.30 | 265 | 0.41 |

The model flags roughly **one in three** risk escalations in advance, but misses about two-thirds of them and more than half of its escalation alerts are false. Recall falls only slightly from 24h to 5 days.

<details>
<summary><b>⚠️ Known limitations</b></summary>
<br>

- **Does not beat a "no change" baseline on overall accuracy.** Its value is in catching about 30–37% of escalations at roughly 41–47% precision.
- **Weak cross-river generalization.** Trained on the four Kosi mainstem stations and tested on Jainagar (Kamla river), warning F1 is 0.31 at 24h and 0.04 at 5 days. The test is thin (45 warning and 4 danger rows in 2025+), so it is indicative rather than conclusive. Treat the model as Kosi-specific.
- **Upstream-station features gave no measurable gain.** Adding upstream readings (Birpur → Basua → Baltara → Kursela) changed warning F1 by less than 0.01 at 3 and 5 days, so they are not used.
- **No rainfall inputs yet.** Forecasts rely on water-level history alone.
- **Reproducibility note.** Results come from the research script; the deployed `.pkl` models may use a slightly different feature set.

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

Inputs per station:

- **Trend features:** `wse_change_1/5/12/24step` (rate of rise or fall), `wse_rolling_std_5/12` (volatility), `wse_accel` (acceleration)
- **Position features:** `dist_to_danger`, `dist_to_warning` (metres to each threshold), `pct_of_range` (position between warning level and highest flood level)
- **Station identity** (one-hot encoded)

Three class-balanced Random Forest classifiers are trained, one per horizon.

---

## ✨ Features

| | |
|---|---|
| 🔮 **Multi-horizon forecasts** | Separate models for 24h, 3-day and 5-day |
| 📍 **5 stations** | Birpur · Basua · Baltara · Kursela (Kosi) and Jainagar (Kamla) |
| 🎚️ **Confidence scores** | Class probabilities with every forecast |
| 🖥️ **Dashboard** | Station cards and 20-reading history charts |
| ⚡ **REST API** | JSON endpoints with Swagger docs |
| ☁️ **Cloud deployed** | Live on FastAPI Cloud |

---

## 🔌 API Endpoints

Base URL: `https://kosi-flood-predictor.fastapicloud.dev`

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/` | Redirects to the dashboard |
| `GET` | `/dashboard/` | Interactive web dashboard |
| `GET` | `/stations/current` | Latest forecasts (24h / 3-day / 5-day) for all stations |
| `GET` | `/stations/{station}/history` | Last 20 readings plus danger, warning and HFL levels |
| `POST` | `/predict` | Custom prediction from your own 20 readings |
| `GET` | `/docs` | Swagger documentation |

---

## 📂 Project Structure

```
kosi-flood-predictor/
├── backend/
│   ├── main.py              # FastAPI app: API, features, predictions
│   ├── __init__.py
│   └── static/dashboard.html
├── models/                  # Trained models and column schemas
│   ├── model_24h.pkl
│   ├── model_3day.pkl
│   └── model_5day.pkl
├── data/processed/resampled_stations.parquet
├── notebook/                # Exploration, preprocessing, experiments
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
- [x] Upstream-station features (tested, no meaningful gain)
- [x] Cross-river generalization test (Kosi → Kamla; weak, see limitations)
- [ ] Lower alert threshold to trade precision for escalation recall
- [ ] Rainfall features (IMD gridded data)
- [ ] Live data ingestion from gauge stations
- [ ] SMS / email alerts when risk level rises
- [ ] Model performance dashboard and monitoring

---

## ⚠️ Disclaimer

This is an educational / research project. Forecasts are statistical estimates and must not be used as the sole basis for evacuation or safety decisions. **Always follow official warnings from the Central Water Commission (CWC) and local disaster management authorities.**

---

<div align="center">

**Priyanshu Prakash** · [@Chukunju](https://github.com/Chukunju)

If you found this useful, please consider giving it a ⭐

*Built for flood-prone communities of the Kosi basin*

</div>
