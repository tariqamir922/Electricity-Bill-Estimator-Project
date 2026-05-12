# Electricity Bill Estimator — Logistic Regression

## Overview
This project predicts whether household electricity usage results in a **High Bill** or **Low Bill** using a Logistic Regression classification model.

It demonstrates a complete machine learning pipeline from data preprocessing to evaluation and visualization.

---

## Dataset
**Source File:** `energydata_complete.csv`

The dataset includes:
- Appliance energy consumption
- Indoor & outdoor temperature/humidity
- Weather conditions (wind speed, etc.)
- Time-based features (hour, day, weekend)

---

## Objective
Classify electricity consumption into:
- **0 → Low Electricity Bill**
- **1 → High Electricity Bill**

---

## Features Used
- Average Temperature
- Average Humidity
- Hour of Day
- Day of Week
- Weekend Indicator
- Appliance Energy Consumption
- Outdoor Temperature
- Outdoor Humidity
- Wind Speed

---

## Machine Learning Pipeline

### 1. Data Preprocessing
- Handling datetime features
- Feature extraction (hour, weekday, weekend)
- Missing value handling (if any)

### 2. Feature Engineering
- Average temperature & humidity
- Time-based encoding
- Energy usage aggregation

### 3. Train-Test Split
- 80% training
- 20% testing

### 4. Model
- StandardScaler for normalization
- Logistic Regression classifier

### 5. Validation
- Stratified 5-Fold Cross Validation

---

## Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC Score

---

## Visualizations
- Confusion Matrix
- ROC Curve
- Cross-validation performance
- Feature impact analysis

---

## Technologies
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

---

## Project Structure
electricity-bill-estimator/
├── electricity_bill_estimator.py
├── energydata_complete.csv
├── electricity_bill_report.png
└── README.md

---

## Author
TARIQ AMIR


## Installation

```bash
pip install -r requirements.txt
```

## Run the Project

```bash
jupyter notebook
```

## Project Output

![Report](electricity_bill_report.png)

## Future Improvements

- Deploy as a web application
- Improve prediction accuracy
- Add real-time electricity usage monitoring

## License

This project is licensed under the MIT License.
