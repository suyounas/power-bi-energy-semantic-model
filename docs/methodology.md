# Methodology — Building the Semantic Model

## 1. Source Data

The underlying time-series data (WTI Crude Oil and Henry Hub Natural Gas, 2018–2023) and the
four anomaly detection model evaluation metrics (Precision, Recall, F1) originate from my
independent ML research project:

**[anomaly-detection-energy-timeseries](https://github.com/suyounas/anomaly-detection-energy-timeseries)**

That project implements and evaluates four unsupervised/classical anomaly detection
approaches — LSTM Autoencoder, Transformer Encoder (built from scratch in PyTorch),
Isolation Forest, and DBSCAN — against a 3-sigma statistical rolling threshold baseline.

This repository takes that same dataset and research output and asks a different
question: **how would a BI team make this analysis available, governed, and reusable
for non-technical stakeholders at scale?** That is the job of a semantic model, and it
is a fundamentally different skill from building the ML models themselves.

---

## 2. Why a Star Schema (Not a Single Flat Table)

A flat table (one row per date with every metric as a column) would be the fastest way
to get a chart on screen, but it does not scale and does not match how BI teams actually
work. Specific design decisions:

**Two fact tables, not one.** `FactEnergyPrices` is at daily grain (every commodity, every
day). `FactModelPredictions` is at *event* grain (only rows where a model flagged a
potential anomaly). Mixing these into a single fact table would force a join key explosion
(every day × every model × every commodity) for data that is mostly empty — five models
across six years of trading days is over 10,000 rows of which fewer than 150 are ever
"flagged". Splitting them keeps both tables lean and each query fast.

**Dimension tables are deliberately narrow.** `DimAnomalyModel` stores the model's
*static* evaluation metrics (Precision/Recall/F1 from the offline Python ablation study)
as dimension attributes, not measures — because they don't change per-row, they describe
the model itself. This is a common semantic modelling pattern: anything that doesn't vary
at fact grain belongs in the dimension, not recomputed via DAX at query time.

**DateKey as an integer (YYYYMMDD), not a date type, for the join key.** This is the
standard Kimball-style pattern for Power BI — integer joins are faster than datetime joins,
and the `Date` column is retained separately in `DimDate` for display and the model's
`Mark as Date Table` setting.

---

## 3. The "Ground Truth" Anomaly Label — Why It's Handled Carefully

The underlying research is explicitly **unsupervised**: no anomaly labels are used during
model training. The `IsAnomalyActual` field in `FactEnergyPrices` is a 3-sigma statistical
threshold applied to daily returns, computed *after the fact*, purely for **evaluation**
purposes — comparing how well each unsupervised model's flagged events line up with a
simple, interpretable, independent reference point.

This distinction matters and is documented explicitly so anyone reviewing the model
(or asking about it in an interview) understands that the semantic model does not
quietly reintroduce supervision into an unsupervised research pipeline — it adds an
evaluation layer on top, which is standard practice.

---

## 4. Relationship Cardinality and Cross-Filter Direction

All five relationships in the model are **one-to-many, single direction** (the standard
default for star schemas):

| From (one) | To (many) | Cross-filter direction |
|---|---|---|
| DimDate | FactEnergyPrices | Single |
| DimDate | FactModelPredictions | Single |
| DimCommodity | FactEnergyPrices | Single |
| DimCommodity | FactModelPredictions | Single |
| DimAnomalyModel | FactModelPredictions | Single |

Single-direction filtering (rather than bidirectional) is the deliberate, recommended
default — it avoids ambiguous filter propagation paths and keeps the model performant as
it scales. Bidirectional filtering is only introduced when a specific report visual
genuinely requires it, and even then only after checking it doesn't create circular
ambiguity with other relationships.

---

## 5. What I Would Do Differently With a Real Operational Data Source

This repository uses CSVs reconstructed from public price history as a stand-in for what,
in a live BI environment, would be a direct connection to an operational system (a market
data feed, a data warehouse, or a Dataflow). If I were building this against SSE's actual
Transmission Digital data estate, the practical differences would be:

- Replace static CSV import with a live or scheduled-refresh **DirectQuery / Import
  hybrid** connection appropriate to data freshness requirements
- Add **incremental refresh** policies on the fact tables, partitioned by `DateKey`, so
  only new days are reprocessed rather than reloading the full history each refresh
- Apply **row-level security (RLS)** roles if different stakeholder groups should see
  different commodity or regional slices
- Move business logic that's currently in DAX measures (e.g. the 3-sigma threshold
  definition) into a documented, version-controlled **data dictionary**, agreed with the
  data engineering team, rather than embedded only in the model

---

## 6. Tools Used

- **Python (pandas, NumPy)** — generation and shaping of the star schema CSVs
- **Power BI Desktop** — semantic model build, relationships, DAX measures
- **DAX** — all measures in `/measures/dax_measures.md`
- Source ML research: **PyTorch**, **scikit-learn** (see linked anomaly detection repo)
