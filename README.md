# Estimating Price Elasticities for Chicken Demand

This project analyzes how disposable income and the prices of chicken, beef, and pork affect chicken consumption in the United States.

A log-log multiple linear regression model is used to estimate income and price elasticities, evaluate model performance, perform hypothesis tests, and visualize the main economic relationships.

## Project Structure

```text
chicken-price-elasticity-analysis/
├── data/
│   └── chicken.csv
├── notebooks/
│   └── price_elasticity_analysis.ipynb
├── .gitignore
├── README.md
└── requirements.txt
## Dataset

The dataset contains 23 annual observations for the United States from 1960 to 1982.

The variables are:

- `consum`: Chicken consumption per capita
- `income`: Disposable income per capita
- `pchick`: Real price of chicken
- `pbeef`: Real price of beef
- `ppork`: Real price of pork

## Methodology

The original multiplicative demand model is transformed into a log-log linear regression model.

The analysis includes:

- Exploratory data analysis
- Original-scale and log-log visualizations
- Multiple linear regression
- Income and price elasticity estimation
- Prediction of chicken demand
- Model performance evaluation
- Single and multiple coefficient hypothesis tests
- Confidence interval estimation
- Comparison of simple and multiple regression models

## Main Results

- R-squared: approximately `0.982`
- Adjusted R-squared: approximately `0.978`
- Income elasticity: approximately `0.343`
- Chicken price elasticity: approximately `-0.505`
- Predicted chicken consumption for the specified scenario: approximately `63.43 lb per capita`

The results suggest that disposable income has a significant positive effect on chicken consumption, while the estimated chicken-price elasticity is negative and consistent with the law of demand.

## Installation

Clone the repository and install the required packages:

```bash
pip install -r requirements.txt
Usage

Open the following notebook in VS Code or Jupyter:

notebooks/price_elasticity_analysis.ipynb

Run all cells from top to bottom to reproduce the analysis.

Author

Nasrin Kefayat