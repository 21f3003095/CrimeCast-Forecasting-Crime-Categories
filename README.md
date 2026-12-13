# CrimeCast: Crime Category Prediction

**A machine learning project for classifying crime incidents using historical data.**

[![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)](https://www.python.org/)
[![Scikit-learn](https://img.shields.io/badge/Machine%20Learning-Scikit--learn-orange?logo=scikitlearn)](https://scikit-learn.org/)

## Overview

CrimeCast explores the use of machine learning to predict crime categories from historical incident records. The dataset contains information about incident dates and locations, victim demographics, premises, weapons, and case status.

The project covers exploratory data analysis, data preprocessing, feature preparation, classification model development, and model evaluation.

## Problem Statement

Given the available attributes of a reported incident, build and evaluate classification models that predict its crime category.

The main objectives are to:

- Explore patterns and relationships in the crime dataset.
- Prepare numerical and categorical features for modelling.
- Handle missing values and encode categorical variables.
- Train and compare classification algorithms.
- Evaluate predictions using appropriate classification metrics.

## Dataset

The repository includes the following files:

| File | Purpose |
|---|---|
| `train.csv` | Training data, including the target variable. |
| `test.csv` | Records for which crime categories are to be predicted. |
| `sample.csv` | Sample/reference data supplied with the project. |

**Target variable:** `Crime_Category`

Features include incident location and timing, geographic area, victim age and sex, modus operandi, premise details, weapon information, and case status.

## Workflow

1. **Data loading** – Read the supplied CSV files.
2. **Exploratory analysis** – Inspect feature types, distributions, and missing values.
3. **Preprocessing** – Prepare numerical and categorical data and handle missing values.
4. **Feature preparation** – Encode categorical variables for model input.
5. **Model development** – Train and compare classification algorithms.
6. **Evaluation** – Review accuracy, classification reports, and confusion matrices.
7. **Prediction** – Generate predictions for the test data.

## Models explored

The notebook includes experiments with:

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier
- K-Nearest Neighbors
- Support Vector Classifier

## Technology

- **Language:** Python
- **Data handling:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Machine learning:** Scikit-learn
- **Environment:** Jupyter Notebook / Google Colab

## Repository Structure

```text
CrimeCast-Forecasting-Crime-Categories/
├── README.md
├── notebook-t22024.ipynb
├── train.csv
├── test.csv
└── sample.csv
```

## Getting Started

Clone the repository:

```bash
git clone https://github.com/21f3003095/CrimeCast-Forecasting-Crime-Categories.git
cd CrimeCast-Forecasting-Crime-Categories
```

Install the main dependencies:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn scipy jupyter
```

Open `notebook-t22024.ipynb` in Jupyter Notebook or Google Colab. Update the dataset paths in the notebook to match the location of the CSV files before running it.

## Evaluation

The notebook uses accuracy, precision, recall, F1-score, classification reports, and confusion matrices to assess model performance. No single performance figure is stated here because results should be taken from a reproducible run of the notebook.

## Responsible Use

Crime classification is an analytical prediction task. Model outputs should not be treated as proof of individual behavior or used as the sole basis for law-enforcement decisions. Historical data can contain gaps and biases that affect predictions.

## Author

**Rishav Sagar** · [GitHub](https://github.com/21f3003095)
