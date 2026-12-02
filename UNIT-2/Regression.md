# **Regression: Simple Linear Regression and Multiple Regression**

A comprehensive, exam-oriented note for **UGC-NET JRF Psychology (December 2026)**, covering definitions, concepts, equations, assumptions, calculations, applications, comparisons and important MCQ traps.

## **1. Meaning and Introduction to Regression**

**Regression analysis** is a statistical technique used to examine the relationship between a dependent variable and one or more independent variables, primarily for prediction and explanation.

It helps researchers:

- Predict the value of one variable from another.
- Estimate the contribution of independent variables to an outcome.
- Understand the direction and magnitude of relationships.
- Examine how several predictors jointly explain an outcome.
- Identify which predictors make unique statistical contributions.

**Example:**

A researcher wants to predict students' academic performance based on their study hours.

- Independent variable (X): Study hours.
- Dependent variable (Y): Academic performance.

Regression estimates how academic performance changes with study hours and allows prediction of performance from study time.

### **1.1 Important terminology**

| Term                     | Meaning                                                                         |
| ------------------------ | ------------------------------------------------------------------------------- |
| Dependent variable (Y)   | Variable being predicted or explained                                           |
| Independent variable (X) | Variable used to predict Y                                                      |
| Predictor variable       | Another term for independent variable                                           |
| Criterion variable       | Another term for dependent variable                                             |
| Regression coefficient   | Indicates the estimated change in Y associated with a unit change in X          |
| Intercept                | Predicted value of Y when X equals zero                                         |
| Residual                 | Difference between observed and predicted values                                |
| Regression equation      | Mathematical equation used for prediction                                       |
| Least squares            | Method used to estimate regression coefficients by minimising squared residuals |

**Important:** Regression is used for prediction and statistical explanation. Regression analysis alone does not establish causation.

# **2. Simple Linear Regression**

Very Important for NET

## **2.1 Meaning and introduction**

**Simple linear regression** examines the linear relationship between one independent variable and one dependent variable.

It is used to predict the value of a dependent variable from a single independent variable.

Example:

A researcher examines whether study hours can predict academic performance.

- X = Study hours.
- Y = Academic performance.

Only one predictor is involved; therefore, it is called simple regression.

## **2.2 Regression equation**

The general simple linear regression equation is:

\\[ Y=a+bX \\]

For predicted values, it is written as:

\\[ \boxed{\hat Y=b_0+b_1X} \\]

Where:

- \\(\hat Y\\) = Predicted value of the dependent variable.
- \\(b_0\\) = Regression intercept.
- \\(b_1\\) = Regression coefficient or slope.
- X = Independent variable.

### **Meaning of intercept**

The intercept is the predicted value of Y when X = 0.

### **Meaning of slope**

The slope indicates how much the predicted value of Y changes when X increases by one unit.

For example:

\\[ \hat Y=40+5X \\]

If X represents study hours and Y represents examination marks:

- Intercept = 40.
- Slope = 5.

This means that for every additional study hour, the predicted examination score increases by 5 marks, according to the fitted model.

If a student studies for 4 hours:

\\[ \hat Y=40+5(4) \\]

\\[ \boxed{\hat Y=60} \\]

The predicted score is 60.

## **2.3 Calculation of regression coefficients**

The regression slope is calculated using:

\\[ b_1=\frac{\sum(X-\bar X)(Y-\bar Y)} {\sum(X-\bar X)^2} \\]

The intercept is:

\\[ b_0=\bar Y-b_1\bar X \\]

Where:

- \\(\bar X\\) = Mean of X.
- \\(\bar Y\\) = Mean of Y.

Another important relationship is:

\\[ \boxed{b\_{YX}=r\frac{S_Y}{S_X}} \\]

Where:

- \\(b\_{YX}\\) = Regression coefficient of Y on X.
- \\(r\\) = Pearson correlation coefficient.
- \\(S_Y\\) = Standard deviation of Y.
- \\(S_X\\) = Standard deviation of X.

## **2.4 Least Squares Method**

The **least squares method** is the most common method for estimating regression coefficients in ordinary linear regression.

It selects the regression line that minimises the sum of squared residuals.

A residual is:

\\[ e=Y-\hat Y \\]

Where:

- Y = Observed value.
- \\(\hat Y\\) = Predicted value.

The least squares objective is:

\\[ \boxed{\sum(Y-\hat Y)^2} \\]

The best-fitting regression line minimises this quantity.

\\(\hat{y} = b_0 + b_1x\\)

\\(\hat{y} = \text{8.49} - \text{0.54}x\\)

Estimated intercept · R-squared = 0.72

Fit

InterceptThrough origin

Focus

DataLinePredictionsResiduals

Generate new data

Drag a point to refit the line.

2468102468PredictorResponse

Give feedback

### **Important characteristics of the least squares regression line**

1. It minimises the sum of squared residuals.
2. The regression line passes through the point of means \\((\bar X,\bar Y)\\) when an intercept is included.
3. The sum of residuals is zero when an intercept is included.
4. The mean of the predicted Y values equals the mean of observed Y values in the sample.
5. It is sensitive to influential outliers.

## **2.5 Regression and correlation**

Regression and correlation are closely related, but they are not identical.

| Correlation                                     | Regression                              |
| ----------------------------------------------- | --------------------------------------- |
| Measures strength and direction of association  | Predicts or explains an outcome         |
| Variables are treated symmetrically             | Distinguishes predictors and outcome    |
| Correlation coefficient is r                    | Regression coefficient is b             |
| r ranges from −1 to +1                          | Slope can be positive, negative or zero |
| Does not directly provide a prediction equation | Provides a prediction equation          |
| Does not establish causation                    | Does not establish causation            |

### **Relationship between regression and correlation**

The regression coefficient of Y on X is:

\\[ b\_{YX}=r\frac{S_Y}{S_X} \\]

The regression coefficient of X on Y is:

\\[ b\_{XY}=r\frac{S_X}{S_Y} \\]

Therefore:

\\[ \boxed{b\_{YX}\times b\_{XY}=r^2} \\]

**Important NET point:** The product of the two regression coefficients equals the square of the correlation coefficient.

## **2.6 Regression lines**

There are two regression lines in bivariate regression:

**A. Regression line of Y on X**

Used to predict Y from X.

\\[ Y-\bar Y=b\_{YX}(X-\bar X) \\]

**B. Regression line of X on Y**

Used to predict X from Y.

\\[ X-\bar X=b\_{XY}(Y-\bar Y) \\]

### **Important characteristics**

- Both regression lines pass through the point of means \\((\bar X,\bar Y)\\).
- When correlation is perfect, the two regression lines coincide.
- When correlation is zero, the two regression lines are perpendicular (for non-degenerate variables).
- The closer the correlation is to ±1, the closer the two lines are to each other.

## **2.7 Standard error of estimate**

The **standard error of estimate** indicates the typical spread of observed values around the regression prediction.

In simple regression, the residual standard error is:

\\[ S_e=\sqrt{\frac{\sum(Y-\hat Y)^2}{n-2}} \\]

Where:

- Y = Observed value.
- \\(\hat Y\\) = Predicted value.
- n = Sample size.

A smaller standard error of estimate indicates that the observed values are generally closer to the regression line.

**NET distinction:**

- Standard deviation measures dispersion around the mean.
- Standard error of estimate measures residual dispersion around the regression line.

## **2.8 Coefficient of determination**

The coefficient of determination is:

\\[ R^2=r^2 \\]

In simple linear regression with an intercept, \\(R^2\\) equals the square of the Pearson correlation between X and Y.

It indicates the proportion of variance in Y explained statistically by the linear regression model.

Example:

If:

\\[ r=0.80 \\]

Then:

\\[ R^2=0.80^2=0.64 \\]

Therefore, 64% of the sample variance in academic performance is accounted for by the linear model using study hours.

The remaining 36% is unexplained by this model.

**Important:** Explained variance does not mean causal influence.

## **2.9 Assumptions of simple linear regression**

1. **Linearity:** The relationship between X and Y should be approximately linear.
2. **Independence of errors:** Residuals should be independent.
3. **Homoscedasticity:** Residual variance should be approximately constant across predicted values or predictor values.
4. **Normality of residuals:** Residuals should be approximately normally distributed for conventional small-sample significance tests and confidence intervals.
5. **No influential outliers:** Extreme observations should not disproportionately influence the regression model.
6. **Correct model specification:** The model should include an appropriate functional form and relevant predictors.

**Important:** Normality of the predictor and outcome variables themselves is not a general requirement for calculating ordinary least squares regression coefficients. The normality assumption concerns residuals when conducting conventional parametric inference.

## **2.10 Applications in psychology**

- Predicting academic achievement from study habits.
- Predicting anxiety scores from stress levels.
- Predicting job performance from aptitude scores.
- Predicting psychological adjustment from self-esteem.
- Predicting loneliness scores from social interaction frequency.

# **3. Multiple Regression**

Very Important for NET

## **3.1 Meaning and introduction**

**Multiple regression** is a statistical technique used to predict or explain one dependent variable using two or more independent variables.

It examines the combined contribution of several predictors to a single outcome.

Example:

A researcher wants to predict academic performance using:

- X₁ = Intelligence.
- X₂ = Study habits.
- X₃ = Motivation.
- Y = Academic performance.

Multiple regression examines how these three predictors jointly relate to academic performance.

## **3.2 Multiple regression equation**

The general equation is:

\\[ \boxed{\hat Y=b_0+b_1X_1+b_2X_2+\cdots+b_kX_k} \\]

Where:

- \\(\hat Y\\) = Predicted dependent variable.
- \\(b_0\\) = Intercept.
- \\(b_1,b_2,\ldots,b_k\\) = Regression coefficients.
- \\(X_1,X_2,\ldots,X_k\\) = Independent variables or predictors.
- k = Number of predictors.

### **Example**

\\[ \hat Y=20+3X_1+2X_2+4X_3 \\]

Where:

- X₁ = Intelligence.
- X₂ = Study habits.
- X₃ = Motivation.

Interpretation:

- Intercept = 20.
- A one-unit increase in intelligence is associated with a 3-unit increase in predicted performance, holding the other predictors constant.
- A one-unit increase in study habits is associated with a 2-unit increase in predicted performance, holding the other predictors constant.
- A one-unit increase in motivation is associated with a 4-unit increase in predicted performance, holding the other predictors constant.

**Important:** Multiple regression coefficients represent the unique association of each predictor with the outcome, conditional on the other predictors in the model.

## **3.3 Types of regression coefficients**

### **A. Unstandardised regression coefficient (B)**

- Expressed in the original measurement units.
- Indicates the expected change in Y for a one-unit increase in X, holding other predictors constant.
- Depends on the scales of measurement.

### **B. Standardised regression coefficient (Beta, β)**

- Expressed in standard deviation units.
- Allows comparison of predictors measured on different scales, with appropriate caution.
- Indicates the expected standard deviation change in Y for a one-standard-deviation increase in a predictor, holding other predictors constant.

**Important:** Standardised coefficients are not always a reliable measure of predictor importance, particularly when predictors are highly correlated.

## **3.4 Multiple coefficient of determination**

The multiple coefficient of determination is:

\\[ \boxed{R^2} \\]

It indicates the proportion of variance in the dependent variable explained jointly by all predictors in the fitted model.

Example:

If:

\\[ R=0.90 \\]

Then:

\\[ R^2=0.81 \\]

This means that 81% of the observed variance in the dependent variable is accounted for by the predictors jointly in the sample model.

## **3.5 Adjusted R-square**

A limitation of ordinary \\(R^2\\) is that it never decreases when additional predictors are added to an ordinary least squares model fitted to the same observations with an intercept.

To address this issue, researchers use **adjusted R-square**.

Formula:

\\[ \boxed{ R^2\_{\text{adj}}= 1-(1-R^2)\frac{n-1}{n-k-1} } \\]

Where:

- \\(R^2\\) = Ordinary coefficient of determination.
- n = Sample size.
- k = Number of predictors.

### **Characteristics**

1. Adjusted R² considers the number of predictors.
2. It penalises unnecessary predictors.
3. It may decrease when an additional predictor is introduced.
4. It is useful when comparing models with different numbers of predictors fitted to the same outcome and sample.

**NET point:** Ordinary R² cannot decrease when predictors are added; adjusted R² can decrease.

## **3.6 Assumptions of multiple regression**

1. **Linearity:** The outcome should have an appropriately linear relationship with the predictors in the specified model.
2. **Independence of errors:** Residuals should be independent.
3. **Homoscedasticity:** Residual variance should be approximately constant.
4. **Normality of residuals:** Required for conventional small-sample inferential tests and confidence intervals.
5. **No perfect multicollinearity:** Predictors should not be perfectly linearly related.
6. **No highly influential outliers:** Influential observations should be examined.
7. **Correct model specification:** Relevant variables and appropriate functional forms should be considered.
8. **Adequate sample size:** Sample size should be sufficient for the number of predictors and complexity of the model.

## **3.7 Multicollinearity**

**Multicollinearity** refers to a situation in which two or more independent variables in a multiple regression model are highly correlated.

Example:

A researcher uses:

- Study hours.
- Total hours spent preparing for examinations.

These predictors may measure very similar characteristics and may be highly correlated.

### **Effects of multicollinearity**

1. Makes regression coefficients unstable.
2. Increases standard errors of coefficients.
3. Makes it difficult to determine the unique contribution of individual predictors.
4. Can result in unexpected coefficient signs.
5. Can make individual predictors statistically non-significant even when the overall model is significant.

### **Detection of multicollinearity**

**A. Variance Inflation Factor (VIF)**

\\[ \boxed{VIF_j=\frac{1}{1-R_j^2}} \\]

Where \\(R_j^2\\) is obtained by regressing predictor j on all the other predictors.

Interpretation:

- VIF = 1: No linear association with the other predictors.
- Higher VIF: Greater multicollinearity.
- VIF above 5 or 10 is sometimes treated as a warning, depending on context.

**B. Tolerance**

\\[ \boxed{\text{Tolerance}=1-R_j^2} \\]

A low tolerance indicates possible multicollinearity.

### **Methods to address multicollinearity**

- Remove redundant predictors when theoretically justified.
- Combine highly related variables into a meaningful composite.
- Increase sample size where possible.
- Use principal component or factor-based approaches when appropriate.
- Apply regularisation methods such as ridge regression when suitable.

## **3.8 Types of multiple regression**

### **A. Standard or simultaneous regression**

All predictors are entered into the regression equation at the same time.

Example:

Intelligence, motivation and study habits are entered simultaneously to predict academic performance.

**Purpose:** Examine the joint contribution of all predictors and the unique contribution of each, controlling the others.

### **B. Hierarchical regression**

Predictors are entered into the model in a theoretically determined order or blocks.

Example:

- Step 1: Age and gender.
- Step 2: Intelligence.
- Step 3: Study habits and motivation.

Researchers examine whether the additional predictors improve the model after accounting for previously entered variables.

The change in explained variance is:

\\[ \Delta R^2=R^2\_{\text{new}}-R^2\_{\text{previous}} \\]

**Purpose:** Examine the incremental contribution of new predictors.

### **C. Stepwise regression**

Predictors are automatically entered into or removed from the model according to statistical selection criteria.

Common approaches include:

- Forward selection.
- Backward elimination.
- Stepwise selection.

**Limitations:**

- Can produce unstable models.
- May overfit the sample data.
- Can inflate Type I error.
- May select variables without strong theoretical justification.

**NET distinction:** Hierarchical regression uses a theoretically planned order; stepwise regression uses statistical selection procedures.

## **3.9 Applications of multiple regression in psychology**

- Predicting academic achievement using intelligence, motivation and study habits.
- Predicting psychological well-being using self-esteem, social support and coping.
- Predicting job performance using aptitude, personality and experience.
- Predicting loneliness using social interaction, self-esteem and social support.
- Predicting anxiety using stress, personality and coping styles.

# **4. Simple Linear Regression vs Multiple Regression**

| Basis                   | Simple Linear Regression                 | Multiple Regression                                        |
| ----------------------- | ---------------------------------------- | ---------------------------------------------------------- |
| Number of predictors    | One                                      | Two or more                                                |
| Dependent variable      | One                                      | One                                                        |
| Purpose                 | Predict Y using one X                    | Predict Y using multiple X variables                       |
| Equation                | \\(\hat Y=b_0+b_1X\\)                    | \\(\hat Y=b_0+b_1X_1+\cdots+b_kX_k\\)                      |
| Regression coefficients | One slope                                | Multiple slopes                                            |
| Complexity              | Relatively simple                        | More complex                                               |
| Multicollinearity       | Not applicable among multiple predictors | Important concern                                          |
| Example                 | Study hours predicting marks             | Intelligence, study habits and motivation predicting marks |

# **5. Regression vs Multiple Correlation**

This distinction is important because both techniques involve prediction and relationships between variables.

| Basis                 | Multiple Correlation               | Multiple Regression                               |
| --------------------- | ---------------------------------- | ------------------------------------------------- |
| Purpose               | Measures joint association         | Predicts an outcome                               |
| Main output           | Multiple correlation coefficient R | Regression equation and coefficients              |
| Dependent variable    | One criterion variable             | One outcome variable                              |
| Independent variables | Two or more                        | Two or more                                       |
| Important measure     | R and R²                           | B, β, R², adjusted R²                             |
| Main focus            | Strength of combined relationship  | Prediction and individual predictor contributions |

**Remember:** Multiple correlation tells us how strongly the predictors are jointly associated with the outcome. Multiple regression provides the equation for predicting that outcome.

# **6. Important Concepts Related to Regression**

## **6.1 Residual**

A residual is the difference between the observed and predicted values.

\\[ e=Y-\hat Y \\]

- Positive residual: Observed value is greater than predicted value.
- Negative residual: Observed value is less than predicted value.
- Zero residual: Predicted and observed values are equal.

## **6.2 Regression toward the mean**

**Regression toward the mean** is a statistical phenomenon in which unusually high or low scores tend to be followed by scores closer to the average when measurements are imperfectly correlated over time.

The concept is associated with **Sir Francis Galton**.

Example:

Students who obtain exceptionally high scores in one examination may obtain scores closer to the average in a subsequent examination.

Similarly, students with unusually low scores may obtain scores closer to the average on retesting.

This does not necessarily mean that the students have improved or deteriorated because of an intervention.

## **6.3 Overfitting**

Overfitting occurs when a regression model captures random fluctuations or noise in the sample rather than only meaningful patterns.

Characteristics:

- Very good performance on training data.
- Poor performance on new or unseen data.
- Often associated with too many predictors or excessive model complexity.

Methods to reduce overfitting:

- Cross-validation.
- Adequate sample size.
- Predictor selection based on theory.
- Regularisation.
- Evaluation using independent data.

## **6.4 Underfitting**

Underfitting occurs when a model is too simple to capture the meaningful relationships present in the data.

Example:

Using only study hours to predict academic performance when motivation, prior knowledge and attendance also contribute substantially.

## **6.5 Regression and prediction vs explanation**

Regression can be used for:

- **Prediction:** Estimating an unknown or future outcome.
- **Explanation:** Examining statistical relationships between predictors and an outcome.

A model that predicts accurately does not necessarily identify causal mechanisms.

# **7. Important Formulas for UGC-NET**

| Concept                            | Formula                                                     |
| ---------------------------------- | ----------------------------------------------------------- |
| Simple linear regression           | \\(\hat Y=b_0+b_1X\\)                                       |
| Slope                              | \\(b_1=\frac{\sum(X-\bar X)(Y-\bar Y)}{\sum(X-\bar X)^2}\\) |
| Intercept                          | \\(b_0=\bar Y-b_1\bar X\\)                                  |
| Regression coefficient of Y on X   | \\(b\_{YX}=r\frac{S_Y}{S_X}\\)                              |
| Regression coefficient of X on Y   | \\(b\_{XY}=r\frac{S_X}{S_Y}\\)                              |
| Product of regression coefficients | \\(b\_{YX}b\_{XY}=r^2\\)                                    |
| Residual                           | \\(e=Y-\hat Y\\)                                            |
| Coefficient of determination       | \\(R^2\\)                                                   |
| Adjusted R²                        | \\(1-(1-R^2)\frac{n-1}{n-k-1}\\)                            |
| Multiple regression                | \\(\hat Y=b_0+b_1X_1+\cdots+b_kX_k\\)                       |
| Variance Inflation Factor          | \\(VIF=\frac{1}{1-R_j^2}\\)                                 |
| Tolerance                          | \\(1-R_j^2\\)                                               |
| Change in explained variance       | \\(\Delta R^2=R^2\_{\text{new}}-R^2\_{\text{previous}}\\)   |

# **8. UGC-NET JRF Important Pointers**

1. Regression is primarily used for prediction and statistical explanation.
2. Simple linear regression involves one predictor and one dependent variable.
3. Multiple regression involves two or more predictors and one dependent variable.
4. The least squares method minimises the sum of squared residuals.
5. The regression line passes through the point of means.
6. There are two regression lines in bivariate regression: X on Y and Y on X.
7. The two regression lines coincide when correlation is perfect.
8. The two regression lines are perpendicular when correlation is zero.
9. The product of the two regression coefficients equals \\(r^2\\).
10. The coefficient of determination is represented by \\(R^2\\).
11. Adjusted R² accounts for the number of predictors.
12. Ordinary R² cannot decrease when predictors are added to the same OLS model with an intercept.
13. Adjusted R² can decrease when unnecessary predictors are added.
14. Multicollinearity occurs when predictors are highly correlated.
15. VIF is used to assess multicollinearity.
16. Hierarchical regression enters predictors in theoretically determined blocks.
17. Stepwise regression uses statistical criteria to select predictors.
18. Standardised beta coefficients are expressed in standard deviation units.
19. Residual equals observed value minus predicted value.
20. Regression toward the mean is associated with Francis Galton.
21. Regression does not establish causation.
22. Normality of residuals is important for conventional inferential testing, not a general requirement for calculating OLS coefficients.

# **9. Common MCQ Traps**

| Statement                                                                     | Correct understanding                                                                   |
| ----------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| Simple regression involves two independent variables.                         | False; it involves one predictor.                                                       |
| Multiple regression involves multiple dependent variables.                    | False; ordinary multiple regression has one dependent variable and multiple predictors. |
| Least squares minimises the sum of residuals.                                 | False; it minimises the sum of squared residuals.                                       |
| Regression line passes through the means of X and Y.                          | True, for the usual model with an intercept.                                            |
| Two regression lines coincide when correlation is perfect.                    | True.                                                                                   |
| Two regression lines are perpendicular when correlation is zero.              | True, under non-degenerate conditions.                                                  |
| Product of regression coefficients equals r.                                  | False; it equals \\(r^2\\).                                                             |
| R² decreases whenever a new predictor is added.                               | False.                                                                                  |
| Adjusted R² can decrease when a predictor is added.                           | True.                                                                                   |
| Multicollinearity occurs among independent variables.                         | True.                                                                                   |
| VIF is used to detect multicollinearity.                                      | True.                                                                                   |
| Hierarchical regression uses theoretically planned entry.                     | True.                                                                                   |
| Stepwise regression uses statistical selection criteria.                      | True.                                                                                   |
| Residual is predicted value minus observed value.                             | False; it is observed minus predicted.                                                  |
| Regression proves that an independent variable causes the dependent variable. | False.                                                                                  |
| Regression toward the mean is associated with Galton.                         | True.                                                                                   |

# **10. Quick Revision Sheet**

| Topic                        | Key point                                      |
| ---------------------------- | ---------------------------------------------- |
| Regression                   | Prediction and explanation                     |
| Simple regression            | One predictor                                  |
| Multiple regression          | Two or more predictors                         |
| Simple regression equation   | \\(\hat Y=b_0+b_1X\\)                          |
| Multiple regression equation | \\(\hat Y=b_0+b_1X_1+\cdots+b_kX_k\\)          |
| Least squares                | Minimises squared residuals                    |
| Residual                     | Observed − predicted                           |
| Intercept                    | Predicted Y when X = 0                         |
| Slope                        | Change in predicted Y for one-unit change in X |
| Regression coefficient       | b                                              |
| Standardised coefficient     | Beta (β)                                       |
| Coefficient of determination | R²                                             |
| Adjusted R²                  | Penalises additional predictors                |
| Multicollinearity            | High correlation among predictors              |
| VIF                          | Measures inflation in coefficient variance     |
| Hierarchical regression      | Theory-based entry of predictors               |
| Stepwise regression          | Statistical selection of predictors            |
| Regression toward the mean   | Francis Galton                                 |
| Main limitation              | Cannot independently establish causation       |

**Final exam takeaway:** Focus especially on the least squares method, two regression lines, the relationship between regression coefficients and correlation, coefficient of determination, adjusted R², multicollinearity, and hierarchical vs stepwise regression. These are key areas for conceptual and formula-based UGC-NET questions.
