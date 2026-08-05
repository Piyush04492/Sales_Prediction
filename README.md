# Sales Prediction Using Advertising Spend

This repository contains a simple Machine Learning project that predicts product sales based on advertising spends across three media channels: **TV**, **Radio**, and **Newspaper**. 

It implements and evaluates basic regression models (**Linear Regression** and **Polynomial Regression**) using Python, scikit-learn, pandas, matplotlib, and seaborn.

---

## 📊 Dataset Overview
The project uses the classic `Advertising.csv` dataset, which contains 200 rows with the following variables:
- **TV**: Advertising spend on TV (in thousands of dollars)
- **Radio**: Advertising spend on Radio (in thousands of dollars)
- **Newspaper**: Advertising spend on Newspaper (in thousands of dollars)
- **Sales**: Sales of the product (target variable, in thousands of units)

---

## 📈 Model Performance & Results

We split the dataset into **80% training** and **20% testing** sets. The results of the models evaluated on the test set are summarized below:

| Model | Mean Absolute Error (MAE) | Root Mean Squared Error (RMSE) | $R^2$ Score |
| :--- | :---: | :---: | :---: |
| **Linear Regression (Baseline)** | 1.4608 | 1.7816 | 0.8994 |
| **Polynomial Regression (Degree 2)** | **0.5262** | **0.6426** | **0.9869** |

### Key Insights & Findings
- **Polynomial Regression (Degree 2)** significantly outperforms the baseline Linear Regression model, explaining **98.69%** of the variance in sales. This indicates substantial interaction effects (e.g., combining TV and Radio advertising spends produces synergistic effects).
- **Advertising Channel Impact** (extracted from Linear Regression coefficients):
  - **Radio Spend** has the highest relative impact per unit spend (`0.1892`).
  - **TV Spend** has a strong positive impact (`0.0447`) and dominates absolute sales volume due to higher overall budgets.
  - **Newspaper Spend** has a negligible impact (`0.0028`) on sales when TV and Radio spends are controlled.

---

## 📁 Repository Structure
```text
.
├── .gitignore               # Files and folders ignored by Git
├── Advertising.csv          # The raw dataset
├── README.md                # Project documentation
├── requirements.txt         # List of Python dependencies
└── sales_prediction.ipynb   # Jupyter Notebook containing EDA and models
```

---

## 🚀 Getting Started

### 1. Prerequisites
Make sure you have Python installed. You can install all dependencies using `pip`:

```bash
pip install -r requirements.txt
```

### 2. Run the Notebook
Launch Jupyter Notebook to view and run the analysis:

```bash
jupyter notebook
```
Open `sales_prediction.ipynb` in the Jupyter interface.
