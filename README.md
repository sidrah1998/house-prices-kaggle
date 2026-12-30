# house-prices-kaggle

# House Prices: what makes a home sell for more?

Predicting what 1,459 houses in Ames, Iowa sold for, using Kaggle's
[House Prices competition](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques).

**Kaggle score: 0.11261**, down from 0.14068 on my earlier version (lower is better).

## What I did
- Explored which features move with price the most
- Turned quality ratings into scores (ordinal encoding) and filled in missing values
- Added a total square footage column
- Compared regression, XGBoost, CatBoost and TabPFN
- Combined Lasso, CatBoost, SVR and LightGBM with a Ridge stack
- Tested on 10 splits, so one lucky split couldn't fool me

## What I found
- Total square footage has a stronger link to price (0.78) than living area alone (0.71)
- Using all the columns helped much more than stacking the models
- The cheapest houses are the hardest to predict, off by about 17%

## Files
- `houseprice-26-improved.ipynb`: the full notebook, with charts and results

## Tools
Python, pandas, scikit-learn, XGBoost, CatBoost, LightGBM, TabPFN

The Ridge stack idea comes from the 2nd place PetFinder solution by [kaggler-ja] Wodori.
