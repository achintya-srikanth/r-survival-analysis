# Clinical Risk & Longitudinal Survival Inference Engine (R)

An enterprise-grade biostatistical analytics suite built in R to preprocess longitudinal patient records, identify and control feature multicollinearity, and map risk-adjusted clinical survival distributions.

## 🔬 Core Methodologies & Statistical Architecture

### 1. Data Ingestion & Collinearity Controls
* **Z-Score Normalization:** Continuous physiological variables undergo standard scale transformations to prevent variance weight imbalances during downstream statistical modeling.
* **Variance Inflation Factors (VIF):** Implements a multivariate linear scan (`car::vif()`) to systematically isolate and mitigate multicollinearity among overlapping metabolic lab markers prior to regression entry.

### 2. Semiparametric Survival Regression & Diagnostics
* **Cox Proportional Hazards Model:** Constructs a multivariate regression mapping ($n=299, \text{events}=96$) to isolate individual hazard ratios, identifying critical clinical metrics displaying strong statistical significance ($p < 0.001$).
* **Proportional Hazards Testing (`cox.zph`):** Executes structural time-dependence tests to confirm compliance with global proportionality principles.

### 3. Covariate-Adjusted Visual Stratification
* **Adjusted Survival Mapping:** Generates clean, non-parametric survival trajectories by isolating key predictive indicators (e.g., `serum_creatinine`) while dynamically holding other baseline covariates constant at the overall sample mean.

## 🚀 Repository Structure
```
├── analysis.Rmd       # Main analytical dashboard (Self-contained code, plots, and narrative)
└── analysis.html      # Knitted document
└── README.md          # Project overview and documentation
