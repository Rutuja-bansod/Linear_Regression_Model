## House Price Prediction – Linear Regression

**Project Overview** :
This project focuses on predicting house prices using regression techniques. It involves exploratory data analysis, understanding relationships between numerical features, building regression models and evaluating their performance.
The project also explores regularization techniques to understand their effect on model performance and generalization.

**Objectives**

1.Understand and explore the housing dataset.

2.Perform exploratory data analysis (EDA).

3.Identify relationships between independent variables and house prices.

4.Build and evaluate regression models.

5.Compare Linear Regression, Ridge Regression and Lasso Regression.

6.Perform statistical and residual diagnostic checks.


**Project Workflow**

*1. Data Understanding and EDA*

- Loaded and inspected the housing dataset.

- Analysed numerical features and their distributions.

- Examined correlations and relationships between variables.

- Identified patterns influencing house prices.

*2. Data Preprocessing*

- Prepared the required numerical features for model building.

- Checked the dataset for relevant data-quality issues.

- Prepared independent variables and the target variable.

*3. Model Building*

- Implemented and compared the following regression algorithms:

- Linear Regression: Built a baseline model to predict house prices.

- Ridge Regression: Applied L2 regularization to examine the effect of reducing large coefficients.

- Lasso Regression: Applied L1 regularization to examine coefficient shrinkage and feature selection.

*4. Model Evaluation*

- Evaluated model performance using:

- R-squared (R²)

- Mean Absolute Percentage Error (MAPE)

*5. Statistical and Diagnostic Testing*

- Performed regression diagnostic checks, including:

- Ordinary Least Squares (OLS) summary.

- Durbin-Watson test for autocorrelation of residuals.

- Lagrange Multiplier (LM) test.

- Shapiro-Wilk test for residual normality.

- Variance Inflation Factor (VIF) for multicollinearity analysis.

**Model Configuration**

- Train-test split: 60% training and 40% testing.

- Random state: 52.

- Ridge regularization: Alpha = 1000.

**Algorithms: Linear Regression, Ridge and Lasso.**

Tools and Libraries
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Statsmodels
- Project File

LinearReg_HousingData.ipynb – Jupyter Notebook containing data analysis, model development, evaluation and diagnostic testing.

Key Learning

Gained practical experience in regression modelling, regularization, model evaluation and statistical diagnostics. Understood how Linear Regression, Ridge and Lasso differ in handling model coefficients and generalization.
