# medical-insurance-premium-prediction
Predicting Annual Medical Insurance Premiums - An End-to-End Linear Regression Project
Business problem. A health-insurance provider wants a transparent, explainable model that estimates the annual premium it should charge a member, based on demographic, lifestyle and clinical attributes. Unlike a black-box model, a linear model lets the underwriting and actuarial teams read off how much each factor (age, BMI, smoking, chronic conditions, etc.) contributes to the price - which is essential for regulatory approval and customer explanations.

Target variable: annual_premium (USD, continuous).

Why linear regression? The relationship between the cost drivers and the premium is expected to be largely additive and monotonic, the coefficients are directly interpretable, and the model is cheap to deploy and audit.

What this notebook covers (end to end):

Data import and first look
Data statistics before cleaning
Exploratory Data Analysis (EDA) plots
Correlations (pre-cleaning)
Outlier detection - IQR method and box plots
Missing-value imputation - mean / median / mode and KNN imputation
Data statistics after cleaning
Correlations and scatter plots (post-cleaning)
Hypothesis testing on categorical variables (t-test, ANOVA, chi-square)
Encoding of categorical variables (one-hot / label / target encoding)
Train/test split and standard scaling
Checking the assumptions of linear regression (with explicit IF checks)
Building the linear model (scikit-learn and statsmodels OLS)
Residual diagnostics
Train / validation / test scoring and over/under-fitting check
Regularisation - Ridge, Lasso and Elastic Net
R-squared and adjusted R-squared
Conclusion
