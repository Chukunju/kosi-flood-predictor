<div align="center">

# 🌊 Kosi Flood Risk Predictor

### Machine-learning early warning for the "Sorrow of Bihar"

Forecasts flood risk **24 hours, 3 days, and 5 days ahead** at five CWC gauge stations — not just a threshold alert, but a genuine lead-time prediction.

[![Python](https://img.shields.io/badge/Python-3.13-blue?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Deployed](https://img.shields.io/badge/Status-Live-success)](https://kosi-flood-predictor.fastapicloud.dev)
[![License](https://img.shields.io/badge/License-MIT-lightgrey)](#)

**[🚀 Live Demo](https://kosi-flood-predictor.fastapicloud.dev)** &nbsp;·&nbsp; **[📘 API Docs](https://kosi-flood-predictor.fastapicloud.dev/docs)**

</div>

---

## 🎯 Why this project

The Kosi River — called the **"Sorrow of Bihar"** — is one of India's most flood-prone rivers, displacing thousands of people nearly every monsoon.

Most existing public flood tools (including India's own official CWC dashboards) are **reactive**: they show you *today's* water level and whether it has *already* crossed a danger threshold. That's useful, but it gives communities almost no time to react once the alert fires.

This project is **predictive** instead: it learns from each station's recent water-level trend — rate of rise, volatility, how close the level already is to the danger threshold — and forecasts what the risk level will *become*, 1 to 5 days before it happens.

### What makes this different from a typical "flood dashboard"

| | Typical CWC-style dashboard | This project |
|---|---|---|
| **What it shows** | Current water level vs. fixed threshold | Forecasted risk level, 24h / 3-day / 5-day ahead |
| **Warning style** | Reactive — alerts once danger is already crossed | Proactive — flags a rising trend before it crosses |
| **Granularity** | Raw readings per station | Engineered trend + threshold-distance features per station |
| **Access** | Web portal, manual lookup | REST API + dashboard, scriptable, JSON out |
| **Transparency** | Pass/fail against a line | Confidence score per risk class, per horizon |

---

## 📊 Results

Trained on **48,677 water-level readings** across 5 stations (`2020-01-01` → `2026-09-23`), resampled to a uniform 6-hour grid, with a clean temporal split: **2020–2024 train / 2025–2026 test** (36,067 / 12,510 rows).

| Horizon | Accuracy | Normal F1 | Warning F1 | Danger F1 |
|:---|:---:|:---:|:---:|:---:|
| 🟢 **24 hours** | **0.957** | 0.977 | 0.874 | 0.962 |
| 🟡 **3 days** | **0.921** | 0.961 | 0.775 | 0.913 |
| 🔴 **5 days** | **0.904** | 0.954 | 0.729 | 0.887 |

Accuracy degrades gracefully with lead time, exactly as expected — the 24h model is highly reliable, while the 5-day model is best read as an early heads-up signal rather than a precise forecast.

<details>
<summary><b>⚠️ Known limitations (being actively worked on)</b></summary>
<br>

- **Warning-class F1 is the weakest of the three classes** at every horizon, since "warning" is a narrow transitional band between normal and danger — this gap widens further out (0.874 → 0.729 from 24h to 5-day).
- **Single-river scope** — all 5 stations are on the Kosi; the model hasn't yet been tested for generalization to a different basin.
- **No rainfall or upstream-discharge inputs yet** — forecasts currently rely on water-level trend alone, not the physical cause of the rise.

</details>

---

## 🏗️ How it works

```mermaid
flowchart LR
    A[CWC Gauge Readings] --> B[Resample to 6h grid]
    B --> C[Feature Engineering]
    C --> D1[24h Model]
    C --> D2[3-day Model]
    C --> D3[5-day Model]
    D1 --> E[FastAPI Backend]
    D2 --> E
    D3 --> E
    E --> F[Dashboard]
    E --> G[REST API /predict]
```

For each station, the latest readings become model inputs:

- **📈 Trend features** — `wse_change_1/5/12/24step` (rate of rise/fall at multiple timescales), `wse_rolling_std_5/12` (volatility), `wse_accel` (is the rise speeding up or slowing down?)
- **📍 Position features** — `dist_to_danger` / `dist_to_warning` (metres from current level to each threshold), `pct_of_range` (where the level sits between warning and HFL, normalized 0–1) — this tells the model not just *how fast* water is moving, but *how close* it already is to danger
- **🏷️ Station identity** (one-hot encoded) — each station has its own thresholds and baseline behavior

Three separate class-balanced Random Forest classifiers are trained — one per horizon — since the most predictive features shift as the forecast window grows.

---

## ✨ Features

| | |
|---|---|
| 🔮 **Multi-horizon forecasts** | Separate tuned models for 24h, 3-day, 5-day |
| 📍 **5 monitoring stations** | Baltara · Basua · Birpur · Jainagar · Kursela |
| 🎚️ **Confidence scores** | Every forecast comes with class probabilities, not just a label |
| 🖥️ **Interactive dashboard** | Live station cards + 20-reading history charts |
| ⚡ **REST API** | Fast JSON endpoints, auto-generated Swagger docs |
| ☁️ **Cloud deployed** | Running live on FastAPI Cloud |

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
| `GET` | `/docs` | Interactive Swagger documentation |

---

## 📂 Project Structure

```
kosi-flood-predictor/
├── backend/
│   ├── main.py              # FastAPI app: API, features, predictions
│   ├── __init__.py
│   └── static/
│       └── dashboard.html   # Frontend dashboard
├── models/                  # Trained models, feature lists, column schemas
│   ├── model_24h.pkl
│   ├── model_3day.pkl
│   └── model_5day.pkl
├── data/
│   └── processed/
│       └── resampled_stations.parquet
├── pyproject.toml           # Dependencies and FastAPI entrypoint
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

| What | URL |
|---|---|
| Dashboard | http://127.0.0.1:8000/ |
| API docs | http://127.0.0.1:8000/docs |

> 💡 For identical results, use the pinned versions in `pyproject.toml` — pickled models can break across scikit-learn versions.

---

## ☁️ Deployment

```bash
fastapi login
fastapi deploy
```

Entrypoint is set in `pyproject.toml`:
```toml
[tool.fastapi]
entrypoint = "backend.main:app"
```

---

## 🧰 Tech Stack

| Layer | Tools |
|---|---|
| Language | Python 3.13 |
| Machine learning | scikit-learn, joblib |
| Data | pandas, NumPy, Parquet (pyarrow) |
| Backend | FastAPI, Uvicorn, Pydantic |
| Frontend | HTML, CSS, JavaScript |
| Hosting | FastAPI Cloud |

---

## 🗺️ Roadmap

- [x] Train models for 24h, 3-day and 5-day horizons
- [x] REST API with probability outputs
- [x] Interactive dashboard
- [x] Cloud deployment
- [ ] Live data ingestion from gauge stations
- [ ] Rainfall and upstream-discharge features
- [ ] Cross-basin generalization test (e.g. Bagmati, Gandak)
- [ ] SMS / email alerts when risk level rises
- [ ] Model performance dashboard and monitoring

---

## ⚠️ Disclaimer

This is an educational / research project. Forecasts are statistical estimates and must not be used as the sole basis for evacuation or safety decisions. **Always follow official warnings from the Central Water Commission (CWC) and local disaster management authorities.**

---

<div align="center">

## 👤 Author

**Priyanshu Prakash** — [@Chukunju](https://github.com/Chukunju)

If you found this project useful, please consider giving it a ⭐

*Built with 💙 for flood-prone communities of the Kosi basin*

</div>
