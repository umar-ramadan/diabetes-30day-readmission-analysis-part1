# 🏥 Hospital Readmission Risk Analysis Among Patients with Diabetes (Part 1)

**Clinical Data Analytics | Python, Inferential Statistics & Effect-Size Analysis**  
*By Nrs Umar Ramadan — Healthcare / Clinical Data Analyst | Registered Nurse*

> **Disclaimer:** Analysis of 100,114 de-identified inpatient encounters across 130 US hospitals (UCI Machine Learning Repository, 1999–2008). Demonstrates statistical association and clinical data cleaning; does not establish causality or constitute medical advice.

---

## 📌 Executive Summary & Business Problem

Unplanned 30-day hospital readmissions are a serious operational, financial, and reputational challenge: they strain bed capacity, overload clinical staff, and erode patient satisfaction—damaging the hospital's community reputation, weakening trust, and hurting its ability to attract and retain new patients. Using **Python (pandas, NumPy, SciPy, Matplotlib)**, I evaluated **44 patient, clinical, medication, and utilisation variables** across **100,114 eligible encounters** (**11.34%** 30-day readmission rate) to isolate **true practical drivers** from statistical noise in large-scale clinical data.

### Key Takeaways for Hospital Operations
* **Prior Utilisation is the #1 Predictor:** Patients with **5 or more prior inpatient admissions** had a **36.9%** readmission rate vs. **8.6%** for those with none ($d = 0.54$, medium effect).
* **Post-Acute Transitions Carry High Risk:** Discharges to **rehabilitation facilities (27.7%)** and **other inpatient institutions (20.9%)** showed markedly higher readmission rates than **home discharges (9.3%)** ($V = 0.114$, modest effect).
* **Statistical Significance ≠ Practical Importance:** While 26 of 44 variables reached $p < 0.05$, 24 had very small or weak effect sizes ($d < 0.20$ or $V < 0.10$), showing why healthcare decisions should rely on effect sizes rather than $p$-values alone.

---

## 📊 Top Associated Factors (Ranked by Practical Effect Size)

| Rank | Factor | Statistical Test | Readmission Rate / Group Comparison | Effect Size | Practical Strength |
|---|---|---|---|---|---|
| **1** | **Previous inpatient admissions** | Welch's t / Mann–Whitney U | **8.6%** (0 prior) → **36.9%** (5+ prior); mean: 1.22 vs. 0.56 ($p < 0.001$) | $d = 0.54$ \| $r = 0.214$ | **Medium** (Strongest overall) |
| **2** | **Discharge destination** | Chi-square ($\chi^2$) | **9.3%** (Home) vs. **27.7%** (Rehab) & **20.9%** (Other Inpatient) ($p < 0.001$) | $V = 0.114$ | **Modest** (Strongest categorical) |
| **3** | **Previous emergency visits** | Welch's t / Mann–Whitney U | **10.6%** (0 prior) → **27.2%** (5+ prior); mean: 0.36 vs. 0.18 ($p < 0.001$) | $d = 0.19$ \| $r = 0.064$ | Very small |
| **4** | **Number of diagnoses** | Welch's t / Mann–Whitney U | Mean: **7.69** vs. **7.37** ($p < 0.001$) | $d = 0.17$ \| $r = 0.086$ | Very small |
| **5** | **Length of stay** | Welch's t / Mann–Whitney U | Mean: **4.77** vs. **4.34** days ($p < 0.001$) | $d = 0.14$ \| $r = 0.093$ | Very small |
| **6** | **Insulin regimen** | Chi-square ($\chi^2$) | **10.2%** (Not prescribed) vs. **14.1%** (Decreased) & **13.3%** (Increased) ($p < 0.001$) | $V = 0.044$ | Weak |

* **Non-Significant Factors:** Gender ($p = 0.409$, $V = 0.003$), weight ($p = 0.896$, $V = 0.005$; 96.8% unrecorded), pioglitazone ($p = 0.054$), rosiglitazone ($p = 0.084$), and glyburide ($p = 0.113$).
* **Data Quality & Statistical Rigour:** Excluded **13 rarely used medications** that failed Chi-square expected-frequency guidelines and flagged **number of procedures** where Welch's t-test ($p < 0.001$, $d = -0.033$) and Mann–Whitney U ($p = 0.170$, $r = -0.007$) disagreed due to skewness.

---

## 💡 Recommendations (For Quality Improvement & Further Study)

* **Prioritise High-Utilisation Patients:** Give extra post-discharge follow-up to patients with prior inpatient admissions (readmission rises from **8.6%** to **36.9%**) or frequent emergency visits (**10.6%** to **27.2%**).
* **Improve Post-Acute Discharge Hand-Offs:** Plan transitions carefully for patients discharged to rehabilitation facilities (**27.7%**) and other inpatient institutions (**20.9%**) compared with home discharges (**9.3%**).
* **Review Follow-Up After Insulin Dose Changes:** Monitor patients whose insulin dose was decreased (**14.1%**) or increased (**13.3%**) vs. those not prescribed insulin (**10.2%**).
* **Target Higher-Risk Age Groups:** Pay close attention to young adults aged **20–30 (14.3%)** and older adults aged **80–90 (12.4%)**.
* **Avoid Stratifying by Non-Significant Factors & Fix Data Gaps:** Do not allocate extra support based on **gender** ($p = 0.409$) or **weight** ($p = 0.896$); instead, improve routine recording of **weight (96.8% unrecorded)**, **serum glucose (94.8%)**, and **HbA1c (83.1%)**.

---

## 🛠️ Methodology & Clinical Data Engineering

* **Cohort Filtering:** Decoded `discharge_disposition_id` via `IDS_mapping.csv` and removed **1,652 encounters ending in death** (codes 11, 19, 20, 21) while retaining 771 hospice encounters, yielding **100,114 encounters** across **70,439 unique patients**.
* **Clinical Feature Engineering:** Consolidated hundreds of raw ICD-9 codes across `diag_1`, `diag_2`, and `diag_3` into **9 broad clinical categories** (Circulatory, Respiratory, Diabetes, etc.) plus `"Not recorded"`, and engineered the binary outcome `readmitted_30` (`<30` days vs. others).
* **Missing Data & Outliers:** Removed 3 low-value columns (`examide`, `citoglipton`, and `medical_specialty` at 49.1% unrecorded), labelled `"?"` and blank lab values (HbA1c 83.1%, glucose 94.8% unrecorded) as `"Not recorded"`, and retained IQR outliers representing genuine clinical observations.
* **Assumption-Driven Testing:** Checked variance equality via median-centred Levene’s test (unequal spread in 7/8 numerical variables) and skewness (6/8 strongly skewed), pairing **Welch’s t-test + Cohen’s $d$** with **Mann–Whitney U + rank-biserial $r$**, and **Chi-square + Cramér’s $V$** for categoricals.

---

## 📂 Repository Deliverables

* 📄 **[Full Technical Report (35-Page PDF)](Diabetes_Readmission_Part1_Report.pdf)** — Complete statistical tables, visualisations, methodology, and clinical interpretations.
* 📓 **[Jupyter Analysis Notebook](Diabetes_Readmission_Part1.ipynb)** — Reproducible Python workflow covering data auditing, cleaning, assumption checks, hypothesis testing, and effect sizes.
* 🗂️ **Datasets:** [`cleaned_diabetic_data.csv`](cleaned_diabetic_data.csv) (100,114 × 48) | [`diabetic_data.csv`](diabetic_data.csv) (raw 101,766 × 50) | [`IDS_mapping.csv`](IDS_mapping.csv) (code definitions).

---

## 🚀 Limitations & Future Roadmap

* **Key Limitations:** Observational US hospital data (1999–2008, stays of 1–14 days with labs/meds); bivariate tests do not adjust for confounding; 16,483 patients have repeat encounters (violating strict independence); unadjusted $\alpha = 0.05$ across 44 tests.
* **Next Steps (Part 2, 3 & 4):**
  1. Apply **Holm–Bonferroni correction** and **post-hoc pairwise comparisons** across multi-category variables.
  2. Build multivariable **Logistic Regression** and **Generalised Estimating Equations (GEE)** models to account for confounding and repeated patients.
  3. Train predictive classifiers (**Random Forest, Gradient Boosting**) evaluated via **ROC-AUC** and **Precision-Recall**.
  4. Deploy an interactive **Power BI dashboard** for clinical stakeholders.

---

## ⚡ Quick Start

```bash
git clone [https://github.com/umar-ramadan/diabetes-30day-readmission-analysis-part1.git](https://github.com/umar-ramadan/diabetes-30day-readmission-analysis-part1.git)
cd diabetes-30day-readmission-analysis-part1
pip install pandas numpy scipy matplotlib jupyter
jupyter notebook Diabetes_Readmission_Part1.ipynb

---

**Author:** Nrs Umar Ramadan — Healthcare / Clinical Data Analyst | Registered Nurse 
**Connect:** [LinkedIn](https://www.linkedin.com/in/umar-ramadan-b11a1a445) | [Email](mailto:umarramadan206@gmail.com)
