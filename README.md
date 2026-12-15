# Hospital Readmission Risk Analysis Among Patients with Diabetes (Part 1)

**Healthcare Data Analytics Project | Python, Clinical Data Cleaning, Inferential Statistics & Effect-Size Analysis**

* **Disclaimer:** Built on the de-identified [UCI Diabetes 130-US Hospitals dataset](https://archive.ics.uci.edu/dataset/296/diabetes+130+us+hospitals+for+years+1999+2008) (1999–2008). Findings describe observational associations within the study cohort—they do not establish causation, predict individual patient outcomes, or serve as clinical advice.

---

## 1. Overview

* **Cohort scale:** **100,114 eligible encounters** across **70,439 unique patients** and **130 US hospitals**.
* **Readmission rate:** **11,357 encounters (11.34%)** resulted in unplanned readmission within 30 days.
* **Testing scope:** **44 statistical tests** across demographic, clinical, medication, and hospital-utilisation variables (**26 significant at nominal α = 0.05**, unadjusted for multiple comparisons), paired with effect sizes to gauge practical magnitude.
* **Stack:** Python 3, pandas, NumPy, SciPy, Matplotlib, Jupyter Notebook.

---

## 2. Repository Structure

* `diabetic_data.csv` — Raw UCI encounter dataset (101,766 rows × 50 columns).
* `IDS_mapping.csv` — Lookup mappings for admission type, discharge disposition, and admission source IDs.
* `cleaned_diabetic_data.csv` — Cleaned analytical dataset (100,114 rows × 48 columns) after cohort filtering, code decoding, and ICD-9 grouping.
* `Diabetes_Readmission_Part1.ipynb` — End-to-end notebook covering cleaning, descriptive statistics, assumption checks, hypothesis tests, and effect sizes.
* `Diabetes_Readmission_Part1_Report.pdf` — 35-page technical report containing full tables, visuals, interpretations, limitations, and recommendations.
* `.gitignore` — Version-control exclusions for local artifacts and temporary files.

---

## 3. Key Findings

### Notable Associations with 30-Day Readmission

*Note: Cohen's d, rank-biserial correlation (r), and Cramér's V measure different scales and test types—do not treat them as interchangeable.*

* **1. Prior inpatient visits:** **36.9%** readmission at 5+ prior visits vs. **8.6%** at 0 prior visits; mean **1.22** (readmitted) vs. **0.56** (non-readmitted; verify group direction in notebook) — Welch's *t* / Mann–Whitney *U*, *d* = 0.54, *r* = 0.214 *(largest numerical difference observed)*.
* **2. Discharge destination:** **27.7%** readmission for rehabilitation facilities and **20.9%** for other inpatient destinations vs. **9.3%** for home discharges — Chi-square, *V* = 0.114 *(modest categorical association)*.
* **3. Prior emergency visits:** **27.2%** readmission at 5+ prior visits vs. **10.6%** at 0 prior visits — Welch's *t* / Mann–Whitney *U*, *d* = 0.19, *r* = 0.064 *(very small numerical difference)*.
* **4. Number of diagnoses:** Mean **7.69** diagnoses in readmitted encounters vs. **7.37** in non-readmitted encounters — Welch's *t* / Mann–Whitney *U*, *d* = 0.17, *r* = 0.086 *(very small numerical difference)*.
* **5. Length of stay:** Mean **4.77 days** in readmitted encounters vs. **4.34 days** in non-readmitted encounters — Welch's *t* / Mann–Whitney *U*, *d* = 0.14, *r* = 0.093 *(very small numerical difference)*.
* **6. Insulin regimen:** **14.1%** readmission for decreased dosage and **13.3%** for increased dosage vs. **10.2%** for no insulin — Chi-square, *V* = 0.044 *(weak categorical association)*.

### Non-Significant Variables & Sparse Categories

* **No statistically significant association:** Gender (*p* = 0.409), weight (*p* = 0.896), pioglitazone, rosiglitazone, and glyburide.
* **Excluded from chi-square inference:** 13 low-frequency medication columns failed expected-frequency assumptions.

### Missing Clinical Measurements

* **Weight:** 96.8% missing.
* **Glucose serum/test:** 94.8% missing.
* **HbA1c:** 83.1% missing.

---

## 4. Data Preparation & Methods

* **Cohort & hospice handling:** Removed **1,652** mortality-related discharge encounters from the initial **101,766** rows; retained **771** hospice encounters (keep in mind that hospice care goals and competing mortality risks differ from standard inpatient care).
* **Feature & missingness handling:** Mapped coded admission/discharge IDs via `IDS_mapping.csv`, grouped ICD-9 diagnoses into nine clinical categories, encoded missing categoricals as `"Not recorded"` (kept distinct from observed clinical values), and dropped `examide`, `citoglipton`, and `medical_specialty` due to zero variance or heavy missingness.
* **Inferential & effect-size workflow:** Assessed variance homogeneity with Levene's test; applied Welch's *t*-test and Mann–Whitney *U* test for continuous/count variables and chi-square tests for categorical variables, paired with Cohen's *d*, rank-biserial *r*, and Cramér's *V* at nominal α = 0.05.

---

## 5. Limitations

* **Non-causal & historical:** Observational data from 1999–2008 may not reflect current clinical protocols, therapies, or healthcare systems.
* **Repeated encounters & bivariate scope:** Multiple encounters per patient introduce within-subject correlation, and single-variable tests do not adjust for confounders.
* **Unadjusted multiplicity & sparsity:** None of the 44 tests apply multiple-testing correction in Part 1, 13 rare medications were excluded from chi-square testing, and heavy missingness in weight, glucose, and HbA1c limits inference.
* **No individual prediction:** Part 1 measures group-level association rather than validated patient-level risk prediction.

---

## 6. Recommendations & Part 2 Roadmap

### Practical Follow-Up Areas

* Audit discharge workflows and post-acute follow-up for patients with frequent prior inpatient or emergency visits.
* Examine clinical complexity and care transitions across home, rehabilitation, and other inpatient discharge settings.
* Investigate inpatient insulin adjustments alongside confounding severity factors rather than treating regimen shifts as standalone causes.
* Address missingness in weight, glucose, and HbA1c where clinically relevant to improve downstream modeling data.

### Planned Part 2 Extensions

* Apply **Holm–Bonferroni** correction across the 44 hypothesis tests.
* Run **post-hoc pairwise comparisons** on significant multi-group variables.
* Fit **multivariable models** to test adjusted associations.
* Build and evaluate **logistic regression and machine-learning models**.
* Publish an interactive **Power BI dashboard** summarizing key cohorts and trends.

---

## 7. Quick Start

* Place `diabetic_data.csv` and `IDS_mapping.csv` in the repository root (sourced from the [UCI Diabetes 130-US Hospitals dataset](https://archive.ics.uci.edu/dataset/296/diabetes+130+us+hospitals+for+years+1999+2008) if not already present locally), then run:

```bash
git clone [https://github.com/umar-ramadan/diabetes-30day-readmission-analysis-part1.git](https://github.com/umar-ramadan/diabetes-30day-readmission-analysis-part1.git)
cd diabetes-30day-readmission-analysis-part1
pip install pandas numpy scipy matplotlib jupyter
jupyter notebook Diabetes_Readmission_Part1.ipynb
