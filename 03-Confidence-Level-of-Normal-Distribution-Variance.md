## Calculating Confidence Intervals for Dispersion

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

> [!NOTE]
> In base R, the mathematical functions $\chi^2_{\alpha/2}$ and $\chi^2_{1-\alpha/2}$ map directly to the `qchisq(p, df)` quantile function, which represents the Inverse Cumulative Distribution Function (Inverse CDF) for the Chi-Squared distribution.