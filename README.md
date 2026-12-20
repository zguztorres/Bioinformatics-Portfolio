# Bioinformatics Portfolio

Projects in data analysis and scientific communication for the life sciences, in Python and R.
Each folder holds the code, the data used, and a short write-up of what the analysis found.

Zaira Guzmán Torres.
[LinkedIn](https://www.linkedin.com/in/zaira-guzman/)

---

### 1. [Crohn's Disease: Factors Associated with Surgery (R)](statistical_analysis)

Statistical analysis of 117 patients with Crohn's disease, looking for factors associated with
the need for surgery. Exploratory analysis, non-parametric testing, logistic regression and
multivariate methods, with a written report that states both the findings and their limits.

**Key findings:** the number of disease episodes was the only significant predictor of surgery
(OR = 1.21, 95% CI 1.04-1.43, p = 0.014); diet type explained 14.1% of the variance in BMI
(ANOVA, eta squared = 0.141), with the placebo group clearly higher; the model reached 65.8%
overall accuracy but only 20.5% sensitivity, so it is reported as insufficient for prediction.

**Tools:** R, tidyverse, ggplot2, FactoMineR, pheatmap, Wilcoxon, ANOVA, logistic regression,
PCA, hierarchical clustering.

### 2. [Biofertilizer Survey: Critical Redesign of Biological Figures (Python)](Data%20Visualization)

A survey of farmers using PGPB biofertilizers on cereal crops in El Salvador (2023), reanalysed
from the raw data. The original report presented its results as 3D pie charts, grouped 3D bars
and word clouds; this project rebuilds the analysis with figures chosen for accurate comparison.

**Key findings:** reported yields were similar between the two best-supported products
(Biopro, median 78 qq/manzana, n = 7; Bioamigo, 76.5, n = 6); across 13 Likert items,
"would recommend" and "more vigorous growth" scored highest (4.40 of 5) and "negative changes"
lowest (1.32); with n = 17 usable records, no causal claim about pesticide use is supported, and
the report says so.

**Tools:** Python, pandas, numpy, scipy, altair.
DOI: [10.5281/zenodo.20369388](https://doi.org/10.5281/zenodo.20369388)

### 3. [Hydropathy Profile of the SIRT1 Protein (R)](P-hidrofobicidad)

A small R tool that computes and plots the Kyte-Doolittle hydropathy profile of a protein
sequence with a sliding window, and reports the most hydrophilic windows. Run on human SIRT1.

**Tools:** R, ggplot2, zoo, base R string handling.

### 4. [Metabolomics Normalization and Heatmap Pipeline (Python)](P-metabolomics)

A proof-of-concept pipeline that filters, normalizes and visualizes a targeted LC-MS abundance
matrix as a heatmap. Metabolite names come from the public study MTBLS13498 (MetaboLights);
**the abundance values are simulated**, so the figure demonstrates the code, not a biological result.

**Tools:** Python, pandas, numpy, seaborn, matplotlib, Jupyter.

---

*Spanish version of each project's write-up is in its `README_es.md`.*
