# **Special Correlation Methods: Biserial, Point-Biserial, Tetrachoric and Phi Coefficient**

A comprehensive, exam-oriented note for **UGC-NET JRF Psychology (December 2026)**, covering definitions, assumptions, formulas, applications, differences and important MCQ traps.

These four correlation methods are used when one or both variables are **dichotomous (divided into two categories)**. The choice of coefficient depends on whether the dichotomy is natural or artificially created and whether the underlying variable is continuous or categorical.

## **1. Introduction to Special Correlation Methods**

In ordinary Pearson correlation, both variables are generally quantitative. However, psychological research frequently involves variables divided into two categories.

Examples:

- Gender categories recorded in a study.
- Pass and fail.
- Employed and unemployed.
- Presence and absence of a particular behaviour.
- High and low anxiety groups created using a cut-off score.

Special correlation coefficients are used to measure relationships involving such variables.

### **1.1 Meaning of dichotomous variables**

A **dichotomous variable** is a variable that has only two categories.

Examples:

| Variable           | Categories               |
| ------------------ | ------------------------ |
| Examination result | Pass / Fail              |
| Employment status  | Employed / Unemployed    |
| Treatment          | Treatment / No treatment |
| Response           | Correct / Incorrect      |
| Disease status     | Present / Absent         |

Dichotomous variables can be classified into two major types.

**A. True or natural dichotomy**

A variable that naturally exists in two distinct categories.

Examples:

- Pass/fail when defined by the examination outcome.
- Presence/absence of a particular condition.
- Correct/incorrect response.

**B. Artificial or derived dichotomy**

A continuous variable that has been divided into two categories using a cut-off point.

Example:

An anxiety score is originally continuous but is divided into:

- High anxiety.
- Low anxiety.

The original anxiety variable is continuous, but it has been artificially converted into two categories.

This distinction is essential for selecting the appropriate correlation coefficient.

## **2. Biserial Correlation**

Important for NET

### **2.1 Meaning and introduction**

**Biserial correlation** measures the relationship between:

- One continuous variable.
- One artificially dichotomised variable.

It is used when one variable is continuous in its underlying nature but has been divided into two categories artificially.

It is represented by:

\\[ r_b \\]

**Example:**

A researcher measures intelligence scores but divides participants into:

- High intelligence.
- Low intelligence.

The researcher wants to examine the relationship between these categories and academic performance.

Since intelligence is originally continuous but artificially divided, biserial correlation is appropriate under its assumptions.

### **2.2 Formula**

\\[ r_b=\frac{M_1-M_0}{\sigma_y} \times\frac{pq}{y} \\]

Where:

- \\(M_1\\) = Mean of the continuous variable for the first group.
- \\(M_0\\) = Mean of the continuous variable for the second group.
- \\(\sigma_y\\) = Standard deviation of the continuous variable.
- \\(p\\) = Proportion of cases in the first category.
- \\(q\\) = Proportion of cases in the second category.
- \\(y\\) = Height of the standard normal curve at the cutting point separating the two groups.

Here:

\\[ p+q=1 \\]

The exact formula may be expressed differently depending on the coding and group definitions.

### **2.3 Assumptions**

1. One variable is continuous in its underlying nature.
2. The continuous variable has been artificially divided into two categories.
3. The underlying continuous variable is approximately normally distributed.
4. The dichotomisation is based on a threshold or cutting point.
5. The relationship between the underlying continuous variable and the other variable is assumed to be linear or consistent with the model.

### **2.4 Applications in psychology**

- Relationship between artificially classified intelligence and academic achievement.
- Relationship between high/low anxiety groups and performance.
- Relationship between artificially divided personality scores and adjustment.
- Psychological testing and educational assessment.

### **2.5 Advantages**

- Useful when a continuous variable has been artificially dichotomised.
- Estimates the relationship that may have existed before categorisation.
- Can recover information about an underlying continuous relationship under its assumptions.

### **2.6 Limitations**

- Depends on the assumption of an underlying normal distribution.
- Requires information about the cutting point and proportions.
- Sensitive to violations of its distributional assumptions.
- Artificially dividing continuous variables generally loses information; retaining the original continuous scores is usually preferable.

**NET memory point:** Biserial correlation = one continuous variable + one artificially dichotomised variable.

## **3. Point-Biserial Correlation**

Very Important for NET

### **3.1 Meaning and introduction**

**Point-biserial correlation** measures the relationship between:

- One continuous variable.
- One naturally dichotomous variable.

It is represented by:

\\[ r\_{pb} \\]

It is mathematically equivalent to Pearson's correlation when one variable is coded as 0 and 1.

**Example:**

A researcher wants to examine the relationship between:

- Examination result: Pass (1) / Fail (0).
- Study hours: Actual number of hours studied.

Since pass/fail is treated as a natural dichotomy and study hours are continuous, point-biserial correlation is appropriate.

### **3.2 Formula**

\\[ r\_{pb}=\frac{M_1-M_0}{\sigma_y} \sqrt{pq} \\]

Where:

- \\(M_1\\) = Mean of the continuous variable for category 1.
- \\(M_0\\) = Mean of the continuous variable for category 0.
- \\(\sigma_y\\) = Standard deviation of the continuous variable.
- \\(p\\) = Proportion of cases in category 1.
- \\(q\\) = Proportion of cases in category 0.

And:

\\[ p+q=1 \\]

### **3.3 Assumptions**

1. One variable is continuous.
2. The other variable is naturally dichotomous.
3. Observations are independent.
4. The continuous variable should be approximately normally distributed within each dichotomous group for conventional parametric inference.
5. The relationship should be appropriately represented by the point-biserial model.

### **3.4 Applications in psychology**

**A. Educational psychology**

- Relationship between pass/fail status and intelligence scores.
- Relationship between correct/incorrect answers and overall test performance.

**B. Clinical psychology**

\- Relationship between presence/absence of a diagnosis and psychological test scores.

**C. Industrial psychology**

- Relationship between selection status and aptitude scores.
- Relationship between employment status and job-related performance measures.

### **3.5 Item analysis and point-biserial correlation**

One particularly important application is **psychological and educational test item analysis**.

Point-biserial correlation is used to examine how well an individual test item discriminates between high-performing and low-performing examinees.

For example:

- Item score: Correct = 1; Incorrect = 0.
- Total test score: Continuous or approximately quantitative.

A positive point-biserial correlation generally indicates that people with higher total test scores are more likely to answer the item correctly.

A negative point-biserial value may indicate:

- A potentially miskeyed item.
- An ambiguous question.
- A poorly functioning item.
- A problem with scoring or coding.

**Important:** The corrected item-total correlation excludes the item from the total score to avoid part-whole inflation. It is often preferred in item analysis.

### **3.6 Advantages**

- Easy to calculate.
- Suitable for naturally dichotomous variables.
- Useful in psychological test construction.
- Helps evaluate the discriminatory power of test items.
- Equivalent to Pearson correlation with 0–1 coding.

### **3.7 Limitations**

- Less appropriate when the dichotomy is artificially created from a continuous variable.
- Can be affected by unequal group proportions.
- May be influenced by outliers in the continuous variable.
- Dichotomous variables provide less information than continuous measurements.

**NET memory point:** Point-biserial = one continuous variable + one naturally dichotomous variable.

## **4. Tetrachoric Correlation**

Important for NET

### **4.1 Meaning and introduction**

**Tetrachoric correlation** measures the relationship between two observed dichotomous variables when both are assumed to represent artificially dichotomised underlying continuous variables.

It is represented by:

\\[ r_t \\]

It estimates the correlation between the two underlying continuous variables before they were divided into categories.

**Example:**

A researcher measures two psychological characteristics:

- Anxiety, divided into high and low.
- Depression, divided into high and low.

If both characteristics are originally continuous and are artificially divided using cut-off scores, tetrachoric correlation may be appropriate.

### **4.2 Basic concept**

Suppose two underlying continuous variables are:

- X = Anxiety score.
- Y = Depression score.

Both variables are divided into two categories.

|              | High depression | Low depression |
| ------------ | --------------- | -------------- |
| High anxiety | a               | b              |
| Low anxiety  | c               | d              |

Tetrachoric correlation estimates the correlation between the original continuous anxiety and depression variables from this 2 × 2 table.

### **4.3 Formula and estimation**

Tetrachoric correlation is generally estimated using the proportions in the four cells of a 2 × 2 contingency table, together with the assumed normal distributions and dichotomisation thresholds.

Unlike Pearson or point-biserial correlation, there is no simple universally used computational shortcut based only on a difference between two means.

Under the assumed bivariate normal model, the cell proportions are used to estimate:

\\[ r_t=\text{Correlation between the two underlying continuous variables} \\]

### **4.4 Assumptions**

1. Both observed variables are dichotomous.
2. Both variables represent underlying continuous characteristics.
3. The underlying variables are approximately normally distributed.
4. The two underlying variables follow a bivariate normal distribution.
5. Each observed dichotomy is produced by a threshold or cutting point.
6. Observations are independent.

### **4.5 Applications in psychology**

- Relationship between artificially divided anxiety and depression scores.
- Relationship between high/low personality characteristics.
- Psychological scale development.
- Latent-variable and factor-analytic research involving dichotomous indicators.
- Analysis of questionnaire items believed to reflect underlying continuous traits.

### **4.6 Advantages**

- Estimates the association between underlying continuous variables.
- Useful when two continuous psychological traits have been artificially categorised.
- Can be useful in latent-variable and psychometric research.

### **4.7 Limitations**

- Requires strong distributional assumptions.
- More complex to calculate than Pearson correlation.
- Estimates may be unstable with small samples or sparse cells.
- Inappropriate when the dichotomous variables are genuinely categorical rather than artificially categorised continuous traits.

**NET memory point:** Tetrachoric correlation = two artificially dichotomised variables.

## **5. Phi Coefficient**

Very Important for NET

### **5.1 Meaning and introduction**

The **phi coefficient** is a measure of association between two naturally dichotomous variables.

It is represented by:

\\[ \phi \\]

It is calculated from a 2 × 2 contingency table.

**Example:**

A researcher examines the relationship between:

- Employment status: Employed / Unemployed.
- Participation in training: Participated / Did not participate.

Both variables are categorical and naturally dichotomous.

Phi coefficient measures the association between them.

### **5.2 Formula**

Consider the following 2 × 2 contingency table:

|       | Y = 1 | Y = 0 |
| ----- | ----- | ----- |
| X = 1 | a     | b     |
| X = 0 | c     | d     |

The phi coefficient is:

\\[ \phi=\frac{ad-bc} {\sqrt{(a+b)(c+d)(a+c)(b+d)}} \\]

Where:

\- a, b, c and d = observed frequencies in the four cells.

### **5.3 Interpretation**

The phi coefficient ranges from:

\\[ -1\leq \phi\leq +1 \\]

- +1 = Perfect positive association.
- −1 = Perfect negative association.
- 0 = No association.

The sign depends on how the categories are coded and ordered.

### **5.4 Applications in psychology**

- Relationship between diagnosis present/absent and treatment received/not received.
- Relationship between pass/fail and employed/unemployed.
- Relationship between two binary behavioural characteristics.
- Analysis of categorical data in psychological research.

### **5.5 Advantages**

- Suitable for two naturally dichotomous variables.
- Easy to calculate using a 2 × 2 contingency table.
- Measures both direction and strength of association.
- Closely related to the chi-square test of association.

### **5.6 Relationship between phi and chi-square**

An important relationship exists between the phi coefficient and the chi-square statistic for a 2 × 2 contingency table.

\\[ \phi=\pm\sqrt{\frac{\chi^2}{N}} \\]

Where:

- \\(\chi^2\\) = Pearson chi-square statistic.
- N = Total sample size.

The sign depends on the direction of association determined by the coding of categories.

**Important:** The chi-square statistic itself does not indicate the direction of association, whereas phi can indicate direction when category coding is specified.

### **5.7 Limitations**

- Applicable to 2 × 2 tables, not general larger contingency tables in its basic form.
- Does not directly estimate the relationship between underlying continuous variables.
- Its magnitude is affected by the marginal distributions of the two variables.
- It is unsuitable for ordinal variables when the ordering information is important.

**NET memory point:** Phi coefficient = two naturally dichotomous variables.

## **6. Comparison of the Four Special Correlation Methods**

Most Important Revision Table

| Correlation method | Variable 1  | Variable 2  | Type of dichotomy |
| ------------------ | ----------- | ----------- | ----------------- |
| Biserial           | Continuous  | Dichotomous | Artificial        |
| Point-biserial     | Continuous  | Dichotomous | Natural           |
| Tetrachoric        | Dichotomous | Dichotomous | Both artificial   |
| Phi coefficient    | Dichotomous | Dichotomous | Both natural      |

### **6.1 Detailed comparison**

| Basis                           | Biserial                                                    | Point-biserial                                   | Tetrachoric                                                       | Phi                                                  |
| ------------------------------- | ----------------------------------------------------------- | ------------------------------------------------ | ----------------------------------------------------------------- | ---------------------------------------------------- |
| Symbol                          | \\(r_b\\)                                                   | \\(r\_{pb}\\)                                    | \\(r_t\\)                                                         | \\(\phi\\)                                           |
| Number of variables             | 2                                                           | 2                                                | 2                                                                 | 2                                                    |
| Continuous variables            | One underlying continuous variable                          | One observed continuous variable                 | Two underlying continuous variables                               | None required                                        |
| Dichotomous variables           | One                                                         | One                                              | Two                                                               | Two                                                  |
| Assumed underlying distribution | Normal                                                      | Normality relevant for conventional inference    | Bivariate normal                                                  | No latent normality assumption                       |
| Main purpose                    | Estimate relationship with an artificially divided variable | Relationship involving a natural binary variable | Estimate relationship between two underlying continuous variables | Association between two binary categorical variables |
| Common application              | Artificial high/low grouping                                | Item analysis                                    | Dichotomised psychological traits                                 | 2 × 2 categorical association                        |

## **7. How to Select the Correct Correlation Coefficient**

This is one of the most important conceptual areas for UGC-NET.

| Situation                                      | Appropriate coefficient |
| ---------------------------------------------- | ----------------------- |
| Two continuous variables                       | Pearson product-moment  |
| Two ranked/ordinal variables                   | Spearman rank-order     |
| One continuous + one artificially dichotomised | Biserial                |
| One continuous + one naturally dichotomous     | Point-biserial          |
| Two artificially dichotomised variables        | Tetrachoric             |
| Two naturally dichotomous variables            | Phi                     |

### **Easy memory trick**

- **Biserial:** One artificial dichotomy.
- **Point-biserial:** One natural dichotomy.
- **Tetrachoric:** Two artificial dichotomies.
- **Phi:** Two natural dichotomies.

## **8. Important Conceptual Distinctions**

### **8.1 Biserial vs Point-Biserial**

Both involve one continuous variable and one dichotomous variable.

The difference is the nature of the dichotomy.

| Biserial                                         | Point-biserial                                         |
| ------------------------------------------------ | ------------------------------------------------------ |
| Artificial dichotomy                             | Natural dichotomy                                      |
| Assumes underlying continuous variable           | Treats variable as genuinely binary                    |
| Estimates association before artificial division | Measures association with the observed binary variable |
| Symbol \\(r_b\\)                                 | Symbol \\(r\_{pb}\\)                                   |

### **8.2 Tetrachoric vs Phi**

Both involve two dichotomous variables.

The difference is whether the dichotomies represent underlying continuous variables.

| Tetrachoric                             | Phi                                         |
| --------------------------------------- | ------------------------------------------- |
| Both dichotomies are artificial         | Both dichotomies are natural                |
| Assumes underlying continuous variables | No underlying continuous variables required |
| Assumes bivariate normality             | Uses a 2 × 2 contingency table              |
| Estimates latent correlation            | Measures observed categorical association   |

### **8.3 Point-Biserial vs Phi**

| Point-biserial                         | Phi                               |
| -------------------------------------- | --------------------------------- |
| One continuous and one binary variable | Two binary variables              |
| Related to Pearson correlation         | Related to chi-square             |
| Useful in item analysis                | Useful in categorical association |

## **9. Important UGC-NET JRF Pointers**

1. Biserial correlation is used when one variable is artificially dichotomised.
2. Point-biserial correlation is used when one variable is naturally dichotomous.
3. Tetrachoric correlation is used when both variables are artificially dichotomised.
4. Phi coefficient is used when both variables are naturally dichotomous.
5. Point-biserial correlation is mathematically equivalent to Pearson correlation when the binary variable is coded 0 and 1.
6. Biserial correlation estimates the relationship with an underlying continuous variable.
7. Tetrachoric correlation estimates the relationship between two underlying continuous variables.
8. Phi coefficient is calculated from a 2 × 2 contingency table.
9. Phi coefficient is related to the chi-square statistic.
10. Point-biserial correlation is frequently used in psychological test item analysis.
11. Corrected item-total correlation is often preferred to avoid part-whole inflation.
12. Tetrachoric correlation assumes underlying bivariate normality.
13. Artificial dichotomisation of continuous variables generally results in loss of information.
14. The sign of phi depends on category coding.
15. Phi and point-biserial are not interchangeable.

## **10. Common MCQ Traps**

| Statement                                                                                  | Correct answer |
| ------------------------------------------------------------------------------------------ | -------------- |
| Biserial correlation involves two naturally dichotomous variables.                         | False          |
| Point-biserial correlation involves one continuous and one naturally dichotomous variable. | True           |
| Tetrachoric correlation involves two artificially dichotomised variables.                  | True           |
| Phi coefficient is used for two naturally dichotomous variables.                           | True           |
| Point-biserial correlation is used in item analysis.                                       | True           |
| Tetrachoric correlation assumes bivariate normality of underlying variables.               | True           |
| Phi coefficient is calculated using a 2 × 2 contingency table.                             | True           |
| Biserial correlation is used when both variables are continuous.                           | False          |
| Phi coefficient is identical to tetrachoric correlation.                                   | False          |
| Point-biserial correlation is mathematically related to Pearson correlation.               | True           |
| Artificial dichotomisation preserves all information.                                      | False          |
| Phi coefficient is related to the chi-square statistic.                                    | True           |

## **11. Quick Revision Sheet**

| Method         | Variables           | Dichotomy       | Key association |
| -------------- | ------------------- | --------------- | --------------- |
| Biserial       | Continuous + binary | Artificial      | \\(r_b\\)       |
| Point-biserial | Continuous + binary | Natural         | \\(r\_{pb}\\)   |
| Tetrachoric    | Binary + binary     | Both artificial | \\(r_t\\)       |
| Phi            | Binary + binary     | Both natural    | \\(\phi\\)      |

**Four-point memory formula for the exam:**

- **Biserial = 1 artificial**
- **Point-biserial = 1 natural**
- **Tetrachoric = 2 artificial**
- **Phi = 2 natural**

The most frequently tested distinction is the difference between **natural and artificial dichotomies**. Make sure you can identify the correct coefficient from a short research scenario, not merely memorise the definitions.
