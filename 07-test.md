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