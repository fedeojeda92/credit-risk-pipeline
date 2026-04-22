# 🏦 Credit Risk Analysis & Data Pipeline

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python)](https://www.python.org/)
[![NumPy](https://img.shields.io/badge/NumPy-1.24%2B-orange?logo=numpy)](https://numpy.org/)
[![Pandas](https://img.shields.io/badge/Pandas-2.0%2B-informational?logo=pandas)](https://pandas.pydata.org/)
[![Seaborn](https://img.shields.io/badge/Seaborn-0.12%2B-blue?logo=seaborn)](https://seaborn.pydata.org/)

## 📌 Project Overview
This project demonstrates an end-to-end data pipeline and exploratory data analysis (EDA) for a financial institution's credit portfolio. The primary objective is to clean raw, inconsistent loan data using low-level array manipulation, and subsequently extract actionable business insights regarding default risks.

By transforming over 10,000 raw records into a machine-learning-ready dataset, this project lays the foundation for future predictive risk modeling.

## 🏗️ Project Architecture

The analysis is divided into two main phases:

### 1. Data Preprocessing (NumPy)
* **File:** `01_credit_risk_preprocessing.ipynb`
* **Focus:** Rigorous data cleaning using strictly `NumPy` for optimized array processing.
* **Key Tasks:** Missing data imputation, string-to-numeric encoding, currency conversion (USD to EUR using historical exchange rates), and matrix restructuring. 
* **Output:** A clean, standardized `10001 x 17` matrix exported as `loan-data-preprocessed.csv`.

### 2. Exploratory Data Analysis (Pandas & Seaborn)
* **File:** `02_eda_and_visualization.ipynb`
* **Focus:** Statistical analysis and visual storytelling to uncover business insights.
* **Key Tasks:** Univariate analysis of capital distribution and bivariate analysis of default rates across different geographic regions and interest rate brackets.

## 💡 Key Business Insights
- **Capital Distribution:** The portfolio heavily concentrates on loans around the median funded amount, indicating a standardized credit product appeal.
- **Geographic Risk:** Default rates are highly correlated with geographic regions. The analysis identified specific macro-regions with higher charge-off probabilities, suggesting the need for dynamic, location-based credit scoring thresholds.

## 📂 Repository Structure
```text
├── 01_credit_risk_preprocessing.ipynb  # Phase 1: Data Cleaning
├── 02_eda_and_visualization.ipynb      # Phase 2: EDA & Dataviz
├── loan-data.csv                       # Raw input data (delimiter: ';')
├── EUR-USD.csv                         # Historical exchange rate data
├── loan-data-preprocessed.csv          # Cleaned output dataset
├── loan-data-dictionary.xlsx           # Comprehensive data dictionary
└── README.md                           # Project documentation
```
## 🚀 How to Run Locally

1. Clone this repository:
   ```bash
   git clone https://github.com/fedeojeda92/credit-risk-pipeline.git

2. Ensure you have Jupyter Notebook or JupyterLab installed.

3. Install dependencies:
   pip install numpy pandas matplotlib seaborn

4. Run 01_credit_risk_preprocessing.ipynb first to generate the clean dataset.

5. Run 02_eda_and_visualization.ipynb to view the analysis and charts.