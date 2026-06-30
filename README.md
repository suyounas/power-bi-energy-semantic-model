# Energy Market Anomaly Detection — Power BI Semantic Model

A star-schema semantic model built on top of my [unsupervised energy market anomaly
detection research](https://github.com/suyounas/anomaly-detection-energy-timeseries),
demonstrating Power BI semantic modelling, DAX measure design, and BI-layer data
governance on top of an ML research project.

**Why this repo exists:** my background is in ML research (Physics PhD, CERN ATLAS,
published anomaly detection methodology) — strong in Python, PyTorch, and statistical
modelling, but Power BI semantic modelling was a genuine gap relative to data analyst
roles I was applying for. This repo is the result of deliberately closing that gap: I
took real output from my own research and rebuilt it the way a BI team would, with a
proper star schema, documented business logic, and production-style DAX.

---

## What's in This Repo

```
power-bi-energy-semantic-model/
├── data/
│   ├── DimDate.csv                  2,191 rows — full calendar 2018–2023
│   ├── DimCommodity.csv             2 rows — WTI Crude Oil, Henry Hub Natural Gas
│   ├── DimAnomalyModel.csv          5 rows — model evaluation metrics from the ML research
│   ├── FactEnergyPrices.csv         4,382 rows — daily price, returns, volatility, z-score
│   └── FactModelPredictions.csv     119 rows — flagged anomaly events per model
├── measures/
│   └── dax_measures.md              ~20 documented DAX measures, organised by folder
├── docs/
│   ├── methodology.md               Design rationale — why this schema, why these choices
│   └── build-guide.md               Step-by-step Power BI Desktop build instructions
└── images/
    └── star_schema_diagram.png      Visual schema reference
```

---

## The Star Schema

![Star schema diagram](images/star_schema_diagram.png)

**Two fact tables at different grains:**
- `FactEnergyPrices` — one row per commodity per day (the full price/returns/volatility
  history)
- `FactModelPredictions` — one row per flagged anomaly event (sparse — only ~150 rows
  across 6 years × 2 commodities × 5 models)

**Three dimension tables:**
- `DimDate` — standard calendar dimension, marked as the model's official date table
- `DimCommodity` — WTI Crude Oil and Henry Hub Natural Gas
- `DimAnomalyModel` — the five anomaly detection approaches evaluated in the source
  research (LSTM Autoencoder, Transformer Encoder, Isolation Forest, DBSCAN, Rolling
  Z-score), with their Precision/Recall/F1 scores as static dimension attributes

Full design rationale — including why two fact tables rather than one, and how the
evaluation-only anomaly label is handled — is in [`docs/methodology.md`](docs/methodology.md).

---

## Source Research

The price data and the four anomaly detection models being compared come from my
independent ML research project:

**[anomaly-detection-energy-timeseries](https://github.com/suyounas/anomaly-detection-energy-timeseries)**
— LSTM Autoencoder, Transformer Encoder (PyTorch, built from scratch), Isolation Forest,
and DBSCAN evaluated against WTI crude oil and Henry Hub natural gas time-series, with a
full ablation study. Methodology write-up: [Medium article](https://medium.com/@sulmanyounas93/unsupervised-anomaly-detection-in-energy-market-time-series-a-comparison-of-lstm-transformer-and-b9e77731fd2e).

**Headline finding carried into this model:** Isolation Forest (F1 = 0.452) significantly
outperformed both neural network approaches on this structured, tabular energy data —
a finding visible directly in the `DimAnomalyModel` table and the model comparison
report page.

---

## How to Build the Actual `.pbix` File

Full step-by-step instructions: [`docs/build-guide.md`](docs/build-guide.md)

Short version: import the five CSVs into Power BI Desktop, set data types, mark
`DimDate` as the date table, build the five relationships shown in the schema diagram,
add the DAX measures from `measures/dax_measures.md`, and build three report pages
(Price Overview, Volatility & Anomaly Detection, Model Comparison).

---

## Skills Demonstrated

| Skill | Where |
|---|---|
| Star schema design (fact/dimension separation, grain decisions) | `data/`, `docs/methodology.md` |
| DAX — aggregations, time intelligence, conditional logic | `measures/dax_measures.md` |
| Business logic documentation | `docs/methodology.md` |
| Translating ML research into BI-consumable structures | This entire repo |
| Data type governance, relationship cardinality | `docs/build-guide.md` Steps 3 & 5 |

---

## About

Built by [Sulman Younas](https://github.com/suyounas) — Physics PhD (CERN ATLAS),
published ML researcher, currently developing Power BI and Azure data engineering skills
alongside ongoing ML research in unsupervised anomaly detection.

[LinkedIn](https://linkedin.com/in/sulman-younas-2a6287bb) · [Medium](https://medium.com/@sulmanyounas93)
