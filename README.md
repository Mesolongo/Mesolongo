# Hi, I'm Meschac 👋

**M.Sc. Candidate in Bioengineering · Cyprus International University**  
Building at the intersection of biological systems and data science.

---

## About Me

I'm a bioengineering graduate student combining domain expertise in biological systems with practical Python and data science skills. My goal is to work in **computational and data-driven bioengineering** — where biological knowledge becomes the differentiator that separates real insight from generic analysis.

- 🎓 M.Sc. Bioengineering — Cyprus International University (expected Jan 2027)
- 🧬 Thesis: *Improving Bioethanol Production Efficiency Through Process Parameter Optimization Using Kinetic Modeling and RSM* — a fully simulation-based study using Python (SciPy, pyDOE2)
- 🌍 Based in Cyprus / Türkiye region
- 📈 Currently: Stage 3 of a structured Python + data science roadmap (Machine Learning with scikit-learn)

---

## Technical Skills

**Languages & Tools**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat&logo=scipy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=flat)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=mysql&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

**Data Science**
- Exploratory Data Analysis (EDA), feature engineering, outlier handling
- Descriptive statistics, probability distributions, hypothesis testing (Kruskal-Wallis, Dunn's with Bonferroni correction), confidence intervals
- Classification and regression, model evaluation (ROC-AUC, Precision-Recall, RMSE, MAE, R², cross-validation)
- Regularization (Ridge, Lasso), log-target transformation, residual diagnostics, feature importance

**Bioengineering & Modeling**
- Kinetic modeling (Andrews substrate inhibition, Arrhenius temperature correction)
- ODE solving with `scipy.integrate.solve_ivp`
- Response Surface Methodology (RSM) with Central Composite Design (`pyDOE2`)
- Fermentation process simulation (*Saccharomyces cerevisiae*)

---

## Portfolio Projects

### 🤖 Machine Learning

| Project | Description | Skills |
|---|---|---|
| [Medical Insurance Charges — Regression](./medical-insurance-regression) | Predicts individual insurance charges using Linear Regression, Ridge, Lasso, and Random Forest. Includes log-target transformation, interaction term engineering, residual diagnostics, and feature importance analysis. Best model: Random Forest (R²=0.877, MAE≈$2,086). Key finding: smoking status dominates all other predictors. | scikit-learn, Pandas, NumPy, Matplotlib, Seaborn |
| [Breast Cancer — Multi-Classifier Comparison](./breast-cancer-classifier-comparison) | Benchmarks 8 classifiers (Logistic Regression, Random Forest, SVM, XGBoost, and more) on the Wisconsin Diagnostic dataset. Includes ROC curves, PR curves, confusion matrices, feature importances, learning curves, and a summary heatmap. | scikit-learn, XGBoost, Matplotlib, Seaborn |

---

### 📊 Exploratory Data Analysis

| Project | Description | Skills |
|---|---|---|
| [Gene Expression Cancer RNA-Seq](./gene-expression-cancer-rnaseq-eda) | EDA on 5 cancer types (BRCA, KIRC, COAD, LUAD, PRAD). Key finding: KIRC shows significantly lower `gene_1` expression than all other types (Kruskal-Wallis + Dunn's post-hoc, Bonferroni correction). | Pandas, Seaborn, SciPy, scikit-posthocs |
| [UCI Wine Quality](./uci-wine-quality-eda) | Quality classification EDA across red and white wines. IQR outlier handling, feature correlation, group comparisons. | Pandas, Matplotlib, Seaborn |
| [Breast Cancer Wisconsin — EDA](./breast-cancer-eda) | Exploratory baseline for the Wisconsin diagnostic dataset prior to modeling. Feature distributions, variance filtering, correlation heatmap. | Pandas, Seaborn |

---

### 🧪 Thesis Simulation *(in progress)*

**Improving Bioethanol Production Efficiency Through Process Parameter Optimization**  
Fully simulation-based M.Sc. thesis — no wet lab. Builds a kinetic model of *Saccharomyces cerevisiae* fermentation and applies RSM to optimize four process parameters (temperature, pH, initial substrate concentration S₀, initial cell concentration X₀).

Key components:
- Andrews substrate inhibition ODE model (`scipy.integrate.solve_ivp`, RK45)
- Arrhenius temperature + Gaussian pH correction factors
- 28-run Central Composite Design (`pyDOE2.ccdesign`)
- Response surface visualization and parameter optimization

---

## Learning Roadmap

```
Stage 1 ✅  EDA          — Pandas, Matplotlib, Seaborn          (3 projects published)
Stage 2 ✅  Statistics   — NumPy, SciPy, hypothesis testing      (RNA-Seq statistical analysis)
Stage 3 🔄  Machine Learning — scikit-learn                     (2 projects published, in progress)
Stage 4 ⏳  Portfolio polish — end-to-end projects, freelancing
```

---

## Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/YOUR-LINKEDIN-HANDLE)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/Mesolongo)

> *"Domain expertise is the differentiator. Anyone can run a model — few can interpret what it means for a biological system."*
