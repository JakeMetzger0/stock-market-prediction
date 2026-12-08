# Predicting S&P 500 Market Direction with Machine Learning

Jake Metzger | ECON 3015A: Programming for Economics and Analytics  
Cal Poly San Luis Obispo | Fall 2026

## Project Overview

Can historical stock market data predict whether the S&P 500 will close higher on the following trading day? Can incorporating recent price movements improve the performance of a machine learning model?

I selected this project because of my interest in investing and financial markets. Investors make decisions under uncertainty, and a model that identifies meaningful predictive patterns could help inform those decisions. My goal was to distinguish a model that appears accurate from one that provides information beyond a simple market benchmark.

## Data and Methodology

The analysis uses a fixed, instructor-provided dataset of 9,282 daily S&P 500 observations from January 2, 1990, through November 9, 2026, originally sourced from Yahoo Finance. The five original predictors are the daily opening price, closing price, high, low, and trading volume. The outcome is 1 when the following trading day's closing price is higher and 0 otherwise.

I used Python, pandas, and a Random Forest classifier containing 30 decision trees. The model was evaluated using an expanding-window historical backtest, beginning with 6,000 training observations and testing subsequent blocks of up to 750 observations. The final evaluation covered 3,281 trading days.

Performance was measured using precision (the proportion of predicted increases that actually occurred) and accuracy (the proportion of all predictions that were correct). An always-up benchmark was included because the market rises on more than half of the test days.

## My Contribution

Building on the classroom starter notebook, I tested two alternative minimum-split settings for the Random Forest and investigated whether adding information about short-term price movements could improve predictions.

For the final extension, I implemented a five-day closing-price ratio: the current closing price divided by the average closing price of the preceding five trading days. A value above 1 means the market is trading above its recent average. A value below 1 means the opposite.

I compared the extended model with a matched baseline that used the same training observations, testing dates, and model settings. I also checked the construction of the outcome variable and the new predictor, and checked that both models used identical test outcomes.

## Results

| Model | Precision | Accuracy |
| --- | ---: | ---: |
| Original baseline (minimum split 100) | 53.73% | 46.48% |
| Minimum split 50 | 52.66% | 46.66% |
| Minimum split 200 | 53.38% | 46.45% |
| Matched baseline | 50.79% | 45.99% |
| Five-day ratio extension | 52.26% | 46.24% |
| Always-up benchmark | 54.13% | 54.13% |

![Bar chart comparing model precision and accuracy](results.png)

Neither alternative minimum-split setting improved precision over the original baseline. Adding the five-day ratio improved precision by 1.47 percentage points relative to the matched baseline. The extended model still fell short of the always-up benchmark.

## Conclusions and Limitations

The results suggest that historical price and volume data provide limited predictive value under the model tested. While the additional predictor improved the matched comparison, the results do not establish that the model can reliably outperform a simple benchmark.

The economic implication is that a precision score above 50% is not sufficient evidence of useful market forecasting. A meaningful evaluation must account for how often the market rises and compare results against an appropriate alternative.

The analysis does not incorporate external economic factors, such as interest rates, inflation, corporate earnings, or unexpected news. Precision and accuracy also do not measure investment profitability, since return magnitudes, trading costs, and execution timing are not modeled. Future work could incorporate additional economic indicators, evaluate different market conditions, and test investment returns.

## Project Resources

- [Final Jupyter Notebook](stock_market_prediction.ipynb)
- [Yahoo Finance: S&P 500 historical data](https://finance.yahoo.com/quote/%5EGSPC/history/)
- [Scikit-learn: Random Forest Classifier](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html)
- [Pandas documentation](https://pandas.pydata.org/docs/)

### Acknowledgments

This project builds on the original course-selected project, "Can You Predict the Stock Market?" (`market_prediction.ipynb`), and the instructor-provided `ECON_3015A_Stock_Market_Baseline_Starter.ipynb`. The extension is an investigation of an additional predictor within the simplified classroom model, not a claim of an original machine learning method. AI assistance with code and analysis is documented in the final notebook.

Completed as part of ECON 3015A at California Polytechnic State University, San Luis Obispo.
