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