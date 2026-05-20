```mermaid
graph TD
    A([Start: Compare Two Sample Means]) --> B{Are the samples independent or dependent?}
    
    %% Independent Branch
    B -->|Independent Samples| C{Are the population variances known?}
    C -->|No: Unknown Sigmas| D{Are population variances presumed equal?}
    D -->|Presumed Equal| E[Two-Sample Equal Variance t-Test]
    D -->|Presumed Unequal| F[Two-Sample Unequal Variance t-Test / Welch's t-Test]
    
    E --> E1[R Call: t.test.twosample.independent]
    F --> F1[R Call: t.test.twosample.independent.simple]

    %% Dependent Branch
    B -->|Dependent / Paired Samples| G{What is the experimental design?}
    G -->|Repeated Measures<br>Same subjects over time/conditions| H[Run Correlation Pre-Test<br>cor.pearson.r.onesample]
    G -->|Matched Pairs<br>Different subjects matched by design| I[MANDATORY Correlation Pre-Test<br>cor.pearson.r.onesample]
    
    H & I --> J{Is correlation significant?<br>p < alpha}
    
    J -->|No: p >= alpha| K[Stop! Matching failed.<br>Treat samples as Independent]
    K --> D
    
    J -->|Yes: p < alpha| L{What data structure is available?}
    
    %% Dependent R Function Mapping
    L -->|Raw Columns or Means + Correlation r| M[R Call: t.test.twosample.dependent]
    L -->|Only Summary of Difference Column| N{Identify Specific Design}
    
    N -->|Repeated Measures| O[R Call: t.test.twosample.dependent.simple.dbar]
    N -->|Matched Pairs| P[R Call: t.test.twosample.dependent.simple.meandiff]

    %% Style Formatting
    classDef default fill:#1f1f1f,stroke:#666,stroke-width:2px,color:#fff;
    classDef highlight fill:#d4af37,stroke:#aa8410,stroke-width:2px,color:#000;
    classDef process fill:#2b4c7e,stroke:#1a365d,stroke-width:2px,color:#fff;
    class A highlight;
    class E1,F1,M,O,P process;
```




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


# Module: Two-Sample Hypothesis Testing (Independent & Dependent)

This documentation provides comprehensive reference architectures, mathematical formulas, and exact custom package execution patterns for comparative two-sample tests of means.

## 1. Core Framework and Case References

### Case A: Independent Samples - Presumed Equal Variances
* **Experimental Design**: Subjects are assigned to two distinct groups completely independent of one another. The background variance of both groups is assumed identical ($\sigma_1^2 = \sigma_2^2$).
* **Test Statistic & Degrees of Freedom**:
$$t = \frac{(\bar{X}_1 - \bar{X}_2) - (\mu_1 - \mu_2)}{\sqrt{s_p^2 \left(\frac{1}{n_1} + \frac{1}{n_2}\right)}} \quad \text{where } df = n_1 + n_2 - 2$$
* **Pooled Variance Derivation**:
$$
\begin{alignat*}{4}
&& s_p^2 &= \frac{(n_1 - 1)s_1^2 + (n_2 - 1)s_2^2}{n_1 + n_2 - 2} && \\
\end{alignat*}
$$

---

### Case B: Independent Samples - Presumed Unequal Variances
* **Experimental Design**: Distinct groups where the assumption of variance homogeneity is violated ($\sigma_1^2 \neq \sigma_2^2$). Employs Welch’s $t$-test.
* **Test Statistic & Satterthwaite Degrees of Freedom**:
$$t = \frac{(\bar{X}_1 - \bar{X}_2) - (\mu_1 - \mu_2)}{\sqrt{\frac{s_1^2}{n_1} + \frac{s_2^2}{n_2}}}$$
$$
\begin{alignat*}{4}
&& df^* &= \frac{\left(\frac{s_1^2}{n_1} + \frac{s_2^2}{n_2}\right)^2}{\frac{\left(\frac{s_1^2}{n_1}\right)^2}{n_1 - 1} + \frac{\left(\frac{s_2^2}{n_2}\right)^2}{n_2 - 1}} && \\
\end{alignat*}
$$

---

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

---

### Case C: Dependent Samples - Full Component Form
* **Experimental Design**: Used when raw paired values are provided or when group metrics are accompanied by a known Pearson correlation value ($r$). This structural formulation explicitly discounts standard error based on paired covariance.
* **Test Statistic & Degrees of Freedom**:
$$t = \frac{(\bar{X}_1 - \bar{X}_2) - (\mu_1 - \mu_2)}{\sqrt{\frac{s_1^2}{n} + \frac{s_2^2}{n} - 2r\left(\frac{s_1}{\sqrt{n}}\right)\left(\frac{s_2}{\sqrt{n}}\right)}} \quad \text{where } df = n - 1$$

> 📌 **Tutor Correction Insight (Slide Typo)**: Note that lecture slide `image_d89a69.jpg` contained a typographical error stating the final term as $- 2r \frac{s_1}{\sqrt{n}} \frac{s_1}{\sqrt{n}}$. The second standard deviation parameter must evaluate to $s_2$ to account properly for structural cross-covariance!

---

### Case D: Dependent Samples - Repeated Measures Summary Shortcut
* **Experimental Design**: The same physical subjects are tracked sequentially (e.g., Before vs. After). The input dataset is summarized solely by the tracking difference metric $\bar{D}$ and its standard deviation $s_d$.
* **Test Statistic & Degrees of Freedom**:
$$t = \frac{\bar{D} - \mu_D}{\frac{s_d}{\sqrt{n}}} \quad \text{where } df = n - 1$$

---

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