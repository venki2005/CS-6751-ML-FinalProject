# Forecasting, Routing, and Staffing for IT Incidents

**CS 675 – Machine Learning | NJIT | Fall 2026**  
**Authors:** Gustavo Abreu, Anup Talegaonkar, and Venkata Vatrapu

## Overview

This project analyzes a real, anonymized ServiceNow incident event log (24,918 incidents / 141,712 events from the UCI Incident Management Process Enriched Event Log) to answer four operational questions under strict no-leakage rules[cite: 1, 3, 16]:

> **Core rule:** Models use only the 15 fields known when an incident is first observed, are trained only on outcomes known before the cutoff, and are evaluated once on a later chronological period[cite: 2, 4].

## Key Results

| Operational Question | Approach | Recommended Model | Later-Period Result |
| :--- | :--- | :--- | :--- |
| **Duration:** How long will this incident stay open? | Regression + 90th percentile | Gradient Boosting (q50) | **127.1 h MAE** vs. 139.5 h median baseline (−9%); per-team median lookup kept as benchmark[cite: 5, 12] |
| **Routing:** Will it reach the right team first? | Classification + ranking | Random Forest | **0.90 ROC AUC**; catches **50%** of reassignments in top 20% review budget; right final team in **top-3 89%** of the time[cite: 7, 12] |
| **Demand:** How much work arrives hourly? | Count time-series regression | Poisson Regression (hour-of-week) | **3.55 MAE** (−21% vs. same hour last week)[cite: 8, 12] |
| **Segments:** Which teams' queues behave alike? | Unsupervised learning | PCA + k-means (k = 2) | Separates **fast resolvers** (median 9.9 h) from **slower specialist queues** (median 117 h)[cite: 10, 12] |

## Main Takeaway

**Handoffs drive duration:** 49% of incidents are reassigned after first observation[cite: 3]. Incidents handled without reassignment have a median resolution time of **0.7 hours**, compared to **41.9 hours** after just one reassignment and **292.1 hours** at 5+ reassignments[cite: 3]. First-time routing is both the largest operational lever and the most predictable outcome modeled[cite: 14, 16].

## Repository Contents

* `Incident Duration Forecasting - Final.ipynb` — Full reproducible experiment (data download with SHA-256 verification, EDA, modeling, evaluation, and decision log)[cite: 16]
* `Incident Duration Forecasting - Final Presentation.pdf` — Slide deck summary[cite: 1]
* `Incident Duration Forecasting - Final Presentation.pptx` — Editable presentation slides[cite: 15]

## How to Run

1. Open `Incident Duration Forecasting - Final.ipynb` in **Google Colab** (CPU runtime; no GPU or Kaggle API key needed)[cite: 16].
2. Select **Runtime → Run all** (~10 minutes)[cite: 16].
3. The notebook automatically downloads the complete UCI archive, verifies its SHA-256 checksum, and runs using `pandas`, `NumPy`, `matplotlib`, and `scikit-learn`[cite: 16].
