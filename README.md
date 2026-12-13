I need help writing a project README for my data science lab.
**Important Rule:** Do NOT generate any Python code for me.

**What I did in this lab:**
* Fitted the same OLS line three ways (the closed form, statsmodels
  and scikit-learn) and got the same intercept and slope from all three
* Added up to 100 columns of pure noise to a regression and watched
  R-squared rise every time, while adjusted R-squared did not
* Split the data before fitting, and scored an eight-feature model on
  the rows it was fitted to and on test rows it never saw
* Used one specification for two jobs: a coefficient with its 95%
  interval, and a test RMSE
* Wrote a small function, holdout_rmse(), that scores any list of
  predictors on the same test rows, and used it on median income alone
* Key findings: slope [YOUR VALUE]; R-squared [YOUR VALUE] with no
  noise and [YOUR VALUE] with 100 noise columns; train RMSE
  [YOUR VALUE] and test RMSE [YOUR VALUE]; AveRooms coefficient
  [YOUR VALUE], 95% CI [YOUR VALUE]; test RMSE with median income
  alone [YOUR VALUE]
* (Only if I did the take-home Challenge) Dropping the districts at
  the 5.0 ceiling: [YOUR RESULT]

**Please write a README.md entry including:**
1. Project Title: OLS as a Line of Best Fit: Estimation versus Prediction
2. Objective: one sentence
3. Methodology: Bullet points of technical steps
4. Key Findings: Summary of results
Write it plainly, in the first person. No words like 'robust', 'comprehensive'
or 'leverage'. Use only the numbers I gave you.
