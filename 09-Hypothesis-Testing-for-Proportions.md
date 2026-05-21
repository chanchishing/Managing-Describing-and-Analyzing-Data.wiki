## Hypothesis Testing for Proportions

When analyzing categorical outcome data, selecting the correct statistical test depends entirely on whether the samples being compared are **independent** or **dependent (paired)**.

### Overview of Tests
* **Fisher’s Exact Two-Sample Proportion Test:** Used for **Independent Groups** (evaluating distinct groups under different conditions).
* **McNemar’s Test for Change:** Used for **Dependent Groups** (evaluating the same set of items or matched pairs before and after a treatment/event).


## 1. Fisher’s Exact Test (Independent Groups)

### Core Concept
Fisher's Exact Test evaluates the association between two categorical variables when the data are derived from two completely distinct, independent processes. It is called an "exact" test because it calculates the exact hypergeometric probability of the observed data layout rather than relying on a large-sample approximation.

### Classical Design Example
* **Research Question:** Is there a difference in the proportion of bottles that are not properly filled when using an "old" versus a "new" filler valve design?
* **Group 1:** Distinct set of bottles filled using the old design.
* **Group 2:** A completely separate, distinct set of bottles filled using the new design.

### Core Assumptions
1. **Independence:** The two processes from which the sample data are drawn are inherently independent in nature.
2. **Distributional Model:** Both processes are based upon the Bernoulli process (binary outcomes: Pass or Fail).
3. **Random Sampling:** The samples are randomly selected from the underlying processes being investigated.

### Mathematical Formulation
The test evaluates whether the true underlying group proportions ($\pi_1$ and $\pi_2$) are equal.

#### Hypotheses

$$H_0: \pi_1 = \pi_2$$

$$H_1: \pi_1 \neq \pi_2$$

#### Structural Contingency Table ($2 \times 2$)
In an independent design, rows represent the separate treatment groups, and columns represent the outcomes. The total sample size $N$ is the sum of both independent groups.

| | Outcome: Pass | Outcome: Fail | Row Total |
| :--- | :---: | :---: | :---: |
| **Group 1** | $a$ | $c$ | $a + c$ |
| **Group 2** | $b$ | $d$ | $b + d$ |
| **Column Total** | $a + b$ | $c + d$ | $a + b + c + d = N$ |

#### Probability Formula ($p$-value)
The exact $p$-value of obtaining the observed configuration under the null hypothesis is given by the hypergeometric distribution formula:

$$p = \frac{(a + b)! (c + d)! (a + c)! (b + d)!}{a! b! c! d! N!}$$

> 💡 **Tutor Insight — Matrix Swapping in Fisher’s Test:** > Because the hypergeometric formula evaluates the combination of all row and column factorials symmetrically in the numerator, **transposing or swapping rows/columns does not alter the math**. If you swap Group 1 and Group 2, or Pass and Fail, the calculated $p$-value remains exactly the same.


```R
# Example: Comparing Old vs New Valve Design (Bottle Filling Experiment)
# Independent designs track unique elements per group.
# Assuming lolcat package is loaded

# 1. Parameter breakdown: 
# Group 1 (Old Valve): Pass = 90, Fail = 10 -> Total n1 = 100
# Group 2 (New Valve): Pass = 95, Fail =  5 -> Total n2 = 100

# 2. Execute Fisher's Exact Test using the specialized lolcat function
cat("--- Fisher's Exact Test Results (lolcat) ---\n")
fisher.lolcat <- proportion.test.twosample.exact.simple(
  x1 = 90,  # Number of successes (Passes) in Group 1
  n1 = 100, # Total sample size of Group 1
  x2 = 95,  # Number of successes (Passes) in Group 2
  n2 = 100  # Total sample size of Group 2
)
print(fisher.lolcat)
```


## 2. McNemar’s Test for Change (Dependent Groups)

### Core Concept
McNemar's test is a non-directional test designed explicitly to analyze **paired categorical data**. It evaluates whether a specific treatment, condition, or interval of time produces a significant aggregate change in proportions across the **same set of items**.

### Classical Design Example
* **Research Question:** Does a targeted equipment maintenance protocol significantly alter the proportion of functional operational items?
* **Condition 1 (Before):** Evaluate a set of items *before* maintenance.
* **Condition 2 (After):** Evaluate the *exact same set of items* *after* maintenance.

### Structural Contingency Table ($2 \times 2$)
Unlike independent tests, the rows represent the outcome at **Time 1 (Before)** and columns represent the outcome at **Time 2 (After)**. The total sample size $n$ is equal to the total number of items or pairs tracked.

| | After Condition: Pass | After Condition: Fail |
| :--- | :---: | :---: |
| **Before Condition: Pass** | $a$ *(Concordant)* | $\mathbf{b}$ *(__Discordant — Swapped__)* |
| **Before Condition: Fail** | $\mathbf{c}$ *(__Discordant — Swapped__)* | $d$ *(Concordant)* |

#### Definitions of Cells
* **Concordant Cells ($a, d$):** Represent items that showed **no change** over time (Passed both times or Failed both times). These provide baseline stability data but contain no information regarding the *direction* of change.
* **Discordant Cells ($b, c$):** Represent items that **changed state**. 
  * Cell $b$ tracks items that degraded (Pass $\rightarrow$ Fail).
  * Cell $c$ tracks items that improved (Fail $\rightarrow$ Pass).

### Mathematical Intuition
Because concordant cells reflect stability, McNemar's test **ignores cells $a$ and $d$** entirely. The null hypothesis states that among the items that do change, transitioning from Pass $\rightarrow$ Fail is just as likely as transitioning from Fail $\rightarrow$ Pass.

#### Hypotheses

$$H_0: \text{Pass}_1\text{Fail}_2 = \text{Fail}_1\text{Pass}_2$$

Where the degrees of freedom ($df$) equal $1$, and the sample size restriction is tracked via:

$$(a+b) + (c+d) = (a+c) + (b+d) = n = \text{number of pairs}$$

#### Test Statistic (Large-Sample Chi-Square Approximation)
To correct for using a continuous Chi-squared distribution to model discrete counting data, the formula incorporates **Yates' Continuity Correction** (subtracting 1 inside the absolute value):

$$\chi^2 = \frac{\\{|b - c| - 1\\}^2}{b + c}$$

### ⚠️ Critical Trap: The Column-Major R Matrix Setup
When configuring matrices in R manually, R populates cells **by column** (column-major order). To match the structural requirements of McNemar's table where rows are "Before" and columns are "After", data must be arranged down columns:

$$\text{Vector Index Layout:} \quad \text{Position 1} = a, \quad \text{Position 2} = c, \quad \text{Position 3} = b, \quad \text{Position 4} = d$$

This dictates that the data vector must always be passed to the matrix constructor in the explicit sequence: `c(a, c, b, d)`. Shuffling rows or columns independently will flip concordant and discordant variables, rendering the test results invalid.

> 🎓 **Exam Tip — Exact vs. Approximate Methods:** > Always look at your sample size constraints. The Chi-square test statistic is an **approximation method** best suited for larger sample sizes. If the number of discordant changes ($b + c$) is small, lean on the **exact binomial framework** (`proportion.test.mcnemar.simple`), which calculates an exact probability distribution rather than a continuous curve approximation.

```R
# ------------------------------------------------------------------------------
# Method A: Exact Binomial Framework (lolcat Package)
# ------------------------------------------------------------------------------
# Highly recommended for small numbers of discordant shifts (b + c).
# This takes the direct discordant cell counts as explicit parameters.

cat("\n--- McNemar's Exact Binomial Test (lolcat) ---\n")
mcnemar.exact <- proportion.test.mcnemar.simple(
  b = 4,   # Pass -> Fail (Degraded)
  c = 56   # Fail -> Pass (Improved)
)
print(mcnemar.exact)

# ------------------------------------------------------------------------------
# Method B: Large-Sample Chi-Square Approximation (Base R)
# ------------------------------------------------------------------------------
# Included for validation against large-sample theory matching slide 29.
# CRITICAL TRAP: Pack vector using Column-Major Order -> c(a, c, b, d)
mcnemar.vector <- c(56, 56, 4, 4) 

maintenance.matrix <- matrix(
  mcnemar.vector,
  nrow = 2,
  byrow = FALSE
)

# Attach spatial context mapping
rownames(maintenance.matrix) <- c("Before: Pass", "Before: Fail")
colnames(maintenance.matrix) <- c("After: Pass", "After: Fail")

cat("\n--- McNemar's Chi-Square Approximation (With Yates' Correction) ---\n")
mcnemar.approx <- mcnemar.test(maintenance.matrix, correct = TRUE)
print(mcnemar.approx)
```