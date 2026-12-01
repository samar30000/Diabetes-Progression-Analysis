# Diabetes Progression Analysis

## Project overview
This project analyzes the Scikit-learn diabetes dataset to explore the relationship between standardized body mass index (BMI) and the one-year diabetes progression score.

The workbook is designed as an educational decision-support analysis. It is not a clinical tool and should not be used to make individual medical decisions.

## Dataset
- Source: Scikit-learn diabetes dataset
- Original research reference: Efron et al. (2004)
- Records: 442
- Predictors in the original dataset: 10
- Analysis variables: standardized BMI and progression score
- Missing values: none identified in the supplied dataset

The predictor values are centered and scaled. In particular, BMI is a standardized feature, not raw BMI in kg/m².

## Analysis workflow
1. Review the original dataset.
2. Reduce the analysis to standardized BMI and progression score for the stated hypothesis.
3. Calculate descriptive statistics (count, mean, median, mode, minimum, maximum, sample variance, sample standard deviation, skewness, and excess kurtosis).
4. Estimate Pearson correlation and a simple linear regression model.
5. Visualize the relationship, BMI quartile averages, and regression residuals.

## Main reported results
- Pearson correlation (r): approximately 0.5865
- R-squared: approximately 0.3439
- Regression slope: approximately 949.4353
- Regression intercept: approximately 152.1335

These results indicate a moderate positive linear association in this sample. Correlation does not establish causation, and the one-predictor model does not explain all variation in progression scores.

## Workbook contents
- `Original_Data`: original records and predictor columns
- `Analysis_Data`: selected variables, quartile grouping, fitted values, residuals, and squared residuals
- `Summary`: descriptive statistics and regression measures
- `Source_Method`: dataset source and preparation notes
- `Editable_Charts`: Excel-native editable charts

## Files
- `Diabetes_Analysis.xlsx` — editable analysis workbook

## Reference
Efron, B., Hastie, T., Johnstone, I., & Tibshirani, R. (2004). Least angle regression. *The Annals of Statistics, 32*(2), 407–499.

Scikit-learn developers. (n.d.). `sklearn.datasets.load_diabetes`. https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_diabetes.html
