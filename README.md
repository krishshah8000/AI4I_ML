# AI4I Predictive Maintenance using Machine Learning

## Overview

This project focuses on predicting machine failures using the **AI4I 2020 Predictive Maintenance Dataset**. The objective is to build and evaluate machine learning models that can identify potential failures before they occur, enabling proactive maintenance and reducing downtime in industrial environments.

The project includes data preprocessing, exploratory data analysis (EDA), feature engineering, model training, evaluation, and prediction on unseen data.

---

## Dataset

- **Dataset:** AI4I 2020 Predictive Maintenance Dataset
- **Target Variable:** `Machine failure`
- **Problem Type:** Binary Classification

### Features Used

- Type
- Air Temperature [K]
- Process Temperature [K]
- Rotational Speed [rpm]
- Torque [Nm]
- Tool Wear [min]

Depending on the experiment, highly correlated features may be removed before training.

---

## Project Workflow

1. Data Loading
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis (EDA)
4. Correlation Analysis
5. Train-Test Split
6. Model Training
7. Model Evaluation
8. Prediction on New Data
9. Model Saving

---

## Machine Learning Models

The repository contains experiments with models such as:

- Logistic Regression (H2O GLM)
- Additional models for comparison (where supported)

---

## Evaluation Metrics

Model performance is evaluated using:

- Accuracy
- AUC (Area Under ROC Curve)
- Confusion Matrix
- Precision
- Recall
- F1-Score

---

## Technologies Used

- Python
- Jupyter Notebook
- H2O.ai
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

---

## Repository Structure

```
AI4I_ML/
│── h2o.ipynb                # Main notebook
│── ai4i.csv                 # Dataset
│── saved_models/            # Trained models (if included)
│── requirements.txt         # Dependencies
│── README.md
```

---

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/krishshah8000/AI4I_ML.git
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Launch Jupyter Notebook:

```bash
jupyter notebook
```

4. Open `h2o.ipynb` and run the cells sequentially.

---

## Results

The trained models are evaluated on a held-out test dataset using standard classification metrics. Performance comparisons help identify suitable approaches for predictive maintenance tasks.
Also give external csv file for predicting and save result in that file also(File:ai4i_predictions)
---

## Future Improvements

- Hyperparameter tuning
- Ensemble learning methods
- XGBoost (when supported by the H2O environment)
- Cross-validation
- Model deployment as a web service or API

---

## Author
KRISH SHAH

**Krish Shah**

GitHub: https://github.com/krishshah8000
