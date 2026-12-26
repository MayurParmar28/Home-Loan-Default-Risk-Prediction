# Home-Loan-Default-Risk-Prediction
This project predicts whether a loan applicant is likely to default, using the Home Credit Default Risk dataset (307K applications and 6 supplementary tables, about 58M rows in total).

It covers data cleaning, EDA, client-level feature engineering with memory-efficient processing, and a comparison of 6 classification models. Tuned LightGBM performed best, with 0.782 ROC-AUC and 68% recall. SHAP analysis shows that external credit scores are the strongest predictors of default.

**Tech stack:** Python, Pandas, NumPy, Scikit-learn, LightGBM, XGBoost, SHAP, Matplotlib, Seaborn
