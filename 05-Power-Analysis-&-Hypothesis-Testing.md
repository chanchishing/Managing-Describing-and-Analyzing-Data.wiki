# Statistical Experimental Design: Power Analysis & Hypothesis Testing

## 1. Problem Scenario and Foundational Assumptions

An engineering study is planned to evaluate the performance of a manufacturing modification intended to minimize a component's output response time (measured in milliseconds). This analysis represents an **Experimental Design Planning Stage** conducted entirely on paper prior to running the experiment or collecting sample data.

### Core Objectives
* **Baseline Identification:** Historical performance data establishes that the current manufacturing process operates at a mean response time of $\mu_0 = 20\text{ ms}$ with a known population standard deviation of $\sigma = 3.5\text{ ms}$.
* **Practical Signficance Criterion:** A modification is only deemed economically viable or cost-effective if it achieves an **effect size ($\Delta$)** reducing the mean response time by at least $4\text{ ms}$. 
* **Target Operational Parameter:** Based on the effect size requirement, the target mean under a successful modification is:
  $$\mu_{\text{effect}} = \mu_0 - \Delta = 20 - 4 = 16\text{ ms}$$

### Core Modeling Assumptions
* **Normality:** The population data from this engineering process is assumed to follow a normal distribution. 
* **Applicability of Central Limit Theorem (CLT):** The Reference Sampling Distributions (RSDs) employed will be approximately normal. Because the underlying population is inherently normal due to mechanical consistency, this assumption holds true even for small sample sizes ($n = 9$).
* **Variance Invariance:** The planning model assumes the underlying population standard deviation remains stable ($\sigma = 3.5\text{ ms}$) after the manufacturing process change, focusing exclusively on shifting the location parameter ($\mu$).

---

## 2. Mathematical Formulation of the Framework

The analysis structures a single, one-tailed composite hypothesis test to evaluate the new process against the baseline, using a predetermined Significance Level ($\alpha$) of $0.05$.

### Formal Hypotheses
* **Null Hypothesis ($H_0$):** $\mu \ge 20\text{ ms}$ (The modification fails to fundamentally reduce response time).
* **Alternative Hypothesis ($H_1$):** $\mu < 20\text{ ms}$ (The modification successfully reduces response time).

### Parameter Mapping for Power Evaluation
To construct the power curve and compute Type II error metrics, specific boundary points are isolated within both statistical universes:
* **Boundary Condition of $H_0$:** Evaluated at $\mu = 20\text{ ms}$ to set the critical threshold line based on the maximum allowable Type I error ($\alpha = 0.05$).
* **Target Condition of $H_1$:** Evaluated at the point alternative $\mu = 16\text{ ms}$ to calculate the exact probability of detection.

---

## 3. Step-by-Step Mathematical Derivations

The experimental parameters specify a planned sample size of $n = 9$. The following multi-line calculations establish the critical boundary in raw units and evaluate the test's operational sensitivity.

### Step 3.1: Derivation of the Critical Sample Mean Boundary ($\bar{X}_{\text{crit}}$)
The critical value represents the absolute "tripwire" threshold in milliseconds below which the null hypothesis is officially rejected. A standard normal critical value ($\alpha = 0.05$, one-tailed lower) corresponds to $z_{\alpha} = -1.645$.

$$
\begin{alignat*}{4}
&& \text{Standard Error (SE)} &= \frac{\sigma}{\sqrt{n}} && \\
&& &= \frac{3.5}{\sqrt{9}} = \frac{3.5}{3} && \\
&& &\approx 1.1667\text{ ms} && \\
&& z_{\text{crit}} &= \frac{\bar{X}_{\text{crit}} - \mu_0}{\text{SE}} && \text{Standardized Score Formula} \\
&& -1.645 &= \frac{\bar{X}_{\text{crit}} - 20}{1.1667} && \text{Substitute known parameters} \\
&& \bar{X}_{\text{crit}} - 20 &= -1.645 \cdot 1.1667 && \text{Isolate the numerator terms} \\
&& \bar{X}_{\text{crit}} &= 20 - 1.9192 && \\
&& \bar{X}_{\text{crit}} &\approx 18.081\text{ ms} && 
\end{alignat*}
$$

> **Operational Rule:** If the empirical sample mean $\bar{X}$ calculated from the 9 components is $\le 18.081\text{ ms}$, the null hypothesis is rejected at a $5\%$ significance level.

### Step 3.2: Derivation of Type II Error ($\beta$) and Statistical Power ($1-\beta$)
Type II error ($\beta$) is the probability of failing to reject $H_0$ given that the true process mean has shifted to the target alternative value ($\mu_1 = 16\text{ ms}$). This occurs if the sample mean randomly lands *above* the established $18.081\text{ ms}$ threshold.

$$
\begin{alignat*}{4}
&& z_{H_1} &= \frac{\bar{X}_{\text{crit}} - \mu_1}{\text{SE}} && \text{Evaluate threshold relative to the alternative center} \\
&& &= \frac{18.081 - 16}{1.1667} && \text{Substitute target alternative mean } \mu_1 = 16 \\
&& &= \frac{2.081}{1.1667} && \\
&& &\approx 1.7837 \approx 1.78 && \text{Standardized value relative to the } H_1 \text{ curve} \\
&& \beta &= P(Z > 1.78) && \text{Probability of landing in the upper tail of the } H_1 \text{ distribution} \\
&& \beta &\approx 0.0372 \text{ (or } 3.72\% \text{)} && \text{Obtained via standard normal distribution table look-up} \\
&& \text{Power} &= 1 - \beta && \text{Definition of Statistical Power} \\
&& &= 1 - 0.0372 && \\
&& &= 0.9628 \text{ (or } 96.28\% \text{)} &&
\end{alignat*}
$$

---

## 4. Analytical Interpretation & Variable Interaction

### Core Metrics Summary Table

| Parameter | Notation | Assigned Value | Domain Definition |
| :--- | :--- | :--- | :--- |
| **Null Population Mean** | $\mu_0$ | $20\text{ ms}$ | Center of the historical reference process. |
| **Alternative Population Mean** | $\mu_1$ | $16\text{ ms}$ | Center of the hypothetical optimized process ($\mu_0 - \Delta$). |
| **Population Standard Deviation** | $\sigma$ | $3.5\text{ ms}$ | Measure of underlying process variation (assumed invariant). |
| **Sample Size** | $n$ | $9$ | Planned number of physical units extracted per experiment. |
| **Significance Level** | $\alpha$ | $0.05 \ (5\\%)$ | Type I Error Rate: Fixed probability of falsely rejecting a true $H_0$. |
| **Critical Metric Threshold** | $\bar{X}_{\text{crit}}$ | $18.081\text{ ms}$ | The mathematical tripwire in raw operational units. |
| **Type II Error Rate** | $\beta$ | $0.0372 \ (3.72\\%)$ | Probability of failing to detect a true $4\text{ ms}$ process shift. |
| **Statistical Power** | $1 - \beta$ | $0.9628 \ (96.28\\%)$ | Sensitivity: Probability of successfully detecting a true $4\text{ ms}$ shift. |

### Deep Dive: Advanced Variable Modification Scenario
If empirical testing reveals that a process modification drops the standard deviation from $\sigma_0 = 3.5\text{ ms}$ to a tighter $\sigma_1 = 2.0\text{ ms}$, the experimental parameters alter dynamically:
* The critical rejection threshold remains anchored at $\bar{X}_{\text{crit}} = 18.081\text{ ms}$ (since $\bar{X}_{\text{crit}}$ is determined entirely by the baseline $H_0$ parameters).
* The narrower dispersion of the $H_1$ curve reduces its overlap with the null region. The standard error drops to $2.0 / \sqrt{9} = 0.667\text{ ms}$, shifting the critical score to $z = (18.081 - 16) / 0.667 \approx 3.12$. 
* Consequently, $\beta$ plummets to $0.09\%$, and the **Statistical Power increases to $99.91\%$**, optimizing experimental detection capability.

---

## 5. Tutor Insight: Business & Executive Translation

### The Translation Gap
In professional environments, presenting raw statistical terms like critical boundaries ($\bar{X}_{\text{crit}} = 18.081\text{ ms}$) or power values ($96.28\%$) to non-technical stakeholders often leads to misinterpretation. Management may misinterpret the $18.081\text{ ms}$ threshold as a sign of underperformance if the ultimate goal is $16\text{ ms}$. 

To bridge this gap, technical metrics must be mapped directly to risk reduction, financial validation, and test reliability concepts.

### Executive KPI Cross-Reference Mapping
* **Critical Value ($18.081\text{ ms}$) $\rightarrow$ *The Environmental Noise Buffer*:** Explain this value as an analytical safety cushion. Due to standard day-to-day random variations, a genuinely successful $16\text{ ms}$ process can occasionally output a sample average of $17.5\text{ ms}$. Setting the alarm trigger at $18.081\text{ ms}$ ensures that a highly successful modification is not accidentally thrown away due to normal sample fluctuations.
* **Statistical Power ($96.28\%$) $\rightarrow$ *Test Plan Reliability/Success Rate*:** Frame this metric as an operational guarantee. It states that if the engineering team successfully achieves their target $4\text{ ms}$ optimization, this test plan provides a $96.28\%$ statistical certainty of proving that success on the very first trial run.
* **Sample Size ($n = 9$) $\rightarrow$ *Resource Allocation Efficiency*:** Frame this as a cost-minimization proof. The power analysis mathematically demonstrates that testing only 9 components provides high reliability, saving the organization from the unnecessary expense and downtime of running over-sized, bloated sample tests.




### 6. Experimental Design & Power Analysis Formula Matrix

In the lolcat package (version 2.0.1), the below functions are part of the Experimental Design Pipeline. Their job is to calculate either the Statistical Power ($1-\beta$) or the Required Sample Size ($n$) before you collect data, ensuring your experiment doesn't fail due to a bad setup.


| Target Parameter | What you want to find | `lolcat` Function Name | Underlying Mathematical Formula / Bound |
| :--- | :--- | :--- | :--- |
| **Mean**<br>*(Variance Unknown)* | **Power ($1-\beta$)** | `power.mean.t.onesample()` | Uses a **Non-central $t$-distribution** with non-centrality parameter:<br>$$\delta = \frac{\mu_1 - \mu_0}{\sigma / \sqrt{n}}$$ |
| **Mean**<br>*(Variance Unknown)* | **Sample Size ($n$)** | `sample.size.mean.t.onesample()` | Uses iterative loops to solve for $n$ on the slide bound:<br>$$n \ge (t_{\alpha/2, (n-1)df} + t_{\beta, (n-1)df})^2 \frac{\sigma^2}{\Delta^2}$$ |
| **Mean**<br>*(Variance Known)* | **Power ($1-\beta$)** | `power.mean.z.onesample()` | Uses the standard **Normal ($Z$) cumulative distribution**:<br>$$1 - \beta = \Phi\left(-z_{1-\alpha/2} + \frac{\|\mu_1 - \mu_0\|}{\sigma / \sqrt{n}}\right)$$ |
| **Mean**<br>*(Variance Known)* | **Sample Size ($n$)** | `sample.size.mean.z.onesample()` | Closed-form exact algebraic solution using $z$-scores:<br>$$n = \left(\frac{z_{\alpha/2} + z_{\beta}}{\Delta / \sigma}\right)^2$$ |
| **Variance / Dispersion** | **Power ($1-\beta$)** | `power.variance.onesample()` | Uses the **Chi-Square ($\chi^2$) distribution** test statistic:<br>$$\chi^2 = \frac{s^2(n-1)}{\sigma_0^2}$$ |
| **Variance / Dispersion** | **Sample Size ($n$)** | `sample.size.variance.onesample()` | Iteratively solves for $n$ using the target variance ratio tail areas:<br>$$\frac{\chi^2_{1-\beta, n-1}}{\chi^2_{\alpha, n-1}} = \frac{\sigma_1^2}{\sigma_0^2}$$ |