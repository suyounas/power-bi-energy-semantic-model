# Build Guide — Creating the Power BI Semantic Model From This Repo

Follow these steps in Power BI Desktop to build the actual `.pbix` file from the CSVs
in `/data`. Estimated time: 2–3 hours for a first pass, including learning each step.

---

## Step 1 — Install Power BI Desktop

Free download: https://www.microsoft.com/en-us/power-platform/products/power-bi/downloads
(Windows only — if you're on Mac, use a Windows VM, or work through the Microsoft Learn
sandbox environment in the free learning path instead.)

---

## Step 2 — Import the Five CSVs

1. Open Power BI Desktop → **Get Data** → **Text/CSV**
2. Import each file from `/data` one at a time:
   - `DimDate.csv`
   - `DimCommodity.csv`
   - `DimAnomalyModel.csv`
   - `FactEnergyPrices.csv`
   - `FactModelPredictions.csv`
3. For each import, click **Transform Data** rather than **Load** directly — this opens
   Power Query Editor where you can verify data types before loading

---

## Step 3 — Set Correct Data Types in Power Query

This step matters for interview purposes — getting data types right is a basic but
commonly-overlooked semantic modelling hygiene step.

| Table | Column | Type |
|---|---|---|
| DimDate | DateKey | Whole Number |
| DimDate | Date | Date |
| DimDate | IsWeekend | True/False |
| FactEnergyPrices | DateKey | Whole Number |
| FactEnergyPrices | CommodityKey | Whole Number |
| FactEnergyPrices | ClosePrice, DailyReturn, Roll30Mean, Roll30Std, Roll30VolPct, ZScore | Decimal Number |
| FactEnergyPrices | IsAnomalyActual | Whole Number (kept as 0/1 flag, not boolean — common BI convention for summable flags) |
| FactModelPredictions | All Key columns | Whole Number |
| FactModelPredictions | AnomalyScore | Decimal Number |
| DimAnomalyModel | Precision, Recall, F1Score | Decimal Number |
| DimAnomalyModel | IsBestPerformer | True/False |

Click **Close & Apply** once verified.

---

## Step 4 — Mark DimDate as the Official Date Table

1. Go to **Model view** (left sidebar icon)
2. Click on the `DimDate` table → **Table tools** ribbon → **Mark as Date Table**
3. Select `Date` as the date column
4. This enables all time-intelligence DAX functions (`SAMEPERIODLASTYEAR`, `DATEADD`, etc.)
   to work correctly

---

## Step 5 — Build the Relationships (Star Schema)

In **Model view**, drag to connect:

1. `DimDate[DateKey]` → `FactEnergyPrices[DateKey]`
2. `DimDate[DateKey]` → `FactModelPredictions[DateKey]`
3. `DimCommodity[CommodityKey]` → `FactEnergyPrices[CommodityKey]`
4. `DimCommodity[CommodityKey]` → `FactModelPredictions[CommodityKey]`
5. `DimAnomalyModel[ModelKey]` → `FactModelPredictions[ModelKey]`

For each relationship, confirm in the properties panel:
- Cardinality: **One to many**
- Cross filter direction: **Single**
- Active: ✅ checked

Compare your finished model visually against `/images/star_schema_diagram.png` —
it should match the same five-table layout.

---

## Step 6 — Add the DAX Measures

1. Right-click `FactEnergyPrices` in the Fields pane → **New measure**
2. Copy each measure definition from `/measures/dax_measures.md` one at a time
3. After creating each measure, right-click it → **Display folder** → type the folder
   name from the `.md` file (e.g. "01 Price Metrics") to organise the Fields pane
4. For measures referencing `FactModelPredictions` or `DimAnomalyModel`, create them on
   those tables instead — DAX best practice is to keep a measure on the table whose data
   it primarily summarises

---

## Step 7 — Build Three Report Pages

**Page 1 — Price Overview**
- Line chart: `ClosePrice` over `Date`, split by `CommodityName`, with a slicer for
  `CommodityName`
- Card visuals: `Latest Close Price`, `Avg Daily Return %`, `YoY Price Change %`
- Add the `Roll30Mean` as a second line on the same chart to show the rolling average band

**Page 2 — Volatility & Anomaly Detection**
- Area chart: `Annualised Volatility` over time
- Scatter plot: flagged anomalies from `FactModelPredictions`, sized by `AnomalyScore`
- KPI card: `Volatility Status` with conditional formatting (red/amber/green)

**Page 3 — Model Comparison**
- Bar chart: `F1Score`, `Precision`, `Recall` by `ModelName` (from `DimAnomalyModel`)
- Highlight `Isolation Forest` as the best performer using a conditional format rule on
  `IsBestPerformer`
- Table visual: full model comparison with all four metrics

---

## Step 8 — Validate the Model

Before considering it interview-ready, check:

- [ ] All five relationships show as solid lines in Model view (not dashed/inactive)
- [ ] `DimDate` shows the calendar icon confirming it's marked as the date table
- [ ] Every measure has a clear, business-readable name (not `Measure 1`, `Measure 2`)
- [ ] At least one time-intelligence measure works correctly when tested against a slicer
- [ ] The model file is saved as `EnergyAnomalyDetection.pbix` in the repo root (add to
      `.gitignore` if the file is large — Power BI files can exceed GitHub's recommended
      size; consider Git LFS if so)

---

## What to Say in Interview About This Project

> "I wanted to close a specific gap before applying for the SSE Lead Data Analyst role —
> Power BI semantic modelling. I took the energy market dataset from my own anomaly
> detection research and built a proper star schema around it: two fact tables at
> different grains, three dimension tables, documented relationships, and about fifteen
> DAX measures including time intelligence. It's on GitHub with a full write-up of the
> design decisions — for example why I split the price data and the model predictions
> into separate fact tables rather than one wide table, and how I handled the
> evaluation-only anomaly label so it doesn't quietly reintroduce supervision into an
> unsupervised research pipeline. It's a small model, but it's built the way I'd want a
> production model built — documented, with clear grain decisions, and ready to scale."
