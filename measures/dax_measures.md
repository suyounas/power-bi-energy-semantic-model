# DAX Measures — Energy Market Anomaly Detection Semantic Model

All measures below are organised into a display folder structure when implemented in Power BI Desktop (Model view → right-click measure → "Display folder"). Suggested folders shown as comments.

---

## 📁 Folder: 01 Price Metrics

```dax
Avg Close Price = 
AVERAGE ( FactEnergyPrices[ClosePrice] )
```

```dax
Min Close Price = 
MIN ( FactEnergyPrices[ClosePrice] )
```

```dax
Max Close Price = 
MAX ( FactEnergyPrices[ClosePrice] )
```

```dax
Price Range = 
[Max Close Price] - [Min Close Price]
```

```dax
Latest Close Price = 
CALCULATE (
    SELECTEDVALUE ( FactEnergyPrices[ClosePrice] ),
    FILTER (
        ALL ( DimDate ),
        DimDate[DateKey] = MAX ( FactEnergyPrices[DateKey] )
    )
)
```

---

## 📁 Folder: 02 Returns and Volatility

```dax
Avg Daily Return = 
AVERAGE ( FactEnergyPrices[DailyReturn] )
```

```dax
Avg Daily Return % = 
FORMAT ( [Avg Daily Return], "0.00%" )
```

```dax
Annualised Volatility = 
AVERAGE ( FactEnergyPrices[Roll30VolPct] )
```

```dax
Max Volatility Spike = 
MAX ( FactEnergyPrices[Roll30VolPct] )
```

-- Demonstrates time intelligence: compares current period volatility to prior period
```dax
Volatility vs Prior Month = 
VAR CurrentVol = [Annualised Volatility]
VAR PriorVol =
    CALCULATE (
        [Annualised Volatility],
        DATEADD ( DimDate[Date], -1, MONTH )
    )
RETURN
    CurrentVol - PriorVol
```

```dax
YoY Price Change % = 
VAR CurrentPrice = [Avg Close Price]
VAR PriorYearPrice =
    CALCULATE (
        [Avg Close Price],
        SAMEPERIODLASTYEAR ( DimDate[Date] )
    )
RETURN
    DIVIDE ( CurrentPrice - PriorYearPrice, PriorYearPrice )
```

---

## 📁 Folder: 03 Anomaly Detection — Ground Truth (Statistical)

-- Count of days flagged as anomalous by the 3-sigma evaluation threshold
-- (Note: this label is for EVALUATION only — never used during model training,
--  preserving the unsupervised principle of the underlying research)
```dax
Total Anomaly Days (Actual) = 
SUM ( FactEnergyPrices[IsAnomalyActual] )
```

```dax
Anomaly Rate % (Actual) = 
DIVIDE (
    [Total Anomaly Days (Actual)],
    COUNTROWS ( FactEnergyPrices )
)
```

```dax
Avg Z-Score = 
AVERAGE ( FactEnergyPrices[ZScore] )
```

```dax
Max Absolute Z-Score = 
MAXX (
    FactEnergyPrices,
    ABS ( FactEnergyPrices[ZScore] )
)
```

---

## 📁 Folder: 04 Anomaly Detection — Model Performance

```dax
Total Flagged Anomalies = 
COUNTROWS ( FactModelPredictions )
```

```dax
Avg Anomaly Score = 
AVERAGE ( FactModelPredictions[AnomalyScore] )
```

-- Model precision/recall/F1 are static evaluation metrics stored in DimAnomalyModel
-- (computed offline from the Python ablation study — see /docs/methodology.md)
```dax
Selected Model F1 Score = 
SELECTEDVALUE ( DimAnomalyModel[F1Score] )
```

```dax
Selected Model Precision = 
SELECTEDVALUE ( DimAnomalyModel[Precision] )
```

```dax
Selected Model Recall = 
SELECTEDVALUE ( DimAnomalyModel[Recall] )
```

-- Dynamic title for visuals that changes based on slicer selection
```dax
Model Comparison Title = 
VAR SelectedModel = SELECTEDVALUE ( DimAnomalyModel[ModelName], "All Models" )
RETURN
    "Anomaly Detection Performance — " & SelectedModel
```

```dax
Best Performing Model = 
CALCULATE (
    SELECTEDVALUE ( DimAnomalyModel[ModelName] ),
    DimAnomalyModel[IsBestPerformer] = TRUE
)
```

---

## 📁 Folder: 05 KPIs and Status Indicators

-- Demonstrates conditional formatting logic pattern commonly used in BI dashboards
```dax
Volatility Status = 
VAR CurrentVol = [Annualised Volatility]
RETURN
    SWITCH (
        TRUE (),
        CurrentVol > 100, "🔴 Extreme",
        CurrentVol > 60, "🟡 Elevated",
        CurrentVol > 0, "🟢 Normal",
        "⚪ No Data"
    )
```

```dax
Days Since Last Anomaly = 
VAR LastAnomalyDate =
    CALCULATE (
        MAX ( DimDate[Date] ),
        FactEnergyPrices[IsAnomalyActual] = 1
    )
VAR MaxDate = MAX ( DimDate[Date] )
RETURN
    DATEDIFF ( LastAnomalyDate, MaxDate, DAY )
```

---

## Design Notes — Why These Measures Were Chosen

This measure set was deliberately built to demonstrate the specific competencies listed in the SSE Lead Data Analyst job description:

| JD Requirement | Measures demonstrating it |
|---|---|
| Expert Power BI semantic modelling | Full star schema with documented relationships (see `/docs/schema-diagram.md`) |
| Define business logic, data definitions, measures and transformations | Every measure documented above with business rationale |
| Time intelligence (implicit BI skill expectation) | `YoY Price Change %`, `Volatility vs Prior Month` using `DATEADD`/`SAMEPERIODLASTYEAR` |
| Translate ambiguous questions into clear data requirements | `Volatility Status` — translates a continuous metric into a business-readable category |
| Work with complex, fragmented data sources | Two commodities (WTI, Henry Hub) on different native scales unified into one fact table |
