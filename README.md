# Hospital Readmission Risk Analysis Among Patients with Diabetes (Part 1)

**Healthcare Data Analytics Project | Python, Clinical Data Cleaning, Inferential Statistics & Effect-Size Analysis**

> **Disclaimer:** This project uses a publicly available, de-identified clinical dataset of 101,766 hospital encounters across 130 US hospitals, obtained from the UCI Machine Learning Repository, for data analytics demonstration. The analysis examines associations between patient, clinical, medication-related, and hospital-utilisation factors and 30-day hospital readmission. Findings are specific to the historical dataset (1999–2008), do not establish causal effects or demonstrate clinical effectiveness, and are not medical advice.

---

## 1. Project Overview & Business Problem

Hospital readmissions can create significant financial, operational, and reputational challenges for healthcare organisations, particularly private hospitals. Repeated admissions increase demands on hospital beds, clinical staff, equipment, and financial resources, while potentially disrupting service efficiency and operational capacity.

For patients, returning to hospital can mean additional medical expenses, transportation costs, time away from work and family, and continued uncertainty about their recovery. When repeated admissions leave patients dissatisfied, negative experiences can spread through communities, damaging hospital reputation, weakening patient confidence, reducing referrals, and making it harder to attract and retain patients.

Although not every readmission is preventable, understanding the factors associated with readmission can help healthcare organisations identify areas that warrant closer investigation and support better patient outcomes and operational performance.

### Project Objectives

Using **100,114 eligible inpatient encounters** across **70,439 unique patients** and **130 US hospitals**, Part 1 investigates two core questions:

1. **Factor Identification:** Which demographic, clinical, medication-related, and hospital-utilisation variables are statistically associated with 30-day hospital readmission?
2. **Practical Magnitude vs. Statistical Significance:** In a dataset of approximately 100,000 encounters, which factors demonstrate more substantial associations rather than merely statistically significant results?

**Tools & Libraries:** Python 3, pandas, NumPy, SciPy, Matplotlib, Seaborn, and Jupyter Notebook.

---

## 2. Project Files

- [View Full Project Report (PDF)](Diabetes_Readmission_Part1_Report.pdf) — **35-page technical report** covering statistical tables, visualisations, methodology, findings, and interpretations.
- [View Analysis Notebook (IPYNB)](Diabetes_Readmission_Part1.ipynb) — Complete Python workflow covering data auditing, cleaning, assumption checks, hypothesis testing, and effect-size calculations.
- [View Original (Raw) Dataset (CSV)](diabetic_data.csv) — Original UCI hospital encounter dataset (**101,766 rows × 50 columns**).
- [View ID Mapping File (CSV)](IDS_mapping.csv) — Lookup tables for coded admission types, discharge dispositions, and admission sources.
- [View Cleaned Dataset (CSV)](cleaned_diabetic_data.csv) — Final analytical dataset (**100,114 rows × 48 columns**) after cohort filtering, code decoding, and ICD-9 diagnosis grouping.

---

## 3. Key Findings

Overall, **11,357 of 100,114 encounters (11.34%)** resulted in readmission within 30 days, while **88,757 encounters (88.66%)** were not readmitted within 30 days.

Across **44 hypothesis tests**, evaluated at a nominal significance level of α = 0.05, **26 factors reached statistical significance**, while **5 were not statistically significant** and **13 rare medication variables were classified as unreliable** because of insufficient expected cell frequencies.

The results demonstrate why statistical significance should be evaluated alongside effect sizes, particularly in large healthcare datasets.

### Top Associated Factors (Ranked by Effect Size)

*Note: Cohen's d, rank-biserial correlation (r), and Cramér's V operate on different scales. Effect sizes are presented alongside group distributions to distinguish practical magnitude from statistical significance.*

| Rank | Factor | Primary Test | Group Comparison / Readmission Rate | Effect Size | Practical Magnitude |
|---|---|---|---|---|---|
| **1** | **Previous inpatient admissions** | Welch's t / Mann–Whitney U | 8.6% (0 prior) → 36.9% (5+ prior); mean: 1.22 vs. 0.56 (p < 0.001) | d = **0.54**; r = **0.214** | **Medium** (strongest numerical factor) |
| **2** | **Discharge destination** | Chi-square (χ²) | 9.3% (Home) vs. 27.7% (Rehabilitation Facility) and 20.9% (Other Inpatient Institution) (p < 0.001) | V = **0.114** | **Modest** (strongest categorical factor) |
| **3** | **Previous emergency visits** | Welch's t / Mann–Whitney U | 10.6% (0 prior) → 27.2% (5+ prior); mean: 0.36 vs. 0.18 (p < 0.001) | d = **0.19**; r = **0.064** | Very small |
| **4** | **Number of diagnoses** | Welch's t / Mann–Whitney U | Median: 9 vs. 8; mean: 7.69 vs. 7.37 (p < 0.001) | d = **0.17**; r = **0.086** | Very small |
| **5** | **Length of stay** | Welch's t / Mann–Whitney U | Median: 4 vs. 4 days; mean: 4.77 vs. 4.34 days (p < 0.001) | d = **0.14**; r = **0.093** | Very small |
| **6** | **Insulin regimen** | Chi-square (χ²) | 10.2% (Not prescribed) vs. 14.1% (Dose decreased) and 13.3% (Dose increased) (p < 0.001) | V = **0.044** | Weak |
| **7** | **Number of medications** | Welch's t / Mann–Whitney U | Median: 16 vs. 15; mean: 16.90 vs. 15.86 (p < 0.001) | d = **0.13**; r = **0.086** | Very small |
| **8** | **Age group** | Chi-square (χ²) | 5.8% (10–20 years) → 14.3% (20–30 years); 9.8% (50–60 years) → 12.4% (80–90 years) (p < 0.001) | V = **0.036** | Weak |

### Non-Significant, Sparse and Missing Factors

- **No Statistically Significant Association:** Gender (p = 0.409, V = 0.003), body weight (p = 0.896, V = 0.005), pioglitazone (p = 0.054), rosiglitazone (p = 0.084), and glyburide (p = 0.113).

- **Disagreement Between Parametric and Non-Parametric Tests:** Number of non-lab procedures was statistically significant under Welch's t-test (p < 0.001, d = -0.033) but not significant under the Mann–Whitney U test (p = 0.170, r = -0.007). This highlights the importance of evaluating distributional characteristics and interpreting results from both tests carefully.

- **Excluded Rare Medications:** **13 low-frequency diabetes medications**, including acetohexamide, troglitazone, and miglitol, failed Chi-square expected-frequency assumptions and were excluded from reliable statistical inference.

- **High Clinical Missingness:** Weight (96.8%), serum glucose (94.8%), and HbA1c (83.1%) were unrecorded in most encounters. Missing values were explicitly labelled as `"Not recorded"` rather than treated as observed clinical measurements. This preserves missingness information but does not eliminate potential missing-data bias.

**Core Takeaway:** Statistical significance (p < 0.001) does not necessarily indicate practical importance. Previous inpatient admissions and discharge destination demonstrated substantially stronger associations than most other demographic, clinical, and medication-related variables.

---

## 4. Analytical Next Steps & Part 2 Roadmap

### Operational and Analytical Focus Areas

- **Audit High-Utilisation Care Pathways:** Investigate patients with one or more previous inpatient admissions or frequent emergency visits, where observed 30-day readmission rates increase considerably.
- **Examine Post-Acute Care Transitions:** Investigate discharge pathways involving rehabilitation facilities (27.7%) and other inpatient institutions (20.9%) compared with home discharges (9.3%), while considering underlying differences in patient characteristics and clinical complexity.
- **Contextualise Inpatient Insulin Adjustments:** Investigate whether higher observed readmission rates following insulin dose reductions (14.1%) or increases (13.3%) are associated with glycaemic instability, underlying disease severity, or other factors.
- **Address Clinical Documentation Gaps:** Consider the high proportion of unrecorded HbA1c, serum glucose, and weight measurements when interpreting these variables and developing subsequent analytical models.

### Planned Part 2 Extensions

1. **Multiple-Testing Control:** Apply Holm–Bonferroni correction across all 44 hypothesis tests to control the family-wise error rate.
2. **Post-Hoc Pairwise Comparisons:** Conduct pairwise comparisons with adjusted p-values for significant multi-category variables, including discharge disposition and ICD-9 diagnosis groups.
3. **Multivariable Adjustment:** Investigate adjusted logistic regression and generalised estimating equation (GEE) models to account for multiple variables, potential confounding, and repeated patient encounters.
4. **Predictive Modelling and Evaluation:** Explore predictive modelling approaches, including logistic regression, Random Forest, and Gradient Boosting, with model evaluation using ROC-AUC, precision-recall analysis, and appropriate validation strategies.
5. **Interactive Visualisation:** Develop a Power BI dashboard to communicate important readmission patterns, patient subgroups, and associated factors.

---

## 5. Methodology & Reproducibility

<details>
<summary><strong>Click to expand Data Cleaning, Cohort Filtering and Statistical Testing Details</strong></summary>

### Data Cleaning and Cohort Filtering Pipeline

The original UCI dataset (**101,766 rows × 50 columns**) underwent a documented data-cleaning and preparation workflow.

- **Cohort Exclusion (Mortality Removal):** Decoded `discharge_disposition_id` using `IDS_mapping.csv` and removed **1,652 encounters ending in death** (codes 11, 19, 20, and 21), as deceased patients cannot experience subsequent readmission. Retained **771 hospice encounters**, including 86 with subsequent readmission records. The resulting analytical cohort contained **100,114 encounters across 70,439 unique patients**.

- **Target Engineering:** Created the binary outcome variable `readmitted_30`:
  - `Yes` = readmitted within 30 days (`<30`): **11,357 encounters**.
  - `No` = readmitted after 30 days (`>30`) or not readmitted (`NO`): **88,757 encounters**.

- **Feature Reduction and Relabelling:** Removed `examide` and `citoglipton` because both contained only `"No"` values, and removed `medical_specialty` because approximately 49.1% of its entries were unrecorded. This reduced the dataset from 50 to 47 columns before subsequent feature engineering. Relabelled `change` (`"Ch"` → `"Yes"`) and expanded six standard payer codes (`MC`, `MD`, `HM`, `BC`, `SP`, and `WC`) while retaining other codes.

- **ICD-9 Clinical Grouping:** Consolidated hundreds of raw ICD-9 diagnosis codes across `diag_1`, `diag_2`, and `diag_3` into nine broad clinical categories: Circulatory, Respiratory, Digestive, Diabetes, Injury, Musculoskeletal, Genitourinary, Neoplasms, and Other, alongside `"Not recorded"`.

- **Missingness and Outlier Policy:** Replaced `"?"` markers and blank laboratory result fields with `"Not recorded"`, resulting in zero remaining null values. Retained all IQR-flagged numerical outliers because they were considered potentially plausible clinical observations rather than automatically treating them as errors.

The final cleaned dataset contained **100,114 rows × 48 columns**.

### Statistical Hypothesis Testing and Effect-Size Setup

- **Numerical Variables (8):** Evaluated variance homogeneity using median-centred Levene's test. Unequal variance was identified in 7 of 8 numerical variables, while 6 of 8 showed strong skewness. Applied both Welch's t-test with pooled Cohen's d and the non-parametric Mann–Whitney U test with rank-biserial correlation (r).

- **Categorical Variables (36):** Applied Pearson's Chi-square test of independence with Cramér's V to measure association strength. Expected cell frequencies were examined to assess test reliability. A test was classified as unreliable if any expected count was below 1 or more than 20% of expected counts were below 5.

- **Temporary Category Grouping:** Sparse categories with fewer than 100 encounters were combined for selected hypothesis tests. These testing-only groupings did not alter the saved `cleaned_diabetic_data.csv`.

- **Significance Threshold:** Statistical tests were evaluated at a nominal significance level of α = 0.05. Multiple-testing correction was reserved for Part 2.

</details>

---

## 6. Limitations

- **Observational and Historical Scope:** The dataset contains de-identified US hospital records from 1999–2008. Findings describe associations within this historical cohort and cannot establish causal relationships or necessarily represent current clinical practice.
- **Repeated Patient Encounters:** The 100,114 encounters represent **70,439 unique patients**, of whom **16,483 had multiple encounters**. Consequently, observations are not strictly independent, which may affect the assumptions of the bivariate statistical tests.
- **Unadjusted Bivariate Testing and Multiplicity:** All 44 factors were evaluated individually without multivariable confounder adjustment or Holm–Bonferroni correction in Part 1. Statistically significant findings should therefore be interpreted cautiously.
- **Selection and Missingness Bias:** Dataset inclusion criteria restricted the cohort to inpatient stays of 1–14 days with recorded laboratory tests and medications. In addition, substantial missingness in weight (96.8%), serum glucose (94.8%), and HbA1c (83.1%) limits interpretation of these clinical variables and may introduce bias.
- **Limited Generalisability:** The dataset represents selected inpatient encounters from US hospitals and may not generalise to all patients with diabetes, contemporary healthcare settings, or other healthcare systems, including Nigeria.

---

## 7. Quick Start

Clone the repository and run the analysis notebook locally.

**1. Clone the repository**

```bash
git clone https://github.com/umar-ramadan/diabetes-30day-readmission-analysis-part1.git
```

**2. Navigate to the project directory**

```bash
cd diabetes-30day-readmission-analysis-part1
```

**3. Install the required libraries**

```bash
pip install pandas numpy scipy matplotlib seaborn jupyter
```

**4. Launch Jupyter Notebook**

```bash
jupyter notebook Diabetes_Readmission_Part1.ipynb
```

---

**Author:** Nrs Umar Ramadan — Healthcare / Clinical Data Analyst | Registered Nurse

**Connect:** [LinkedIn](https://www.linkedin.com/in/umar-ramadan-b11a1a445) | [Email](mailto:umarramadan206@gmail.com)
