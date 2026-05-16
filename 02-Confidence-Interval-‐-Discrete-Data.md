## Calculating Confidence Intervals

Confidence intervals can be calculated for various statistics beyond simple sample means. When dealing with discrete data, relying on the Central Limit Theorem (CLT) for normal approximations can lead to poor interval coverage if the sample size $n$ is small ($n < 30$) or parameters are near extreme boundaries ($0$ or $1$). 

To resolve this, **exact confidence intervals** are computed using the underlying discrete probability distributions directly, eliminating reliance on large-sample approximations of CLT.

* **Proportion:** Evaluated via the exact Binomial distribution.
* **Poisson Counts:** Evaluated via the exact Poisson distribution.


## Binomial Proportion (Exact Binomial)

Many formulas exist to generate confidence intervals for proportions. To ensure strict probability coverage even with small sample sizes, the `lolcat` package utilizes calculations based on the **exact binomial distribution** (historically known as the *Clopper-Pearson* interval).

### Mathematical Formulation
The exact binomial confidence interval for a proportion uses quantile values from the **Beta distribution** ($\beta$). This serves as an analytical shortcut instead of iteratively solving binomial combinatorial sums.

Let:
* $n$ = total number of trials
* $p$ = sample proportion
* $np$ = observed number of successes ($x$)
* $\alpha$ = significance level (where Confidence Level = $1 - \alpha$)

The upper and lower confidence limits are bounded as follows:

$$
\begin{alignat*}{4}
&&\pi_{Lower} &= \beta\left(\frac{\alpha}{2}; np, n - np + 1\right) && \\
&&\pi_{Upper} &= \beta\left(1 - \frac{\alpha}{2}; np + 1, n - np\right) && \\
\end{alignat*}
$$

> [!NOTE]
> The Beta distribution parameters alter slightly between the lower and upper bounds to adjust the degrees of freedom required to precisely contain the discrete tail probabilities.

### RStudio Implementation
To compute these intervals using the `lolcat` package (installable via `remotes::install_github("burrm/lolcat")`), use the following functions:

```R
# Full hypothesis testing framework along with the exact interval
proportion.test.onesample.exact(x, n, p = 0.5, alternative = "two.sided", conf.level = 0.95)

# Streamlined calculation strictly focused on bounding limits
proportion.test.onesample.exact.simple(x, n, conf.level = 0.95)
```