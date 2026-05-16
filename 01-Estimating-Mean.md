

```
START: Continuous Data 
  │
  └───> STEP 1: Run Normality Test
          │     (e.g. Anderson-Darling Normality Test, Shapiro-Wilk Test)
          │
          ├───> PASS: Data IS Normal (p ≥ 0.05)
          │       │
          │       ├───> GOAL A: Estimations for Individual Values / Proportions
          │       │               └───> Use Z-distribution
          │       │                     Statistic: Sample Standard Deviation (s)
          │       │                     Calculation Denominator: Divide by (n - 1) [unbiased estimator of σ]
          │       │                     *Do NOT divide by √n (measures individual samples, not means)*
          │       │
          │       └───> GOAL B: Confidence Interval or Test for the Mean (μ)
          │                               [Sample size 'n' does not matter here!]
          │                               ├───> If σ is KNOWN   ──> Use Z-Distribution
          │                               │                         Statistic: Population Standard Error (σ / √n)
          │                               └───> If σ is UNKNOWN ──> Use t-Distribution (df = n - 1)
          │                                                         Statistic: Standard Error of the Mean (s / √n)
          │                                                         *Where 's' uses denominator (n - 1)*
          │
          └───> FAIL: Data is NOT Normal (p < 0.05)
                  │
                  └───> GOAL C: Confidence Interval or Test for the Mean (μ)
                          │   [Sample size 'n' is critical here!]
                          │
                          ├───> If n ≥ 30 (Large Sample)
                          │       └───> Central Limit Theorem SAVES you! Sample means are normal.
                          │               ├───> If σ is KNOWN   ──> Use Z-Distribution
                          │               │                         Statistic: Population Standard Error (σ / √n)
                          │               └───> If σ is UNKNOWN ──> Use t-Distribution (df = n - 1)
                          │                                         Statistic: Standard Error of the Mean (s / √n)
                          │                                         *Where 's' uses denominator (n - 1)*
                          │
                          └───> If n < 30 (Small Sample)
                                  └───> STUCK! Data is not normal, and sample is too small for CLT.
                                        Must use Non-Parametric tests (e.g., Wilcoxon) or bootstrapping.
```



```
START: Continuous Data 
  │
  └───> STEP 1: Run Normality Test
          |     (e.g. Anderson Darling Normality Test, Shapiro-Wilk Test)
          │
          ├───> PASS: Data IS Normal (p ≥ 0.05)
          │       │
          │       ├───> GOAL A: Point Estimate of Mean
          │       │               └───> Use Z-distribution
          │       │                     Statistic: Sample Standard Deviation (s)
          │       │                     Calculation Denominator: Divide by (n - 1)[unbiased estimator of σ]
          │       │                     *Do NOT divide by √n (measures individual sample)*
          │       │
          │       └───> GOAL B: Confidence Interval or Test for the Mean (μ)
          │                               [Sample size 'n' does not matter here!]
          │                               ├───> If σ is KNOWN   ──> Use Z-Distribution
          │                               │                         Statistic: Population Standard Error (σ / √n)
          │                               └───> If σ is UNKNOWN ──> Use t-Distribution (df = n - 1)
          │                                                         Statistic: Standard Error of the Mean (s / √n)
          │                                                         *Where 's' uses denominator (n - 1) [unbiased estimator of σ]*
          │
          └───> FAIL: Data is NOT Normal (p < 0.05)
                  │
                  └───> GOAL C: Confidence Interval or Test for the Mean (μ)
                          │   [Sample size 'n' is critical here!]
                          │
                          ├───> If n ≥ 30 (Large Sample)
                          │       └───> Central Limit Theorem SAVES you! Means are normal.
                          │               ├───> If σ is KNOWN   ──> Use Z-Distribution
                          │               │                         Statistic: Population Standard Error (σ / √n)
                          │               └───> If σ is UNKNOWN ──> Use t-Distribution (df = n - 1)
                          │                                         Statistic: Standard Error of the Mean (s / √n)
                          │                                         *Where 's' uses denominator (n - 1) [unbiased estimator of σ]*
                          │
                          └───> If n < 30 (Small Sample)
                                  └───> STUCK! Data is not normal, and sample is too small for CLT.
                                        Must use Non-Parametric tests (e.g., Wilcoxon) or bootstrapping.
```



