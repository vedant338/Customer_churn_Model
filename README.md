# Customer Churn Prediction on E-commerce Events

Predicts which recent buyers will **not buy again in the next 14 days**, using about 110M events (5.3M users) from October and November 2019.

## Data
[eCommerce behavior data from multi category store](https://www.kaggle.com/datasets/mkechinov/ecommerce-behavior-data-from-multi-category-store) (REES46). The data is not included in this repo.

## Method
- DuckDB converts the CSV files to Parquet and builds the features.
- Each example is a user who bought in the 14 days before a cutoff date. Features use only events before the cutoff.
- Time-based split, with cutoffs of 18 Oct (train), 1 Nov (validation) and 15 Nov (test).
- Models: recency rule, logistic regression and histogram gradient boosting, tuned over 15 settings.
- The final model is retrained on train and validation, then scored once on test.

## Results
| Model (validation) | ROC-AUC | PR-AUC (returners) | Top-10% lift |
|---|---|---|---|
| Recency rule | 0.611 | 0.286 | 1.56 |
| Logistic regression | 0.691 | 0.431 | 2.60 |
| Gradient boosting | 0.696 | 0.439 | 2.65 |

**Final test:** ROC-AUC 0.682, PR-AUC (returners) 0.425, top-10% lift 2.36.

Churn rate is 77-79%, so accuracy is not used.

What drives the predictions
Repeat buying is the strongest signal. Buyers who purchased on more days, or made more purchases, have much lower predicted churn.
Recent engagement matters. A long gap since the last visit raises risk, while more activity in the last 3 days lowers it.
Browsing volume isn't loyalty. With the other features taken into account, many views or sessions raise predicted risk. This may reflect browsing without buying, but we haven't tested that.
Broader shopping lowers risk. Buyers who explored more categories and products were predicted as more likely to return.

SHAP explains how the model behaves. It does not show cause and effect.

## Run it
Open the notebook in Google Colab and run the cells in order. A Kaggle account may be needed for the download.

## Limitations
- Only two months of data and a 14-day feature window.
- "Churn" means no purchase in 14 days, not that the customer left for good.
- The test period includes Black Friday.
## shap_summary
<img width="329" height="299" alt="shap_summary" src="https://github.com/user-attachments/assets/ead63082-7b9e-43e7-a9c6-f2fb621cac42" />

