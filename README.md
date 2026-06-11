# Hi, I'm Meschac 👋

**M.Sc. Bioengineering Candidate · Cyprus International University (graduating Jan 2027)**  
Building data science skills to solve real bioengineering problems.

---

## About Me

I'm a bioengineering graduate student with hands-on lab experience and domain expertise in fermentation kinetics and bioprocess optimization. I'm actively building a **data science portfolio** to work as a **junior data analyst or data scientist** — specifically at the intersection of biological systems and data-driven decision-making.

**What makes me different:** I don't just run models. I understand *why* they matter in a bioengineering context. I know substrate inhibition kinetics, ODE-based process simulation, response surface methodology, and *Saccharomyces cerevisiae* fermentation. I can translate between lab constraints and analytical workflows.

**Currently:**
- ✅ Completed a structured 3-stage Python + ML learning roadmap (**9 published projects**)
- 🧬 **M.Sc. Thesis in progress** (experimental phase: July–Oct 2026): Kinetic modeling + Response Surface Methodology optimization of bioethanol production using *S. cerevisiae*
- 🎯 **Actively seeking:** Junior data analyst/scientist roles (remote, freelance via Upwork, full-time via LinkedIn)
- 📍 Based in Cyprus / Türkiye region | Native French speaker, fluent English

---

## Technical Stack

**Core Data Stack**
- ![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) **Pandas, NumPy, SciPy** — data wrangling, numerical computing, statistical testing
- ![Scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white) **Classification, Regression, Clustering, Model Selection** — cross-validation, hyperparameter tuning, regularization
- **Visualization:** Matplotlib, Seaborn
- **SQL:** PostgreSQL (CTEs, window functions, normalized schema design)
- **Version control:** Git & GitHub

**Bioengineering & Modeling**
- **ODE solving:** `scipy.integrate.solve_ivp` (RK45, Radau)
- **Kinetic models:** Andrews substrate inhibition, Monod kinetics, temperature/pH correction factors (Arrhenius, Gaussian)
- **Experimental design:** Response Surface Methodology (RSM), Central Composite Design via `pyDOE2`
- **Fermentation systems:** *Saccharomyces cerevisiae*, bioethanol production, batch & fed-batch processes
- **Tools:** Jupyter notebooks, `.py` scripts for reproducibility

**Statistics & Hypothesis Testing**
- Descriptive statistics, probability distributions
- Parametric & non-parametric tests (Kruskal-Wallis, Dunn's post-hoc with Bonferroni correction)
- Confidence intervals, effect sizes
- Feature engineering & outlier handling (IQR, domain-informed)

---

## Portfolio: 9 Published Projects

Organized by learning stage. Each project lives in its own GitHub repo at **github.com/Mesolongo** with full documentation, reproducible code, and insights.

---

### **Stage 1: Exploratory Data Analysis (EDA)** ✅

Master data exploration, visualization, and domain-informed feature analysis.

| Project | Dataset | Key Insight | Skills |
|---|---|---|---|
| **[Breast Cancer Wisconsin — EDA](https://github.com/Mesolongo/breast-cancer-eda)** | UCI Diagnostic Dataset (569 samples, 30 features) | Variance filtering; feature correlation patterns; baseline for downstream modeling | Pandas, Seaborn, distribution analysis |
| **[UCI Wine Quality — EDA](https://github.com/Mesolongo/uci-wine-quality-eda)** | Red & White wine (6,497 samples, 11 chemical features) | Quality class imbalance; IQR outlier handling; group-wise feature comparisons | Pandas, Matplotlib, Seaborn, IQR-based outlier detection |
| **[Gene Expression Cancer RNA-Seq](https://github.com/Mesolongo/gene-expression-cancer-rnaseq-eda)** | TCGA (5 cancer types: BRCA, KIRC, COAD, LUAD, PRAD; ~801 genes) | **KIRC shows significantly lower `gene_1` expression than all others** (Kruskal-Wallis H=87.4, p<0.001; Dunn's post-hoc with Bonferroni correction). Statistical rigor + biological interpretation. | SciPy, scikit-posthocs, hypothesis testing, CI visualization |

---

### **Stage 2: Statistics + SQL** ✅

Deepen statistical reasoning and learn database-backed analytics.

| Project | Description | Key Skills |
|---|---|---|
| **[TCGA RNA-Seq Statistical Analysis](https://github.com/Mesolongo/tcga-statistical-analysis)** | Kruskal-Wallis test on gene expression across cancer types; Dunn's post-hoc with Bonferroni correction; confidence interval visualization | Non-parametric hypothesis testing, multiple comparison correction, publication-ready plots |
| **[SQL Capstone: TCGA Normalized Schema](https://github.com/Mesolongo/tcga-sql-analysis)** | PostgreSQL normalized design with CTEs, window functions (RANK, AVG OVER PARTITION BY), aggregate queries on RNA-Seq data | Database design, complex queries, analytical SQL, reproducible pipelines |

---

### **Stage 3: Machine Learning with scikit-learn** ✅

Classification, regression, hyperparameter tuning, and model evaluation.

| Project | Dataset | Model & Performance | Key Insight | Skills |
|---|---|---|---|---|
| **[Pima Indians Diabetes — Binary Classification](https://github.com/Mesolongo/pima-diabetes-classifier)** | UCI Diabetes (768 samples, 8 features) | Logistic Regression, feature engineering | Created **Glucose×BMI interaction term** → ranked 2nd in feature importance. Domain-informed feature engineering beats raw features. | scikit-learn, feature engineering, domain reasoning |
| **[Heart Disease UCI — Classification](https://github.com/Mesolongo/heart-disease-classifier)** | UCI Heart Disease (303 samples, 13 features) | Multiple classifiers; XGBoost best (9/10 score) | Engineered **HR_Efficiency = thalach / (220 - age)** — domain logic improves model interpretability and captures physiological meaning. | Feature engineering, domain knowledge, model selection |
| **[Breast Cancer Wisconsin — 8-Classifier Benchmark](https://github.com/Mesolongo/breast-cancer-classifier-comparison)** | UCI Diagnostic Dataset (569 samples, 30 features) | **SVM: 98.25% test accuracy**; also tuned LR, DT, RF, KNN, NB, GB, XGBoost | Comprehensive model comparison. ROC curves, PR curves, confusion matrices, feature importances, learning curves, summary heatmap. SVM's margin-maximization ideal for high-dimensional medical data. | scikit-learn, XGBoost, model tuning, ROC-AUC, model comparison |
| **[Medical Insurance Charges — Regression](https://github.com/Mesolongo/medical-insurance-regression)** | Kaggle Insurance (1,338 samples, 6 features) | **Random Forest: R²=0.877, MAE≈$2,086**; Ridge, Lasso, Linear alternatives | Log-transform target; residual diagnostics; feature importance shows **smoking status dominates all others**. Irregular pricing driven by single behavioral factor. | Regularization (Ridge, Lasso), log transformation, residual diagnostics, feature importance |
| **[Protein Tertiary Structure (CASP) — Regression](https://github.com/Mesolongo/protein-tertiary-structure)** | UCI CASP (~45,000 samples, 9 features) | **Random Forest: R²=0.6556, RMSE=3.60 Å, MAE=2.47 Å** | RidgeCV, LassoCV, Random Forest benchmarked. Biological interpretation: model captures structural variance but high residuals reflect protein complexity. Prediction errors ~2.5 Å reasonable for atomic-scale problems. | scikit-learn, Random Forest tuning, RandomizedSearchCV, domain-informed model selection |
| **[Unsupervised Learning: Mice Protein Expression — K-Means & Hierarchical Clustering](https://github.com/Mesolongo/mice-protein-clustering)** | UCI Mice Protein (1,080 samples, 77 protein features) | **K-Means evaluated for K=4 (data-driven elbow) and K=8 (domain-driven, mouse genotypes)**; silhouette analysis; crosstab comparison of cluster assignments vs. biological class labels | Data-driven vs. domain-driven clustering choices. Unsupervised clustering validated against known biological groupings. High interpretability when clusters align with phenotypes. | K-Means, silhouette analysis, clustering validation, domain interpretation |

---

### **Stage 4: Time Series Forecasting** ✅

ARIMA, seasonal decomposition, stationarity testing, and forecast evaluation.

| Project | Dataset | Model & Performance | Key Insight | Skills |
|---|---|---|---|---|
| **[Daily Female Births California (1959) — SARIMA Forecasting](https://github.com/Mesolongo/daily-births-forecast)** | California births (365 days, daily count) | **SARIMA(1,0,1)(1,1,1,7): AIC=2429.680**; test MAE≈5.57, RMSE≈6.82 births (baseline mean ~41/day) | Seasonal differencing (D=1) critical improvement. P=3 rejected for lacking biological justification — model selection driven by parsimony, not data alone. Strong seasonality (7-day weekly cycle). Full 8-stage pipeline published with README. | ARIMA, seasonal decomposition, stationarity testing (ADF), auto_arima, grid search, forecast evaluation |

---

## Current Work: M.Sc. Thesis

**Improving Bioethanol Production Efficiency Through Process Parameter Optimization Using Kinetic Modeling and Response Surface Methodology**

**Status:** Simulation phase complete (Spring 2026); experimental phase: July–Oct 2026

### The Problem
Industrial bioethanol fermentation often relies on one-factor-at-a-time testing. This ignores **parameter interactions** and wastes resources. A computational model + RSM can optimize yield efficiently.

### The Solution
1. **Kinetic Model** (ODE-based)
   - Andrews substrate inhibition: handles high-sugar inhibition in fermentation
   - *Saccharomyces cerevisiae* dynamics (biomass X, substrate S, product P)
   - Temperature correction: Arrhenius equation
   - pH correction: Gaussian factor around optimum
   - Solved via `scipy.integrate.solve_ivp` (RK45 method)

2. **Experimental Design**
   - Response Surface Methodology (RSM) with **Central Composite Design (28 runs)**
   - Factors: Temperature (T), pH, initial substrate (S₀), initial biomass (X₀)
   - Python implementation: `pyDOE2.ccdesign()`

3. **Optimization**
   - Response surface visualization (3D plots)
   - Parameter optimization: maximize ethanol yield, minimize fermentation time
   - Validation: experimental runs (July–Oct 2026)

### Code & Reproducibility
- Full ODE model in Python (`.py` modules + Jupyter notebooks)
- CCD design matrix, parameter ranges, simulation outputs
- Response surface plots, optimization results
- Will generate synthetic fermentation dataset post-validation

---

## Why This Matters

| **In the job market** | **Why it's different** |
|---|---|
| Standard data analyst role: "Build a dashboard of sales data" | I can: Model *why* the data looks this way (domain-informed analysis) |
| Generic ML engineer: "Fit a model to predict X" | I can: Understand bioprocess constraints, interpret results in biological context, catch unrealistic predictions |
| Bioengineering role without data skills: "Run experiments, hope for insights" | I can: Design experiments statistically, simulate before building, optimize in silico first |

---

## Learning Philosophy

I learn by **doing**, not by watching. My approach:
1. **Concept first** — understand the idea with an analogy or plain-English blueprint
2. **Code independently** — I write all the code, then ask for review
3. **One idea at a time** — depth over breadth
4. **Reproducibility** — every project lives on GitHub with a README and clean `.py` files

This is how I've built 9 projects in 6 months while balancing grad school and a thesis.

---

## Seeking

**Junior Data Analyst / Data Scientist roles** in:
- Biotech, pharma, food & beverage, or agritech
- Roles emphasizing **domain understanding** + analytics (not just model-building)
- Remote or Cyprus-based; freelance via Upwork + full-time via LinkedIn

**Skills I bring:**
- Data pipeline design (EDA → modeling → interpretation)
- Statistical rigor (hypothesis testing, confidence intervals)
- Biological domain expertise (fermentation, kinetics, experimental design)
- Clean, reproducible Python code
- Communication: can explain statistical results to non-technical stakeholders

---

## Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/meschac-biodata)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/Mesolongo)
[![Upwork](https://img.shields.io/badge/Upwork-6FDA44?style=flat&logo=upwork&logoColor=white)](https://upwork.com/freelancers/meschac)

---

> *"Domain expertise is the differentiator. Anyone can train a model on clean data — few can ask the right questions about what that model means in a biological system."*
