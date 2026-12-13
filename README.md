# OLS as a Line of Best Fit: Estimation versus Prediction

## Objective
I explored the difference between estimation and prediction using ordinary least squares (OLS) regression on the California Housing dataset.

## Methodology
- Fitted an OLS regression using the closed-form solution, statsmodels and scikit-learn to compare coefficient estimates.
- Added up to 100 random noise variables to examine their effects on R-squared and adjusted R-squared.
- Split the dataset into 80% training and 20% testing before fitting an eight-feature linear regression model.
- Estimated the relationship between average rooms and median house value while controlling for median income.
- Evaluated the same model specification for estimation using a 95% confidence interval and prediction using test RMSE.
- Created a reusable `holdout_rmse()` function to evaluate different combinations of predictors.
- Removed districts at the housing value ceiling and examined changes in regression coefficients and test RMSE.

## Key Findings
- All three OLS methods produced the same intercept of 0.450856 and slope of 0.417938.
- R-squared increased from 0.4734 to 0.4758 after adding 100 noise variables, while adjusted R-squared decreased from 0.4734 to 0.4732.
- The eight-feature model produced a training RMSE of 0.7197 and a testing RMSE of 0.7456, showing a relatively small gap between training and testing performance.
- The AveRooms coefficient was -0.0381 with a 95% confidence interval of [-0.0430, -0.0333], showing a statistically significant negative association with median house value when controlling for income.
- Using median income alone produced a test RMSE of 0.8421, compared to 0.7456 with all eight predictors.
- Removing censored districts reduced test RMSE from 0.7456 to 0.6429. However, this changed the population being studied and limited the model's ability to represent all California districts.

Overall, I found that a higher R-squared or a statistically significant coefficient does not necessarily mean a model will predict well. Estimation and prediction serve different purposes and require different evaluation methods.
