# 🌊 Kosi Flood Risk Predictor

Machine-learning early warning system for the Kosi River basin — predicts flood
risk 24 hours, 3 days, and 5 days ahead at five CWC gauge stations, served
through a FastAPI backend with a live dashboard.

**[Live Demo](https://kosi-flood-predictor.fastapicloud.dev)** · **[API Docs](https://kosi-flood-predictor.fastapicloud.dev/docs)**

---

## Why this project

The Kosi River — called the "Sorrow of Bihar" — is one of India's most
flood-prone rivers, displacing thousands most monsoons. Official alerts
largely flag danger only once water has already crossed a threshold. This
project instead learns from recent water-level trends at each gauge station
to forecast risk *before* it happens, giving communities and authorities a
lead-time window to prepare.

## Results

Trained on 48,677 water-level readings across 5 stations (2020-01-01 to
2026-09-23), resampled to a 6-hour grid, with a 2020–2024 train / 2025–2026
test split (36,067 train / 12,510 test rows).

| Horizon | Accuracy | Normal F1 | Warning F1 | Danger F1 |
|---|---|---|---|---|
| 24 hours | 0.957 | 0.977 | 0.874 | 0.962 |
| 3 days   | 0.921 | 0.961 | 0.775 | 0.913 |
| 5 days   | 0.904 | 0.954 | 0.729 | 0.887 |

As expected, accuracy degrades with lead time — the 24h model is
substantially more reliable than the 5-day model, which should be read as a
longer-range early signal rather than a precise forecast.

**Known limitations** (being worked on — see Roadmap):
- Warning-class F1 is consistently the weakest of the three classes, since
  "warning" is a narrow transitional band between normal and danger — this
  gap widens further out (0.874 → 0.729 from 24h to 5-day).
- All 5 stations are on the same river (Kosi); the model hasn't been tested
  for generalization to a different basin.
- No rainfall or upstream-discharge inputs yet — forecasts are based on
  water-level trend alone.

## How it works

For each station, the latest readings are turned into model inputs:

- **Trend features** — `wse_change_1step/5step/12step/24step` (rate of
  rise/fall at multiple timescales), `wse_rolling_std_5/12` (short- and
  long-term volatility), `wse_accel` (acceleration of rise/fall)
- **Position features** — `dist_to_danger` / `dist_to_warning` (metres
  between current level and each threshold), and `pct_of_range` (where the
  current level sits between warning and HFL, normalized 0–1) — so the model
  knows not just how fast water is moving but how close it already is to
  danger
- **Station identity** (one-hot encoded) — each station has its own
  thresholds and baseline behavior

Three separate Random Forest classifiers (class-balanced) are trained, one
per horizon, since accuracy and the most useful features differ at each lead
time.

## Features

- 🔮 Multi-horizon forecasts — separate models for 24h, 3-day, 5-day
- 📍 5 monitoring stations — Baltara, Basua, Birpur, Jainagar, Kursela
- 🎚️ Confidence scores — every forecast includes class probabilities
- 🖥️ Interactive dashboard — live station cards, 20-reading history charts
- ⚡ REST API — JSON endpoints with auto-generated Swagger docs
- ☁️ Cloud deployed — running on FastAPI Cloud

## API Endpoints

Base URL: `https://kosi-flood-predictor.fastapicloud.dev`

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Redirects to the dashboard |
| GET | `/dashboard/` | Interactive web dashboard |
| GET | `/stations/current` | Latest forecasts (24h / 3-day / 5-day) for all stations |
| GET | `/stations/{station}/history` | Last 20 readings plus danger, warning and HFL levels |
| POST | `/predict` | Custom prediction from your own 20 readings |
| GET | `/docs` | Interactive Swagger documentation |

## Project Structure

\`\`\`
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
\`\`\`

## Run Locally

\`\`\`bash
git clone https://github.com/Chukunju/kosi-flood-predictor.git
cd kosi-flood-predictor

python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate

pip install "fastapi[standard]" scikit-learn joblib numpy pandas pyarrow
uvicorn backend.main:app --reload
\`\`\`

| What | URL |
|---|---|
| Dashboard | http://127.0.0.1:8000/ |
| API docs | http://127.0.0.1:8000/docs |

> For identical results, use the pinned versions in `pyproject.toml` —
> pickled models can break across scikit-learn versions.

## Deployment

\`\`\`bash
fastapi login
fastapi deploy
\`\`\`

Entrypoint is set in `pyproject.toml`:
\`\`\`toml
[tool.fastapi]
entrypoint = "backend.main:app"
\`\`\`

## Tech Stack

| Layer | Tools |
|---|---|
| Language | Python 3.13 |
| Machine learning | scikit-learn, joblib |
| Data | pandas, NumPy, Parquet (pyarrow) |
| Backend | FastAPI, Uvicorn, Pydantic |
| Frontend | HTML, CSS, JavaScript |
| Hosting | FastAPI Cloud |

## Roadmap

- [x] Train models for 24h, 3-day and 5-day horizons
- [x] REST API with probability outputs
- [x] Interactive dashboard
- [x] Cloud deployment
- [ ] Live data ingestion from gauge stations
- [ ] Rainfall and upstream-discharge features
- [ ] Cross-basin generalization test (e.g. Bagmati, Gandak)
- [ ] SMS / email alerts when risk level rises
- [ ] Model performance dashboard and monitoring

## Disclaimer

This is an educational / research project. Forecasts are statistical
estimates and must not be used as the sole basis for evacuation or safety
decisions. Always follow official warnings from the Central Water Commission
(CWC) and local disaster management authorities.

## Author

**Priyanshu Prakash** — [@Chukunju](https://github.com/Chukunju)

If you found this project useful, consider giving it a ⭐

*Built with 💙 for flood-prone communities of the Kosi basin*
