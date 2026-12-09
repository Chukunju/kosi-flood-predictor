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

- **Trend features:** `wse_change_1/5/12/24step` (rate of rise
