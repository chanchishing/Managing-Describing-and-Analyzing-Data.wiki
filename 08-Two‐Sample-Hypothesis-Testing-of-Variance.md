# Two-Sample Hypothesis Testing for Variances

This documentation outlines the analytical frameworks, structural criteria, and exact programmatic executions for testing the equality of variances ($\sigma_1^2 = \sigma_2^2$) across independent and dependent experimental designs.

```
START: Two-Sample Hypothesis Test for Variances (σ₁² vs. σ₂²)
  │
  ├─── Assumption Check: Parent populations MUST be Normally Distributed!
  │                      (The F-test is extremely sensitive to non-normality)
  │
  ├───[1] INDEPENDENT SAMPLES (Distinct groups, independent observations)
  │    │
  │    └───> Check Available Dataset Structure
  │          │
  │          ├───> CASE A: Raw Columns / Vectors Given (g1, g2)
  │          │     └───> F-Test for Independent Vector Variances
  │          │           R Call: variance.test.twosample.independent()
  │          │
  │          └───> CASE B: Summary Statistics Only (s₁², s₂², n₁, n₂)
  │                └───> F-Test for Independent Summary Variances
  │                      R Call: variance.test.twosample.independent.simple()
  │
  └───[2] PAIRED / DEPENDENT SAMPLES (Linked blocks, Repeated measures/Matched pairs)
       │
       └───> STEP 1: RUN CORRELATION PRE-TEST (H₀: ρ = 0 vs. H₁: ρ ≠ 0)
             │        Using: cor.pearson.r.onesample.simple()
             │
             ├───> FAIL: Correlation is NOT significant (p ≥ α)
             │     └───> Stop! Matching/Pairing failed to create dependency.
             │           Bypass dependent methods ──> Divert to [1] INDEPENDENT SAMPLES
             │
             └───> PASS: Correlation IS significant (p < α)
                   │     Dependency framework is mathematically unlocked!
                   │
                   └───> Check Available Dataset Structure
                         │
                         ├───> CASE C: Raw Columns / Vectors Given (g1, g2)
                         │     └───> Paired Sample Variance Test (Pitman-Morgan)
                         │           R Call: variance.test.twosample.dependent()
                         │
                         └───> CASE D: Summary Statistics + Sample Correlation (r) Given
                               └───> Paired Variance Summary Test (Pitman-Morgan Summary)
                                     R Call: variance.test.twosample.dependent.simple()
```


## [1] Independent Samples (Distinct groups, independent observations) 

### Case A: Independent Samples - Raw Vectors
* **Experimental Design**: Observations are compiled across two completely unlinked, separate populations. Parent distributions are strictly assumed to follow a normal distribution.
* **Test Statistic & Degrees of Freedom**:

$$F = \frac{s_1^2}{s_2^2} \quad \text{where } df_1 = n_1 - 1, \; df_2 = n_2 - 1$$

> 📌 **Computational Practicality**: By convention, the larger sample variance is assigned to the numerator ($s_1^2 \ge s_2^2$). This maps the test statistic to $F \ge 1$, simplifying manual calculations to the right tail of the F-distribution.

```R
# lolcat call

variance.test.twosample.independent(g1, g2, alternative = "two.sided", conf.level = 0.95)
```

### Case B: Independent Samples - Summary Statistics
* **Experimental Design**: Used when raw observations are missing, and only sample variances ($s_1^2, s_2^2$) and sizes ($n_1, n_2$) are provided. Assumes independent normal parent populations.
* **Test Statistic & Degrees of Freedom**:

$$F = \frac{s_1^2}{s_2^2} \quad \text{where } df_1 = n_1 - 1, \; df_2 = n_2 - 1$$

```R
# lolcat call

variance.test.twosample.independent.simple(
  sample.variance.g1 = s1^2,
  sample.size.g1     = n1,
  sample.variance.g2 = s2^2,
  sample.size.g2     = n2,
  conf.level         = 0.95
)
```

## [2] Paired / Dependent Samples (Linked blocks, Repeated measures/Matched pairs)

### Pre-Test Stage: Dependent Samples Association Validation
Executing a variance comparison test on dependent samples requires verifying that a meaningful correlation links the pairs. Without a statistically significant association, the covariance structures collapse, rendering dependent variance models invalid.
* **Hypotheses**:

$$H_0: \rho = 0 \quad \text{vs.} \quad H_1: \rho \neq 0$$

* **Mathematical Underpinning of the Pre-Test**:

$$
\begin{alignat*}{4}
&& t &= \frac{r\sqrt{n-2}}{\sqrt{1-r^2}} && \text{Where } df = n - 2 \\
\end{alignat*}
$$

> ⚠️ **CRITICAL INSTRUCTION**: If the $p$-value from the summary correlation test is $\ge \alpha$, **STOP**. Your pairing holds no statistical validity. Abort the dependent pathway and process the data using an independent model.

```R
# lolcat

sample_r <- cor(x1, x2, method = "pearson")

cor.pearson.r.onesample.simple(
  r           = sample_r,
  n           = paired_n,
  alternative = "two.sided"
)
```

### Case C: Dependent Samples - Raw Vectors
* **Experimental Design**: The same subjects are measured twice or explicitly matched by design criteria. It requires analyzing the structural relationship between the groups.
* **Visual Diagnostic (ISO Plot)**: A scatter plot compares Group 1 ($X$-axis) against Group 2 ($Y$-axis) relative to a diagonal reference line ($Y = X$). 
  * Equal variances ($s_1^2 = s_2^2$) display as a balanced, uniform elliptical cloud running parallel to the reference line.
  * Unequal variances ($\sigma_1^2 \neq \sigma_2^2$) display as an asymmetric funnel or fan shape, showing expanding vertical spread across the axes.
* **Test Statistic (Pitman-Morgan Form)**:

$$t = \frac{(s_1^2 - s_2^2)\sqrt{n-2}}{2 s_1 s_2 \sqrt{1 - r^2}} \quad \text{where } df = n - 2$$

```R
# lolcat call

variance.test.twosample.dependent(g1, g2, alternative = "two.sided", conf.level = 0.95)
```

### Case D: Dependent Samples - Summary Statistics
* **Experimental Design**: Tracking paired dependencies when raw vectors are absent. The problem statement provides the summary metric variances ($s_1^2, s_2^2$), the sample size ($n$), and the Pearson correlation coefficient ($r$).
* **Test Statistic & Degrees of Freedom**:

$$t = \frac{(s_1^2 - s_2^2)\sqrt{n-2}}{2 s_1 s_2 \sqrt{1 - r^2}} \quad \text{where } df = n - 2$$

```R
# lolcat call

variance.test.twosample.dependent.simple(
  sample.variance.g1 = s1^2,
  sample.variance.g2 = s2^2,
  r                  = sample_r,
  n                  = paired_n,
  alternative        = "two.sided",
  conf.level         = 0.95
)
```

## 2. Theoretical Anatomy Deep Dive

Comparing variances across dependent samples requires a fundamentally different mathematical approach than the independent F-test. Because the variables are correlated, their covariance must be accounted for.

The Pitman-Morgan formulation transforms the variance equality test into a linear correlation test. It evaluates two transformed variables for each pair:
1. The combined sum ($S_i = X_{1i} + X_{2i}$)
2. The difference ($D_i = X_{1i} - X_{2i}$)

The population covariance between these two new metrics is derived as follows:

$$
\begin{alignat*}{4}
&& \text{Cov}(S, D) &= \text{Cov}(X_1 + X_2, X_1 - X_2) && \\
&&                  &= \text{Cov}(X_1, X_1) - \text{Cov}(X_1, X_2) + \text{Cov}(X_2, X_1) - \text{Cov}(X_2, X_2) && \text{Distribute Covariance operator} \\
&&                  &= \text{Var}(X_1) - \text{Var}(X_2) && \because \text{Cov}(X_1,X_2) = \text{Cov}(X_2,X_1) \\
&&                  &= \sigma_1^2 - \sigma_2^2 && \\
\end{alignat*}
$$

This derivation proves that testing whether the sum ($S$) and difference ($D$) are uncorrelated ($\text{Cov}(S,D) = 0$) is mathematically identical to testing whether the underlying group variances are equal ($\sigma_1^2 = \sigma_2^2$). This relationship explains why the final test statistic utilizes a $t$-distribution with a standard correlation layout rather than an $F$-distribution.