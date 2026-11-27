# Machine Learning Portfolio

**English** | [العربية](README.ar.md)

10 end-to-end machine learning projects across seven kinds of problem: classification, regression, clustering, time series, NLP, recommendation and survival analysis, plus anomaly detection, explainability and computer vision. Each lives in its own repository with code, tests or an executed notebook, saved results and an English and Arabic README. This repository is the entry point.

## Projects at a glance

| # | Project | Task | Best model | Real result | Repo |
| --- | --- | --- | --- | --- | --- |
| 1 | Bank term deposit prediction | Classification | Gradient boosting | ROC-AUC 0.814, PR-AUC 0.495 (baseline 0.113). Top 10% of scored clients holds 47% of all subscribers (4.7x lift). | [bank-term-deposit-prediction](https://github.com/Ibrahim-Al-Jid/bank-term-deposit-prediction) |
| 2 | Audi used-car price prediction | Regression | Gradient boosting (tuned) | MAE about GBP 1,570 (6.9% average error) on held-out cars. Guessing the median price gives GBP 8,340. | [audi-car-price-prediction](https://github.com/Ibrahim-Al-Jid/audi-car-price-prediction) |
| 3 | BigMart customer segmentation | Clustering | K-Means (k = 5) | 5 business segments, silhouette 0.280. Grocery stores hold 12.6% of rows but 1.9% of revenue. | [bigmart-customer-segmentation](https://github.com/Ibrahim-Al-Jid/bigmart-customer-segmentation) |
| 4 | Bike demand forecasting | Time series | Gradient boosting | 24h-ahead MAE 42.3 rentals/hour, 31% below the same-hour-last-week baseline (61.6). 1h ahead: 29.2. Six rolling-origin test windows. | [bike-demand-forecasting](https://github.com/Ibrahim-Al-Jid/bike-demand-forecasting) |
| 5 | Newsgroups text classification | NLP, 20 classes | Linear SVM, word + char TF-IDF | 71.9% accuracy, macro-F1 0.706 on a later-dated test split (chance 5.3%). The same model scores 86.2% if headers leak the answer. | [newsgroups-text-classification](https://github.com/Ibrahim-Al-Jid/newsgroups-text-classification) |
| 6 | Credit card fraud detection | Imbalanced classification / anomaly detection | LightGBM | PR-AUC 0.803 (95% CI 0.715 to 0.884) on a chronological split with 74 test frauds. Catches 76% of fraud at 0.8 precision. Not clearly better than logistic regression (0.757). | [credit-card-fraud-detection](https://github.com/Ibrahim-Al-Jid/credit-card-fraud-detection) |
| 7 | MovieLens recommender system | Recommender | Hybrid (ALS + ItemKNN + content) | NDCG@10 0.121 against 0.079 for popularity on a per-user time split. ALS and ItemKNN are statistically tied. | [movielens-recommender-system](https://github.com/Ibrahim-Al-Jid/movielens-recommender-system) |
| 8 | Dry bean classification with explainability | Multiclass classification | XGBoost + TreeSHAP | Accuracy 0.921, macro-F1 0.932 on 2,709 held-out grains. Five models are within noise of each other. SHAP and permutation importance compared. | [dry-bean-multiclass-explainability](https://github.com/Ibrahim-Al-Jid/dry-bean-multiclass-explainability) |
| 9 | Telco churn survival analysis | Survival analysis | Cox proportional hazards | Held-out C-index 0.854. On a 12-month churn label, plain classifiers rank slightly better (ROC-AUC 0.909 logistic against 0.894 Cox). | [telco-churn-survival-analysis](https://github.com/Ibrahim-Al-Jid/telco-churn-survival-analysis) |
| 10 | Fashion-MNIST with classical ML | Image classification | Histogram gradient boosting (pixels) | Test accuracy 0.894 (95% CI 0.887 to 0.900), macro-F1 0.893, no deep learning. Statistically tied with the MLP runner-up (McNemar p = 0.091). Shirt is the weak class (F1 0.694). | [fashion-mnist-classical-vision](https://github.com/Ibrahim-Al-Jid/fashion-mnist-classical-vision) |

Numbers are taken from each repository's own `results/`. Each project explains how the metric was measured and where it is weak. Where models are tied within noise, the README says so.

## What the projects have in common

- **No leakage.** Preprocessing is fitted on training data only. Time-ordered problems use time-ordered splits (rolling origin, per-user time split, chronological split) because random splits flatter the model.
- **Honest evaluation.** Data is split before anything is fitted, models are compared with cross-validation or a validation block, and the test set is scored once. Every result comes with a baseline, and the larger projects report confidence intervals or paired tests.
- **Metrics that match the problem.** PR-AUC and review-budget recall for rare fraud, NDCG@10 for rankings, concordance for survival, MAE in real units for forecasts and prices, silhouette plus business profiles for clusters.
- **Real data problems fixed, not hidden.** Examples: features known only after the outcome were excluded, headers that leak the newsgroup were removed and the leak measured (86.2% against 71.9%), impossible zeros were treated as missing.
- **Reproducible.** Each repository has `requirements.txt`, a script or notebook that regenerates the results, and English and Arabic documentation with a changelog.

## Skills shown

Data cleaning and auditing, feature engineering, pipelines, cross-validation, hyperparameter search, imbalanced classification and anomaly detection, threshold choice from business economics, regression with a log target, time-series forecasting with leak-free lags, text classification with TF-IDF, collaborative filtering and matrix factorisation, survival analysis (Kaplan-Meier, Cox, AFT), model explainability (SHAP, permutation importance), PCA, K-Means, DBSCAN, error analysis and communicating results.

Tools: Python, pandas, NumPy, scikit-learn, LightGBM, XGBoost, SHAP, lifelines, Matplotlib, Seaborn, Jupyter.

## Also on this profile

- [power-bi-analytics-portfolio](https://github.com/Ibrahim-Al-Jid/power-bi-analytics-portfolio): five Power BI projects with cleaned data, DAX measures and dashboards.

## About

Maintained by [Ibrahim Hamdy](https://github.com/Ibrahim-Al-Jid). [Zeinab Ahmed](https://github.com/ZeinbAhmed21) is a collaborator on this repository.

New projects get added here as they are finished. Released under the [MIT License](LICENSE).
