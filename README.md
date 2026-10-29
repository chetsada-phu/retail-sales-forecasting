# Retail Sales Forecasting
**Chetsada Phummee** | Python, LightGBM, Ridge, seasonal models

A 90-day sales forecasting study using the Kaggle [Store Item Demand Forecasting Challenge](https://www.kaggle.com/competitions/demand-forecasting-kernels-only). Compare six methods across 500 store-item series and 913,000 historical records, then produce a competition-format `submission.csv` with 45,000 rows.

## Read the notebook
[Retail_Sales_Forecasting.ipynb](Retail_Sales_Forecasting.ipynb)

This is my portfolio adaptation of an earlier technical assessment. It retains the model implementations, references, and evaluation caveats. It is not an official GoSoft project or endorsement.

## Run on Kaggle
1. Create a notebook attached to the competition data and import this notebook.
2. Run the setup cell if required, then Run All / Save & Run All.
3. The final artifact is `/kaggle/working/submission.csv`, containing `id,sales` in test-ID order. Other diagnostic files are also written to the working directory.

## Run locally
Use Python 3.11+ (the reference run used Python 3.13.7). From this repository root:
```sh
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```
Download the competition data to `data/`, then open the notebook and Run All. Local artifacts go to `outputs/`. The dataset is not included on GitHub. Packages or hardware can affect exact reproduction.

## Evaluation and recorded results
Eight expanding-window origins across 2015 and 2016, each predicting 90 days; select the lowest mean local validation MAE. January-March 2017 is a diagnostic comparison, not an untouched holdout.

| Method | Mean validation MAE |
|---|---:|
| Weekly naive | 10.915 |
| Annual 364-day | 8.485 |
| Seasonal multiplicative | 6.307 |
| Ridge calendar | 6.247 |
| LightGBM | 6.152 |
| Fixed 50:50 LightGBM + seasonal blend | **5.939** |

The blend's recorded mean validation MAE is 3.46% below standalone LightGBM. Sales lags and shifted rolling features are checked for future-data leakage. These results are local MAE, not Kaggle leaderboard scores.

## Verification of this edition
The public notebook was executed end to end locally on 29 October 2026, with the package-installation cell skipped because the required libraries were already installed. The rerun produced mean validation MAE **5.938877** for the blend and **6.151638** for LightGBM. The generated CSV passed checks for exactly 45,000 rows, columns `id,sales`, unique IDs matching the competition test data, and finite nonnegative predictions. Kaggle-style mounted-directory discovery and rejection of ambiguous dataset matches were also checked locally. This does not claim a fresh execution on Kaggle or a new submission.

## Reported Kaggle submission
The author's screenshot records `notebook0495256d8d - Version 3`, completed **after the deadline**, with Public Score **14.01855** and Private Score **12.76441**. Exact correspondence with this repository's notebook has not been verified. These are not claimed as reproduced results, rank, or official competition placement.

## Limits
Validation was reused during development after 2017 diagnostics had been inspected. The seasonal trend switches from a linear branch in validation to quadratic fitting with the longer final history. Independent confirmation requires a new untouched period. No 2018 actuals, prediction intervals, promotion/price/stock data, or replenishment-cost evaluation are available. Observed sales are not necessarily unconstrained demand.

## Attribution
Data: Kaggle competition, subject to its terms. Method references: Hyndman & Athanasopoulos, *Forecasting: Principles and Practice*; LightGBM and scikit-learn documentation. The notebook also credits Ashish Sinha's Store Prediction kernel as an exploration reference; SeasonalMultiplicative is a local adaptation, not a copied/reproduced Kaggle submission. See the notebook's full reference list.
