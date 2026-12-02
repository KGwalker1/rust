# **Correlational Analysis: Correlation (Product Moment, Rank Order), Partial Correlation and Multiple Correlation**

A comprehensive, exam-oriented note for **UGC-NET JRF Psychology (December 2026)**, covering the major concepts, formulas, assumptions, interpretations, comparisons and important MCQ traps.

## **1. Meaning and Introduction to Correlational Analysis**

**Correlational analysis** is a statistical technique used to examine the degree and direction of relationship between two or more variables.

It helps determine:

- Whether variables are related.
- Whether the relationship is positive or negative.
- How strong or weak the relationship is.
- Whether the relationship remains after controlling other variables.
- How well multiple variables are jointly related to another variable.

**Example:** A researcher investigates the relationship between online gaming addiction and loneliness among university students.

- Variable X: Online gaming addiction score.
- Variable Y: Loneliness score.

Correlation indicates whether students with higher gaming addiction scores tend to have higher or lower loneliness scores.

**Important:** Correlation does not establish causation. Even a strong correlation cannot, by itself, demonstrate that one variable causes changes in another.

### **1.1 Characteristics of correlation**

1. It measures association between variables.
2. It indicates the direction of a relationship.
3. It indicates the strength of a relationship.
4. It can be positive, negative or zero.
5. It ranges from −1 to +1 for standard correlation coefficients.
6. It is commonly used in psychological research.
7. It does not independently establish cause-and-effect relationships.

## **2. Types of Correlation**

Correlation can be classified according to direction, degree and the number of variables involved.

### **2.1 Based on direction**

**A. Positive correlation**

Two variables move in the same direction. When one increases, the other tends to increase; when one decreases, the other tends to decrease.

Example:

- Study time and academic performance.
- Height and weight.

The correlation coefficient is positive.

\\[ 0\<r\leq +1 \\]

**B. Negative correlation**

Two variables move in opposite directions. When one increases, the other tends to decrease.

Example:

- Stress and life satisfaction (where higher stress tends to accompany lower satisfaction).
- Absenteeism and academic performance.

\\[ -1\leq r<0 \\]

**C. Zero correlation**

There is no observed linear relationship between two variables.

\\[ r=0 \\]

Important: Zero Pearson correlation does not necessarily mean that no relationship exists. A nonlinear relationship may still be present.

### **2.2 Based on degree or strength**

| Correlation coefficient | General interpretation        |
| ----------------------- | ----------------------------- |
| +1.00                   | Perfect positive correlation  |
| −1.00                   | Perfect negative correlation  |
| 0.70 to 0.99            | Strong positive correlation   |
| 0.30 to 0.69            | Moderate positive correlation |
| 0.01 to 0.29            | Weak positive correlation     |
| 0                       | No linear correlation         |
| −0.01 to −0.29          | Weak negative correlation     |
| −0.30 to −0.69          | Moderate negative correlation |
| −0.70 to −0.99          | Strong negative correlation   |

_Note:_ These are illustrative guidelines, not universal cut-offs. Interpretation depends on the research field, measurement reliability and context.

### **2.3 Based on the number of variables**

1. **Simple correlation:** Relationship between two variables.
2. **Partial correlation:** Relationship between two variables while controlling one or more other variables.
3. **Multiple correlation:** Relationship between one dependent variable and two or more independent variables considered jointly.

## **3. Pearson's Product-Moment Correlation**

Important for NET

### **3.1 Introduction**

**Karl Pearson** developed the product-moment correlation coefficient, commonly known as Pearson's correlation coefficient.

It measures the **strength and direction of the linear relationship between two quantitative variables**.

It is represented by:

\\[ r\_{xy} \\]

It is also called:

- Pearson's r.
- Product-moment correlation.
- Pearson product-moment correlation coefficient (PPMCC).

### **3.2 Formula**

The computational formula is:

\\[ r=\frac{N\sum XY-(\sum X)(\sum Y)} {\sqrt{[N\sum X^2-(\sum X)^2][N\sum Y^2-(\sum Y)^2]}} \\]

Another commonly used formula is:

\\[ r=\frac{\sum (X-\bar X)(Y-\bar Y)} {\sqrt{\sum(X-\bar X)^2\sum(Y-\bar Y)^2}} \\]

Where:

- \\(X\\) = scores on the first variable.
- \\(Y\\) = scores on the second variable.
- \\(\bar X\\) = mean of X.
- \\(\bar Y\\) = mean of Y.
- \\(N\\) = number of paired observations.

### **3.3 Interpretation**

The Pearson correlation coefficient ranges from −1 to +1.

- +1: Perfect positive linear relationship.
- −1: Perfect negative linear relationship.
- 0: No linear relationship.

For example:

| Correlation | Interpretation                 |
| ----------- | ------------------------------ |
| +0.85       | Strong positive relationship   |
| +0.45       | Moderate positive relationship |
| −0.75       | Strong negative relationship   |
| −0.20       | Weak negative relationship     |
| 0.00        | No linear relationship         |

### **3.4 Assumptions of Pearson correlation**

1. **Quantitative variables:** Both variables should generally be measured on interval or ratio scales.
2. **Linearity:** The relationship between variables should be approximately linear.
3. **Independence:** Observations should be independent of one another.
4. **Bivariate normality:** For conventional significance testing and confidence intervals, the paired observations should approximately follow a bivariate normal distribution.
5. **Homoscedasticity:** The variability of one variable should be reasonably constant across the values of the other variable.
6. **Absence of influential outliers:** Extreme observations can substantially affect Pearson's r.

**Important distinction:** Pearson's r can be calculated without normally distributed variables. Normality is particularly relevant to conventional inferential tests and confidence intervals, not to the arithmetic calculation itself.

### **3.5 Coefficient of determination**

The square of Pearson's correlation coefficient is called the **coefficient of determination**.

\\[ r^2 \\]

It indicates the proportion of variance shared or accounted for by the linear relationship in a simple bivariate setting.

Example:

If:

\\[ r=0.80 \\]

Then:

\\[ r^2=0.64 \\]

This indicates that 64% of the variance in one variable is statistically associated with the other through their linear relationship.

**Important:** It does not mean that one variable causes 64% of the other variable.

### **3.6 Advantages**

- Easy to calculate and interpret.
- Measures both strength and direction.
- Uses the actual numerical values of observations.
- Useful for psychological and educational research.
- Provides the basis for regression and other statistical analyses.

### **3.7 Limitations**

- Sensitive to outliers.
- Measures linear relationships, not all possible relationships.
- May be misleading when variables have restricted ranges.
- Does not establish causation.
- Can be affected by measurement error.

## **4. Spearman's Rank-Order Correlation**

Important for NET

### **4.1 Introduction**

**Charles Spearman (1904)** developed the rank-order correlation coefficient.

It measures the strength and direction of a **monotonic relationship** between two variables using their ranks.

It is represented by:

\\[ r_s \quad \text{or} \quad \rho_s \\]

It is also known as:

- Spearman's rho.
- Rank-order correlation.
- Spearman rank correlation coefficient.

A monotonic relationship means that as one variable increases, the other generally tends to increase or decrease, although the relationship need not be linear.

### **4.2 Formula**

When there are no tied ranks:

\\[ r_s=1-\frac{6\sum d^2}{N(N^2-1)} \\]

Where:

- \\(d\\) = difference between the two ranks for each individual.
- \\(d^2\\) = squared rank difference.
- \\(N\\) = number of paired observations.

**Important:** The shortcut formula is appropriate when there are no tied ranks. When ties occur, assign average ranks and calculate the Pearson correlation of the ranked variables.

### **4.3 Example**

Suppose a researcher ranks five students according to their study habits and academic performance.

| Student   | Study habit rank | Performance rank | d   | d²    |
| --------- | ---------------- | ---------------- | --- | ----- |
| A         | 1                | 1                | 0   | 0     |
| B         | 2                | 3                | −1  | 1     |
| C         | 3                | 2                | 1   | 1     |
| D         | 4                | 5                | −1  | 1     |
| E         | 5                | 4                | 1   | 1     |
| **Total** |                  |                  |     | **4** |

Applying the formula:

\\[ r_s=1-\frac{6(4)}{5(5^2-1)} \\]

\\[ =1-\frac{24}{120} \\]

\\[ \boxed{r_s=0.80} \\]

This indicates a strong positive rank-order relationship.

### **4.4 Assumptions**

1. Observations are paired.
2. Variables can be ranked.
3. Observations are independent.
4. The relationship should be monotonic for the coefficient to provide a meaningful measure of association.
5. The observations should represent the population or sample of interest.

Unlike Pearson correlation, Spearman correlation does not require normally distributed variables.

### **4.5 Applications**

- Ranking students based on performance.
- Relationship between personality rankings and social adjustment rankings.
- Relationship between ordinal questionnaire responses.
- Research involving non-normal quantitative data.
- Situations involving influential outliers or nonlinear but monotonic relationships.

### **4.6 Advantages**

- Suitable for ordinal data.
- Does not require normality.
- Less sensitive to extreme values than Pearson correlation in many situations.
- Can measure monotonic relationships that are not linear.
- Easy to interpret.

### **4.7 Limitations**

- Converting data into ranks may lose information about the actual numerical distances between scores.
- Less efficient than Pearson correlation when its assumptions are satisfied and the relationship is linear.
- Does not measure non-monotonic relationships effectively.
- Tied ranks require appropriate handling.

## **5. Pearson vs Spearman Correlation**

| Basis            | Pearson Product-Moment                            | Spearman Rank-Order                          |
| ---------------- | ------------------------------------------------- | -------------------------------------------- |
| Developer        | Karl Pearson                                      | Charles Spearman                             |
| Year             | Commonly associated with 1890s                    | 1904                                         |
| Symbol           | r                                                 | \\(r_s\\) or \\(\rho_s\\)                    |
| Data             | Quantitative, generally interval/ratio            | Ordinal or quantitative converted into ranks |
| Measures         | Linear relationship                               | Monotonic relationship                       |
| Method           | Uses actual scores                                | Uses ranks                                   |
| Normality        | Relevant for conventional inference               | Not required                                 |
| Outliers         | More sensitive                                    | Often less sensitive                         |
| Tied ranks       | Not applicable as a ranking procedure             | Must be handled appropriately                |
| Main application | Linear association between quantitative variables | Rank-based or monotonic association          |

**NET memory point:**

- Pearson = Product-moment = Actual scores = Linear relationship.
- Spearman = Rank-order = Ranks = Monotonic relationship.

## **6. Partial Correlation**

Important for NET

### **6.1 Meaning**

**Partial correlation** measures the relationship between two variables while statistically controlling the influence of one or more additional variables.

It helps determine whether the relationship between two variables remains after removing the linear influence of another variable.

It is represented by:

\\[ r\_{XY.Z} \\]

This means the correlation between X and Y while controlling Z.

### **6.2 Example**

Suppose a researcher finds a relationship between:

- X = Study hours.
- Y = Academic performance.
- Z = Intelligence.

Intelligence may be related to both study hours and academic performance.

Partial correlation examines the relationship between study hours and academic performance after statistically controlling intelligence.

It helps answer:

**Does study time remain related to academic performance when the influence of intelligence is controlled?**

### **6.3 Formula for first-order partial correlation**

\\[ r\_{XY.Z}= \frac{r\_{XY}-r\_{XZ}r\_{YZ}} {\sqrt{(1-r\_{XZ}^{2})(1-r\_{YZ}^{2})}} \\]

Where:

- \\(r\_{XY}\\) = correlation between X and Y.
- \\(r\_{XZ}\\) = correlation between X and Z.
- \\(r\_{YZ}\\) = correlation between Y and Z.

### **6.4 Worked example**

Suppose:

\\[ r\_{XY}=0.70 \\]

\\[ r\_{XZ}=0.50 \\]

\\[ r\_{YZ}=0.60 \\]

Then:

\\[ r\_{XY.Z}= \frac{0.70-(0.50)(0.60)} {\sqrt{(1-0.50^2)(1-0.60^2)}} \\]

\\[ =\frac{0.40}{\sqrt{(0.75)(0.64)}} \\]

\\[ =\frac{0.40}{0.693} \\]

\\[ \boxed{r\_{XY.Z}\approx 0.577} \\]

The partial correlation is approximately 0.58, indicating a moderate positive relationship after controlling Z.

### **6.5 Types of partial correlation**

**A. First-order partial correlation**

The relationship between two variables after controlling one additional variable.

Example: Correlation between anxiety and performance while controlling intelligence.

**B. Second-order partial correlation**

The relationship between two variables after controlling two additional variables.

Example: Relationship between anxiety and performance after controlling intelligence and age.

**C. Higher-order partial correlation**

The relationship between two variables after controlling three or more additional variables.

### **6.6 Uses**

- Controlling the influence of confounding variables statistically.
- Investigating relationships between psychological variables.
- Examining whether a relationship remains after controlling demographic factors.
- Understanding complex relationships among variables.

### **6.7 Advantages**

- Helps identify relationships independent of selected control variables.
- Reduces the influence of measured third variables.
- Useful in correlational psychological research.
- Provides more detailed analysis than simple correlation.

### **6.8 Limitations**

- Does not establish causation.
- Only controls the variables included in the analysis.
- Measurement error in control variables can affect results.
- May produce misleading conclusions if important variables are omitted.
- Statistical control is not equivalent to experimental control.

**NET point:** Partial correlation controls statistically for the influence of other variables; it does not physically eliminate those variables from the research situation.

## **7. Multiple Correlation**

Important for NET

### **7.1 Meaning**

**Multiple correlation** measures the relationship between one dependent variable and a combination of two or more independent variables.

It examines how strongly a set of predictor variables is jointly associated with a criterion variable.

It is represented by:

\\[ R\_{Y.12} \\]

Where:

- Y = dependent or criterion variable.
- 1 and 2 = predictor variables.

### **7.2 Example**

A researcher wants to predict academic performance using:

- X₁ = Intelligence.
- X₂ = Study habits.
- X₃ = Motivation.
- Y = Academic performance.

Multiple correlation examines the combined relationship of intelligence, study habits and motivation with academic performance.

### **7.3 Formula for two predictor variables**

For predictors X₁ and X₂ and criterion variable Y:

\\[ R\_{Y.12}^{2}= \frac{r\_{Y1}^{2}+r\_{Y2}^{2} -2r\_{Y1}r\_{Y2}r\_{12}} {1-r\_{12}^{2}} \\]

Therefore:

\\[ R\_{Y.12}=\sqrt{R\_{Y.12}^{2}} \\]

Where:

- \\(r\_{Y1}\\) = correlation between Y and X₁.
- \\(r\_{Y2}\\) = correlation between Y and X₂.
- \\(r\_{12}\\) = correlation between X₁ and X₂.

### **7.4 Characteristics**

1. It involves one criterion variable and two or more predictors.
2. It measures their combined association with the criterion.
3. The multiple correlation coefficient is represented by R.
4. R ranges from 0 to 1 in ordinary multiple regression with an intercept.
5. R does not have a negative value.
6. \\(R^2\\) represents the proportion of variance in the criterion accounted for by the predictors jointly in the fitted sample model.

### **7.5 Multiple coefficient of determination**

The square of the multiple correlation coefficient is known as the **multiple coefficient of determination**.

\\[ R^2 \\]

Example:

If:

\\[ R=0.80 \\]

Then:

\\[ R^2=0.64 \\]

This indicates that the predictors jointly account for 64% of the observed variance in the criterion variable in the fitted model.

The remaining 36% is not accounted for by that model.

### **7.6 Uses**

- Predicting academic achievement.
- Predicting job performance.
- Predicting psychological adjustment.
- Studying the combined contribution of several personality traits.
- Examining how multiple factors are associated with an outcome.

### **7.7 Advantages**

- Considers multiple predictors simultaneously.
- Helps improve prediction compared with using a single predictor in many situations.
- Shows the combined relationship between predictors and an outcome.
- Useful in educational, clinical and organisational psychology.

### **7.8 Limitations**

- Multicollinearity among predictors can make individual predictor estimates unstable.
- Adding predictors can increase sample \\(R^2\\) even when they contribute little meaningful information.
- Correlation among predictors complicates interpretation of their individual contributions.
- Does not establish causation.
- Requires adequate sample size and appropriate model assumptions for reliable inference.

**Important distinction:** Multiple correlation is the overall association between a set of predictors and an outcome. Multiple regression is the modelling procedure used to estimate the outcome from those predictors.

## **8. Partial Correlation vs Multiple Correlation**

| Basis        | Partial Correlation                                            | Multiple Correlation                                                  |
| ------------ | -------------------------------------------------------------- | --------------------------------------------------------------------- |
| Main purpose | Measures relationship between two variables controlling others | Measures joint relationship of multiple predictors with one criterion |
| Variables    | Two main variables plus control variables                      | One criterion and two or more predictors                              |
| Symbol       | \\(r\_{XY.Z}\\)                                                | \\(R\_{Y.12}\\)                                                       |
| Direction    | Positive or negative                                           | Non-negative                                                          |
| Range        | −1 to +1                                                       | 0 to +1                                                               |
| Focus        | Isolating a relationship                                       | Combined prediction/association                                       |
| Example      | Study hours and marks controlling intelligence                 | Study hours and intelligence jointly related to marks                 |

## **9. Simple, Partial and Multiple Correlation: Quick Comparison**

| Feature                  | Simple correlation  | Partial correlation                | Multiple correlation                              |
| ------------------------ | ------------------- | ---------------------------------- | ------------------------------------------------- |
| Number of main variables | Two                 | Two, controlling others            | One criterion, multiple predictors                |
| Purpose                  | Measure association | Measure adjusted association       | Measure joint association                         |
| Symbol                   | r                   | \\(r\_{XY.Z}\\)                    | R                                                 |
| Range                    | −1 to +1            | −1 to +1                           | 0 to +1                                           |
| Example                  | Anxiety and stress  | Anxiety and stress controlling age | Anxiety and stress jointly related to performance |

## **10. Important Related Concepts**

### **10.1 Spurious correlation**

A **spurious correlation** is an apparent relationship between two variables that arises due to the influence of a third variable or other underlying factors.

Example: Ice-cream sales and drowning incidents may both increase during summer. Temperature is a possible common influencing variable.

The relationship does not necessarily mean that ice-cream sales cause drowning.

### **10.2 Positive and negative correlations do not indicate value judgments**

- Positive correlation does not necessarily mean a good relationship.
- Negative correlation does not necessarily mean a bad relationship.

The signs indicate only the direction of association.

### **10.3 Restricted range**

When the range of scores is restricted, the observed correlation may be reduced.

Example: If a study examines only highly intelligent students, the restricted range of intelligence scores may weaken the observed relationship between intelligence and academic performance.

### **10.4 Correlation and causation**

Three conditions commonly discussed in causal inference are:

1. Association between variables.
2. Temporal precedence (the cause precedes the effect).
3. Elimination or adequate control of alternative explanations.

Correlation alone establishes only association, not the other causal conditions.

## **11. Important Formulas for UGC-NET**

| Concept                               | Formula                                                                           |
| ------------------------------------- | --------------------------------------------------------------------------------- |
| Pearson correlation                   | \\(r=\frac{\sum (X-\bar X)(Y-\bar Y)}{\sqrt{\sum(X-\bar X)^2\sum(Y-\bar Y)^2}}\\) |
| Spearman correlation (no ties)        | \\(r_s=1-\frac{6\sum d^2}{N(N^2-1)}\\)                                            |
| First-order partial correlation       | \\(r\_{XY.Z}=\frac{r\_{XY}-r\_{XZ}r\_{YZ}}{\sqrt{(1-r\_{XZ}^2)(1-r\_{YZ}^2)}}\\)  |
| Multiple correlation (two predictors) | \\(R^2\_{Y.12}=\frac{r\_{Y1}^2+r\_{Y2}^2-2r\_{Y1}r\_{Y2}r\_{12}}{1-r\_{12}^2}\\)  |
| Coefficient of determination          | \\(r^2\\)                                                                         |
| Multiple coefficient of determination | \\(R^2\\)                                                                         |

## **12. UGC-NET JRF Important Pointers**

1. **Karl Pearson** is associated with product-moment correlation.
2. **Charles Spearman (1904)** introduced rank-order correlation.
3. Pearson correlation measures a linear relationship.
4. Spearman correlation measures a monotonic relationship.
5. Pearson correlation uses actual numerical scores.
6. Spearman correlation uses ranks.
7. Pearson's r ranges from −1 to +1.
8. Spearman's rho ranges from −1 to +1.
9. Partial correlation controls the influence of one or more variables.
10. First-order partial correlation controls one variable.
11. Second-order partial correlation controls two variables.
12. Multiple correlation measures the joint relationship of multiple predictors with one criterion.
13. Multiple correlation coefficient R is non-negative.
14. The square of the correlation coefficient is the coefficient of determination.
15. Correlation does not establish causation.
16. Zero Pearson correlation does not rule out a nonlinear relationship.
17. Spearman correlation is appropriate for ordinal data.
18. Partial correlation is a statistical technique, not an experimental manipulation.
19. Restricted range can reduce the observed correlation.
20. Outliers can substantially influence Pearson's correlation coefficient.

## **13. Common MCQ Traps**

| Statement                                                            | Correct understanding                     |
| -------------------------------------------------------------------- | ----------------------------------------- |
| Pearson correlation measures every type of relationship.             | False; it measures linear association.    |
| Spearman correlation uses actual scores directly.                    | False; it uses ranks.                     |
| Spearman correlation requires normality.                             | False.                                    |
| A zero correlation means no relationship exists.                     | False; nonlinear relationships may exist. |
| Correlation proves causation.                                        | False.                                    |
| Partial correlation controls other variables statistically.          | True.                                     |
| First-order partial correlation controls two variables.              | False; it controls one.                   |
| Multiple correlation can be negative.                                | False; R is non-negative.                 |
| \\(r^2\\) is the coefficient of determination.                       | True.                                     |
| Multiple correlation involves one criterion and multiple predictors. | True.                                     |
| A strong correlation always means a causal relationship.             | False.                                    |
| Spearman correlation is suitable for ranked data.                    | True.                                     |

## **14. Quick Revision Sheet**

| Concept                        | Remember                            |
| ------------------------------ | ----------------------------------- |
| Pearson correlation            | Product-moment correlation          |
| Pearson's developer            | Karl Pearson                        |
| Spearman correlation           | Rank-order correlation              |
| Spearman's developer           | Charles Spearman                    |
| Pearson measures               | Linear relationship                 |
| Spearman measures              | Monotonic relationship              |
| Pearson data                   | Quantitative scores                 |
| Spearman data                  | Ranks / ordinal data                |
| Partial correlation            | Controls other variables            |
| First-order partial            | Controls one variable               |
| Second-order partial           | Controls two variables              |
| Multiple correlation           | One criterion + multiple predictors |
| Pearson/Spearman range         | −1 to +1                            |
| Multiple correlation range     | 0 to +1                             |
| Coefficient of determination   | \\(r^2\\) or \\(R^2\\)              |
| Main limitation of correlation | Cannot establish causation          |

**Final exam takeaway:** The most important distinctions are Pearson vs Spearman, simple vs partial vs multiple correlation, linear vs monotonic relationships, and the interpretation of \\(r^2\\). These are especially useful for conceptual and formula-based UGC-NET questions.
