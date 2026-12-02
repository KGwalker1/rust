# **Statistics in Psychology: Measures of Central Tendency and Dispersion, Normal Probability Curve, Parametric and Non-parametric Tests, Power Analysis and Effect Size**

A complete, exam-oriented note for **UGC-NET JRF Psychology (December 2026)**, covering definitions, formulas, assumptions, applications, differences between statistical tests and important examination points.

# **1. Introduction to Statistics in Psychology**

**Statistics** is the branch of mathematics concerned with collecting, organising, presenting, analysing and interpreting numerical data.

In psychology, statistics helps researchers:

- Summarise psychological data.
- Measure individual differences.
- Compare groups.
- Examine relationships between variables.
- Test research hypotheses.
- Draw conclusions about populations.
- Evaluate psychological theories and interventions.

## **Types of Statistics**

### **A. Descriptive Statistics**

Descriptive statistics are used to organise, summarise and describe collected data.

Examples:

- Mean.
- Median.
- Mode.
- Range.
- Variance.
- Standard deviation.
- Graphs and frequency distributions.

### **B. Inferential Statistics**

Inferential statistics are used to draw conclusions about a population based on sample data.

Examples:

- t-test.
- ANOVA.
- Chi-square test.
- Correlation.
- Regression.
- Mann-Whitney U test.
- Wilcoxon signed-rank test.

| Descriptive statistics                                 | Inferential statistics               |
| ------------------------------------------------------ | ------------------------------------ |
| Summarises collected data                              | Draws conclusions about a population |
| Describes sample characteristics                       | Tests hypotheses                     |
| Includes mean and SD                                   | Includes t-test and ANOVA            |
| Does not itself establish population-level conclusions | Uses probability and sampling theory |

# **2. Measures of Central Tendency**

## **A. Meaning**

**Measures of central tendency** are statistical measures that identify the central or representative value of a distribution.

They indicate around which value observations tend to cluster.

The three major measures are:

1. Mean.
2. Median.
3. Mode.

## **B. Arithmetic Mean**

The **arithmetic mean** is the sum of all observations divided by the total number of observations.

It is commonly called the average.

### **Formula**

For an ungrouped dataset:

\\[ \bar X=\frac{\sum X}{N} \\]

Where:

- \\(\bar X\\) = Arithmetic mean.
- \\(\sum X\\) = Sum of all observations.
- \\(N\\) = Number of observations.

For frequency distributions:

\\[ \bar X=\frac{\sum fX}{N} \\]

Where \\(f\\) represents frequency.

### **Example**

Scores: 10, 20, 30, 40, 50.

\\[ \bar X=\frac{10+20+30+40+50}{5} \\]

\\[ \bar X=30 \\]

The mean score is 30.

### **Characteristics of Mean**

- Uses every observation.
- Has a unique value.
- Suitable for interval and ratio data.
- Useful in further statistical calculations.
- Sensitive to extreme values.
- The algebraic sum of deviations from the mean is zero.

\\[ \sum(X-\bar X)=0 \\]

### **Advantages**

- Easy to calculate and understand.
- Uses all observations.
- Relatively stable across samples.
- Useful in advanced statistical analysis.

### **Limitations**

- Affected by extreme scores.
- May not represent highly skewed distributions.
- Not appropriate for nominal data.
- May produce a value that does not actually occur in the dataset.

## **C. Median**

The **median** is the middle value of a dataset when observations are arranged in ascending or descending order.

It divides the distribution into two equal halves.

### **Formula**

For an odd number of observations:

\\[ \text{Median}=\left(\frac{N+1}{2}\right)^{th} \text{ observation} \\]

For an even number of observations:

\\[ \text{Median}= \frac{\left(\frac N2\right)^{th} +\left(\frac N2+1\right)^{th}}{2} \\]

### **Example 1: Odd Number**

Scores: 10, 20, 30, 40, 50.

Median = 30.

### **Example 2: Even Number**

Scores: 10, 20, 30, 40.

\\[ \text{Median}=\frac{20+30}{2}=25 \\]

### **Characteristics**

- Divides the distribution into two equal halves.
- Less affected by extreme values.
- Appropriate for ordinal data.
- Useful for skewed distributions.
- Does not use the magnitude of every observation in the same way as the mean.

### **Advantages**

- Easy to understand.
- Resistant to extreme scores.
- Useful for skewed distributions.
- Suitable for ordinal data.

### **Limitations**

- Does not use all observations in calculating its value.
- Less useful for certain algebraic and statistical calculations.
- May be less stable than the mean across samples.

## **D. Mode**

The **mode** is the value that occurs most frequently in a dataset.

### **Example**

Scores: 10, 20, 20, 30, 40, 20, 50.

Mode = 20.

### **Types of Mode**

| Type       | Meaning                                         |
| ---------- | ----------------------------------------------- |
| Unimodal   | One mode                                        |
| Bimodal    | Two modes                                       |
| Trimodal   | Three modes                                     |
| Multimodal | More than one mode                              |
| No mode    | No value occurs more frequently than the others |

### **Characteristics**

- Represents the most frequently occurring value.
- Can be used with nominal data.
- Not affected by extreme values.
- May have more than one value.
- Does not necessarily lie at the centre of the distribution.

### **Advantages**

- Simple to identify.
- Useful for categorical data.
- Represents the most common observation.
- Not influenced by extreme scores.

### **Limitations**

- May not be unique.
- May not represent the entire dataset.
- Not suitable for many advanced statistical calculations.

## **E. Comparison of Mean, Median and Mode**

| Feature               | Mean                      | Median               | Mode                         |
| --------------------- | ------------------------- | -------------------- | ---------------------------- |
| Meaning               | Arithmetic average        | Middle value         | Most frequent value          |
| Uses all observations | Yes                       | No                   | No                           |
| Extreme values        | Highly affected           | Less affected        | Generally unaffected         |
| Nominal data          | No                        | No                   | Yes                          |
| Ordinal data          | Not generally appropriate | Yes                  | Yes                          |
| Interval/ratio data   | Yes                       | Yes                  | Yes                          |
| Uniqueness            | Always unique             | Generally unique     | May be multiple              |
| Best suited for       | Symmetrical distributions | Skewed distributions | Most frequent category/value |

## **F. Relationship Between Mean, Median and Mode**

In a perfectly symmetrical unimodal distribution:

\\[ \text{Mean}=\text{Median}=\text{Mode} \\]

In a positively skewed distribution:

\\[ \text{Mean}>\text{Median}>\text{Mode} \\]

In a negatively skewed distribution:

\\[ \text{Mean}<\text{Median}<\text{Mode} \\]

**Understanding skewness**

**Symmetrical distribution**

**Positively skewed (right-skewed)**

**Negatively skewed (left-skewed)**

### **Empirical Relationship**

For a moderately skewed unimodal distribution, Pearson's empirical relationship is:

\\[ \text{Mode}\approx3(\text{Median})-2(\text{Mean}) \\]

**NET pointer:** This is an approximate empirical relationship, not a universal mathematical identity.

# **3. Measures of Dispersion**

## **A. Meaning**

**Measures of dispersion** indicate the extent to which observations are spread out or scattered around a central value.

While central tendency identifies the typical value, dispersion explains how much individual scores differ from one another.

Example:

- Group A: 48, 49, 50, 51, 52.
- Group B: 10, 30, 50, 70, 90.

Both groups have a mean of 50, but Group B has much greater variability.

## **B. Types of Measures of Dispersion**

Major measures include:

1. Range.
2. Quartile deviation.
3. Mean deviation.
4. Variance.
5. Standard deviation.
6. Coefficient of variation.

## **C. Range**

**Range** is the difference between the highest and lowest observations.

### **Formula**

\\[ R=X\_{\max}-X\_{\min} \\]

Example:

Scores: 10, 20, 30, 40, 50.

\\[ R=50-10=40 \\]

### **Characteristics**

- Simplest measure of dispersion.
- Depends only on the highest and lowest values.
- Highly affected by extreme observations.
- Does not consider the distribution of all scores.

### **Coefficient of Range**

\\[ \frac{L-S}{L+S} \\]

Where:

- \\(L\\) = Largest value.
- \\(S\\) = Smallest value.

## **D. Quartile Deviation**

Quartile deviation is also called the **semi-interquartile range**.

It measures the spread of the middle 50% of observations.

### **Formula**

\\[ QD=\frac{Q_3-Q_1}{2} \\]

Where:

- \\(Q_1\\) = First quartile (25th percentile).
- \\(Q_3\\) = Third quartile (75th percentile).

Interquartile range:

\\[ IQR=Q_3-Q_1 \\]

Example:

If \\(Q_1=20\\) and \\(Q_3=60\\):

\\[ QD=\frac{60-20}{2}=20 \\]

### **Characteristics**

- Less affected by extreme values.
- Useful for skewed distributions.
- Appropriate when the median is used as a measure of central tendency.
- Ignores the lowest and highest 25% of observations in its calculation.

## **E. Mean Deviation**

**Mean deviation** is the arithmetic average of the absolute deviations of observations from a central value.

It can be calculated around the mean or median.

### **Formula**

For individual observations:

\\[ MD=\frac{\sum |X-A|}{N} \\]

Where:

- \\(X\\) = Individual observation.
- \\(A\\) = Mean or median.
- \\(N\\) = Number of observations.

For frequency distributions:

\\[ MD=\frac{\sum f|X-A|}{N} \\]

### **Characteristics**

- Uses all observations.
- Absolute deviations prevent positive and negative deviations from cancelling out.
- Mean absolute deviation around the median is generally minimised at the median.
- Less commonly used in advanced statistical analysis than variance and standard deviation.

## **F. Variance**

**Variance** measures the average squared deviation of observations from the mean.

It indicates how widely observations are distributed around the mean.

\\(Var(X) = E(X^2) - [E(X)]^2\\)

For this normal curve with sigma 1.4, the identity above becomes

\\(Var(X)=\sigma^2=(\text{1.4})^2=\text{1.96}\\)

\\(\sigma\\)

μ-σ+σValue of XRelative density

Give feedback

### **Population Variance**

\\[ \sigma^2=\frac{\sum(X-\mu)^2}{N} \\]

Where:

- \\(\sigma^2\\) = Population variance.
- \\(X\\) = Individual observation.
- \\(\mu\\) = Population mean.
- \\(N\\) = Population size.

### **Sample Variance**

\\[ s^2=\frac{\sum(X-\bar X)^2}{n-1} \\]

Where:

- \\(s^2\\) = Sample variance.
- \\(\bar X\\) = Sample mean.
- \\(n\\) = Sample size.

**Why divide by&#x20;**\\(n-1\\)**?**

The sample mean is estimated from the sample itself. Dividing by \\(n-1\\), rather than \\(n\\), provides an unbiased estimator of population variance under the usual independent random sampling assumptions.

This is called **Bessel's correction**.

### **Characteristics**

- Uses all observations.
- Expressed in squared units.
- Highly useful in inferential statistics.
- Sensitive to extreme scores.
- Variance cannot be negative.

## **G. Standard Deviation**

**Standard deviation (SD)** is the positive square root of variance.

It measures the average spread of observations around the mean in the original units of measurement.

### **Formula**

Population standard deviation:

\\[ \sigma=\sqrt{\frac{\sum(X-\mu)^2}{N}} \\]

Sample standard deviation:

\\[ s=\sqrt{\frac{\sum(X-\bar X)^2}{n-1}} \\]

### **Characteristics**

- Uses all observations.
- Expressed in the same units as the original data.
- Sensitive to extreme values.
- Widely used in psychological research.
- Helps understand variability within a distribution.
- Used in calculating z-scores and standard errors.

### **Interpretation**

- Low SD = Scores are relatively close to the mean.
- High SD = Scores are widely spread around the mean.
- SD = 0 = All observations are identical.

## **H. Coefficient of Variation**

The **coefficient of variation (CV)** is a relative measure of dispersion that expresses standard deviation as a percentage of the mean.

### **Formula**

\\[ CV=\frac{SD}{\text{Mean}}\times100 \\]

### **Uses**

- Compares variability between datasets with different means.
- Useful when measurements are expressed in different scales or units.
- Lower CV indicates less relative variability.

**Limitation:** CV is generally unsuitable for scales with arbitrary zero points, such as Celsius temperature, and is most meaningful for ratio-scale data with a meaningful non-zero mean.

## **I. Comparison of Measures of Dispersion**

| Measure                  | Formula                   | Main characteristic        |
| ------------------------ | ------------------------- | -------------------------- |
| Range                    | Maximum − Minimum         | Simplest measure           |
| Interquartile range      | \\(Q_3-Q_1\\)             | Spread of middle 50%       |
| Quartile deviation       | \\((Q_3-Q_1)/2\\)         | Semi-interquartile range   |
| Mean deviation           | \\(\sum\|X-A\|/N\\)       | Average absolute deviation |
| Variance                 | Average squared deviation | Spread in squared units    |
| Standard deviation       | Square root of variance   | Spread in original units   |
| Coefficient of variation | \\(SD/Mean\times100\\)    | Relative variability       |

# **4. Normal Probability Curve (NPC)**

## **A. Meaning**

The **Normal Probability Curve** is a symmetrical, bell-shaped probability distribution in which observations are distributed around the mean.

It is also known as the Gaussian distribution, named after mathematician Carl Friedrich Gauss.

It is widely used in psychological testing, intelligence research and statistical inference.

## **B. Characteristics of Normal Probability Curve**

1. Bell-shaped and symmetrical.
2. Mean, median and mode are equal.
3. Total area under the curve is 1 or 100%.
4. Half of the area lies on either side of the mean.
5. The curve is unimodal.
6. The tails extend indefinitely in both directions.
7. The curve approaches but never touches the horizontal axis.
8. The distribution is completely determined by its mean and standard deviation.
9. Skewness is zero.
10. Kurtosis is 3 (excess kurtosis = 0).

## **C. Mathematical Formula**

The probability density function of a normal distribution is:

\\[ f(x)=\frac{1}{\sigma\sqrt{2\pi}} e^{-\frac{(x-\mu)^2}{2\sigma^2}} \\]

Where:

- \\(x\\) = Observation.
- \\(\mu\\) = Population mean.
- \\(\sigma\\) = Population standard deviation.
- \\(\pi\\) = Mathematical constant.
- \\(e\\) = Exponential constant.

## **D. Empirical Rule: 68–95–99.7 Rule**

One of the most important properties of the normal distribution is the percentage of observations falling within standard deviation intervals.

**Normal curve and standard deviation intervals**

| Within ±1 SD | 68.27% |
| ------------ | ------ |
| Within ±2 SD | 95.45% |
| Within ±3 SD | 99.73% |

Approximate percentage in each region:

| Region                               | Percentage  |
| ------------------------------------ | ----------- |
| Mean to +1 SD                        | 34.13%      |
| Mean to −1 SD                        | 34.13%      |
| Between 1 SD and 2 SD on either side | 13.59% each |
| Between 2 SD and 3 SD on either side | 2.14% each  |
| Beyond 3 SD on either side           | 0.135% each |

## **E. Standard Normal Distribution**

A normal distribution with:

- Mean = 0.
- Standard deviation = 1.

is called the **standard normal distribution**.

It is represented using the z-score.

### **Z-score Formula**

\\[ Z=\frac{X-\mu}{\sigma} \\]

Where:

- \\(X\\) = Individual score.
- \\(\mu\\) = Mean.
- \\(\sigma\\) = Standard deviation.

### **Interpretation**

| Z-score | Interpretation          |
| ------- | ----------------------- |
| 0       | Exactly at the mean     |
| +1      | One SD above the mean   |
| −1      | One SD below the mean   |
| +2      | Two SD above the mean   |
| −2      | Two SD below the mean   |
| +3      | Three SD above the mean |

Example:

A student scores 80 on a test where the mean is 60 and SD is 10.

\\[ Z=\frac{80-60}{10}=2 \\]

The student's score is two standard deviations above the mean.

## **F. Applications of NPC in Psychology**

- Interpretation of intelligence scores.
- Standardisation of psychological tests.
- Comparison of individual scores.
- Calculation of percentiles.
- Identification of unusually high or low scores.
- Understanding sampling distributions.
- Statistical hypothesis testing.
- Interpretation of z-scores and standard scores.

## **G. Skewness and Kurtosis**

### **Skewness**

Skewness refers to the degree and direction of asymmetry in a distribution.

| Type              | Characteristics          |
| ----------------- | ------------------------ |
| Zero skewness     | Symmetrical distribution |
| Positive skewness | Longer tail on the right |
| Negative skewness | Longer tail on the left  |

### **Kurtosis**

Kurtosis describes the tail heaviness of a distribution relative to the normal distribution under the conventional moment-based definition.

| Type        | Characteristics                                         | Excess kurtosis |
| ----------- | ------------------------------------------------------- | --------------- |
| Mesokurtic  | Normal-like kurtosis                                    | 0               |
| Leptokurtic | Heavier tails and more peaked centre relative to normal | Positive        |
| Platykurtic | Lighter tails and flatter centre relative to normal     | Negative        |

**NET pointer:** Normal distribution = zero skewness, kurtosis 3, excess kurtosis 0.

# **5. Parametric Tests**

## **A. Meaning**

**Parametric tests** are statistical tests that make assumptions about population distributions or parameters and use sample statistics to test hypotheses about those parameters.

They commonly involve assumptions such as:

- Normality of errors or relevant sampling distributions.
- Independence of observations.
- Appropriate measurement scale.
- Homogeneity of variance for certain group comparisons.

Examples:

- t-test.
- ANOVA.
- Pearson correlation.
- Regression.

## **B. Characteristics**

1. Often require interval or ratio-level outcomes.
2. Frequently involve assumptions about normality.
3. May require homogeneity of variance.
4. Use population parameters such as means and variances.
5. Often have greater statistical power than corresponding non-parametric tests when assumptions are satisfied.
6. Are suitable for many psychological research designs.

# **6. t-test**

## **A. Meaning**

The **t-test** is a parametric statistical test used to determine whether a mean differs significantly from a reference value or whether two means differ significantly from each other.

It was developed by William Sealy Gosset, who published under the pseudonym **Student** in 1908.

## **B. Types of t-tests**

### **1. One-Sample t-test**

Used to determine whether the mean of a sample differs significantly from a known or hypothesised population mean.

Formula:

\\[ t=\frac{\bar X-\mu_0}{s/\sqrt n} \\]

Where:

- \\(\bar X\\) = Sample mean.
- \\(\mu_0\\) = Hypothesised population mean.
- \\(s\\) = Sample standard deviation.
- \\(n\\) = Sample size.

Example:

Testing whether the average anxiety score of students differs from a reference value of 50.

### **2. Independent-Samples t-test**

Used to compare the means of two independent groups.

Example:

Comparing the mean loneliness scores of male and female students.

For the equal-variance version:

\\[ t=\frac{\bar X_1-\bar X_2} {s_p\sqrt{\frac{1}{n_1}+\frac{1}{n_2}}} \\]

Where \\(s_p\\) is the pooled standard deviation.

Pooled variance:

\\[ s_p^2= \frac{(n_1-1)s_1^2+(n_2-1)s_2^2} {n_1+n_2-2} \\]

**Welch's t-test** is an alternative that does not assume equal population variances.

### **3. Paired-Samples t-test**

Used when two sets of scores are related or dependent.

Common applications:

- Before-and-after measurements.
- Matched participants.
- Repeated measurements on the same individuals.

Formula:

\\[ t=\frac{\bar D}{s_D/\sqrt n} \\]

Where:

- \\(\bar D\\) = Mean of difference scores.
- \\(s_D\\) = Standard deviation of difference scores.
- \\(n\\) = Number of pairs.

Example:

Comparing students' anxiety scores before and after counselling.

## **C. Assumptions of t-test**

1. Observations are independent where required by the design.
2. The dependent variable is approximately continuous.
3. Relevant population errors or differences are approximately normally distributed, particularly important in small samples.
4. For the conventional independent-samples pooled t-test, group variances are equal.
5. Paired t-tests require approximate normality of the difference scores, not necessarily each set of raw scores.

## **D. Degrees of Freedom**

| Test                      | Degrees of freedom |
| ------------------------- | ------------------ |
| One-sample t-test         | \\(n-1\\)          |
| Paired-samples t-test     | \\(n-1\\) pairs    |
| Independent pooled t-test | \\(n_1+n_2-2\\)    |

For Welch's t-test, degrees of freedom are estimated using the Welch–Satterthwaite approximation.

## **E. Advantages and Limitations**

**Advantages**

- Compares means directly.
- Widely used and understood.
- Often statistically powerful when assumptions are met.
- Useful in experimental and correlational research.

**Limitations**

- Sensitive to extreme values.
- Assumption violations can affect validity.
- Not appropriate for every type of measurement scale.
- Conventional independent t-test assumes equal variances.

# **7. Non-parametric Tests**

## **A. Meaning**

**Non-parametric tests** are statistical tests that do not require the same specific population-distribution assumptions as many classical parametric tests.

They are often called distribution-free tests, although they may still require assumptions such as independence, symmetry or similar distribution shapes depending on the test.

They are particularly useful when:

- Data are ordinal.
- Data are markedly non-normal.
- Sample sizes are small and parametric assumptions are not reasonable.
- Observations are expressed as ranks or signs.

## **B. Characteristics**

1. Often use ranks, signs or frequencies.
2. Do not generally require normally distributed populations.
3. Useful for ordinal data.
4. Can be applied to some nominal data.
5. Often less affected by extreme numerical values.
6. May have lower power than parametric alternatives when parametric assumptions are satisfied.
7. Different non-parametric tests have different assumptions.

# **8. Sign Test**

## **A. Meaning**

The **Sign Test** is a non-parametric test used to examine differences between paired observations or to test a population median.

It considers only the direction of differences, represented by positive (+) and negative (−) signs.

The magnitude of differences is ignored.

## **B. Applications**

- Before-and-after comparisons.
- Paired observations.
- Testing a population median against a hypothesised value.

Example:

A researcher measures anxiety before and after counselling and records whether each participant's anxiety increased or decreased.

## **C. Procedure**

1. Calculate the difference between paired observations.
2. Assign a positive or negative sign.
3. Ignore zero differences.
4. Count positive and negative signs.
5. Test whether the two signs occur with equal probability under the null hypothesis.

Under the null hypothesis:

\\[ P(+)=P(-)=0.5 \\]

The test is commonly based on the binomial distribution.

## **D. Advantages**

- Simple to understand and calculate.
- Does not require normality.
- Useful for ordinal data.
- Less affected by extreme magnitudes.

## **E. Limitations**

- Ignores the magnitude of differences.
- May have lower statistical power than the Wilcoxon signed-rank test.
- Provides less detailed information about changes.

**NET pointer:** Sign test uses direction only; it does not consider the size of differences.

# **9. Wilcoxon Signed-Rank Test**

## **A. Meaning**

The **Wilcoxon Signed-Rank Test** is a non-parametric alternative to the paired-samples t-test.

It is used to compare two related samples or repeated measurements.

Unlike the Sign Test, it considers both the direction and the ranks of the absolute differences.

## **B. Applications**

- Before-and-after measurements.
- Repeated measurements.
- Matched pairs.
- Ordinal or non-normally distributed paired data.

Example:

Comparing anxiety scores before and after a psychological intervention when the paired differences do not satisfy the assumptions for a paired t-test.

## **C. Procedure**

1. Calculate differences between paired observations.
2. Exclude zero differences.
3. Rank the absolute differences from smallest to largest.
4. Attach the original positive or negative signs to the ranks.
5. Calculate the sum of positive ranks and negative ranks.
6. Determine the test statistic and significance.

The test commonly uses the smaller of the positive and negative rank sums in its traditional presentation.

## **D. Assumptions**

- Observations are paired.
- Pairs are independent of other pairs.
- Differences can be ranked.
- For the usual interpretation as a test of median location shift, the distribution of paired differences should be approximately symmetric.

## **E. Advantages**

- Does not require normally distributed differences.
- Uses more information than the Sign Test.
- Suitable for paired ordinal data.
- Useful for repeated measurements.

## **F. Limitations**

- Assumes meaningful ranking of differences.
- Interpretation requires care when distributions are asymmetric.
- May have lower power than paired t-test when normality assumptions hold.

# **10. Mann–Whitney U Test**

## **A. Meaning**

The **Mann–Whitney U Test** is a non-parametric test used to compare two independent groups.

It is an alternative to the independent-samples t-test.

It is also known as the Wilcoxon rank-sum test, although some presentations distinguish the test statistic conventions.

## **B. Applications**

- Comparing two independent groups.
- Ordinal data.
- Continuous data that do not meet relevant parametric assumptions.

Example:

Comparing loneliness scores between students living in hostels and students living with their families.

## **C. Procedure**

1. Combine observations from both groups.
2. Rank all observations together.
3. Calculate the sum of ranks for each group.
4. Calculate the U statistics.
5. Determine statistical significance using the appropriate distribution or approximation.

### **Formula**

\\[ U_1=n_1n_2+\frac{n_1(n_1+1)}{2}-R_1 \\]

\\[ U_2=n_1n_2+\frac{n_2(n_2+1)}{2}-R_2 \\]

Where:

- \\(n_1,n_2\\) = Sample sizes.
- \\(R_1,R_2\\) = Rank sums for the respective groups.

The smaller U is commonly used as the test statistic.

## **D. Assumptions**

- Two independent groups.
- Independent observations.
- At least ordinal measurement.
- Similar distribution shapes are needed if the result is to be interpreted specifically as a difference in medians or location.

## **E. Advantages**

- Does not require normality.
- Useful for ordinal data.
- Suitable for two independent groups.
- Less sensitive to extreme numerical values than mean-based procedures.

## **F. Limitations**

- Uses ranks rather than original numerical magnitudes.
- May be less powerful than an independent t-test under suitable parametric conditions.
- Does not automatically test equality of medians in all circumstances.

**NET pointer:** Mann–Whitney U = two independent groups.

# **11. Kruskal–Wallis Test**

## **A. Meaning**

The **Kruskal–Wallis Test** is a non-parametric test used to compare three or more independent groups.

It is an alternative to one-way independent-groups ANOVA.

It is based on the ranks of observations.

## **B. Applications**

Example:

Comparing loneliness scores among students from three different academic years.

## **C. Formula**

\\[ H=\frac{12}{N(N+1)} \sum\_{i=1}^{k}\frac{R_i^2}{n_i} -3(N+1) \\]

Where:

- \\(H\\) = Kruskal–Wallis test statistic.
- \\(N\\) = Total number of observations.
- \\(k\\) = Number of independent groups.
- \\(R_i\\) = Sum of ranks in group \\(i\\).
- \\(n_i\\) = Number of observations in group \\(i\\).

A tie correction may be required when observations have tied ranks.

## **D. Procedure**

1. Combine observations from all groups.
2. Rank the observations.
3. Calculate rank sums for each group.
4. Calculate the H statistic.
5. Compare the result with the appropriate chi-square approximation or exact distribution.

For sufficiently large samples, the statistic is approximately chi-square distributed with:

\\[ df=k-1 \\]

## **E. Assumptions**

- Three or more independent groups.
- Independent observations.
- Ordinal or higher measurement level.
- Similar distribution shapes for interpreting the result as a location or median difference.

## **F. Advantages**

- Does not require normality.
- Suitable for ordinal data.
- Compares multiple independent groups.
- Useful when one-way ANOVA assumptions are not appropriate.

## **G. Limitations**

- Does not identify exactly which groups differ.
- Post-hoc comparisons are needed after a significant result.
- Uses ranks rather than raw numerical values.

**NET pointer:** Kruskal–Wallis = three or more independent groups.

# **12. Friedman Test**

## **A. Meaning**

The **Friedman Test** is a non-parametric test used to compare three or more related or dependent groups.

It is an alternative to repeated-measures ANOVA.

It is based on ranking observations within each participant or block.

## **B. Applications**

Example:

Measuring anxiety among the same students under three different conditions:

- Before counselling.
- Immediately after counselling.
- One month after counselling.

## **C. Formula**

\\[ \chi_F^2= \frac{12}{nk(k+1)} \sum R_j^2-3n(k+1) \\]

Where:

- \\(n\\) = Number of participants or blocks.
- \\(k\\) = Number of related conditions.
- \\(R_j\\) = Sum of ranks for condition \\(j\\).

A correction may be needed for ties.

## **D. Procedure**

1. Collect scores under three or more related conditions.
2. Rank scores within each participant or block.
3. Calculate rank sums for each condition.
4. Calculate the Friedman statistic.
5. Compare the statistic with an appropriate reference distribution.

Approximate degrees of freedom:

\\[ df=k-1 \\]

## **E. Assumptions**

- Three or more related conditions.
- Participants or blocks are independent of one another.
- Data can be ranked.
- Repeated observations are meaningfully matched across conditions.

## **F. Advantages**

- Does not require normality.
- Useful for repeated-measures data.
- Suitable for ordinal data.
- Can compare three or more related conditions.

## **G. Limitations**

- Uses ranks instead of raw scores.
- Does not identify which conditions differ without post-hoc tests.
- May have lower power than repeated-measures ANOVA when its assumptions are satisfied.

**NET pointer:** Friedman = three or more related groups.

# **13. Comparison of Parametric and Non-parametric Tests**

| Parametric test            | Non-parametric alternative | Research situation                 |
| -------------------------- | -------------------------- | ---------------------------------- |
| Independent-samples t-test | Mann–Whitney U             | Two independent groups             |
| Paired-samples t-test      | Wilcoxon signed-rank       | Two related measurements           |
| Paired-samples t-test      | Sign test                  | Paired differences; direction only |
| One-way independent ANOVA  | Kruskal–Wallis             | Three or more independent groups   |
| Repeated-measures ANOVA    | Friedman                   | Three or more related conditions   |

### **Important Comparison of Non-parametric Tests**

| Test                 | Number of groups/conditions | Relationship | Main purpose                |
| -------------------- | --------------------------- | ------------ | --------------------------- |
| Sign Test            | Two                         | Paired       | Direction of differences    |
| Wilcoxon signed-rank | Two                         | Paired       | Ranked differences          |
| Mann–Whitney U       | Two                         | Independent  | Compare independent groups  |
| Kruskal–Wallis       | Three or more               | Independent  | Compare independent groups  |
| Friedman             | Three or more               | Related      | Compare repeated conditions |

**Quick selection guide**

**Are the observations independent or related?**

**Independent**

Two groups: Mann–Whitney U

Three or more: Kruskal–Wallis

**Related**

Two measurements: Wilcoxon signed-rank or Sign Test

Three or more: Friedman

# **14. Power Analysis**

## **A. Meaning**

**Statistical power** is the probability that a statistical test will correctly reject a false null hypothesis.

In simple terms, power indicates the ability of a statistical test to detect an actual effect when that effect exists.

### **Formula**

\\[ \text{Power}=1-\beta \\]

Where:

- \\(\beta\\) = Probability of Type II error.
- Power = Probability of correctly rejecting a false null hypothesis.

### **Example**

If the probability of Type II error is 0.20:

\\[ \text{Power}=1-0.20=0.80 \\]

Therefore, statistical power is 80%.

## **B. Types of Errors in Hypothesis Testing**

| Reality     | Reject H₀                | Fail to reject H₀ |
| ----------- | ------------------------ | ----------------- |
| H₀ is true  | Type I error (α)         | Correct decision  |
| H₀ is false | Correct decision (power) | Type II error (β) |

### **Type I Error**

- Occurs when a true null hypothesis is rejected.
- Also called a false positive.
- Probability is represented by alpha (\\(\alpha\\)).

### **Type II Error**

- Occurs when a false null hypothesis is not rejected.
- Also called a false negative.
- Probability is represented by beta (\\(\beta\\)).

## **C. Factors Affecting Statistical Power**

### **1. Sample Size**

- Larger sample sizes generally increase statistical power.
- More observations improve precision and reduce standard errors.

### **2. Effect Size**

- Larger true effects are generally easier to detect.
- Smaller effects require larger samples to detect with the same power.

### **3. Significance Level (Alpha)**

- Increasing alpha generally increases power.
- However, it also increases the risk of Type I error.

### **4. Measurement Reliability**

- More reliable measurements reduce measurement error.
- This can improve the ability to detect genuine relationships or differences.

### **5. Variability**

- Lower unexplained variability generally increases power.
- Greater variability makes effects more difficult to detect.

### **6. Research Design**

- Efficient designs, appropriate matching and repeated measurements can improve precision.
- Poor design and measurement can reduce power.

## **D. Power Analysis**

Power analysis is a statistical procedure used to determine whether a study has an adequate sample size to detect an effect of a specified magnitude.

It is particularly important during research planning.

### **Types of Power Analysis**

**1. A Priori Power Analysis**

- Conducted before collecting data.
- Determines the required sample size.
- Most useful for research planning.

**2. Post Hoc Power Analysis**

- Conducted after data collection using observed results.
- Often criticised because observed power is largely determined by the observed p-value and effect estimate.
- Confidence intervals and effect-size estimates are generally more informative when interpreting completed studies.

**3. Sensitivity Analysis**

\- Determines the minimum effect size that a study can detect for a given sample size, alpha and desired power.

**4. Compromise Power Analysis**

\- Determines the relationship between Type I and Type II error probabilities when sample size and effect size are fixed, according to a specified error trade-off.

### **Common Power Levels**

| Power | Interpretation                               |
| ----- | -------------------------------------------- |
| 0.70  | 70% chance of detecting the specified effect |
| 0.80  | Common conventional target                   |
| 0.90  | Higher power                                 |
| 0.95  | Very high power                              |

**NET pointer:** A power of 0.80 means a 20% probability of Type II error under the specified assumptions.

# **15. Effect Size**

## **A. Meaning**

**Effect size** is a quantitative measure of the magnitude or strength of a difference, relationship or association between variables.

It indicates how large or meaningful an observed effect is, independently of statistical significance alone.

A p-value tells us about the compatibility of the data with a null hypothesis; effect size helps us understand the magnitude of the result.

## **B. Importance of Effect Size**

- Indicates the practical magnitude of findings.
- Helps compare findings across studies.
- Helps calculate sample size for power analysis.
- Supports meta-analysis.
- Prevents overreliance on statistical significance.
- Helps interpret the real-world importance of psychological findings.

## **C. Types of Effect Size**

### **1. Cohen's d**

Cohen's d measures the standardised difference between two means.

\\[ d=\frac{\bar X_1-\bar X_2}{SD\_{\text{pooled}}} \\]

For independent groups, the pooled SD is commonly used when equal population variances are assumed.

Approximate conventional benchmarks:

| Cohen's d | Interpretation |
| --------- | -------------- |
| 0.20      | Small          |
| 0.50      | Medium         |
| 0.80      | Large          |

These are guidelines, not universal standards.

### **2. Pearson's Correlation Coefficient (r)**

Measures the strength and direction of a linear relationship between two variables.

\\[ -1\leq r\leq+1 \\]

| Value | Interpretation                       |
| ----- | ------------------------------------ |
| +1    | Perfect positive linear relationship |
| 0     | No linear correlation                |
| −1    | Perfect negative linear relationship |

Common approximate benchmarks for absolute correlation magnitude:

- 0.10 = Small.
- 0.30 = Medium.
- 0.50 = Large.

### **3. Eta-Squared (**\\(\eta^2\\)**)**

Used in ANOVA to represent the proportion of total variance associated with a factor.

\\[ \eta^2=\frac{SS\_{\text{between}}}{SS\_{\text{total}}} \\]

Where:

- \\(SS\_{\text{between}}\\) = Between-groups sum of squares.
- \\(SS\_{\text{total}}\\) = Total sum of squares.

Common approximate benchmarks:

| Eta-squared | Interpretation |
| ----------- | -------------- |
| 0.01        | Small          |
| 0.06        | Medium         |
| 0.14        | Large          |

### **4. Partial Eta-Squared**

Measures the proportion of variance associated with an effect relative to that effect plus its associated error variance.

\\[ \eta_p^2= \frac{SS\_{\text{effect}}} {SS\_{\text{effect}}+SS\_{\text{error}}} \\]

It is commonly reported in factorial and repeated-measures ANOVA.

### **5. Odds Ratio (OR)**

Measures the odds of an outcome occurring in one group relative to another.

\\[ OR=\frac{\text{Odds in Group 1}}{\text{Odds in Group 2}} \\]

- OR = 1: No difference in odds.
- OR greater than 1: Higher odds in Group 1.
- OR less than 1: Lower odds in Group 1.

### **6. Cohen's f**

Used as an effect-size measure in ANOVA.

\\[ f=\sqrt{\frac{\eta^2}{1-\eta^2}} \\]

Common benchmarks:

- 0.10 = Small.
- 0.25 = Medium.
- 0.40 = Large.

## **D. Effect Size vs Statistical Significance**

| Statistical significance                             | Effect size                                                       |
| ---------------------------------------------------- | ----------------------------------------------------------------- |
| Indicates evidence against a null hypothesis         | Indicates magnitude of an effect                                  |
| Often evaluated using p-value                        | Measured using d, r, eta-squared, etc.                            |
| Influenced by sample size                            | Describes magnitude, though its estimate has sampling uncertainty |
| Does not automatically indicate practical importance | Helps evaluate practical importance                               |

**Important:** A very small effect can become statistically significant with a sufficiently large sample. A large observed effect may fail to reach statistical significance in a small sample.

# **16. Confidence Interval and Its Relationship with Effect Size**

A **confidence interval (CI)** is a range of values calculated from sample data that, under repeated sampling and the assumptions of the method, would contain the true population parameter at the stated proportion of times.

For example, a 95% confidence interval indicates that the procedure would capture the true parameter in approximately 95% of repeated samples.

### **Importance**

- Indicates precision of an estimate.
- Provides information about uncertainty.
- Helps interpret effect sizes.
- A narrow interval indicates greater precision than a wide interval, all else equal.

**Important distinction:** A 95% confidence interval does not mean there is a 95% probability that the fixed population parameter lies within the particular interval already calculated, under the standard frequentist interpretation.

# **17. Important Statistical Decision Rules**

| Statistical concept | Meaning                                                                                                        |
| ------------------- | -------------------------------------------------------------------------------------------------------------- |
| p-value             | Probability, assuming H₀ and the model assumptions, of obtaining results at least as extreme as those observed |
| Alpha (α)           | Predefined Type I error rate                                                                                   |
| Type I error        | Rejecting a true H₀                                                                                            |
| Type II error       | Failing to reject a false H₀                                                                                   |
| Power               | \\(1-\beta\\)                                                                                                  |
| Effect size         | Magnitude of an effect                                                                                         |
| Confidence interval | Range expressing estimation uncertainty                                                                        |
| Degrees of freedom  | Number of independent pieces of information available for estimating a statistical quantity                    |

### **p-value Decision Rule**

- If \\(p\leq\alpha\\): Reject the null hypothesis.
- If \\(p>\alpha\\): Fail to reject the null hypothesis.

**Important:** A p-value is not the probability that the null hypothesis is true.

# **18. Complete Comparison of Statistical Tests**

This table is especially important for UGC-NET matching questions.

| Research situation                               | Parametric test            | Non-parametric test              |
| ------------------------------------------------ | -------------------------- | -------------------------------- |
| One sample compared with a reference mean/median | One-sample t-test          | One-sample Sign Test             |
| Two independent groups                           | Independent-samples t-test | Mann–Whitney U                   |
| Two related measurements                         | Paired-samples t-test      | Wilcoxon signed-rank / Sign Test |
| Three or more independent groups                 | One-way ANOVA              | Kruskal–Wallis                   |
| Three or more related measurements               | Repeated-measures ANOVA    | Friedman                         |

# **19. Important Scholars and Contributions**

| Scholar                           | Contribution                                          |
| --------------------------------- | ----------------------------------------------------- |
| Carl Friedrich Gauss              | Normal distribution                                   |
| Abraham de Moivre                 | Early mathematical development of normal distribution |
| Karl Pearson                      | Statistical methods, correlation and skewness         |
| William Sealy Gosset (Student)    | Student's t-distribution and t-test                   |
| Frank Wilcoxon                    | Wilcoxon signed-rank and rank-sum methods             |
| Henry Mann and Donald Whitney     | Mann–Whitney U test                                   |
| William Kruskal and Wilson Wallis | Kruskal–Wallis test                                   |
| Milton Friedman                   | Friedman test                                         |
| Jacob Cohen                       | Statistical power and effect-size benchmarks          |

# **20. UGC-NET JRF: Important Examination Pointers**

1. Mean, median and mode are measures of central tendency.
2. Range, quartile deviation, variance and standard deviation are measures of dispersion.
3. The mean uses all observations and is sensitive to extreme scores.
4. Median is particularly useful for skewed distributions.
5. Mode is suitable for nominal data.
6. The sum of deviations from the mean is zero.
7. Sample variance uses \\(n-1\\), known as Bessel's correction.
8. Standard deviation is the square root of variance.
9. The coefficient of variation is a relative measure of dispersion.
10. The normal curve is symmetrical and bell-shaped.
11. Mean = Median = Mode in a normal distribution.
12. Approximately 68.27% of observations lie within ±1 SD.
13. Approximately 95.45% lie within ±2 SD.
14. Approximately 99.73% lie within ±3 SD.
15. Standard normal distribution has mean 0 and SD 1.
16. Positive skewness has a longer right tail.
17. Negative skewness has a longer left tail.
18. The t-test was developed by William Sealy Gosset.
19. Independent t-test compares two independent groups.
20. Paired t-test compares two related measurements.
21. Sign Test considers only the direction of differences.
22. Wilcoxon signed-rank test considers direction and ranks of differences.
23. Mann–Whitney U compares two independent groups.
24. Kruskal–Wallis compares three or more independent groups.
25. Friedman compares three or more related conditions.
26. Power = \\(1-\beta\\).
27. Type I error = Rejecting a true null hypothesis.
28. Type II error = Failing to reject a false null hypothesis.
29. Cohen's d measures standardised mean difference.
30. Eta-squared measures variance associated with an effect in ANOVA.
31. Power analysis helps determine adequate sample size.
32. A priori power analysis is conducted before data collection.
33. Effect size indicates magnitude, not merely statistical significance.

# **21. Common MCQ Traps**

| Statement                                                         | Correct answer                 |
| ----------------------------------------------------------------- | ------------------------------ |
| Mean is not affected by extreme scores.                           | False                          |
| Median is suitable for ordinal data.                              | True                           |
| Mode can be used for nominal data.                                | True                           |
| Standard deviation is the square of variance.                     | False                          |
| Variance is expressed in the original measurement units.          | False; it is in squared units. |
| The normal curve has zero skewness.                               | True                           |
| Approximately 95% of scores lie within ±1 SD.                     | False                          |
| The standard normal distribution has mean 1 and SD 0.             | False                          |
| Positive skewness means a longer right tail.                      | True                           |
| Independent t-test compares related samples.                      | False                          |
| Paired t-test compares repeated or matched observations.          | True                           |
| Sign Test considers the magnitude of differences.                 | False                          |
| Wilcoxon signed-rank test is used for two independent groups.     | False                          |
| Mann–Whitney U is used for two independent groups.                | True                           |
| Kruskal–Wallis is used for related groups.                        | False                          |
| Friedman is used for three or more related conditions.            | True                           |
| Power is equal to beta.                                           | False                          |
| Power is equal to 1 − beta.                                       | True                           |
| A priori power analysis is conducted before data collection.      | True                           |
| Effect size and p-value mean the same thing.                      | False                          |
| A statistically significant result must have a large effect size. | False                          |
| A large sample always produces a large effect size.               | False                          |

## **22. Final Quick Revision Sheet**

**Central tendency**

- Mean = Average.
- Median = Middle value.
- Mode = Most frequent value.

**Dispersion**

- Range = Maximum − Minimum.
- IQR = Q3 − Q1.
- QD = IQR / 2.
- Variance = Average squared deviation.
- SD = Square root of variance.
- CV = SD / Mean × 100.

**Normal curve**

- Mean = Median = Mode.
- ±1 SD = 68.27%.
- ±2 SD = 95.45%.
- ±3 SD = 99.73%.

**Non-parametric tests**

- Sign = Direction of paired differences.
- Wilcoxon = Ranked paired differences.
- Mann–Whitney = Two independent groups.
- Kruskal–Wallis = Three or more independent groups.
- Friedman = Three or more related conditions.

**Power and effect size**

- Power = 1 − β.
- Type I error = α.
- Type II error = β.
- Cohen's d = Standardised mean difference.
- Pearson's r = Correlation effect size.
- Eta-squared = ANOVA effect size.

**Exam strategy:** Give particular attention to the formulas for mean, variance, standard deviation, z-score and non-parametric tests. Also memorise the independent-versus-related group distinction among Mann–Whitney, Wilcoxon, Kruskal–Wallis and Friedman. These are especially important for UGC-NET numerical, matching and statement-based questions.
