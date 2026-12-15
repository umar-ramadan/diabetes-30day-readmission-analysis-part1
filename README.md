# Hospital Readmission Risk Analysis Among Patients with Diabetes (Part 1)
**Healthcare Data Analytics Project | Python, Clinical Feature Engineering & Inferential Statistics**

> **Disclaimer:** Uses de-identified UCI inpatient data (`1999–2008`) to demonstrate clinical data analytics and hypothesis testing. Findings show statistical associations, not clinical causation or medical advice.

---

## 1. Business Problem & Objective
Unplanned 30-day readmissions among diabetic patients inflate healthcare costs, strain inpatient bed capacity, and signal gaps in glycemic control or discharge transitions. Repeated hospitalizations also erode patient satisfaction and trust—damaging a hospital’s public ratings, reputation, and ability to attract new patients.

**Objective:** Identify which demographic, clinical, and hospital-related factors are significantly associated with 30-day readmission across **100,114 eligible encounters** from **70,439 unique patients** across **130 US hospitals** using descriptive statistics, distribution tests, appropriate hypothesis tests, and effect-size analysis to guide targeted discharge and follow-up care.


**Tech Stack:** `Python 3` · `pandas` · `NumPy` · `SciPy` · `Matplotlib` · `Jupyter Notebook`

---

## 2. Repository Files

* `diabetic_data.csv` & `IDS_mapping.csv` — Raw UCI dataset (`101,766 × 50`) and administrative code lookup table.
* `cleaned_diabetic_data.csv` — Analysis-ready dataset (`100,114 × 48`, 0 missing values) after cohort filtering and ICD-9 grouping.
* `Diabetes_Readmission_Part1.ipynb` — Full Python workflow for cleaning, assumption checks, and 44 hypothesis tests.
* `Diabetes_Readmission_Part1_Report.pdf` — 35-page technical report with full statistical tables, charts, and clinical recommendations.

---

## 3. Key Findings

Of **100,114 eligible encounters**, **11,357 (11.34%)** were readmitted within 30 days. While **26 of 44 factors** reached statistical significance ($\alpha = 0.05$), effect-size ranking separated real clinical drivers from sample-size noise:

| Rank | Factor | Key Finding | Test | Effect Size | Strength |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | **Previous inpatient visits** | Readmission jumped from **8.6%** (0 prior) to **36.9%** (5+ prior); mean **1.22** vs. **0.56** | Welch's $t$ / MWU | $d = 0.54$ ($r = 0.214$) | **Medium** |
| **2** | **Discharge destination** | **9.3%** (Home) vs. **27.7%** (Rehab Facility) & **20.9%** (Other Inpatient) | Chi-square | $V = 0.114$ | **Modest** |
| **3** | **Previous emergency visits** | Readmission rose from **10.6%** (0 prior) to **27.2%** (5+ prior) | Welch's $t$ / MWU | $d = 0.19$ ($r = 0.064$) | **Very small** |
| **4** | **Number of diagnoses** | Readmitted averaged **7.69** vs. **7.37** diagnoses | Welch's $t$ / MWU | $d = 0.17$ ($r = 0.086$) | **Very small** |
| **5** | **Length of stay** | Readmitted averaged **4.77** vs. **4.34** days | Welch's $t$ / MWU | $d = 0.14$ ($r = 0.093$) | **Very small** |
| **6** | **Insulin regimen** | **10.2%** (none) vs. **14.1%** (dose decreased) & **13.3%** (dose increased) | Chi-square | $V = 0.044$ | **Weak** |

* **Not Significant:** Gender ($p = 0.409$), weight ($p = 0.896$), pioglitazone, rosiglitazone, and glyburide.
* **Excluded:** 13 rarely prescribed medications violated Chi-square expected-frequency guidelines and were excluded from inference.

---

## 4. Methodology Summary

* **Cohort & Cleaning:** Removed 1,652 mortality encounters (cannot be readmitted), retained 771 hospice encounters, labeled missing values `"Not recorded"`, decoded IDs, grouped ICD-9 codes into 9 clinical categories, and dropped zero-variance/high-missingness columns (`examide`, `citoglipton`, `medical_specialty`).
* **Statistical Rigor:** Used Levene's test for variance equality, paired **Welch's $t$-test** (Cohen's $d$) with non-parametric **Mann-Whitney $U$** (rank-biserial $r$) for skewed counts, and **Chi-square** (Cramér's $V$) for categorical features.

---

## 5. Recommendations, Limitations & Next Steps

* **Clinical Priorities:** Focus transitional care and early follow-up on patients with **prior inpatient/ED utilization**, **post-acute facility discharges**, and **inpatient insulin dose changes**. Improve EHR capture of weight (96.8% missing), glucose (94.8%), and A1C (83.1%).
* **Key Limitations:** Observational associations only (non-causal); encounter-level data across 70,439 patients (16,483 repeat patients); bivariate testing without multivariable adjustment or multiple-testing correction.
* **Part 2 Roadmap:** Holm-Bonferroni correction, post-hoc pairwise comparisons, multivariable predictive modeling (Logistic Regression / tree ensembles), and an interactive Power BI dashboard.

---

## 6. Quick Start

```bash
git clone [https://github.com/umar-ramadan/diabetes-30day-readmission-analysis-part1.git](https://github.com/umar-ramadan/diabetes-30day-readmission-analysis-part1.git)
cd diabetes-30day-readmission-analysis-part1
pip install pandas numpy scipy matplotlib jupyter
jupyter notebook Diabetes_Readmission_Part1.ipynb
