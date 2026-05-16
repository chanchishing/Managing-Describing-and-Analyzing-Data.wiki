## Calculating Confidence Intervals

Confidence intervals can be calculated for various statistics beyond simple sample means. When dealing with discrete data, relying on the Central Limit Theorem (CLT) for normal approximations can lead to poor interval coverage if the sample size $n$ is small ($n < 30$) or parameters are near extreme boundaries ($0$ or $1$). 

To resolve this, **exact confidence intervals** are computed using the underlying discrete probability distributions directly, eliminating reliance on large-sample approximations of CLT.

* **Proportion:** Evaluated via the exact Binomial distribution.
* **Poisson Counts:** Evaluated via the exact Poisson distribution.


## Proportion (Exact Binomial)

Many formulas exist to generate confidence intervals for proportions. To ensure strict probability coverage even with small sample sizes, the `lolcat` package utilizes calculations based on the **exact binomial distribution** (historically known as the *Clopper-Pearson* interval).

### Mathematical Formulation
The exact binomial confidence interval for a proportion uses values from the **Inverse Cumulative Distribution Function (Inverse CDF / Quantile Function)** of the continuous **Beta distribution** ($\beta$). This serves as an analytical shortcut instead of iteratively solving binomial combinatorial sums. Because a proportion is bounded on two sides (strictly between 0 and 1), the Beta distribution requires two shape parameters to dynamically balance the observed successes ($np$) against failures ($n - np$).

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
> $\beta(\cdot)$ is the inverse of the Beta distribution CDF, which maps directly to the `qbeta(p, shape1, shape2)` quantile function in R. The shape parameters alter slightly between the lower and upper bounds to adjust the degrees of freedom required to precisely contain the discrete tail probabilities.

### RStudio Implementation
To compute these intervals using the `lolcat` package (installable via `remotes::install_github("burrm/lolcat")`), use the following functions:

```R
# Full hypothesis testing framework along with the exact interval
proportion.test.onesample.exact(x, n, p = 0.5, alternative = "two.sided", conf.level = 0.95)

# Streamlined calculation strictly focused on bounding limits
proportion.test.onesample.exact.simple(x, n, conf.level = 0.95)
```

**Parameter Breakdown:**
* `x`: Total number of observed successes ($np$).
* `n`: Total number of trials.
* `p`: The hypothesized null proportion $p_0$ (defaults to `0.5`).
* `alternative`: Defines the test direction (`"two.sided"`, `"less"`, or `"greater"`).
* `conf.level`: Confidence coefficient ($1 - \alpha$), typically `0.95`.

---

## Poisson Counts

Parallel to the binomial distribution, a multitude of approximations exist for rates, but `lolcat` leverages the exact mathematical formulation derived directly from the **exact Poisson distribution**.

### Mathematical Formulation
The exact Poisson confidence interval for a Poisson Count uses values from the **Inverse Cumulative Distribution Function (Inverse CDF / Quantile Function)** of the continuous **Gamma distribution** ($G$). 

Unlike the Beta distribution, the function $G(\cdot)$ requires only **one continuous parameter** inside the parentheses here because the standard rate parameter is locked at $1$ to match the discrete unit scale of the Poisson count. Since Poisson processes track occurrences over an open-ended window ($\ge 0$ with no upper bound or "failures"), the shape of the curve depends entirely on a single data metric: the raw event count ($x$). The baseline exposure variable $n$ is handled entirely outside of the Gamma quantile function as a division modifier to scale the raw count boundaries into a rate ($\lambda$).

Let:
* $n$ = total exposure time, area, or sample size multiplier
* $\lambda$ = estimated rate per unit of exposure
* $x$ = total observed event counts, defined by:

$$x = \lambda \cdot n$$

The exact rate interval limits are calculated via:

$$
\begin{alignat*}{4}
&&\lambda_{Lower} &= \frac{G\left(\frac{\alpha}{2}, x\right)}{n} && \\
&&\lambda_{Upper} &= \frac{G\left(1 - \frac{\alpha}{2}, x + 1\right)}{n} && \\
\end{alignat*}
$$

> [!NOTE]
> $G(\cdot)$ is the inverse of the Gamma Distribution CDF which maps directly to the `qgamma(p, shape, rate = 1)` quantile function of R, where `shape = x` (or `x + 1`) is the single parameter provided by your data.

### RStudio Implementation
In RStudio, exact intervals for Poisson variables within the `lolcat` ecosystem are executed using:


BBBB

## Poisson Counts

Parallel to the binomial distribution, a multitude of approximations exist for rates, but `lolcat` leverages the exact mathematical formulation derived directly from the **exact Poisson distribution**.

### Mathematical Formulation
The exact Poisson confidence interval for a Poisson Count uses the quantile values from the continuous **Gamma distribution** ($G$). The Gamma distribution acts as the continuous conjugate space for Poisson processes.

Let:
* $n$ = total exposure time, area, or sample size multiplier
* $\lambda$ = estimated rate per unit of exposure
* $x$ = total observed event counts, defined by:

$$x = \lambda \cdot n$$

The exact rate interval limits are calculated via:

$$
\begin{alignat*}{4}
&&\lambda_{Lower} &= \frac{G\left(\frac{\alpha}{2}, x\right)}{n} && \\
&&\lambda_{Upper} &= \frac{G\left(1 - \frac{\alpha}{2}, x + 1\right)}{n} && \\
\end{alignat*}
$$

### RStudio Implementation
In RStudio, exact intervals for Poisson variables within the `lolcat` ecosystem are executed using:

```R
poisson.test.onesample.simple(x, n = 1, conf.level = 0.95)
```

**Parameter Breakdown:**
* `x`: Observed total number of discrete events.
* `n`: Total baseline exposure window (time, spatial area, or sample indexing multiplier). Point estimate $\hat{\lambda} = \frac{x}{n}$. Defaults to `1`.
* `conf.level`: Confidence coefficient ($1 - \alpha$), typically `0.95`.