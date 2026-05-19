# Cheat Sheet: Statistical Error Types and Conditional Probabilities

## 1. The Decision Matrix

When running a hypothesis test, there are four possible outcomes based on reality versus your decision:

| Reality | Decision: Do Not Reject $H_0$ ("Accept") | Decision: Reject $H_0$ ("Alarm") |
| :--- | :--- | :--- |
| **$H_0$ is Actually True** (Status Quo) | **Correct Decision** (Confidence: $1 - \alpha$) | **Type I Error** (Significance Level: $\alpha$) |
| **$H_0$ is Actually False** (Real Change) | **Type II Error** (Beta Risk: $\beta$) | **Correct Decision** (Statistical Power: $1 - \beta$) |

---

## 2. Core Operational Definitions

### Type I Error & Significance ($\alpha$)
* **Definition:** The probability of rejecting the null hypothesis when it is actually true. 
* **Business Term:** **False Positive** (Crying wolf; declaring an effect exists when it doesn't).
* **Conditional Probability Formula:**
  $$\alpha = P(\text{Reject } H_0 \mid H_0 \text{ is True})$$

### Confidence Level ($1 - \alpha$)
* **Definition:** The probability of making the right call by *not* rejecting the null hypothesis when no true change has occurred.
* **Business Term:** **True Negative** (Correctly identifying that everything is running normally).
* **Conditional Probability Formula:**
  $$\text{Confidence} = P(\text{Do Not Reject } H_0 \mid H_0 \text{ is True}) = 1 - \alpha$$

### Type II Error & Beta Risk ($\beta$)
* **Definition:** The probability of failing to reject the null hypothesis when it is actually false.
* **Business Term:** **False Negative** (Missing a target; failing to detect a real modification or breakthrough).
* **Conditional Probability Formula:**
  $$\beta = P(\text{Do Not Reject } H_0 \mid H_0 \text{ is False})$$

### Statistical Power ($1 - \beta$)
* **Definition:** The probability of making the right call by successfully rejecting the null hypothesis when a true effect exists.
* **Business Term:** **True Positive / Sensitivity** (The detection strength or reliability of your test configuration).
* **Conditional Probability Formula:**
  $$\text{Power} = P(\text{Reject } H_0 \mid H_0 \text{ is False}) = 1 - \beta$$