# 🏥 30-Day Hospital Readmission Risk Analysis Among Patients with Diabetes (Part 1)

## A Clustered-Data Analysis of 100,114 Inpatient Encounters Across 130 US Hospitals Using GEE in Python

- **Overall 30-Day Readmission Rate:** `11.34%`
- **Factors Tested:** `30`
- **Statistically Significant Factors:** `23` (`Holm-adjusted`)
- **Strongest Risk Factor:** `Previous Inpatient Admissions`
- **Tools:** Python (`pandas`, `NumPy`, `Matplotlib`, `Statsmodels`) in Jupyter Notebook
- **Data Source:** [UCI Machine Learning Repository — Diabetes 130-US Hospitals (1999–2008)](https://archive.ics.uci.edu/dataset/296/diabetes+130-us+hospitals+for+years+1999-2008)

<img width="1026" height="542" alt="part1_inpatient_readmission_rate" src="https://github.com/user-attachments/assets/99d164f7-be76-4623-8913-256a177d8194" />

## Business Problem
When a patient ends up back in the hospital within 30 days of discharge, both sides pay for it. Patients deal with extra medical bills, more time in a hospital bed, and added stress. Hospitals lose bed space, spend more on repeat care, and take a hit to their reputation and patient trust.

## Project Objective
This project looks at which patient, clinical, and hospital-history factors are linked to 30-day readmission across 100,114 hospital stays (70,439 patients, after excluding 1,652 stays that ended in death). Because many patients appear more than once, I used Generalized Estimating Equations (GEE) to account for repeat visits. The goal is to spot higher-risk groups so hospitals can improve discharge planning and follow-up care.

### Key Findings
1. **Previous Inpatient Admissions:** The strongest factor. Readmission jumps from **8.6%** among patients with `no previous admissions` (**reference category**) to **36.9%** among those with `5 or more` (**OR 6.25×**). `Modeled continuously`, each extra admission multiplies the odds by **1.34×**.
2. **Discharge Destination:** A major risk factor. Readmission jumps from **9.3%** among patients `discharged home` (**reference category**) to **36.7%** among those sent to `psychiatric units` (**OR 5.65×**) and **27.7%** for `rehabilitation facilities` (**OR 3.74×**). Patients discharged to `hospice/home` have much lower odds (**4.8%**, **OR 0.49×**).
3. **Previous Emergency Visits:** A strong utilization driver. Readmission jumps from **10.6%** among patients with `no prior ER visits` (**reference category**) to **31.0%** among those with `4 visits` (**OR 3.77×**) and stays high at **27.2%** for `5 or more` (**OR 3.14×**). `Modeled continuously`, each extra ER visit multiplies the odds by **1.16×**.
4. **Number of Diagnoses:** A clear clinical driver. Readmission jumps from **7.0%** among patients with `1–3 diagnoses` (**reference category**) to **12.7%** among those with `9 or more` (**OR 1.93×**). `Modeled continuously`, each additional diagnosis multiplies the odds by **1.10×**.
5. **Number of Medications:** A steady complexity marker. Readmission jumps from **7.6%** among patients on `1–5 medications` (**reference category**) to **13.2%** among those on `21–30` (**OR 1.84×**), before leveling off at **12.9%** for `31 or more` (**OR 1.79×**). `Modeled continuously`, each extra medication multiplies the odds by **1.02×**.
6. **Length of Stay:** A consistent hospital-stay driver. Readmission jumps from **9.3%** among patients staying `1–2 days` (**reference category**) to **13.7%** among those staying `7–8 days` (**OR 1.54×**), before plateauing at **13.4%** for `9 or more days` (**OR 1.50×**). `Modeled continuously`, each extra day multiplies the odds by **1.05×**.

- **Other Associated Factors (17):** `Outpatient visits`, `insulin`, `secondary diagnosis`, `additional diagnosis`, `max glucose serum result`, `lab procedures`, `diabetes medication prescribed`, `primary diagnosis`, `change in diabetes medication`, `number of procedures`, `race`, `admission type`, `A1C result`, `admission source`, `metformin`, `payer`, and `age group` are all statistically associated with 30-Day readmission (Holm-adjusted `p <= 0.021`; full details in the PDF report).
- **Non-Significant Factors (7):** `Gender`, `repaglinide`, `glipizide`, `pioglitazone`, `glimepiride`, `rosiglitazone`, and `glyburide` are not statistically associated with 30-Day readmission (Holm-adjusted `p >= 0.095`; full details in the PDF report).

<img width="1381" height="819" alt="part1_odds_ratio_ranking" src="https://github.com/user-attachments/assets/d7346e98-2e40-4ddc-853c-aa574530ba79" />


*Note: Only categories whose 95% CI excludes 1 are ranked; each OR uses its own reference group, and small groups (e.g., psychiatric discharge, n = 139) have wide uncertainty—so cross-factor comparisons are a guide only.*

## Project Files
1. **Full Project Report (PDF):** 41-page documented analysis with charts & tables — [View File](Diabetes_Readmission_Analysis_Report_part1.pdf)
2. **Jupyter Notebook (`.ipynb`):** Reproducible cleaning, EDA, and GEE code — [View File](https://github.com/umar-ramadan/diabetes-30day-readmission-analysis-part1/blob/main/Diabetes_Readmission_Analysis_Code_Part1.ipynb)
3. **Raw Data (`.csv`):** Original UCI Diabetes 130-US Hospitals dataset — [View File](https://github.com/umar-ramadan/diabetes-30day-readmission-analysis-part1/blob/main/diabetic_data.csv)
4. **Cleaned Data (`.csv`):** Processed encounter-level dataset used for analysis — [View File](https://github.com/umar-ramadan/diabetes-30day-readmission-analysis-part1/blob/main/cleaned_diabetic_data.csv)
5. **IDs Mapping (`.csv`):** File containing descriptions of the encoded columns (`admission_type`, `discharge_disposition`, `admission_source`) — [View File](https://github.com/umar-ramadan/diabetes-30day-readmission-analysis-part1/blob/main/IDS_mapping.csv)


<details>
<summary>Methodology</summary>

- **Data Cleaning:** Replaced missing markers (`?`, `None`) with clear labels, grouped ICD-9 diagnosis codes into 9 categories, decoded admission and discharge codes using `IDS_mapping.csv`, and removed 1,652 stays that ended in death, leaving **100,114** hospital stays from **70,439** patients.
- **Exploratory Data Analysis:** Checked distributions, missing values, and outliers (keeping realistic extreme values), and binned the 8 numerical variables into `_category` columns for summary tables and charts.
- **Statistical Modeling (GEE):** Ran univariable Generalized Estimating Equations (GEE) grouped by `patient_nbr` to handle repeat visits. I applied the **Holm correction** across all 30 tested factors to limit false positives. I also modeled the 8 raw numerical columns separately, as a supplementary analysis outside the correction.

</details>

<details>
<summary>Recommendations</summary>

1. **Previous Inpatient Admissions:** Record admissions in the past year. Start discharge planning early, consider a case manager, and book follow-up before discharge.
2. **Discharge Destination:** Use a written hand-over to each receiving service and review returns from rehabilitation, psychiatric, and other inpatient settings.
3. **Previous Emergency Visits:** Flag repeat emergency users, find out why they return, and link them to outpatient care.
4. **Number of Diagnoses:** Coordinate care across conditions with one discharge plan.
5. **Number of Medications:** Reconcile medicines, check for duplicates, and use teach-back with the patient.
6. **Length of Stay:** Check readiness for discharge and support needs after longer stays.

For the full list of recommendations covering all 23 significant factors (plus priority levels: Act, Consider, Monitor), see the PDF report (`Diabetes_Readmission_Analysis_Report_part1.pdf`, pages 38–39).

</details>

<details>
<summary>Limitations</summary>

- **Association only:** The results do not prove that any factor causes readmission.
- **One factor at a time:** Each factor was tested separately rather than in a single multivariable model, so sicker patients may overlap across multiple factors (like more admissions, meds, and diagnoses).
- **Old, US data:** The dataset covers 1999–2008 across 130 US hospitals, so it may not reflect current treatments or non-US health systems, including Nigeria.
- **Missing data:** Key fields like `A1Cresult` and `max_glu_serum` are mostly unrecorded, and `weight` and `medical_specialty` had to be dropped completely.

</details>

<details>
<summary>Next Steps</summary>

- **Multivariable GEE:** Fit a single multivariable GEE model to see which factors stay linked to readmission after accounting for the others.
- **Readmission prediction:** Build a model (such as logistic regression) for predicting readmission.
- **Exchangeable correlation check:** Re-run the models with an exchangeable correlation structure once the unstable ones are fixed, then compare.
- **Power BI dashboard:** Put readmission rates, high-risk groups, and recommendations on one screen for managers.

</details>

## Contact
**Nrs Umar Ramadan** — Healthcare Data Analyst  
- **Email:** [umarramadan206@gmail.com](mailto:umarramadan206@gmail.com)  
- **LinkedIn:** [Umar Ramadan](https://www.linkedin.com/in/umar-ramadan-b11a1a445)
