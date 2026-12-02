# **Factor Analysis: Assumptions, Methods, Rotation and Interpretation**

A comprehensive, exam-oriented note for **UGC-NET JRF Psychology (December 2026)**, covering the meaning, types, assumptions, methods of extraction, factor rotation, interpretation, applications and important MCQ traps.

## **1. Meaning and Introduction to Factor Analysis**

**Factor analysis** is a multivariate statistical technique used to identify underlying factors or dimensions that explain the pattern of correlations among a large number of observed variables.

It reduces a large number of related variables into a smaller number of meaningful factors.

In psychology, many psychological characteristics cannot be measured directly. Instead, they are assessed through several observable behaviours, responses or test items.

Factor analysis helps identify the underlying psychological dimensions responsible for the relationships among these observed variables.

**Example:**

A researcher administers a personality questionnaire containing 30 items.

The items may measure:

- Sociability.
- Talkativeness.
- Assertiveness.
- Emotional stability.
- Worry.
- Mood fluctuations.

Factor analysis may identify a smaller number of underlying dimensions, such as Extraversion and Neuroticism.

Thus, factor analysis helps explain the relationships among observed variables through a smaller number of underlying factors.

### **1.1 Important characteristics**

1. It is a multivariate statistical technique.
2. It examines relationships among several observed variables.
3. It identifies underlying dimensions called factors.
4. It reduces the complexity of large datasets.
5. It is widely used in psychological test construction and validation.
6. It helps identify the structure of psychological constructs.
7. It can be used for exploratory and confirmatory purposes.

### **1.2 Important terminology**

| Term               | Meaning                                                             |
| ------------------ | ------------------------------------------------------------------- |
| Observed variables | Variables directly measured or recorded                             |
| Latent variables   | Underlying variables that cannot be directly observed               |
| Factor             | Underlying dimension explaining correlations among variables        |
| Factor loading     | Relationship between an observed variable and a factor              |
| Communality        | Proportion of a variable's variance explained by the common factors |
| Uniqueness         | Variance specific to a variable, including measurement error        |
| Eigenvalue         | Amount of variance accounted for by a factor                        |
| Factor matrix      | Matrix showing factor loadings                                      |
| Rotation           | Procedure used to obtain a more interpretable factor structure      |
| Factor score       | Estimated score of an individual on an underlying factor            |

## **2. Historical Background and Important Contributors**

Factor analysis developed through the work of several psychologists and statisticians.

| Contributor             | Major contribution                                                                      |
| ----------------------- | --------------------------------------------------------------------------------------- |
| Francis Galton          | Early work on individual differences, correlation and measurement                       |
| Charles Spearman (1904) | Two-factor theory of intelligence; early application of factor analysis                 |
| Karl Pearson            | Mathematical and statistical foundations, including correlation                         |
| Louis Leon Thurstone    | Multiple-factor theory; centroid method; simple structure                               |
| Raymond B. Cattell      | Factor-analytic approach to personality; scree test                                     |
| Godfrey Thomson         | Sampling theory of intelligence                                                         |
| J. P. Guilford          | Structure of Intellect model and factor-analytic research                               |
| Henry Kaiser            | Kaiser criterion and Varimax rotation                                                   |
| Lee J. Cronbach         | Psychometric theory and reliability; not primarily a factor-extraction method developer |

**Important NET point:** Charles Spearman is associated with the early development of factor analysis through his two-factor theory of intelligence (1904).

# **3. Types of Factor Analysis**

Factor analysis is broadly classified into two major types.

## **3.1 Exploratory Factor Analysis (EFA)**

**Exploratory Factor Analysis** is used when the researcher does not have a clearly established factor structure and wants to discover the underlying dimensions in a dataset.

It explores how many factors may exist and which observed variables are associated with each factor.

**Example:**

A researcher develops a new psychological questionnaire containing 40 items to measure emotional adjustment.

The researcher does not know how many underlying dimensions exist.

EFA may identify factors such as:

- Emotional regulation.
- Social adjustment.
- Self-confidence.
- Stress management.

### **Characteristics**

1. Used to explore underlying factor structures.
2. Does not require a fully specified factor structure beforehand.
3. Helps identify the number of factors.
4. Examines the relationship between observed variables and factors.
5. Commonly used during early stages of scale development.

## **3.2 Confirmatory Factor Analysis (CFA)**

**Confirmatory Factor Analysis** is used to test whether an already specified factor structure fits the observed data.

The researcher begins with a theoretically established model and examines whether the data support it.

**Example:**

A researcher believes that a psychological well-being scale contains four dimensions:

- Self-acceptance.
- Positive relationships.
- Autonomy.
- Purpose in life.

CFA tests whether the observed questionnaire responses fit this four-factor model.

### **Characteristics**

1. Based on a theoretically specified model.
2. Tests an expected factor structure.
3. Examines relationships between observed and latent variables.
4. Uses model-fit indices.
5. Commonly used for validation of established psychological scales.

### **EFA vs CFA**

| Basis               | EFA                         | CFA                              |
| ------------------- | --------------------------- | -------------------------------- |
| Full form           | Exploratory Factor Analysis | Confirmatory Factor Analysis     |
| Purpose             | Discover factor structure   | Test specified factor structure  |
| Prior theory        | Less restrictive            | Requires a specified model       |
| Factor structure    | Explored from data          | Specified before analysis        |
| Main use            | Scale development           | Scale validation                 |
| Model specification | More flexible               | More restrictive                 |
| Common question     | How many factors exist?     | Does the proposed structure fit? |

**NET memory point:** EFA explores; CFA confirms.

# **4. Assumptions of Factor Analysis**

Very Important for NET

Factor analysis requires several statistical and conceptual conditions for meaningful results.

## **4.1 Adequate sample size**

An adequate number of participants is required to obtain stable factor solutions.

Sample size depends on:

- Number of variables.
- Strength of factor loadings.
- Number of common factors.
- Communalities.
- Number of indicators per factor.
- Complexity of the model.

A commonly quoted guideline is 5–10 participants per variable, but this is not a universal requirement.

Larger samples are generally preferred, especially when factor loadings are weak or communalities are low.

**Important:** There is no single sample-size rule that applies to every factor analysis.

## **4.2 Correlation among variables**

Factor analysis requires meaningful relationships among the observed variables.

If all variables are unrelated, there is little common variance to explain.

However, if variables are excessively correlated, multicollinearity or singularity may create problems.

## **4.3 Linearity**

Factor analysis generally assumes that relationships among observed variables can be represented adequately through linear associations.

Strong nonlinear relationships may not be captured appropriately by conventional factor analysis.

## **4.4 Multivariate normality**

Multivariate normality is particularly important for certain estimation methods, especially maximum likelihood factor analysis, and for conventional inferential procedures.

However, it is not an absolute requirement for every extraction method.

For example:

- Principal axis factoring does not require strict multivariate normality.
- Maximum likelihood estimation relies more strongly on distributional assumptions.

## **4.5 Absence of extreme multicollinearity and singularity**

Variables should have sufficient relationships to permit factor extraction, but they should not be perfectly correlated.

- **Multicollinearity:** Very high correlations among variables.
- **Singularity:** One variable can be expressed as an exact linear combination of other variables.

These conditions can make the correlation matrix difficult or impossible to invert.

## **4.6 Appropriate measurement**

Variables should generally be quantitative and measured at interval or ratio levels for conventional Pearson-based factor analysis.

However, categorical and ordinal data can also be analysed using suitable methods, such as:

- Tetrachoric correlations for binary indicators.
- Polychoric correlations for ordinal indicators.

## **4.7 Adequate communalities**

Variables should have sufficient common variance with the other variables.

Low communalities indicate that the extracted common factors explain relatively little of a variable's variance.

## **4.8 Factorability**

The correlation matrix should contain enough common variance to justify factor analysis.

Factorability is commonly examined using:

- Kaiser-Meyer-Olkin (KMO) measure.
- Bartlett's test of sphericity.

# **5. Tests of Factorability**

## **5.1 Kaiser-Meyer-Olkin (KMO) Measure**

The **Kaiser-Meyer-Olkin measure of sampling adequacy** examines whether the pattern of correlations is suitable for factor analysis.

It compares the magnitude of observed correlations with the magnitude of partial correlations.

A high KMO value indicates that correlations among variables can be explained reasonably well by common factors.

### **Interpretation of KMO**

| KMO value  | Interpretation      |
| ---------- | ------------------- |
| 0.90–1.00  | Excellent           |
| 0.80–0.89  | Very good           |
| 0.70–0.79  | Good                |
| 0.60–0.69  | Mediocre/acceptable |
| 0.50–0.59  | Poor                |
| Below 0.50 | Unacceptable        |

These are commonly used guidelines, not rigid universal standards.

**Important:** KMO values are generally expected to be at least 0.50 before proceeding with factor analysis.

## **5.2 Bartlett's Test of Sphericity**

Bartlett's test examines whether the observed correlation matrix is significantly different from an identity matrix.

An identity matrix would indicate that the variables are uncorrelated.

### **Hypotheses**

**Null hypothesis (H₀):**

The correlation matrix is an identity matrix.

**Alternative hypothesis (H₁):**

The correlation matrix is not an identity matrix.

### **Interpretation**

- Significant result (p < 0.05): Reject H₀; there is evidence of correlations suitable for factor analysis.
- Non-significant result (p ≥ 0.05): Insufficient evidence that the correlation matrix differs from an identity matrix.

**NET point:** A significant Bartlett's test supports factorability.

### **KMO vs Bartlett's Test**

| KMO                                            | Bartlett's Test                                                      |
| ---------------------------------------------- | -------------------------------------------------------------------- |
| Measures sampling adequacy                     | Tests whether the correlation matrix differs from an identity matrix |
| Based on correlations and partial correlations | Based on the correlation matrix                                      |
| Higher values are preferred                    | Significant p-value is preferred                                     |
| Generally, KMO ≥ 0.50                          | Generally, p < 0.05                                                  |

# **6. Methods of Factor Extraction**

Factor extraction refers to the statistical procedures used to identify the underlying factors from observed variables.

Several methods are available.

## **6.1 Principal Component Analysis (PCA)**

**Principal Component Analysis** is a data-reduction technique that transforms a set of correlated observed variables into a smaller set of uncorrelated components.

It creates components that account for as much total variance as possible.

### **Characteristics**

1. Reduces the number of observed variables.
2. Uses total variance, including common, specific and error variance.
3. Produces uncorrelated components.
4. Components are linear combinations of observed variables.
5. Commonly used for data reduction.

### **Example**

A researcher has 20 academic-performance indicators.

PCA may combine them into a smaller number of components representing broad performance dimensions.

### **Important distinction**

PCA is frequently discussed alongside factor analysis, but it is **not technically a common factor analysis method**.

- PCA explains total observed variance.
- Common factor analysis explains shared variance among observed variables.

This distinction is very important for UGC-NET.

## **6.2 Principal Axis Factoring (PAF)**

Principal Axis Factoring is a common factor extraction method that identifies underlying factors using the shared variance among observed variables.

It attempts to explain the common variance rather than total variance.

### **Characteristics**

1. Focuses on common variance.
2. Estimates communalities.
3. Extracts underlying latent factors.
4. Does not require strict multivariate normality.
5. Commonly used in exploratory factor analysis.

**Important:** PAF is particularly useful when the research goal is to identify latent psychological constructs.

## **6.3 Maximum Likelihood Method (ML)**

Maximum Likelihood Factor Analysis estimates factor loadings and other parameters by finding the values that make the observed data most likely under the specified factor model.

### **Characteristics**

1. Uses statistical estimation procedures.
2. Generally assumes multivariate normality for conventional inference.
3. Allows statistical testing of the factor model.
4. Provides standard errors and confidence intervals under its assumptions.
5. Can be used to compare alternative factor models.

**Important:** Maximum likelihood is useful when researchers want statistical tests and inferential procedures for factor models.

## **6.4 Centroid Method**

The centroid method is an early method of factor extraction associated with **Louis Leon Thurstone**.

It uses a mathematical procedure based on the correlation matrix to obtain factors.

### **Characteristics**

- Historically important in factor analysis.
- Associated with Thurstone.
- Used in early developments of multiple-factor analysis.
- Has largely been replaced by more modern extraction procedures in many applications.

## **6.5 Image Factoring**

Image factoring is based on the concept of common variance estimated through the predictable portions of variables from the remaining variables.

It separates the predictable or common component from the unique component.

It is associated with the image theory of factor analysis.

# **7. Principal Component Analysis vs Common Factor Analysis**

Frequently Tested

| Basis             | PCA                            | Common Factor Analysis                                 |
| ----------------- | ------------------------------ | ------------------------------------------------------ |
| Main purpose      | Data reduction                 | Identify latent factors                                |
| Variance used     | Total variance                 | Common variance                                        |
| Specific variance | Included                       | Excluded from common factors                           |
| Error variance    | Included                       | Excluded from common factors                           |
| Output            | Components                     | Factors                                                |
| Main focus        | Summarising observed variables | Explaining correlations                                |
| Examples          | Principal components           | Principal axis factoring, maximum likelihood factoring |

**Remember:** PCA is a component-based reduction technique; PAF and maximum likelihood are common factor extraction methods.

# **8. Determining the Number of Factors**

One of the most important decisions in factor analysis is determining how many factors should be retained.

Several methods are used.

## **8.1 Kaiser Criterion (Eigenvalue-Greater-Than-One Rule)**

The Kaiser criterion recommends retaining factors with eigenvalues greater than 1 when analysing a correlation matrix.

### **Meaning of eigenvalue**

An eigenvalue indicates the amount of variance accounted for by a factor or component.

For standardised variables, an eigenvalue greater than 1 indicates that the factor accounts for more variance than a single standardised variable.

**Example:**

| Factor   | Eigenvalue | Decision       |
| -------- | ---------- | -------------- |
| Factor 1 | 4.5        | Retain         |
| Factor 2 | 2.8        | Retain         |
| Factor 3 | 1.4        | Retain         |
| Factor 4 | 0.8        | Usually reject |
| Factor 5 | 0.4        | Usually reject |

According to the Kaiser criterion, the first three factors would be retained.

**Important:** The eigenvalue-greater-than-one rule is a guideline and may overestimate or underestimate the number of factors.

## **8.2 Scree Test**

The **scree test** was introduced by Raymond B. Cattell (1966).

It involves plotting eigenvalues against the factor or component numbers.

Researchers identify the point where the curve changes from a steep decline to a relatively flat line.

This point is called the **elbow**.

Factors before the elbow are generally retained, while factors after it are considered to explain relatively little additional variance.

**NET point:** Scree test = Raymond Cattell.

## **8.3 Percentage of Variance Explained**

Researchers examine the cumulative percentage of variance explained by retained factors.

A larger cumulative percentage generally indicates that the retained factors explain more of the observed variance.

However, there is no universal percentage threshold for all psychological studies.

## **8.4 Parallel Analysis**

Parallel analysis compares the observed eigenvalues with eigenvalues obtained from random data of the same dimensions.

Factors are retained when their observed eigenvalues exceed the corresponding random-data eigenvalues.

It is often considered more accurate than relying only on the Kaiser criterion.

## **8.5 Theoretical Considerations**

The number of retained factors should also make theoretical and psychological sense.

Researchers should consider:

- Theoretical relevance.
- Interpretability.
- Number of variables loading on each factor.
- Reliability and stability.
- Replication in other samples.

**Important:** Factor retention should not be based solely on an eigenvalue rule.

# **9. Factor Rotation**

Very Important for NET

## **9.1 Meaning of factor rotation**

**Factor rotation** is a mathematical procedure used to obtain a simpler and more interpretable factor structure.

After extraction, the initial factor solution may contain complex loadings, making it difficult to understand which variables belong to which factors.

Rotation rearranges the factor axes to produce a clearer pattern of loadings.

It does not fundamentally change the overall fit of an orthogonal factor solution or the total common variance represented by the retained factors.

### **Purpose of rotation**

1. Improve interpretability.
2. Achieve a simpler factor structure.
3. Make it easier to identify variables associated with each factor.
4. Reduce complex loading patterns.
5. Help identify meaningful psychological dimensions.

## **9.2 Types of Factor Rotation**

Factor rotation is broadly classified into:

1. Orthogonal rotation.
2. Oblique rotation.

### **A. Orthogonal Rotation**

Orthogonal rotation assumes that the extracted factors are uncorrelated with one another.

The angle between the rotated factor axes remains 90 degrees.

Common methods include:

- Varimax.
- Quartimax.
- Equamax.

#### **1. Varimax Rotation**

**Developed by Henry Kaiser (1958).**

Varimax is the most commonly discussed orthogonal rotation method.

It maximises the variance of squared factor loadings within each factor.

Its objective is to produce:

- High loadings on some variables.
- Low loadings on other variables.

This creates a clearer factor structure.

**Example:**

A personality questionnaire may show:

- Items related to sociability loading highly on Factor 1.
- Items related to emotional instability loading highly on Factor 2.

Varimax attempts to make these loading patterns clearer while keeping the factors uncorrelated.

**NET point:** Varimax = Orthogonal rotation = Kaiser.

#### **2. Quartimax Rotation**

Quartimax attempts to simplify the factor structure by simplifying the loading pattern of each variable.

It seeks to make each variable load highly on fewer factors.

A limitation is that it can produce a general factor on which many variables load highly.

**NET point:** Quartimax simplifies variables.

#### **3. Equamax Rotation**

Equamax combines aspects of Varimax and Quartimax.

It attempts to balance the simplification of factors and variables.

### **B. Oblique Rotation**

Oblique rotation allows the extracted factors to correlate with one another.

This is especially appropriate in psychology because many psychological characteristics are related.

Common methods include:

- Direct Oblimin.
- Promax.

#### **1. Direct Oblimin**

Direct Oblimin is an oblique rotation method that allows factors to correlate.

It is useful when psychological dimensions are expected to have relationships.

#### **2. Promax Rotation**

Promax is another oblique rotation method.

It is computationally efficient and is often used for larger datasets.

It begins with a simpler orthogonal solution and then permits correlated factors.

## **9.3 Orthogonal vs Oblique Rotation**

| Basis                     | Orthogonal Rotation                        | Oblique Rotation                          |
| ------------------------- | ------------------------------------------ | ----------------------------------------- |
| Factor relationship       | Factors remain uncorrelated                | Factors may correlate                     |
| Angle                     | 90 degrees                                 | Not necessarily 90 degrees                |
| Main methods              | Varimax, Quartimax, Equamax                | Direct Oblimin, Promax                    |
| Psychological application | When factors are theoretically independent | When psychological dimensions are related |
| Factor correlation        | Zero                                       | May be non-zero                           |

**Important NET point:** In psychology, oblique rotation is often more realistic because psychological traits such as anxiety, stress, self-esteem and emotional adjustment may be correlated.

# **10. Interpretation of Factor Analysis**

After extracting and rotating the factors, researchers interpret the factor solution.

Interpretation involves examining factor loadings, communalities, eigenvalues and the overall factor structure.

## **10.1 Factor Loadings**

A **factor loading** indicates the strength and direction of the relationship between an observed variable and an underlying factor.

It is often interpreted similarly to a correlation coefficient in standardised factor solutions.

For example:

| Variable         | Factor 1 | Factor 2 |
| ---------------- | -------- | -------- |
| Sociability      | 0.85     | 0.10     |
| Talkativeness    | 0.80     | 0.15     |
| Assertiveness    | 0.75     | 0.20     |
| Worry            | 0.12     | 0.82     |
| Mood instability | 0.18     | 0.78     |

Interpretation:

- Factor 1 represents Extraversion.
- Factor 2 represents Neuroticism.

Variables with high loadings on a factor help researchers identify and name that factor.

### **Common guidelines for factor loadings**

| Loading magnitude | General interpretation  |
| ----------------- | ----------------------- |
| 0.30              | Minimal or weak loading |
| 0.40              | Moderate loading        |
| 0.50              | Stronger loading        |
| 0.60 or above     | High loading            |

These are conventional guidelines, not fixed rules. Interpretation depends on sample size, communalities and the purpose of the analysis.

**Important:** The sign of a factor loading indicates direction, not the strength of the relationship. A loading of −0.80 is as strong in magnitude as +0.80.

## **10.2 Communality**

**Communality** refers to the proportion of variance in an observed variable explained by the common factors.

It is represented by:

\\[ h^2 \\]

For an orthogonal factor solution:

\\[ h^2=a_1^2+a_2^2+\cdots+a_k^2 \\]

Where:

- \\(a_1,a_2,\ldots,a_k\\) = Factor loadings of a variable.
- k = Number of retained factors.

### **Example**

Suppose a variable has loadings:

- Factor 1 = 0.60.
- Factor 2 = 0.50.

Then:

\\[ h^2=0.60^2+0.50^2 \\]

\\[ =0.36+0.25 \\]

\\[ \boxed{h^2=0.61} \\]

Therefore, 61% of the variance in the variable is explained by the two common factors.

## **10.3 Uniqueness**

Uniqueness refers to the proportion of variance in an observed variable not explained by the common factors.

It includes:

- Specific variance.
- Measurement error.

For a standardised variable:

\\[ u^2=1-h^2 \\]

If communality is 0.61:

\\[ u^2=1-0.61=0.39 \\]

Therefore, 39% of the variance is unique or unexplained by the common factors.

## **10.4 Eigenvalues**

An eigenvalue represents the amount of variance explained by a factor or component.

A higher eigenvalue indicates that the factor accounts for more variance.

For a correlation matrix based on standardised variables, the sum of all eigenvalues equals the number of variables.

## **10.5 Cross-loading**

Cross-loading occurs when an observed variable has substantial loadings on more than one factor.

Example:

| Variable             | Factor 1 | Factor 2 |
| -------------------- | -------- | -------- |
| Emotional confidence | 0.62     | 0.58     |

This variable loads substantially on both factors.

Cross-loading can make interpretation difficult because the variable may represent more than one psychological dimension.

## **10.6 Naming the factors**

Factors are named based on the psychological meaning of the variables that load highly on them.

Example:

| Variables with high loadings              | Possible factor name |
| ----------------------------------------- | -------------------- |
| Sociability, talkativeness, assertiveness | Extraversion         |
| Worry, emotional instability, nervousness | Neuroticism          |
| Planning, organisation, responsibility    | Conscientiousness    |
| Creativity, imagination, curiosity        | Openness             |

Factor naming involves theoretical judgement and should not be based only on statistical values.

# **11. Factor Matrix and Rotated Factor Matrix**

### **11.1 Factor matrix**

A factor matrix contains the loadings of observed variables on the extracted factors before rotation.

It shows the initial relationship between variables and factors.

### **11.2 Rotated factor matrix**

A rotated factor matrix contains the factor loadings after the rotation procedure.

It is usually easier to interpret because rotation aims to achieve a simpler structure.

**NET point:** The rotated factor matrix is commonly used for identifying and naming factors.

### **11.3 Pattern Matrix and Structure Matrix**

These are particularly important when oblique rotation is used.

**Pattern Matrix:**

- Shows the unique contribution of each factor to an observed variable.
- Represents regression-like coefficients of variables on factors.

**Structure Matrix:**

\- Shows the correlations between observed variables and factors.

When factors are correlated, the pattern and structure matrices are not necessarily identical.

| Pattern Matrix                                            | Structure Matrix                                 |
| --------------------------------------------------------- | ------------------------------------------------ |
| Factor-variable regression coefficients                   | Factor-variable correlations                     |
| Shows unique factor contributions                         | Shows overall associations                       |
| Used to interpret factor structure under oblique rotation | Shows correlations between variables and factors |

**NET point:** Pattern matrix and structure matrix are particularly relevant to oblique rotation.

# **12. Factor Analysis in Psychological Research**

Factor analysis has several applications in psychology.

### **12.1 Intelligence testing**

- Identification of general and specific cognitive abilities.
- Study of verbal, numerical and spatial abilities.
- Development of intelligence tests.

Example: Spearman's two-factor theory.

### **12.2 Personality assessment**

- Identification of personality dimensions.
- Development of personality inventories.
- Examination of personality structure.

Example: Cattell's 16 Personality Factors and the Five-Factor Model.

### **12.3 Psychological test construction**

- Identifying dimensions represented by questionnaire items.
- Removing redundant items.
- Examining construct validity.
- Developing subscales.

### **12.4 Clinical psychology**

- Identification of dimensions underlying symptoms.
- Study of anxiety and depression scales.
- Development of clinical assessment instruments.

### **12.5 Educational psychology**

- Identification of dimensions of academic aptitude.
- Development of achievement tests.
- Examination of learning-related factors.

# **13. Important Theories Related to Factor Analysis**

## **13.1 Spearman's Two-Factor Theory (1904)**

Charles Spearman proposed that intelligence consists of:

1. General intelligence (g).
2. Specific abilities (s).

**General factor (g):**

- Common to different intellectual tasks.
- Influences overall intellectual performance.

**Specific factor (s):**

- Unique to a particular task.
- Explains abilities required for specific activities.

Spearman used correlations among test performances to support his theory.

## **13.2 Thurstone's Multiple-Factor Theory**

Louis Leon Thurstone challenged the idea that intelligence could be adequately described by a single general factor.

He proposed several primary mental abilities.

His original group commonly includes:

1. Verbal Comprehension (V).
2. Word Fluency (W).
3. Number (N).
4. Spatial Visualization (S).
5. Associative Memory (M).
6. Perceptual Speed (P).
7. Inductive Reasoning (R).

**Important:** Thurstone's theory is associated with multiple-factor analysis and the concept of simple structure.

## **13.3 Cattell's Factor-Analytic Approach**

Raymond B. Cattell used factor analysis extensively in personality research.

He developed the **16 Personality Factors (16PF)** model.

He also proposed:

- Fluid intelligence (Gf).
- Crystallised intelligence (Gc).

**Important:** Cattell is associated with the scree test and factor-analytic approaches to personality and intelligence.

# **14. Limitations of Factor Analysis**

1. Results depend on the quality of the data.
2. Factor solutions can differ depending on extraction and rotation methods.
3. Naming factors involves subjective interpretation.
4. Inadequate sample sizes can produce unstable solutions.
5. Factor analysis does not establish causal relationships.
6. Different researchers may obtain different factor structures.
7. Incorrect decisions about the number of factors can lead to misleading conclusions.
8. Cross-loading variables may complicate interpretation.
9. It may not capture complex nonlinear relationships adequately.
10. A statistically good factor structure does not automatically establish construct validity.

# **15. Important Comparison Tables for UGC-NET**

## **15.1 Extraction methods**

| Method                   | Main purpose             | Important feature                       |
| ------------------------ | ------------------------ | --------------------------------------- |
| PCA                      | Data reduction           | Uses total variance                     |
| Principal Axis Factoring | Common factor extraction | Uses common variance                    |
| Maximum Likelihood       | Common factor extraction | Statistical inference and model testing |
| Centroid Method          | Early factor extraction  | Associated with Thurstone               |
| Image Factoring          | Common factor extraction | Uses predictable variance               |

## **15.2 Rotation methods**

| Rotation       | Type       | Main characteristic                        |
| -------------- | ---------- | ------------------------------------------ |
| Varimax        | Orthogonal | Simplifies factor loadings                 |
| Quartimax      | Orthogonal | Simplifies variables                       |
| Equamax        | Orthogonal | Combines aspects of Varimax and Quartimax  |
| Direct Oblimin | Oblique    | Allows correlated factors                  |
| Promax         | Oblique    | Computationally efficient oblique rotation |

## **15.3 Important factor-analysis terms**

| Term              | Meaning                                                       |
| ----------------- | ------------------------------------------------------------- |
| Factor loading    | Relationship between variable and factor                      |
| Communality       | Variance explained by common factors                          |
| Uniqueness        | Specific variance plus error variance                         |
| Eigenvalue        | Variance accounted for by factor/component                    |
| Cross-loading     | Variable loads substantially on multiple factors              |
| KMO               | Sampling adequacy                                             |
| Bartlett's test   | Tests whether correlation matrix differs from identity matrix |
| Scree test        | Determines factor retention using an elbow                    |
| Parallel analysis | Compares observed eigenvalues with random-data eigenvalues    |
| Factor rotation   | Improves interpretability                                     |

# **16. UGC-NET JRF Important Pointers**

1. Charles Spearman developed the early factor-analytic approach to intelligence in 1904.
2. Spearman proposed general (g) and specific (s) factors.
3. Thurstone proposed multiple primary mental abilities.
4. Thurstone is associated with the centroid method and simple structure.
5. Raymond Cattell developed the scree test.
6. Kaiser developed the Kaiser criterion and Varimax rotation.
7. EFA explores the underlying factor structure.
8. CFA tests a theoretically specified factor structure.
9. PCA uses total variance.
10. Common factor analysis focuses on shared variance.
11. Principal Axis Factoring is a common factor extraction method.
12. Maximum Likelihood is an estimation method that permits statistical inference under its assumptions.
13. KMO measures sampling adequacy.
14. Bartlett's test examines whether the correlation matrix differs from an identity matrix.
15. KMO values of 0.50 or above are generally considered acceptable.
16. A significant Bartlett's test supports factorability.
17. Kaiser criterion retains factors with eigenvalues greater than 1.
18. Scree test identifies the elbow in the eigenvalue plot.
19. Parallel analysis compares observed eigenvalues with random-data eigenvalues.
20. Varimax is an orthogonal rotation.
21. Direct Oblimin and Promax are oblique rotations.
22. Orthogonal rotation assumes uncorrelated factors.
23. Oblique rotation permits correlated factors.
24. Communality represents variance explained by common factors.
25. Uniqueness includes specific variance and error variance.
26. Factor loading indicates the relationship between a variable and a factor.
27. Cross-loading occurs when a variable loads on multiple factors.
28. Pattern and structure matrices are particularly important in oblique rotation.
29. Factor analysis is widely used in psychological test construction and validation.
30. Factor analysis does not establish causation.

# **17. Common MCQ Traps**

| Statement                                                                  | Correct understanding                               |
| -------------------------------------------------------------------------- | --------------------------------------------------- |
| Factor analysis is a univariate statistical technique.                     | False; it is multivariate.                          |
| PCA is technically identical to common factor analysis.                    | False.                                              |
| PCA uses total variance.                                                   | True.                                               |
| Principal Axis Factoring focuses on common variance.                       | True.                                               |
| EFA tests a fully specified theoretical model.                             | False; CFA does this.                               |
| CFA tests a proposed factor structure.                                     | True.                                               |
| KMO examines sampling adequacy.                                            | True.                                               |
| Bartlett's test should be significant for factorability.                   | True.                                               |
| Kaiser criterion retains eigenvalues below 1.                              | False; the conventional rule retains those above 1. |
| Scree test was developed by Cattell.                                       | True.                                               |
| Varimax is an oblique rotation.                                            | False; it is orthogonal.                            |
| Promax allows factors to correlate.                                        | True.                                               |
| Orthogonal factors are correlated.                                         | False.                                              |
| Communality includes only error variance.                                  | False.                                              |
| Uniqueness includes specific and error variance.                           | True.                                               |
| Factor loading indicates the relationship between a variable and a factor. | True.                                               |
| Cross-loading means loading on multiple factors.                           | True.                                               |
| Factor analysis establishes causation.                                     | False.                                              |
| Thurstone is associated with multiple-factor theory.                       | True.                                               |
| Kaiser is associated with Varimax rotation.                                | True.                                               |

# **18. Quick Revision Sheet**

| Topic              | Remember                                |
| ------------------ | --------------------------------------- |
| Factor analysis    | Identifies underlying factors           |
| Spearman           | Two-factor theory, 1904                 |
| Thurstone          | Multiple-factor theory, centroid method |
| Cattell            | Scree test                              |
| Kaiser             | Kaiser criterion, Varimax               |
| EFA                | Explores factor structure               |
| CFA                | Confirms specified factor structure     |
| PCA                | Total variance                          |
| PAF                | Common variance                         |
| Maximum Likelihood | Statistical estimation and inference    |
| KMO                | Sampling adequacy                       |
| Bartlett's test    | Correlation matrix vs identity matrix   |
| Kaiser criterion   | Eigenvalue greater than 1               |
| Scree test         | Elbow in eigenvalue plot                |
| Parallel analysis  | Observed vs random eigenvalues          |
| Varimax            | Orthogonal rotation                     |
| Quartimax          | Orthogonal rotation                     |
| Equamax            | Orthogonal rotation                     |
| Direct Oblimin     | Oblique rotation                        |
| Promax             | Oblique rotation                        |
| Factor loading     | Variable-factor relationship            |
| Communality        | Common variance explained               |
| Uniqueness         | Specific + error variance               |
| Cross-loading      | Variable loads on multiple factors      |
| Pattern matrix     | Unique factor contributions             |
| Structure matrix   | Variable-factor correlations            |

**Final exam takeaway:** Give particular attention to the distinction between PCA and common factor analysis, EFA and CFA, KMO and Bartlett's test, factor extraction methods, orthogonal and oblique rotation, and communality versus uniqueness. These are central conceptual areas in factor-analysis questions for UGC-NET Psychology.
