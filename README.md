# Loan Default Analysis Using Python

**Statistical analysis of loan application data using Python, probability, sampling and hypothesis testing.**

This project examines a sample of 15,376 loan applications to understand the applicant profile and investigate how the recorded payment-difficulty outcome varies across selected applicant groups. The analysis combines descriptive statistics, conditional probability, Bayes' theorem, stratified sampling, IQR-based outlier assessment, sampling distributions, confidence intervals, t-tests, ANOVA and chi-square tests.

The work is exploratory. It identifies patterns and statistical associations in the supplied sample; it does not build or validate an individual loan-default prediction model.

> **Important outcome definition:** The supplied data dictionary defines `TARGET = 1` as a client who experienced payment difficulties: a late payment exceeding an unspecified number of days on at least one of the first unspecified number of loan instalments. The exact day and instalment thresholds are not supplied. For that reason, this README uses **payment-difficulty outcome** or **`TARGET = 1`** rather than treating the label as a fully specified default event.

---

## Contents

- [Business problem](#business-problem)
- [Objectives and questions](#objectives-and-business-questions)
- [Dataset overview](#dataset-overview)
- [Analytical workflow](#analytical-workflow)
- [Reusable Python functions](#reusable-python-functions)
- [Key statistical findings](#key-statistical-findings)
- [Probability and Bayes analysis](#probability-and-bayes-analysis)
- [Sampling analysis](#sampling-analysis)
- [Outlier assessment](#outlier-assessment)
- [Hypothesis tests and confidence intervals](#hypothesis-tests-and-confidence-intervals)
- [Business interpretation and recommendations](#business-interpretation-and-recommendations)
- [Limitations and quality checks](#limitations-and-quality-checks)
- [Tools and technologies](#tools-and-technologies)
- [How to reproduce the analysis](#how-to-reproduce-the-analysis)
- [Repository structure](#repository-structure)
- [Author](#author)

## Business problem

A lender needs to understand the characteristics of its applicant portfolio and the patterns associated with repayment difficulty. Applicant records contain financial information, demographic attributes, contract details and other contextual variables. Statistical analysis can describe this population, quantify observed outcome rates, and test whether selected group differences or associations are supported by the data.

This project addresses the following practical question:

**What does the applicant dataset show about payment-difficulty outcomes, and which observed differences are statistically supported strongly enough to justify further investigation?**

The analysis deliberately separates three things:

1. **Descriptive patterns** — what is observed in this dataset.
2. **Statistical evidence** — whether a difference or association is unlikely to be explained by sampling variation under a stated test.
3. **Business decisions** — what a lender might investigate next, subject to broader evidence, fairness requirements and validation.

Statistical association is not proof of causation and is not, by itself, a defensible loan approval rule.

## Objectives and business questions

1. Describe the applicant population using categorical and numerical statistics.
2. Establish the observed share of applications with `TARGET = 1`.
3. Calculate conditional, joint and reverse conditional probabilities by gender.
4. Examine whether a proportional gender-stratified sample gives similar summaries to the full dataset.
5. Use box plots and the IQR rule to flag extreme values in income, credit and annuity.
6. Explore how sample size and the number of repeated samples affect the distribution of sample means.
7. Compare selected financial means with stated reference values using one-sample t-tests.
8. Estimate confidence intervals for credit amount and group means.
9. Test whether average annuity differs by contract type using one-way ANOVA.
10. Test whether four categorical variables are associated with `TARGET` using chi-square tests.

## Dataset overview

The supplied source files are:

| File | Purpose |
|---|---|
| `application.csv` | Applicant-level loan application dataset used by the notebook |
| `columns_description.xlsx` | Data dictionary describing the 122 application fields |
| `Statistics Project Loan Default Analysis(2).ipynb` | Python notebook containing the analysis and reusable functions |
| `Loan_Default_Statistical_Analysis_Executive_Review(1).pptx` | 18-slide presentation of the main results, charts and management interpretation |

### Dataset profile

| Measure | Result |
|---|---:|
| Application records | 15,376 |
| Columns | 122 |
| Numeric columns | 106 |
| Object / categorical columns | 16 |
| Unique `SK_ID_CURR` values | 15,376 |
| Duplicate applicant IDs | 0 |
| `TARGET = 1` records | 1,254 |
| `TARGET = 0` records | 14,122 |
| Observed `TARGET = 1` rate | 8.16% |

The data dictionary contains a description for each of the 122 fields. Important variables used in the analysis include:

| Column | Meaning in the supplied data dictionary |
|---|---|
| `SK_ID_CURR` | Application / loan record identifier |
| `TARGET` | Payment-difficulty outcome indicator |
| `NAME_CONTRACT_TYPE` | Cash or revolving loan |
| `CODE_GENDER` | Applicant gender code |
| `FLAG_OWN_CAR` | Whether the applicant owns a car |
| `FLAG_OWN_REALTY` | Whether the applicant owns a house or flat |
| `AMT_INCOME_TOTAL` | Applicant income |
| `AMT_CREDIT` | Credit amount of the loan |
| `AMT_ANNUITY` | Loan annuity |
| `AMT_GOODS_PRICE` | Price of goods for consumer loans |
| `DAYS_BIRTH` | Age in days relative to the application date |
| `DAYS_EMPLOYED` | Employment start timing relative to the application date |
| `EXT_SOURCE_1/2/3` | Normalized scores from external data sources |

The data dictionary does not identify a currency or monetary unit. Values are therefore reported as **source units**; the benchmark figures of 160,000, 180,000 and 30,000 are treated as values specified by the project task, not as independently verified government or industry standards.

### Missingness and data quality

The dataset contains **454,702 missing cells**, equal to approximately **24.24% of all cells**. A total of 14,949 records (about 97.2%) contain at least one missing value; only 427 rows are complete across all 122 fields. There are no duplicate `SK_ID_CURR` identifiers.

Examples of fields with substantial missingness:

| Column | Missing values |
|---|---:|
| `COMMONAREA_AVG` | 69.45% |
| `OWN_CAR_AGE` | 66.20% |
| `YEARS_BUILD_AVG` | 65.83% |
| `EXT_SOURCE_1` | 56.23% |
| `OCCUPATION_TYPE` | 30.97% |

The main notebook does not implement a comprehensive missing-value imputation strategy. Most of the categorical tests use fields that are complete, while `AMT_ANNUITY` has one missing observation and its analyses use non-missing values.

The value `365243` appears 2,711 times in `DAYS_EMPLOYED`. The supplied data dictionary does not explain this code. It should be treated as a special encoded value pending source documentation, not interpreted literally as 365,243 days of employment.

## Analytical workflow

### 1. Load and inspect the data

The notebook loads `application.csv` into a Pandas DataFrame and inspects the first five rows. It then separates columns by data type for the descriptive-statistics functions.

The original data contains 16 object columns and 106 numeric columns. The categorical summary function processes object/category columns with no more than 20 unique non-missing values. It therefore summarizes 15 categorical columns; `ORGANIZATION_TYPE`, with 57 distinct values, is skipped by the function's threshold.

The numerical summary function processes all numeric columns. This includes identifier, binary flag and encoded indicator fields as well as continuous financial measures. Those columns should not all be interpreted as continuous variables.

### 2. Descriptive statistics

**Categorical variables:** `categorical_analysis(df)` reports the three most frequent values, the mode and the number of unique values for eligible categorical columns.

Examples of the most frequent values in the complete dataset include:

| Variable | Most frequent value | Second | Third |
|---|---|---|---|
| `NAME_CONTRACT_TYPE` | Cash loans | Revolving loans | — |
| `CODE_GENDER` | F | M | — |
| `FLAG_OWN_CAR` | N | Y | — |
| `FLAG_OWN_REALTY` | Y | N | — |
| `NAME_TYPE_SUITE` | Unaccompanied | Family | Spouse, partner |
| `NAME_INCOME_TYPE` | Working | Commercial associate | Pensioner |

**Numerical variables:** `numerical_analysis(df)` calculates Q1, Q2, Q3, mean, median, skewness, kurtosis, standard deviation and variance.

Selected financial summaries:

| Variable | Non-missing n | Mean | Median | Skewness |
|---|---:|---:|---:|---:|
| `AMT_INCOME_TOTAL` | 15,376 | 175,875.80 | 148,500.00 | 122.12 |
| `AMT_CREDIT` | 15,376 | 598,550.18 | 512,997.75 | 1.30 |
| `AMT_ANNUITY` | 15,375 | 27,076.13 | 24,885.00 | 1.53 |

Income is extremely right-skewed. Its mean is higher than its median, and the maximum value is 117,000,000 source units. This is why the median and distribution shape should be considered alongside the mean. The mean alone does not describe a typical applicant well in a distribution with such an extreme upper tail.

![Applicant income distribution on a logarithmic scale](Outputs/Visualizations/02_income_distribution.png)

### 3. Probability analysis

The notebook calculates the observed conditional default probability within each gender group, then joint probabilities and a Bayes posterior.

### 4. Stratified sampling

A 30% sample is selected using `train_test_split` with `stratify=application_df["CODE_GENDER"]` and `random_state=42`. The selected sample contains 4,613 records and closely preserves the gender composition of the full dataset.

### 5. Outlier assessment

Box plots are generated for `AMT_INCOME_TOTAL`, `AMT_CREDIT` and `AMT_ANNUITY`. An IQR filter is then applied sequentially to those columns. The filtered dataset is used for the sample-size simulations; the hypothesis tests are run on the original applicant DataFrame.

### 6. Sampling distributions

The notebook repeatedly samples with replacement and plots the resulting sample means. It explores different sample sizes and, separately, different numbers of repetitions.

### 7. Statistical inference

The notebook uses three one-sample t-tests, confidence intervals, one-way ANOVA and four chi-square tests. The presentation adds effect-size summaries (Cramér's V and eta-squared) to help interpret the strength of the associations and group differences.

## Reusable Python functions

The notebook defines six user-defined functions. They make recurring calculations and plots easier to reuse across columns and sample configurations.

| Function | Purpose | Inputs | Output / use |
|---|---|---|---|
| `categorical_analysis(df)` | Summarizes categorical columns with up to 20 unique values | DataFrame | Top 1, Top 2, Top 3, mode and unique count |
| `numerical_analysis(df)` | Computes descriptive statistics for numeric columns | DataFrame | Quartiles, mean, median, skewness, kurtosis, standard deviation and variance |
| `visualize_outliers(df, columns)` | Creates side-by-side box plots | DataFrame and column list | Visual comparison of selected distributions |
| `remove_outliers_iqr(df, columns)` | Filters rows outside sequential IQR fences | DataFrame and column list | Filtered DataFrame |
| `evaluate_sample_size_impact(df, column, sample_sizes, num_samples=1000)` | Compares sample-mean distributions at different sample sizes | DataFrame, column, sample-size list and repetition count | Histograms of simulated sample means |
| `evaluate_num_samples_impact(df, column, sample_size, num_samples_list)` | Compares the stability of simulated histograms at different repetition counts | DataFrame, column, fixed sample size and repetition counts | Histograms of repeated sample means |

The functions are reusable within the notebook, but they are not yet packaged as a standalone Python module. The two sampling-visualization functions use a fixed 2×2 subplot layout, so they are designed around four settings rather than arbitrary list lengths. The sampling functions also do not accept a random seed; repeated plots can therefore differ between runs.

Probability calculations and statistical tests are written directly in notebook cells rather than wrapped in reusable functions.

## Key statistical findings

### Overall payment-difficulty profile

There are 1,254 records with `TARGET = 1` and 14,122 with `TARGET = 0`. The observed positive-class share is **8.16%**.

The outcome is imbalanced. If a predictive model is developed later, accuracy alone would not be a sufficient performance measure; recall, precision, precision-recall curves, calibration and group-level performance should also be considered.

![Payment difficulty distribution](Outputs/Visualizations/01_payment_difficulty_distribution.png)

### Gender-based default probabilities

| Measure | Female | Male |
|---|---:|---:|
| Applicants | 10,219 | 5,157 |
| `TARGET = 1` cases | 701 | 553 |
| Observed `TARGET = 1` rate | 6.86% | 10.72% |

The male rate is **3.86 percentage points** higher than the female rate in this unadjusted sample comparison. The female group still contributes more positive-target cases in absolute count because it is a larger share of the applicant population.

![Observed payment-difficulty rate by gender](Outputs/Visualizations/03_default_probability_by_gender.png)

This is an observational group comparison, not evidence that gender causes payment difficulty. Gender should be used, if at all, for careful fairness monitoring and not as an automatic rejection rule.

### Contract type and ownership groups

| Grouping variable | Group | Applicants | `TARGET = 1` rate |
|---|---|---:|---:|
| Contract type | Cash loans | 13,939 | 8.41% |
| Contract type | Revolving loans | 1,437 | 5.71% |
| Car ownership | No car | 10,179 | 8.45% |
| Car ownership | Owns car | 5,197 | 7.58% |
| Property ownership | Does not own property | 4,910 | 8.53% |
| Property ownership | Owns property | 10,466 | 7.98% |

The chi-square tests indicate an association for contract type, but not for car or property ownership at the 5% significance level. The differences in ownership-group rates should not be presented as statistically established findings.

### Income differences by outcome: descriptive only

The notebook's descriptive output shows:

| `TARGET` group | Applicants | Mean income | Median income |
|---|---:|---:|---:|
| `TARGET = 0` | 14,122 | 169,169.43 | 153,000 |
| `TARGET = 1` | 1,254 | 251,399.96 | 135,000 |

The positive-target group's mean is higher while its median is lower. The large difference between mean and median reflects the influence of extreme values. **The notebook does not run a direct statistical test of income by `TARGET`**, so these descriptive values do not establish that income is associated with or predicts payment difficulty.

## Probability and Bayes analysis

The notebook uses the following denominators:

| Probability | Calculation | Result |
|---|---|---:|
| \(P(TARGET=1 \mid Female)\) | 701 / 10,219 | 6.86% |
| \(P(TARGET=1 \mid Male)\) | 553 / 5,157 | 10.72% |
| \(P(Female \cap TARGET=1)\) | 701 / 15,376 | 4.56% |
| \(P(Male \cap TARGET=1)\) | 553 / 15,376 | 3.60% |
| \(P(Female \mid TARGET=1)\) | 701 / 1,254 | 55.90% |
| \(P(Male \mid TARGET=1)\) | 553 / 1,254 | 44.10% |

The distinction matters:

- \(P(TARGET=1 \mid Female)\) asks what proportion of female applicants have the positive target.
- \(P(Female \mid TARGET=1)\) asks what proportion of all positive-target applicants are female.

A larger share of all positive-target cases can belong to a group even when that group's within-group positive-target rate is lower.

## Sampling analysis

### Gender-stratified sample

The notebook uses a 30% stratified sample based on `CODE_GENDER`.

| Measure | Full dataset | 30% stratified sample |
|---|---:|---:|
| Records | 15,376 | 4,613 |
| Female share | 66.46% | 66.46% |
| Male share | 33.54% | 33.54% |
| Overall `TARGET = 1` rate | 8.16% | 8.28% |
| Female `TARGET = 1` rate | 6.86% | 6.98% |
| Male `TARGET = 1` rate | 10.72% | 10.86% |

The sample closely reproduces the full dataset's gender proportions and observed rates. However, stratifying by gender does not force the target rate to match exactly, and it does not by itself prove that the data represents a wider lending population.

**Scope note:** The notebook does not implement a separate simple random sample or a formal three-way comparison between the full dataset, simple random sample and gender-stratified sample. It also does not calculate the full joint-probability and Bayes analysis again for the stratified sample.

![Full dataset and stratified sample comparison](Outputs/Visualizations/04_stratified_sample_vs_full_dataset.png)

### Sample size versus number of samples

The `evaluate_sample_size_impact` function uses sample sizes **30, 50, 100 and 200**, with **1,000 repetitions** per size, sampling with replacement from the IQR-filtered data. It is applied to `AMT_INCOME_TOTAL` and `AMT_ANNUITY`.

The `evaluate_num_samples_impact` function fixes the sample size at **50** and varies the number of repetitions (**100, 500, 1,000 and 2,000**) for `AMT_INCOME_TOTAL`, using the original data.

These experiments illustrate two different ideas:

- Increasing the **sample size** generally reduces the variability of the sample mean.
- Increasing the **number of repetitions** makes the simulated histogram more stable and smooth; with sample size fixed at 50, it does not itself reduce the underlying variability of individual sample means.

The simulations use sampling with replacement and no fixed seed, so exact plot shapes can change between runs.

## Outlier assessment

The notebook uses the 1.5 × IQR rule on income, credit amount and annuity. The initial full-data fences and counts are:

| Column | Q1 | Q3 | Lower fence | Upper fence | Values outside original fences |
|---|---:|---:|---:|---:|---:|
| `AMT_INCOME_TOTAL` | 112,500 | 202,500 | -22,500 | 337,500 | 705 |
| `AMT_CREDIT` | 270,000 | 808,650 | -537,975 | 1,616,625 | 334 |
| `AMT_ANNUITY` | 16,542 | 34,492.50 | -10,383.75 | 61,418.25 | 369 |

The notebook applies filters **sequentially**, recalculating the IQR fences on the remaining rows at each step. It removes 705 rows at the income step, 310 additional rows at the credit step, and 246 additional rows at the annuity step, leaving **14,115 rows**. The annuity step also drops its one missing annuity value. The total reduction is 1,261 rows (about 8.2%).

These sequential removal counts are not the same as the number of outliers flagged independently in each original column. After later filters change the data distribution, rechecking the final data with newly calculated IQR fences can still flag some values. Therefore, the final box plots do not prove that every possible IQR outlier has been removed.

High income, credit or annuity values may be genuine observations. The filtered dataset is used for sampling-distribution plots, while the notebook's hypothesis tests use the original applicant DataFrame. Outlier removal should be justified for a specific analytical question, not treated as an automatic data-cleaning rule.

![Financial outlier box plots](Outputs/Visualizations/05_financial_outlier_boxplots.png)

## Hypothesis tests and confidence intervals

The notebook uses a nominal significance level of **α = 0.05**. The reference values of 160,000, 180,000 and 30,000 are treated as task-specified benchmarks; the supplied materials do not verify them as government thresholds or industry standards.

### One-sample t-tests

| Variable | Reference mean | Sample mean | df | t-statistic | p-value | Conclusion at 5% |
|---|---:|---:|---:|---:|---:|---|
| `AMT_INCOME_TOTAL` | 160,000 | 175,875.80 | 15,375 | 2.0788 | 0.0377 | Reject H₀: sample evidence indicates a different mean |
| `AMT_INCOME_TOTAL` | 180,000 | 175,875.80 | 15,375 | -0.5400 | 0.5892 | Fail to reject H₀ |
| `AMT_ANNUITY` | 30,000 | 27,076.13 | 15,374 | -25.0151 | 2.10 × 10⁻¹³⁵ | Reject H₀: sample evidence indicates a different mean |

All three tests are two-sided one-sample t-tests. The income distribution is extremely right-skewed and includes an extreme maximum, so the mean and t-test result may be sensitive to influential observations. The 160,000 comparison is also close to the 5% threshold. These tests compare means with reference values; they do not test whether income is associated with `TARGET`.

### Confidence intervals

| Estimate | Mean | 95% confidence interval |
|---|---:|---:|
| Overall `AMT_CREDIT` | 598,550.18 | 592,184.60 to 604,915.76 |
| Overall `AMT_INCOME_TOTAL` | 175,875.80 | 160,906.12 to 190,845.48 |
| Overall `AMT_ANNUITY` | 27,076.13 | 26,847.02 to 27,305.23 |

The mean `AMT_CREDIT` for female applicants is **596,506.72**, which lies inside the overall credit-mean confidence interval. Since female applicants are part of the overall sample, this comparison is not an independent two-group test and should not be interpreted as proof that female and overall means are equal.

### Income confidence intervals by car ownership

| Group | n | Mean income | 95% confidence interval |
|---|---:|---:|---:|
| Owns a car | 5,197 | 193,993.90 | 191,057.28 to 196,930.52 |
| Does not own a car | 10,179 | 166,625.41 | 144,063.36 to 189,187.45 |

The intervals **do not overlap**; the lower bound for car owners is approximately 1,870 source units above the upper bound for non-owners. The notebook's printed interpretation says they overlap slightly, which is inconsistent with the actual interval bounds. A direct two-sample test (for example, Welch's t-test) is preferable to relying only on interval overlap. This comparison concerns income by car ownership, not default risk.

![Income confidence intervals by car ownership](Outputs/Visualizations/06_income_confidence_intervals_by_car_ownership.png)

### One-way ANOVA: annuity by contract type

The ANOVA compares mean `AMT_ANNUITY` between cash and revolving loan applicants.

| Contract type | n | Mean annuity |
|---|---:|---:|
| Cash loans | 13,938 | 28,246.51 |
| Revolving loans | 1,437 | 15,724.16 |

- **H₀:** Mean annuity is equal across contract types.
- **H₁:** At least one contract-type mean differs.
- **F-statistic:** 1,038.0933
- **Degrees of freedom:** (1, 15,373)
- **p-value:** 1.88 × 10⁻²²⁰
- **Eta-squared:** 0.0633

The test provides strong evidence that average annuity differs by contract type. The observed mean difference is about 12,522 source units. This describes differences in the financial obligations represented by the annuity field; it does not show that contract type causes payment difficulty. Normality and equal-variance assumptions are not documented in the notebook.

![Mean annuity by contract type](Outputs/Visualizations/07_mean_annuity_by_contract_type.png)

### Chi-square tests: categorical variables versus `TARGET`

| Variable | χ² statistic | df | p-value | Cramér's V | Result at 5% |
|---|---:|---:|---:|---:|---|
| `CODE_GENDER` | 67.7852 | 1 | 1.82 × 10⁻¹⁶ | 0.0664 | Significant association; small effect |
| `NAME_CONTRACT_TYPE` | 12.3366 | 1 | 0.000444 | 0.0283 | Significant association; very small effect |
| `FLAG_OWN_CAR` | 3.3415 | 1 | 0.0676 | 0.0147 | Not significant |
| `FLAG_OWN_REALTY` | 1.3031 | 1 | 0.2536 | 0.0092 | Not significant |

The minimum expected cell count across these contingency tables is greater than 117, so the expected-frequency condition is satisfied for these tests. Independence of applicant records is assumed from the dataset structure. No multiple-testing correction is documented.

Cramér's V is small for the two statistically significant associations. This is an important distinction: a small p-value does not necessarily indicate a strong relationship or a useful lending decision rule.

![Observed target rates across categorical groups](Outputs/Visualizations/08_target_association_by_category.png)

## Business interpretation and recommendations

The evidence supports several areas for further investigation. These are recommendations to test, not outcomes measured by this project.

| Priority | Evidence from this analysis | Recommended next step | What to monitor |
|---|---|---|---|
| 1. Improve data understanding | 24.24% of all cells are missing; `DAYS_EMPLOYED` includes 2,711 records coded as 365243 | Confirm source definitions, document special codes and assess missingness by `TARGET` before modelling | Missingness by field and outcome, valid-value ranges, data-quality exceptions |
| 2. Strengthen financial analysis | Income is extremely right-skewed; mean and median tell different stories | Compare income, credit and annuity across `TARGET` groups with distribution-aware methods and effect sizes | Group medians, quantiles, confidence intervals and robust test results |
| 3. Improve contract-level affordability review | Mean annuity differs substantially between cash and revolving contracts | Review annuity and affordability patterns within each contract type, with suitable assumption checks | Annuity distribution, repayment burden and contract-specific outcomes |
| 4. Use probability carefully | Observed `TARGET = 1` rates differ across gender groups | Report group rates for research and fairness monitoring; investigate adjusted, policy-compliant performance measures | Group-level outcome rates, confidence intervals and fairness indicators |
| 5. Improve sampling reproducibility | The stratified sample is reproducible, but the simulation functions have no seed parameter | Add a seed parameter and compare against a separately drawn simple random sample | Sample composition, rate differences and variability of sample estimates |
| 6. Treat outliers as investigation signals | Sequential IQR filtering removes 8.2% of rows from the sample | Review extreme records and compare conclusions with and without a documented treatment strategy | Sensitivity of means, confidence intervals and group comparisons |

### Recommended next analysis

The current notebook does **not** directly test whether income, credit amount or annuity differs between `TARGET = 1` and `TARGET = 0`. This is the most important analytical extension. Compare those financial distributions by target group using robust descriptive statistics and suitable two-sample tests, then consider a multivariable model only after data definitions, missingness, fairness, validation design and class imbalance have been addressed.

Gender and other demographic attributes should not be used as automatic approval or rejection criteria. The observed association is unadjusted and small, and the analysis does not establish a causal relationship. Any lending policy must follow applicable fair-lending and regulatory requirements.

## Limitations and quality checks

1. **Target definition is incomplete:** The dictionary does not specify the exact late-payment day threshold or number of instalments used to assign `TARGET = 1`.
2. **Dataset provenance is not supplied:** The applicant-level CSV is now included in this repository. The supplied project files do not establish its original source, license or redistribution permission; verify those rights before keeping the repository public or redistributing the data.
3. **Currency is not specified:** Monetary figures are shown in source units, not labeled as dollars or rupees.
4. **Missing values remain:** No complete imputation or missingness-by-target analysis is implemented.
5. **Special employment code:** The value 365243 in `DAYS_EMPLOYED` is not explained in the supplied dictionary.
6. **Numerical summaries include encoded fields:** `SK_ID_CURR`, `TARGET` and numeric flags are included by `numerical_analysis`; their means and skewness are not generally useful as continuous-variable summaries.
7. **No simple random sample comparison:** The notebook creates a gender-stratified sample but does not create the separate simple random sample mentioned in the task description.
8. **Income versus target not tested:** The notebook reports group means and medians but does not conduct a direct two-group test or adjust for other variables.
9. **Confidence-interval interpretation:** Comparing a subgroup mean with a confidence interval for an overall mean is not an independent group test. The notebook's statement about the car-ownership intervals is also incorrect; the numerical intervals do not overlap.
10. **Outlier filtering is sequential:** The per-column removal counts depend on the order of filtering and updated quartiles. Later filters can change earlier distributions, so rechecking the final data can still flag IQR outliers.
11. **Sampling simulations are stochastic:** The repeated-sampling functions do not set a seed and use sampling with replacement.
12. **Test assumptions are only partly documented:** The notebook does not report normality or equal-variance checks for the t-tests/ANOVA, and it does not apply a multiple-testing correction.
13. **No predictive model:** There is no logistic regression, machine-learning model, calibration analysis, out-of-time validation or individual risk score.
14. **No SQL or Power BI layer:** The uploaded project materials contain a Python statistical notebook and executive presentation, not a SQL analysis or interactive Power BI dashboard.

## Tools and technologies

- **Python**
- **Pandas** — tabular data loading and descriptive analysis
- **NumPy** — numerical operations and repeated sampling
- **SciPy** — t-tests, confidence intervals, ANOVA and chi-square tests
- **Matplotlib** and **Seaborn** — box plots and sampling-distribution visualizations
- **Scikit-learn** — gender-stratified train/test sampling
- **Jupyter Notebook** — documented analysis workflow
- **Excel workbook** — supplied data dictionary

## How to reproduce the analysis

### 1. Set up the environment

Use Python 3.10 or later, then install the dependencies:

```bash
python -m venv .venv
```

Activate the environment and install:

```bash
pip install -r requirements.txt
```

### 2. Add the source data

The source CSV is already included at `Dataset/application.csv`. The supplied data dictionary is available at `Dataset/columns_description.xlsx`.

Before redistributing the repository, confirm that the CSV's original source and license permit public sharing. If you do not have redistribution permission, remove the applicant-level CSV from the public repository and provide instructions for obtaining it from its authorised source.

### 3. Run the notebook

From the repository root:

```bash
jupyter lab
```

Open:

```text
Notebooks/Statistics Project Loan Default Analysis.ipynb
```

The notebook reads `application.csv`. Run Jupyter from the `Notebooks/` folder, or update the notebook's CSV path to `../Dataset/application.csv` when launching Jupyter from the repository root. Run the cells in order.

## Repository structure

This tree reflects the files and folder names currently present on the repository's `main` branch. It includes the application CSV now uploaded to `Dataset/` and does not include a separate `Documentation/` folder.

```text
loan-default-analysis-python-statistics/
├── README.md
├── .gitignore
├── requirements.txt
├── Dataset/
│   ├── application.csv
│   └── columns_description.xlsx
├── Notebooks/
│   └── Statistics Project Loan Default Analysis.ipynb
├── Outputs/
│   └── Visualizations/
│       ├── 01_payment_difficulty_distribution.png
│       ├── 02_income_distribution.png
│       ├── 03_default_probability_by_gender.png
│       ├── 04_stratified_sample_vs_full_dataset.png
│       ├── 05_financial_outlier_boxplots.png
│       ├── 06_income_confidence_intervals_by_car_ownership.png
│       ├── 07_mean_annuity_by_contract_type.png
│       └── 08_target_association_by_category.png
└── Presentation/
    └── Loan_Default_Statistical_Analysis_Executive_Review_Professionally_Formatted.pptx
```

The visualization files are the eight project charts extracted from the executive presentation. The presentation in the repository is the professionally formatted 18-slide version.


## Author

**Mohammed Muflih PM**  
Data Analytics Portfolio Project  
Python | Statistics | Probability | Sampling | Hypothesis Testing

---

*This project demonstrates a statistics-focused analytical workflow: understanding an applicant dataset, describing financial variables, measuring observed probabilities, studying sampling behaviour, assessing outliers, testing selected statistical claims and translating the results into responsible business recommendations.*
