# **Experimental Designs: ANOVA, Factorial Designs, Randomized Block Designs, Repeated Measures, Latin Square, Cohort Studies, Time Series, MANOVA, ANCOVA and Single-Subject Designs**

A comprehensive, exam-oriented note for **UGC-NET JRF Psychology (December 2026)**, covering the meaning, types, assumptions, procedures, applications, comparisons and important examination points.

## **1. Experimental Designs: Introduction**

An **experimental design** is a systematic plan for conducting research in which the researcher manipulates one or more independent variables (IVs), controls extraneous variables and observes their effects on dependent variables (DVs).

### **1.1 Main characteristics**

1. **Manipulation:** Researcher deliberately changes the independent variable.
2. **Control:** Extraneous variables are controlled as far as possible.
3. **Randomization:** Participants are randomly assigned to conditions where appropriate.
4. **Comparison:** Outcomes are compared across experimental conditions.
5. **Replication:** Procedures are repeated to assess consistency.

### **1.2 Major types of experimental designs**

| Design            | Main characteristic                                             |
| ----------------- | --------------------------------------------------------------- |
| Between-subjects  | Different participants in different conditions                  |
| Within-subjects   | Same participants experience multiple conditions                |
| Factorial         | Two or more independent variables                               |
| Randomized block  | Participants grouped into homogeneous blocks                    |
| Repeated measures | Same participants measured across conditions or time            |
| Latin square      | Controls two blocking variables                                 |
| Single-subject    | Repeated observations of an individual or small number of units |

# **2. Analysis of Variance (ANOVA)**

## **2.1 Meaning and definition**

**Analysis of Variance (ANOVA)** is a statistical technique developed by **Ronald A. Fisher** that tests whether the means of three or more groups differ significantly.

Although it is called analysis of variance, its main purpose is to test differences between means by examining variability.

It compares:

- **Between-group variance:** Variation due to differences among group means.
- **Within-group variance:** Variation among individuals within each group.

### **Example**

A researcher wants to compare the effectiveness of three teaching methods on students' academic performance:

- Group A: Lecture method
- Group B: Discussion method
- Group C: Activity-based method

ANOVA determines whether the mean performance differs significantly across the three groups.

## **2.2 Basic principle of ANOVA**

ANOVA uses the F-ratio:

\\[ F=\frac{\text{Between-group variance}}{\text{Within-group variance}} \\]

- A large F-value suggests that group differences are large relative to variation within groups.
- A small F-value suggests that observed group differences may be explained by within-group variability.

\\(F = \frac{\text{between-group variation}}{\text{within-group variation}}\\)

Evidence of difference

PlotTable

Mean spacing

Within spread

Generate data

Drag a dot to test one observation · Generate data makes another simulated dataset

Drag dotsGrand mean 500255075100Group AMean 39Group BMean 50Group CMean 61Within variationMean square 19.5Between variationMean square 726ANOVA · α = 0.05F = 37.29p < 0.001Evidence of difference

Give feedback

## **2.3 Hypotheses in ANOVA**

For three groups:

**Null hypothesis (H₀):**

\\[ \mu_1=\mu_2=\mu_3 \\]

There is no significant difference among the population means.

**Alternative hypothesis (H₁):**

At least one population mean differs from another.

Important: A significant ANOVA does not tell us exactly which groups differ. Post-hoc tests are generally required.

## **2.4 Types of ANOVA**

### **A. One-way ANOVA**

One-way ANOVA examines the effect of **one independent variable (factor)** with two or more levels on one continuous dependent variable.

Example:

Studying the effect of three types of therapy on anxiety scores.

- IV: Type of therapy
- Levels: CBT, behavioural therapy, relaxation therapy
- DV: Anxiety score

**Hypotheses:**

\\[ H_0:\mu_1=\mu_2=\mu_3 \\]

\\[ H_1:\text{At least one mean differs} \\]

**Assumptions:**

1. Independence of observations.
2. Normally distributed residuals within groups.
3. Homogeneity of variance across groups.
4. Continuous dependent variable.
5. No severe influential outliers.

**Post-hoc tests:**

| Test         | Purpose                                                                 |
| ------------ | ----------------------------------------------------------------------- |
| Tukey HSD    | Pairwise comparisons; commonly used when equal variances are reasonable |
| Bonferroni   | Controls familywise error through adjusted significance levels          |
| Scheffé      | Flexible comparisons, including complex contrasts                       |
| Games–Howell | Pairwise comparisons when variances and/or sample sizes differ          |

### **B. Factorial ANOVA**

Factorial ANOVA examines the effects of **two or more independent variables simultaneously** on a dependent variable.

It allows researchers to study both individual effects and interactions.

Example:

A researcher studies the effect of:

- Teaching method: Lecture vs Discussion
- Gender: Male vs Female

On academic performance.

This is a **2 × 2 factorial design**.

It contains four experimental conditions:

| Teaching method | Gender |
| --------------- | ------ |
| Lecture         | Male   |
| Lecture         | Female |
| Discussion      | Male   |
| Discussion      | Female |

### **Three effects in factorial ANOVA**

**1. Main effect**

The independent effect of one factor on the dependent variable, averaging across the levels of the other factor.

Example: Whether teaching method affects academic performance irrespective of gender.

**2. Main effect of the second factor**

Whether gender is associated with differences in academic performance, averaging across teaching methods.

**3. Interaction effect**

An interaction occurs when the effect of one independent variable depends on the level of another independent variable.

Example: Discussion-based teaching may be more effective for one group, whereas lecture-based teaching may be more effective for another.

NET-important distinction

- Main effect = independent effect of a factor.
- Interaction effect = combined effect in which the influence of one factor depends on another.

### **Factorial design notation**

| Design    | Meaning                                              |
| --------- | ---------------------------------------------------- |
| 2 × 2     | Two factors, each with two levels                    |
| 2 × 3     | Two factors: one with two levels, another with three |
| 2 × 2 × 2 | Three factors, each with two levels                  |

Total number of conditions in a fully crossed factorial design:

\\[ \text{Number of conditions}=a\times b\times c \\]

For a 2 × 3 design:

\\[ 2\times3=6\text{ conditions} \\]

### **Advantages of factorial ANOVA**

- Examines multiple independent variables.
- Identifies interaction effects.
- More informative than studying each factor separately.
- Can improve research efficiency.

### **Limitations**

- Complex interpretation when several interactions occur.
- Requires sufficient sample size.
- Higher-order interactions can be difficult to explain.

# **3. Randomized Block Design (RBD)**

## **3.1 Meaning**

A **Randomized Block Design** is an experimental design in which participants are first divided into relatively homogeneous groups called blocks based on an important extraneous variable.

Participants within each block are then randomly assigned to different experimental treatments.

Its purpose is to reduce error variance by controlling individual differences associated with the blocking variable.

### **Example**

A researcher wants to compare three therapies for depression.

Participants differ in their initial depression severity.

The researcher divides them into:

- Mild depression block
- Moderate depression block
- Severe depression block

Within each block, participants are randomly assigned to:

- CBT
- Behavioural therapy
- Relaxation therapy

Thus, initial depression severity is controlled through blocking.

## **3.2 Main characteristics**

1. Participants are grouped according to a relevant extraneous variable.
2. Each block contains relatively similar participants.
3. Each treatment is represented within every block in a complete randomized block design.
4. Random assignment takes place within each block.
5. Blocking reduces variability caused by the blocking variable.

## **3.3 Statistical principle**

The total variation is divided into:

- Treatment variation
- Block variation
- Error variation

For a simple additive randomized block design:

\\[ SS_T=SS\_{\text{treatment}}+SS\_{\text{block}}+SS_E \\]

The treatment effect is tested using:

\\[ F=\frac{MS\_{\text{treatment}}}{MS_E} \\]

## **3.4 Advantages**

- Controls an important source of extraneous variation.
- Improves precision.
- May increase statistical power.
- Useful when participants differ systematically.

## **3.5 Limitations**

- Requires a suitable blocking variable.
- Participants must be classified into blocks before randomization.
- More complicated than a completely randomized design.
- In a standard complete block design, every block receives every treatment.

**NET point:** Blocking is used to control nuisance variation; randomization is used to reduce systematic assignment bias.

# **4. Repeated Measures Design**

## **4.1 Meaning**

A **Repeated Measures Design** is a within-subjects experimental design in which the same participants are exposed to two or more experimental conditions or measured repeatedly over time.

Each participant serves as their own control.

### **Example**

A researcher examines the effect of three relaxation techniques on stress.

The same 30 participants experience:

1. Deep breathing.
2. Progressive muscle relaxation.
3. Guided imagery.

Stress scores are recorded under each condition.

## **4.2 Types**

**A. Repeated measures across conditions**

The same participants experience different experimental conditions.

Example: Comparing three memory tasks using the same participants.

**B. Repeated measures across time**

The same participants are measured at multiple time points.

Example: Measuring anxiety before therapy, immediately after therapy and three months later.

## **4.3 Characteristics**

- Same participants in every condition.
- Reduces error caused by individual differences.
- Requires fewer participants than an equivalent between-subjects design in many situations.
- Observations within a participant are correlated.

## **4.4 Assumptions**

1. Independence between participants.
2. Appropriate continuous dependent variable.
3. Normally distributed difference scores or model residuals, depending on the analysis.
4. **Sphericity** for repeated-measures ANOVA with three or more levels of a within-subject factor.

### **Sphericity**

Sphericity refers to the equality of the variances of the differences between every pair of repeated conditions.

It is commonly assessed using **Mauchly's test of sphericity**.

- If Mauchly's test is non-significant, there is no evidence of a violation.
- If significant, the sphericity assumption is considered violated.

Corrections include:

- Greenhouse–Geisser correction.
- Huynh–Feldt correction.

These adjust the degrees of freedom to reduce the risk of inflated Type I error.

## **4.5 Order effects**

Repeated exposure to conditions can produce:

- **Practice effect:** Performance improves through familiarity.
- **Fatigue effect:** Performance decreases due to tiredness.
- **Carryover effect:** One condition influences performance in a subsequent condition.

### **Control methods**

- Counterbalancing.
- Randomizing condition order.
- Providing rest periods.
- Using a Latin square where suitable.

## **4.6 Advantages**

- Controls individual differences.
- Often requires a smaller sample.
- Increases statistical power when within-person correlations are useful.
- Useful for studying change over time.

## **4.7 Limitations**

- Order and carryover effects.
- Participant fatigue.
- Practice effects.
- Missing observations can complicate analysis.
- Not appropriate when the intervention produces irreversible changes that affect later conditions.

# **5. Latin Square Design**

## **5.1 Meaning**

A **Latin Square Design** is an experimental design used to control two sources of extraneous variation, in addition to examining the effect of treatments.

It arranges treatments so that each treatment appears exactly once in every row and once in every column.

Rows and columns represent two blocking variables.

### **Example: Four treatments**

Suppose a researcher wants to compare four teaching methods while controlling:

- Teacher differences.
- Classroom differences.

A 4 × 4 Latin square may be used.

|           | Classroom 1 | Classroom 2 | Classroom 3 | Classroom 4 |
| --------- | ----------- | ----------- | ----------- | ----------- |
| Teacher 1 | A           | B           | C           | D           |
| Teacher 2 | B           | C           | D           | A           |
| Teacher 3 | C           | D           | A           | B           |
| Teacher 4 | D           | A           | B           | C           |

Each treatment occurs exactly once in every row and column.

## **5.2 Main characteristics**

1. Controls two blocking variables.
2. Number of treatments = number of rows = number of columns.
3. Each treatment occurs once in each row.
4. Each treatment occurs once in each column.
5. Treatment allocation should be randomized within the constraints of the Latin square.

## **5.3 Advantages**

- Controls two nuisance variables.
- Reduces experimental error.
- Requires fewer observations than some full factorial arrangements.
- Useful when two major sources of variation are identifiable.

## **5.4 Limitations**

- Requires equal numbers of treatments, rows and columns.
- Assumes an additive structure in the classical design.
- Treatment-by-block interactions are not separately estimated in the standard model.
- Missing observations complicate analysis.
- Not suitable for every experimental situation.

### **Important distinction**

| Design                       | What it controls       |
| ---------------------------- | ---------------------- |
| Completely randomized design | No explicit blocking   |
| Randomized block design      | One blocking variable  |
| Latin square design          | Two blocking variables |

**NET memory point:** Latin square = one treatment occurrence in every row and every column.

# **6. Cohort Studies**

## **6.1 Meaning**

A **Cohort Study** is an observational research design in which a group of people sharing a common characteristic or experience is followed over time to examine the occurrence of outcomes.

A cohort may be defined by:

- Year of birth.
- Exposure to a particular risk factor.
- Employment status.
- Educational experience.
- Membership in a particular population.

Example: Following university students who play online games regularly and those who do not, to examine differences in psychological outcomes over several years.

Cohort studies are generally longitudinal and observational, not experimental.

## **6.2 Types of cohort studies**

### **A. Prospective cohort study**

Participants are identified in the present and followed into the future.

Example:

Researchers recruit students in 2026 and follow them for five years to examine the relationship between gaming habits and loneliness.

**Characteristics:**

- Data are collected over time.
- Exposure is measured before the outcome occurs.
- Useful for examining incidence and temporal relationships.

### **B. Retrospective cohort study**

Researchers use existing records or past information to identify exposure and subsequent outcomes.

Example:

Researchers examine university records from 2015–2020 to investigate whether a particular exposure was associated with later psychological difficulties.

**Characteristics:**

- Uses previously collected data.
- Usually faster and less expensive than a prospective study.
- Depends heavily on the accuracy and completeness of records.

### **C. Ambidirectional cohort study**

Combines retrospective and prospective approaches.

Researchers examine past records and continue following participants into the future.

## **6.3 Important terms**

**Exposure:** A characteristic or risk factor being studied.

**Outcome:** The event or condition being investigated.

**Incidence:** Number of new cases occurring in a population over a specified period.

**Relative risk (RR):** Ratio of incidence in the exposed group to incidence in the unexposed group.

\\[ RR=\frac{\text{Incidence in exposed group}} {\text{Incidence in unexposed group}} \\]

Interpretation:

- RR = 1: No association in terms of relative risk.
- RR greater than 1: Higher incidence in exposed group.
- RR less than 1: Lower incidence in exposed group.

## **6.4 Advantages**

- Establishes temporal sequence between exposure and outcome more clearly than a cross-sectional study.
- Can examine multiple outcomes from one exposure.
- Useful for studying rare exposures.
- Can calculate incidence and relative risk.

## **6.5 Limitations**

- Time-consuming, especially prospective studies.
- Expensive.
- Loss to follow-up can introduce attrition bias.
- Confounding variables may influence results.
- Not ideal for studying very rare outcomes.

### **Cohort versus case-control study**

| Feature        | Cohort study          | Case-control study       |
| -------------- | --------------------- | ------------------------ |
| Starting point | Exposure status       | Outcome status           |
| Direction      | Exposure to outcome   | Outcome to past exposure |
| Groups         | Exposed and unexposed | Cases and controls       |
| Common measure | Relative risk         | Odds ratio               |
| Useful for     | Rare exposures        | Rare outcomes            |
| Time           | Often longitudinal    | Often retrospective      |

**NET point:** Cohort studies are observational; researchers do not randomly assign participants to exposures.

# **7. Time Series Design**

## **7.1 Meaning**

A **Time Series Design** involves collecting repeated observations of a variable at regular intervals before and after an intervention or event.

It is frequently used in quasi-experimental research to determine whether an intervention is associated with a change in an outcome.

### **Example**

A researcher examines the effect of a new school counselling programme on student absenteeism.

Absenteeism is measured monthly:

- Six months before the programme.
- Six months after the programme.

The researcher compares the pattern before and after implementation.

## **7.2 Basic structure**

The design is represented as:

\\[ O_1\ O_2\ O_3\ O_4\ X\ O_5\ O_6\ O_7\ O_8 \\]

Where:

- O = Observation or measurement.
- X = Intervention.

Several observations are taken before and after the intervention.

## **7.3 Types**

### **A. Interrupted Time Series Design**

An outcome is repeatedly measured before and after an intervention.

The intervention interrupts the existing trend.

Researchers examine whether the intervention changes:

- Level: An immediate increase or decrease.
- Slope: A change in the rate of increase or decrease.

### **B. Controlled Interrupted Time Series**

Includes a comparison group that does not receive the intervention.

It helps distinguish intervention effects from broader changes occurring over time.

### **C. Multiple Time Series**

Observations are collected across multiple groups or locations over time.

## **7.4 Advantages**

- Examines trends over time.
- Useful when random assignment is not feasible.
- Allows examination of immediate and gradual intervention effects.
- Uses multiple observations rather than a single pre-test and post-test.

## **7.5 Limitations**

- History effects: External events may influence outcomes.
- Instrumentation changes: Measurement procedures may change over time.
- Regression to the mean.
- Seasonal variations.
- Autocorrelation: Consecutive observations may be related.
- Other simultaneous interventions may influence the results.

### **Important distinction**

| Pre-test–post-test design                   | Time series design                          |
| ------------------------------------------- | ------------------------------------------- |
| Usually one measurement before and after    | Multiple measurements before and after      |
| Limited information about trends            | Examines trends and changes in patterns     |
| More vulnerable to unexplained fluctuations | Better ability to model pre-existing trends |

**NET point:** Interrupted time series is a quasi-experimental design, not necessarily a randomized experiment.

# **8. MANOVA (Multivariate Analysis of Variance)**

## **8.1 Meaning**

**MANOVA** is a statistical technique used to examine whether independent variables produce significant differences across two or more related dependent variables simultaneously.

It extends ANOVA to multiple dependent variables.

### **Example**

A researcher wants to examine the effect of three therapy types on:

- Depression.
- Anxiety.
- Stress.

Instead of conducting three separate ANOVAs, MANOVA examines the combined pattern of differences across the three outcomes.

## **8.2 Characteristics**

- Two or more dependent variables.
- One or more categorical independent variables.
- Tests group differences in a combined dependent-variable space.
- Considers correlations among dependent variables.

## **8.3 Major multivariate test statistics**

| Test               | Description                                                 |
| ------------------ | ----------------------------------------------------------- |
| Wilks' Lambda (Λ)  | Commonly used multivariate test statistic                   |
| Pillai's Trace     | Often considered relatively robust to assumption violations |
| Hotelling's Trace  | Tests multivariate group differences                        |
| Roy's Largest Root | Based on the largest characteristic root                    |

### **Wilks' Lambda**

Wilks' Lambda measures the proportion of multivariate variability not explained by group differences.

- Smaller values generally indicate stronger group differences.
- Values range from 0 to 1 in the standard setting.

## **8.4 Assumptions**

1. Independence of observations.
2. Multivariate normality within groups.
3. Homogeneity of variance-covariance matrices.
4. No severe multicollinearity or singularity among dependent variables.
5. Appropriate continuous dependent variables.
6. No extreme multivariate outliers.

**Box's M test** is commonly used to assess equality of covariance matrices, although it is sensitive to departures from normality and sample-size issues.

## **8.5 Advantages**

- Tests multiple dependent variables together.
- Accounts for correlations among outcomes.
- May reduce the problem of inflated Type I error from running many separate ANOVAs.
- Provides an overall multivariate test.

## **8.6 Limitations**

- More complicated interpretation.
- Requires adequate sample size.
- Assumptions can be demanding.
- A significant multivariate result does not identify which individual dependent variables differ; follow-up analyses may be needed.

### **ANOVA versus MANOVA**

| Feature             | ANOVA               | MANOVA                                   |
| ------------------- | ------------------- | ---------------------------------------- |
| Dependent variables | One                 | Two or more                              |
| Main purpose        | Compare group means | Compare groups across combined outcomes  |
| Statistical basis   | F-test              | Multivariate test statistics             |
| Example             | Effect on anxiety   | Effect on anxiety, depression and stress |

**NET point:** MANOVA = multiple dependent variables; factorial ANOVA = multiple independent variables. Do not confuse the two.

# **9. ANCOVA (Analysis of Covariance)**

## **9.1 Meaning**

**ANCOVA** is a statistical technique that combines ANOVA and regression to compare group means while statistically controlling the influence of one or more continuous variables called covariates.

It adjusts dependent-variable scores for differences associated with covariates.

### **Example**

A researcher compares three therapy programmes on post-treatment anxiety.

However, participants differ in their initial anxiety levels.

- IV: Type of therapy.
- DV: Post-treatment anxiety.
- Covariate: Pre-treatment anxiety.

ANCOVA statistically adjusts post-treatment scores for baseline anxiety differences.

## **9.2 Purpose of ANCOVA**

1. Control the influence of relevant covariates.
2. Reduce unexplained error variance.
3. Improve statistical precision.
4. Compare adjusted group means.

## **9.3 Basic model**

\\[ Y\_{ij}=\mu+\tau_i+\beta(X\_{ij}-\bar X)+\epsilon\_{ij} \\]

Where:

- \\(Y\_{ij}\\) = Dependent-variable score.
- \\(\mu\\) = Overall mean.
- \\(\tau_i\\) = Effect of the treatment group.
- \\(\beta\\) = Regression coefficient for the covariate.
- \\(X\_{ij}\\) = Covariate score.
- \\(\epsilon\_{ij}\\) = Error term.

## **9.4 Assumptions**

1. Independence of observations.
2. Normally distributed residuals.
3. Homogeneity of variance.
4. Linear relationship between the covariate and dependent variable.
5. **Homogeneity of regression slopes:** The relationship between the covariate and dependent variable should be similar across groups in the standard ANCOVA model.
6. Covariate should be measured reliably.
7. The covariate should generally be measured before treatment and should not be affected by the treatment.

## **9.5 Homogeneity of regression slopes**

This is an important ANCOVA assumption.

It means that the regression relationship between the covariate and the dependent variable is similar across groups.

If the relationship differs substantially between groups, the standard ANCOVA model may be inappropriate. A group-by-covariate interaction may need to be modelled.

## **9.6 Advantages**

- Controls baseline differences statistically.
- Can improve precision.
- Useful in quasi-experimental and experimental research.
- Allows adjusted mean comparisons.

## **9.7 Limitations**

- Cannot eliminate all confounding.
- Depends on assumptions about the covariate relationship.
- Measurement error in the covariate reduces its usefulness.
- Statistical adjustment cannot replace randomization.
- Controlling a variable affected by treatment can introduce bias.

### **ANOVA versus ANCOVA versus MANOVA**

| Feature             | ANOVA               | ANCOVA                                          | MANOVA                                     |
| ------------------- | ------------------- | ----------------------------------------------- | ------------------------------------------ |
| Dependent variables | One                 | One                                             | Two or more                                |
| Covariate           | Not required        | One or more                                     | Not inherent to basic MANOVA               |
| Main purpose        | Compare means       | Compare adjusted means                          | Compare multivariate outcomes              |
| Example             | Therapy and anxiety | Therapy and anxiety, adjusting baseline anxiety | Therapy and anxiety, depression and stress |

**NET memory point:**

- ANOVA = comparison of means.
- ANCOVA = comparison of adjusted means.
- MANOVA = comparison across multiple dependent variables.

# **10. Single-Subject Designs (Single-Case Experimental Designs)**

## **10.1 Meaning**

A **Single-Subject Design** is a research design in which the behaviour or outcome of an individual, or a small number of individuals, is measured repeatedly under different experimental conditions.

The participant serves as their own control.

It is particularly useful in clinical psychology, behavioural therapy, special education and applied behaviour analysis.

### **Example**

A psychologist examines whether a reinforcement programme reduces disruptive behaviour in a child.

The child's behaviour is recorded:

- Before intervention.
- During intervention.
- After intervention is withdrawn, if ethically and practically appropriate.

## **10.2 Characteristics**

1. One or a small number of participants.
2. Repeated measurement of behaviour.
3. Systematic introduction or withdrawal of interventions.
4. Comparison of behavioural patterns across phases.
5. Focus on individual-level change rather than group averages.

## **10.3 Major types**

### **A. AB Design**

The simplest single-subject design.

- A = Baseline phase.
- B = Intervention phase.

Example:

- A: Record disruptive behaviour without intervention.
- B: Introduce a reinforcement programme and measure behaviour.

**Limitation:** It is difficult to establish that the intervention caused the change because there is no replication or withdrawal phase.

### **B. ABA Design (Withdrawal/Reversal Design)**

Contains three phases:

- A = Baseline.
- B = Intervention.
- A = Withdrawal of intervention.

Example:

1. Record baseline disruptive behaviour.
2. Introduce reinforcement.
3. Withdraw reinforcement and observe behaviour.

If behaviour changes with intervention and returns towards baseline after withdrawal, this supports a functional relationship.

### **C. ABAB Design**

Contains four phases:

- A = Baseline.
- B = Intervention.
- A = Withdrawal.
- B = Reintroduction.

It is stronger than AB because the intervention effect is demonstrated through repeated introduction and withdrawal.

**Limitation:** Withdrawing an effective intervention may be unethical, especially when serious harm could result.

### **D. Multiple Baseline Design**

The intervention is introduced at different times across multiple baselines.

Baselines may be established across:

1. Different participants.
2. Different behaviours.
3. Different settings.

Example:

A psychologist introduces a study-skills intervention to three students at different times.

If each student's behaviour changes only after the intervention is introduced, evidence for an intervention effect is strengthened.

**Important advantage:** The intervention does not need to be withdrawn.

### **E. Alternating Treatments Design**

Two or more interventions are rapidly alternated to compare their effects.

Example:

A psychologist alternates between:

- Positive reinforcement.
- Token economy.

The effects are compared on the target behaviour.

It is also called a **multi-element design**.

### **F. Changing Criterion Design**

The intervention is introduced while the performance criterion is changed gradually.

Example:

A student is encouraged to increase study time in stages:

- 20 minutes.
- 30 minutes.
- 40 minutes.
- 50 minutes.

If behaviour changes in accordance with each criterion, this provides evidence of intervention effectiveness.

## **10.4 Advantages**

- Provides detailed information about individual behaviour.
- Useful for clinical and therapeutic interventions.
- Allows repeated evaluation of treatment effects.
- Useful when large samples are unavailable.
- Supports evidence-based individualised intervention.

## **10.5 Limitations**

- Generalisation to wider populations may be limited.
- Behaviour can be influenced by external factors.
- Requires careful repeated measurement.
- Some designs require intervention withdrawal, which may be unethical.
- Observer bias and measurement reliability can be concerns.

## **10.6 Comparison of single-subject designs**

| Design                 | Structure        | Main feature                               |
| ---------------------- | ---------------- | ------------------------------------------ |
| AB                     | A → B            | Baseline followed by intervention          |
| ABA                    | A → B → A        | Intervention withdrawal                    |
| ABAB                   | A → B → A → B    | Withdrawal and reintroduction              |
| Multiple baseline      | Staggered A → B  | Intervention introduced at different times |
| Alternating treatments | A/B/A/B          | Rapid comparison of interventions          |
| Changing criterion     | A → B₁ → B₂ → B₃ | Gradually changing performance criterion   |

**NET-important researchers:**

- **B. F. Skinner:** Experimental analysis of behaviour; foundational work supporting single-subject behavioural research.
- **Sidney W. Bijou:** Applied single-subject research in child development and behaviour.
- **Donald M. Baer, Montrose M. Wolf and Todd R. Risley (1968):** Influential paper on the dimensions of applied behaviour analysis.

# **11. Comparison of Major Experimental and Quasi-Experimental Designs**

| Design            | Main purpose                           | Participants / measurements              | Key feature                            |
| ----------------- | -------------------------------------- | ---------------------------------------- | -------------------------------------- |
| One-way ANOVA     | Compare means across groups            | Independent groups                       | One factor                             |
| Factorial ANOVA   | Study main and interaction effects     | Independent groups or mixed arrangements | Two or more factors                    |
| Randomized block  | Control one nuisance variable          | Blocks of homogeneous participants       | Randomization within blocks            |
| Repeated measures | Compare conditions or time points      | Same participants                        | Within-subject design                  |
| Latin square      | Control two nuisance variables         | Rows and columns                         | Each treatment once per row and column |
| Cohort study      | Examine exposure-outcome relationships | Followed over time                       | Observational                          |
| Time series       | Examine intervention-related changes   | Repeated observations                    | Before and after intervention          |
| MANOVA            | Compare groups on multiple outcomes    | Independent groups                       | Multiple DVs                           |
| ANCOVA            | Compare adjusted means                 | Groups plus covariates                   | Statistical adjustment                 |
| Single-subject    | Evaluate individual-level change       | One or a few participants                | Repeated individual measurement        |

# **12. Important Conceptual Distinctions for UGC-NET**

## **12.1 Between-subjects versus within-subjects designs**

| Between-subjects                               | Within-subjects                          |
| ---------------------------------------------- | ---------------------------------------- |
| Different participants in different conditions | Same participants in multiple conditions |
| Individual differences may increase error      | Controls stable individual differences   |
| No within-person carryover between conditions  | Possible order and carryover effects     |
| Requires independent groups                    | Repeated observations are dependent      |

## **12.2 Experimental versus quasi-experimental designs**

| Experimental design                                    | Quasi-experimental design                                        |
| ------------------------------------------------------ | ---------------------------------------------------------------- |
| Researcher manipulates IV                              | Usually involves an intervention or naturally occurring exposure |
| Random assignment is a key feature of true experiments | Random assignment is absent or not fully implemented             |
| Stronger control over confounding                      | Greater risk of selection and confounding effects                |
| Example: Randomized controlled trial                   | Example: Interrupted time series                                 |

## **12.3 ANOVA, MANOVA and ANCOVA: Quick distinction**

| Statistical method | Number of DVs | Main additional feature          |
| ------------------ | ------------- | -------------------------------- |
| ANOVA              | One           | Tests group mean differences     |
| Factorial ANOVA    | One           | Multiple IVs and interactions    |
| MANOVA             | Two or more   | Jointly tests multiple outcomes  |
| ANCOVA             | Usually one   | Controls continuous covariates   |
| MANCOVA            | Two or more   | MANOVA with covariate adjustment |

# **13. Important UGC-NET Pointers**

1. **Ronald Fisher** is closely associated with the development of ANOVA and experimental design.
2. One-way ANOVA involves one independent variable with two or more levels.
3. Factorial ANOVA examines main effects and interaction effects.
4. A 2 × 3 factorial design contains six treatment combinations.
5. Randomized block design controls one important nuisance variable.
6. Latin square design controls two blocking variables.
7. Repeated measures design uses the same participants across multiple conditions or time points.
8. Sphericity is an important assumption of repeated-measures ANOVA when a within-subject factor has three or more levels.
9. Mauchly's test examines sphericity.
10. Greenhouse–Geisser and Huynh–Feldt are corrections for violations of sphericity.
11. Cohort studies begin with exposure status and follow participants for outcomes.
12. Prospective cohort studies follow participants into the future.
13. Retrospective cohort studies use past records or information.
14. Cohort studies commonly calculate relative risk.
15. Case-control studies commonly calculate odds ratios.
16. Interrupted time series uses multiple observations before and after an intervention.
17. MANOVA involves multiple dependent variables.
18. Wilks' Lambda, Pillai's Trace, Hotelling's Trace and Roy's Largest Root are MANOVA statistics.
19. ANCOVA adjusts group comparisons using continuous covariates.
20. Homogeneity of regression slopes is an important ANCOVA assumption.
21. ABAB design involves intervention withdrawal and reintroduction.
22. Multiple baseline design does not require withdrawal of an intervention.
23. Changing criterion design gradually changes the target performance level.
24. Alternating treatments design compares interventions by rapidly alternating them.
25. A significant omnibus ANOVA does not identify exactly which groups differ.

# **14. Common MCQ Traps**

| Statement                                                         | Correct understanding                                        |
| ----------------------------------------------------------------- | ------------------------------------------------------------ |
| ANOVA compares variances only.                                    | False. It uses variance to test mean differences.            |
| Factorial ANOVA has only one IV.                                  | False. It has two or more factors.                           |
| A main effect and interaction effect are identical.               | False. They represent different effects.                     |
| Randomized block design controls two nuisance variables.          | Generally false; it controls one blocking variable.          |
| Latin square controls one nuisance variable.                      | False; it controls two blocking variables.                   |
| Repeated measures uses different participants in every condition. | False; the same participants are measured repeatedly.        |
| Sphericity means equal group sample sizes.                        | False; it concerns variances of pairwise difference scores.  |
| Mauchly's significant result supports sphericity.                 | False; it indicates evidence of violation.                   |
| Cohort study is necessarily experimental.                         | False; it is observational.                                  |
| Case-control study begins with exposure status.                   | False; it begins with outcome status.                        |
| Time series requires only one pre-test and one post-test.         | False; it uses repeated observations over time.              |
| MANOVA has multiple independent variables by definition.          | False; it has multiple dependent variables.                  |
| ANCOVA is simply another name for ANOVA.                          | False; it statistically adjusts for covariates.              |
| AB design is strong proof of causality.                           | False; it has limited control over alternative explanations. |
| Multiple baseline requires withdrawing treatment.                 | False; intervention is introduced at staggered times.        |
| ABAB is always ethically appropriate.                             | False; withdrawal may be harmful or unethical.               |

# **15. Quick Revision Sheet**

| Topic                            | Remember                                              |
| -------------------------------- | ----------------------------------------------------- |
| ANOVA                            | Compare three or more means using an F-ratio          |
| One-way ANOVA                    | One independent variable                              |
| Factorial ANOVA                  | Two or more IVs; main and interaction effects         |
| Randomized block                 | One blocking variable                                 |
| Repeated measures                | Same participants across conditions or time           |
| Sphericity                       | Equal variances of pairwise difference scores         |
| Mauchly's test                   | Tests sphericity                                      |
| Latin square                     | Two blocking variables                                |
| Cohort study                     | Exposure → Outcome                                    |
| Prospective cohort               | Follow into the future                                |
| Retrospective cohort             | Use past records                                      |
| Relative risk                    | Cohort study                                          |
| Time series                      | Repeated observations before and after intervention   |
| MANOVA                           | Multiple dependent variables                          |
| Wilks' Lambda                    | MANOVA statistic                                      |
| ANCOVA                           | Adjusted mean comparisons                             |
| Homogeneity of regression slopes | ANCOVA assumption                                     |
| AB                               | Baseline → Intervention                               |
| ABA                              | Baseline → Intervention → Withdrawal                  |
| ABAB                             | Baseline → Intervention → Withdrawal → Reintroduction |
| Multiple baseline                | Staggered intervention                                |
| Alternating treatments           | Rapid comparison of interventions                     |
| Changing criterion               | Gradually changing behavioural target                 |

**Most important distinctions to memorise:** Factorial ANOVA versus MANOVA, randomized block versus Latin square, repeated measures versus between-subjects, cohort versus case-control, and ANCOVA versus ANOVA. These are particularly suitable for conceptual and match-the-following questions in UGC-NET Psychology.
