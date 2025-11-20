# 🔋 Battery Degradation Modelling

A complete pipeline for battery health analysis, degradation modelling, and predictive forecasting using Python and machine learning.

## 📘 Overview

This project implements a 12-step, end-to-end analytical framework designed to:

- Understand lithium-ion battery behaviour
- Quantify degradation across operating cycles
- Predict future performance using ML models
- Identify failure mechanisms and end-of-life thresholds

It supports real-world battery test datasets, performs full diagnostics, and generates actionable insights for:

- Cycle life prediction
- State of Health (SoH) estimation
- Efficiency and C-rate analysis
- Data-driven battery performance evaluation

## 🧩 Key Features

### 1. Automated Data Processing
- Smart file detection & automatic dataset loading
- Schema validation + column consistency checks
- Multi-session dataset merging
- Full data quality reporting (missing values, invalid rows, duplicates)

### 2. Exploratory & Statistical Analysis
- Univariate & bivariate variable exploration
- Distribution analysis (Voltage, Current, Capacity, Energy, Temperature)
- Operational limit compliance checks (Voltage 2.9–4.2V, C-rate)

### 3. Charge/Discharge Phase Separation
- Current-based classification into:
  - Charging (I > 0)
  - Discharging (I < 0)
  - Rest (I = 0)
- Independent study of charge vs discharge performance

### 4. Capacity & Efficiency Analysis
- Per-cycle charge and discharge capacity calculation
- Coulombic efficiency computation
- Identification of phase-specific degradation patterns

### 5. C-Rate Normalization & Impact Study
- C-rate = Current / Nominal Capacity
- Stress-level analysis (2C–3C operation)
- Rate capability and performance evaluation

### 6. Predictive Machine Learning Models
- Polynomial Regression (Degree 1–3)
- Forecasting future capacity up to 150+ cycles
- High model accuracy (R² up to 0.97)

### 7. State of Health (SoH) Framework
- Baseline SoH from first 5 stable cycles
- Cycle-wise SoH computation
- End-of-life (80% threshold) detection

### 8. Visualization Dashboard
- Voltage–capacity curves colored by cycle
- Capacity fade and degradation trends
- Efficiency profiles
- C-rate relationships

### 9. Comprehensive Reporting
- Failure diagnosis & degradation mechanism analysis
- Technical + business impact assessment
- Final conclusions & recommendations

## 🛠️ Technologies Used

- **Python**
- **Pandas, NumPy**
- **Matplotlib, Seaborn**
- **Scikit-learn**
- **Statistical diagnostics & EDA tools**

## 🎯 Use Cases

- Battery R&D laboratories
- Electric vehicle (EV) battery evaluation
- Energy storage system (ESS) analysis
- Predictive maintenance + fleet analytics
- Manufacturing QA/QC validation
- Academic + industrial research

## 📌 Summary

This project delivers a complete analytical ecosystem for battery health modelling — covering everything from data ingestion, phase separation, C-rate analysis and efficiency tracking to machine-learning-based degradation forecasting and SoH estimation.
