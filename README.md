# Machine Learning Portfolio

**English** | [العربية](README.ar.md)

Three end-to-end machine learning projects: one classification, one regression, one clustering. Each lives in its own repository with an executed notebook, a reusable `src/` script, saved results and a short methodology note. This repository is the entry point.

## Projects at a glance

| # | Project | Task | Best model | Real result | Repo |
| --- | --- | --- | --- | --- | --- |
| 1 | Bank term deposit prediction | Classification | Gradient boosting | ROC-AUC 0.814, PR-AUC 0.495 (baseline 0.113). Top 10% of scored clients holds 47% of all subscribers (4.7x lift). | [bank-term-deposit-prediction](https://github.com/Ibrahim-Al-Jid/bank-term-deposit-prediction) |
| 2 | Audi used-car price prediction | Regression | Gradient boosting (tuned) | MAE about GBP 1,570 (6.9% average error) on held-out cars. Guessing the median price gives GBP 8,340. | [audi-car-price-prediction](https://github.com/Ibrahim-Al-Jid/audi-car-price-prediction) |
| 3 | BigMart customer segmentation | Clustering | K-Means (k = 5) | 5 business segments, silhouette 0.280. Grocery stores hold 12.6% of rows but 1.9% of revenue. | [bigmart-customer-segmentation](https://github.com/Ibrahim-Al-Jid/bigmart-customer-segmentation) |

Numbers are taken from each repository's own results. Each project explains how the metric was measured and where it is weak.

## What the projects have in common

- **No leakage.** Scaling and encoding happen inside a scikit-learn `Pipeline`, fitted on training data only.
- **Honest evaluation.** Data is split before anything is fitted, models are compared with cross-validation, and the test set is used once. Every regression and classification result comes with a baseline.
- **Metrics that match the problem.** PR-AUC and lift for an imbalanced campaign, pounds of error for prices, silhouette plus business profiles for clusters.
- **Real data problems fixed, not hidden.** Examples: a feature that is only known after the outcome was excluded, outlier trimming that deleted the expensive cars was removed, impossible zeros were treated as missing.
- **Reproducible.** Each repository has `requirements.txt`, a script that regenerates the results, and an English and Arabic README.

## Skills shown

Data cleaning and auditing, feature engineering, pipelines, cross-validation, hyperparameter search, imbalanced classification, threshold choice from business economics, regression with a log target, PCA, K-Means, DBSCAN, error analysis and communicating results.

Tools: Python, pandas, NumPy, scikit-learn, Matplotlib, Seaborn, Jupyter.

## Also on this profile

- [power-bi-analytics-portfolio](https://github.com/Ibrahim-Al-Jid/power-bi-analytics-portfolio): five Power BI projects with cleaned data, DAX measures and dashboards.

## About

Maintained by [Ibrahim Hamdy](https://github.com/Ibrahim-Al-Jid). [Zeinab Ahmed](https://github.com/ZeinbAhmed21) is a collaborator on this repository.

New projects get added here as they are finished. Released under the [MIT License](LICENSE).
