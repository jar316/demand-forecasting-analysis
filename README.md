# Demand Forecasting: Bike Sharing Usage

## What this project is about
This project looks at historical bike rental data to understand demand patterns
and build simple forecasts that are actually useful for planning.

The goal isn’t to predict demand perfectly. It’s to answer a more practical question:
**does adding basic structure (like seasonality) meaningfully improve planning accuracy
over naive assumptions?**

---

## The data
The dataset contains daily bike rental counts over multiple years.
Each row represents the total number of rentals for a single day.

This is a good fit for planning problems because demand:
- varies over time
- shows clear seasonal patterns
- directly impacts staffing, capacity, and operations

---

## How the analysis works

### 1. Explore the data
I started by plotting daily demand over time to understand:
- overall trend
- seasonality
- variability

This confirmed strong weekly patterns, which guided the forecasting approach.

### 2. Define the forecasting problem
The task is to forecast daily demand over a short future window
using only information available at the time.

The data is split chronologically so future information never leaks into training.

### 3. Build simple forecast baselines
Two forecasts are compared:

- **Naive baseline**  
  Assumes future demand equals the most recent observed value.

- **Weekly seasonal baseline**  
  Uses historical average demand by day of week.

Forecasts are evaluated using mean absolute error (MAE) on a holdout period.

---

## Key takeaway
Accounting for weekly seasonality significantly improves forecast accuracy
compared to a naive baseline.

This shows that **simple, explainable assumptions capture most of the signal needed
for planning**, without introducing unnecessary complexity.

---

## Why this matters
For operational planning, slightly better accuracy is useful,
but interpretability and reliability matter more.

This analysis shows that:
- basic seasonality is high-leverage
- complex models aren’t always justified
- disciplined baselines are often good enough

---

## Limitations
These forecasts are meant for directional planning, not exact prediction.
They work best when demand follows historical patterns and break down when behavior
changes in ways the data can’t capture.

---

## Tools used
- Python (pandas, matplotlib)
- JupyterLab

---

## Project structure

