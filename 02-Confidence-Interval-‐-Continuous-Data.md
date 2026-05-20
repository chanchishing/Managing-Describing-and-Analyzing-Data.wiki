```
START: Continuous Data 
  │
  └───> STEP 1: Run Normality Test
         │     (e.g., Anderson-Darling Normality Test, Shapiro-Wilk Test)
         │
         ├───> PASS: Data IS Normal (p ≥ 0.05)
         │     │
         │     ├───> GOAL A: Estimations for Individual Values / Proportions
         │     │               └───> Use Z-distribution
         │     │                     Statistic: Sample Standard Deviation (s)
         │     │                     Calculation Denominator: Divide by (n - 1) [unbiased estimator of variance σ²]
         │     │                     *Do NOT divide by √n (measures individual samples, not means)*
         │     │
         │     ├───> GOAL B: Confidence Interval or Test for the Mean (μ)
         │     │               [Sample size 'n' does not matter here!]
         │     │               ├───> If σ is KNOWN  ──> Use Z-Distribution
         │     │               │                     Statistic: Population Standard Error (σ / √n)
         │     │               └───> If σ is UNKNOWN ──> Use t-Distribution (df = n - 1)
         │     │                                     Statistic: Standard Error of the Mean (s / √n)
         │     │                                     *Where 's' uses denominator (n - 1) [unbiased estimator of variance σ²]*
         │     │
         │     └───> GOAL D: Confidence Interval or Test for Variance (σ²) / Std Dev (σ)
         │                     └───> Use Chi-Squared (χ²) Distribution (df = n - 1)
         │                           Formula: Bounds = √[s²(n-1) / χ²_critical]
         │                           *Valid ONLY here because χ² strictly requires normal parent population variables!*
         │
         └───> FAIL: Data is NOT Normal (p < 0.05)
               │
               ├───> GOAL C: Confidence Interval or Test for the Mean (μ)
               │       │   [Sample size 'n' is critical here!]
               │       │
               │       ├───> If n ≥ 30 (Large Sample)
               │       │       └───> Central Limit Theorem SAVES you! Sample means are normal.
               │       │             ├───> If σ is KNOWN  ──> Use Z-Distribution
               │       │             │                     Statistic: Population Standard Error (σ / √n)
               │       │             └───> If σ is UNKNOWN ──> Use t-Distribution (df = n - 1)
               │       │                                   Statistic: Standard Error of the Mean (s / √n)
               │       │
               │       └───> If n < 30 (Small Sample)
               │               └───> STUCK! Data is not normal, and sample is too small for CLT.
               │                     Must use Non-Parametric tests (e.g., Wilcoxon) or bootstrapping.
               │
               └───> TRYING TO ESTIMATE VARIANCE (σ²) HERE?
                       └───> COMPLETELY STUCK! (Regardless of sample size 'n')
                             The Central Limit Theorem does NOT save variance calculations. 
                             Standard χ² formulas fail hard due to extreme sensitivity to kurtosis.
                             Must bypass lolcat wrappers and use bootstrapping/robust resampling.
```









## Calculating Confidence Intervals for Dispersion (Goal D)

Beyond estimating center tendencies like means or proportions, data analytics often requires bounding the parameters of statistical dispersion: **Variance ($\sigma^2$)** and **Standard Deviation ($\sigma$)**. 

Unlike confidence intervals for the mean, interval estimation for variance is highly sensitive to distribution shapes and lacks robustness against violations of basic assumptions.

---

## Variance & Standard Deviation Interval Estimation

To generate a confidence interval for a variance or standard deviation parameter, calculations are conventionally handled using a framework derived directly from the **Chi-Squared ($\chi^2$) distribution**.

### Mathematical Formulation
The mathematical derivation that maps sample variance ($s^2$) to population variance ($\sigma^2$) states that the standardized variance ratio follows a Chi-Squared distribution with $n - 1$ degrees of freedom:

$$\frac{(n-1)s^2}{\sigma^2} \sim \chi^2_{(n-1)}$$

By isolating $\sigma^2$ and taking the square root to obtain the boundaries for $\sigma$, the exact confidence bounds are formulated as follows:

$$
\begin{alignat*}{4}
&&\sqrt{\frac{s^2(n - 1)}{\chi^2_{\alpha/2, \, (n-1)df}}} &< \sigma < \sqrt{\frac{s^2(n - 1)}{\chi^2_{1 - \alpha/2, \, (n-1)df}}} && \\
\end{alignat*}
$$

Let:
* $n$ = sample size
* $df$ = degrees of freedom ($n - 1$)
* $s^2$ = sample variance
* $\sigma$ = population standard deviation parameter
* $\alpha$ = significance level (where Confidence Level = $1 - \alpha$)

> [!NOTE]
> $\chi^2_{\alpha/2}$ and $\chi^2_{1-\alpha/2}$ are Inverse CDF) for the Chi-Squared distribution, which map directly to the `qchisq(p, df)` in base R.

> [!IMPORTANT]
> **Strict Normality Constraint:** This formulation is exclusively applicable to data drawn from a **Normal Distribution**. Because a Chi-Squared distribution is defined mathematically as the sum of squared, independent standard normal variables ($Z^2$), this interval framework possesses zero robustness against non-normality. If the underlying population exhibits high kurtosis or heavy tails, this interval will be too narrow, underestimating true uncertainty.

### RStudio Implementation
Within the `lolcat` package ecosystem, confidence intervals for dispersion parameters can be executed using the following functions:

```R
# Full hypothesis testing framework for a single sample variance
variance.test.onesample(x, alternative = "two.sided", conf.level = 0.95)

# Streamlined calculation utilizing calculated sample summaries
variance.test.onesample.simple(sample.variance, sample.size, conf.level = 0.95)
```

**Parameter Breakdown:**
* `x`: The raw continuous data vector.
* `sample.variance`: The calculated sample variance ($s^2$).
* `sample.size`: The total number of observations ($n$) used to derive the variance.
* `conf.level`: Confidence coefficient ($1 - \alpha$), typically `0.95`.
