

# Module: Two-Sample Hypothesis Testing (Independent & Dependent)

This documentation provides comprehensive reference architectures, mathematical formulas, and exact custom package execution patterns for comparative two-sample tests of means.

```
START: Two-Sample Hypothesis Test for Means
  │
  ├───[1] INDEPENDENT SAMPLES (Distinct groups, random assignment)
  │    │
  │    └───> Check Population Variances (σ₁², σ₂²)
  │          │   (Note: Always assumed unknown in your core slides)
  │          │
  │          ├───> CASE A: Presumed EQUAL (σ₁² = σ₂²)
  │          │     └───> Pooled-Variance t-Test (df = n₁ + n₂ - 2)
  │          │           └───> Go to REFERENCE CASE A
  │          │
  │          └───> CASE B: Presumed UNEQUAL (σ₁² ≠ σ₂²)
  │                └───> Welch's t-Test / Satterthwaite Approximation
  │                      └───> Go to REFERENCE CASE B
  │
  └───[2] DEPENDENT SAMPLES / PAIRED OBS (Observations linked in pairs)
       │
       ├───> DESIGN 1: Repeated Measures (Same individual tested twice over time/conditions)
       ├───> DESIGN 2: Matched Pairs (Different individuals paired explicitly by design parameters)
       │
       └───> STEP 1: RUN CORRELATION PRE-TEST (H₀: ρ = 0 vs. H₁: ρ ≠ 0)
             │        Using: cor.pearson.r.onesample()
             │
             ├───> FAIL: Correlation is NOT significant (p ≥ α)
             │     └───> Stop! Matching variable is irrelevant. Pairing failed.
             │           Bypass dependent methods entirely ──> Divert to [1] INDEPENDENT SAMPLES
             │
             └───> PASS: Correlation IS significant (p < α)
                   │     Dependency discount is mathematically valid!
                   │
                   └───> Check Available Dataset Structure
                         │
                         ├───> CASE C: Raw Columns Given OR Sample Metrics + Correlation Coefficient (r) Given
                         │     └───> Long-Form Variance-Covariance t-Test (df = n - 1)
                         │           └───> Go to REFERENCE CASE C
                         │
                         └───> Summary Statistics of Differences Only
                               │
                               ├───> CASE D: Design is Repeated Measures
                               │     └───> Simple D-Bar Single Column Variant
                               │           └───> Go to REFERENCE CASE D
                               │
                               └───> CASE E: Design is Matched Pairs
                                     └───> Mean Difference Single Column Variant
                                           └───> Go to REFERENCE CASE E
```



## [1] Independent Samples (Distinct groups, random assignment)

### Case A: Independent Samples - Presumed Equal Variances
* **Experimental Design**: Subjects are assigned to two distinct groups completely independent of one another. The background variance of both groups is assumed identical ($\sigma_1^2 = \sigma_2^2$).
* **Test Statistic & Degrees of Freedom**:

$$t = \frac{(\bar{X}_1 - \bar{X}_2) - (\mu_1 - \mu_2)}{\sqrt{s_p^2 \left(\frac{1}{n_1} + \frac{1}{n_2}\right)}} \quad \text{where } df = n_1 + n_2 - 2$$

```R
# lolcat test function to use 

t.test.twosample.independent(x1, x2, alternative = "two.sided", conf.level = 0.95)
```


* **Pooled Variance Derivation**:

$$
\begin{alignat*}{4}
&& s_p^2 &= \frac{(n_1 - 1)s_1^2 + (n_2 - 1)s_2^2}{n_1 + n_2 - 2} && \\
\end{alignat*}
$$


### Case B: Independent Samples - Presumed Unequal Variances
* **Experimental Design**: Distinct groups where the assumption of variance homogeneity is violated ($\sigma_1^2 \neq \sigma_2^2$). Employs Welch’s $t$-test.
* **Test Statistic & Satterthwaite Degrees of Freedom**:

$$t = \frac{(\bar{X}_1 - \bar{X}_2) - (\mu_1 - \mu_2)}{\sqrt{\frac{s_1^2}{n_1} + \frac{s_2^2}{n_2}}}$$

$$
\begin{alignat*}{4}
&& df^* &= \frac{\left(\frac{s_1^2}{n_1} + \frac{s_2^2}{n_2}\right)^2}{\frac{\left(\frac{s_1^2}{n_1}\right)^2}{n_1 - 1} + \frac{\left(\frac{s_2^2}{n_2}\right)^2}{n_2 - 1}} && \\
\end{alignat*}
$$

```
# lolcat test function to use 

t.test.twosample.independent.simple(
  sample.mean1, sample.sd1, sample.n1, 
  sample.mean2, sample.sd2, sample.n2, 
  alternative = "two.sided", conf.level = 0.95
)
```


## [2] Dependent Sample / Paired Observations Linked in Pairs

### Pre-Test Stage: Dependent Samples Association Validation
Before executing dependent sample calculations, it is mandatory to test if the paired samples show a statistically meaningful relationship. If the correlation is non-significant, you lose statistical power by dropping your degrees of freedom down to $n-1$ without shrinking your standard error.
* **Hypotheses**: 

$$H_0: \rho = 0 \quad \text{vs.} \quad H_1: \rho \neq 0$$

* **Mathematical Underpinning of the Pre-Test**:

$$
\begin{alignat*}{4}
&& t &= \frac{r}{\text{SE}_r} && \\
&&   &= \frac{r}{\sqrt{\frac{1 - r^2}{n - 2}}} && \text{Definition of Correlation Standard Error} \\
&&   &= \frac{r\sqrt{n-2}}{\sqrt{1-r^2}} && \text{Simplified with } df = n - 2 \\
\end{alignat*}
$$

> ⚠️ **CRITICAL INSTRUCTION**: If the $p$-value from the Pearson pre-test is $\ge \alpha$, **STOP**. Your pairing variable is invalid. Divert immediately to the **Independent Samples** track.

```R
# Pre-Test Stage: Dependent Samples Association Validation Workflow
# Step 1: Extract sample Pearson correlation coefficient
r_val <- cor(x1, x2, method = "pearson")

# Step 2: Test significance of the correlation parameter (Rho = 0) using lolcat test function
cor.pearson.r.onesample(r = r_val, n = length(x1), alternative = "two.sided")
```



### Case C: Dependent Samples - Full Component Form
* **Experimental Design**: Used when raw paired values are provided or when group metrics are accompanied by a known Pearson correlation value ($r$). This structural formulation explicitly discounts standard error based on paired covariance.
* **Test Statistic & Degrees of Freedom**:

$$t = \frac{(\bar{X}_1 - \bar{X}_2) - (\mu_1 - \mu_2)}{\sqrt{\frac{s_1^2}{n} + \frac{s_2^2}{n} - 2r\left(\frac{s_1}{\sqrt{n}}\right)\left(\frac{s_2}{\sqrt{n}}\right)}} \quad \text{where } df = n - 1$$


### Case D: Dependent Samples - Repeated Measures Summary Shortcut
* **Experimental Design**: The same physical subjects are tracked sequentially (e.g., Before vs. After). The input dataset is summarized solely by the tracking difference metric $\bar{D}$ and its standard deviation $s_d$.
* **Test Statistic & Degrees of Freedom**:

$$t = \frac{\bar{D} - \mu_D}{\frac{s_d}{\sqrt{n}}} \quad \text{where } df = n - 1$$


### Case E: Dependent Samples - Matched Pairs Summary Shortcut
* **Experimental Design**: Separate, distinct entities matched explicitly by design variables (e.g., identical twins, age-matched controls). The problem statement shortcut presents mean differences directly.
* **Test Statistic & Degrees of Freedom**:

$$t = \frac{\bar{D}_{\text{diff}} - \mu_{\text{diff}}}{\frac{s_d}{\sqrt{n}}} \quad \text{where } df = n - 1$$



## 2. Theoretical Anatomy Deep Dive

The long-form denominator used in Case C and the single-column difference calculation used in Cases D & E are algebraically identical.

The variance properties of two subtracted random variables are defined by:
$$\text{Var}(X_1 - X_2) = \text{Var}(X_1) + \text{Var}(X_2) - 2 \cdot \text{Cov}(X_1, X_2)$$

Since sample covariance is scaled directly by individual variations ($s_{12} = r \cdot s_1 \cdot s_2$), substituting this back into a standard error framework yields:

$$
\begin{alignat*}{4}
&& \text{SE}_{\text{paired}} &= \sqrt{\frac{s_1^2}{n} + \frac{s_2^2}{n} - \frac{2 \cdot \text{Cov}(X_1, X_2)}{n}} && \\
&&                           &= \sqrt{\frac{s_1^2}{n} + \frac{s_2^2}{n} - 2r\left(\frac{s_1}{\sqrt{n}}\right)\left(\frac{s_2}{\sqrt{n}}\right)} && \text{Substitute } \text{Cov}(X_1,X_2) = r s_1 s_2 \\
&&                           &= \frac{s_d}{\sqrt{n}} && \text{Collapsing paired rows into raw difference vectors } D \\
\end{alignat*}
$$

By tracking the same subject or matching pairs tightly, a positive correlation ($r > 0$) causes the standard error to shrink. This reduction yields a higher calculated $t$-value, giving you a substantial statistical power advantage over independent evaluation options!



```R
# ==============================================================================
# Case A: Independent Samples - Presumed Equal Variances
# ==============================================================================
t.test.twosample.independent(x1, x2, alternative = "two.sided", conf.level = 0.95)


# ==============================================================================
# Case B: Independent Samples - Presumed Unequal Variances
# ==============================================================================
t.test.twosample.independent.simple(
  sample.mean1, sample.sd1, sample.n1, 
  sample.mean2, sample.sd2, sample.n2, 
  alternative = "two.sided", conf.level = 0.95
)


# ==============================================================================
# Pre-Test Stage: Dependent Samples Association Validation Workflow
# ==============================================================================
# Step 1: Extract sample Pearson correlation coefficient
r_val <- cor(x1, x2, method = "pearson")

# Step 2: Test significance of the correlation parameter (Rho = 0)
cor.pearson.r.onesample(r = r_val, n = length(x1), alternative = "two.sided")


# ==============================================================================
# Case C: Dependent Samples - Full Component Form (Raw Columns or Given r)
# ==============================================================================
t.test.twosample.dependent(x1, x2, alternative = "two.sided", conf.level = 0.95)


# ==============================================================================
# Case D: Dependent Samples - Repeated Measures Summary Shortcut (D-bar)
# ==============================================================================
t.test.twosample.dependent.simple.dbar(dbar, sd, n, alternative = "two.sided", conf.level = 0.95)


# ==============================================================================
# Case E: Dependent Samples - Matched Pairs Summary Shortcut (Mean Difference)
# ==============================================================================
t.test.twosample.dependent.simple.meandiff(meandiff, sd, n, alternative = "two.sided", conf.level = 0.95)
```