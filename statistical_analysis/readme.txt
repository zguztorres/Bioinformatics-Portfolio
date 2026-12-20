# Crohn's Disease: Factors Associated with Surgery

Statistical analysis of a dataset of 117 patients with Crohn's disease, asking which patient
characteristics are associated with needing surgery. Written as a full analysis with a report
that states the findings together with their limits.

## The question

Crohn's disease is an inflammatory bowel condition that can require surgery in severe cases.
Using eight variables (sex, diet type, surgery, age, height, weight, BMI and number of disease
episodes), the analysis asks which of them separate the patients who were operated on from those
who were not, and whether they are enough to predict surgery.

## Key findings

- **Number of episodes is the main factor associated with surgery.** Patients who had surgery
  had more episodes (mean 3.33 vs 1.86, Wilcoxon W = 892.5, p < 0.001) and were older
  (57.6 vs 53.2 years, W = 1099, p = 0.015). BMI showed no difference (p = 0.764).
- **In the logistic model, only episodes remained significant** (OR = 1.21, 95% CI 1.04-1.43,
  p = 0.014): each additional episode raised the odds of surgery by about 21%. Age was positive
  but not significant (p = 0.083).
- **The model is not good enough to predict surgery, and the report says so.** McFadden pseudo
  R-squared was 0.075, overall accuracy 65.8%, specificity 88.5% but sensitivity only 20.5%:
  it identifies patients who will not need surgery, and misses most of those who will.
- **Diet affected BMI, not surgery.** One-way ANOVA found the placebo group had a higher mean BMI
  (28.70 kg/m2) than Diet 1 (24.75) and Diet 2 (24.95), both p < 0.001 after FDR correction;
  diet explained 14.1% of the variance in BMI (eta squared = 0.141).
- **Multivariate analysis found no hidden structure linked to surgery.** In PCA the first two
  components held 39.8% and 27.4% of the variance, and the 95% confidence ellipses for the two
  surgery groups overlapped almost completely. Hierarchical clustering (Euclidean distance,
  average linkage, cophenetic correlation 0.743) split the cohort at k = 2, but the split
  isolated two outliers (weight above 110 kg, BMI above 42) rather than two clinical profiles.

## Method

1. **Exploratory analysis.** Univariate description of all eight variables (histograms, boxplots,
   Q-Q plots, bar charts), then bivariate analysis by variable type.
2. **Testing.** Shapiro-Wilk rejected normality for all five numeric variables, so non-parametric
   methods were used throughout: Wilcoxon for two groups, Kruskal-Wallis for more than two, and
   Spearman correlation. Chi-squared for categorical pairs.
