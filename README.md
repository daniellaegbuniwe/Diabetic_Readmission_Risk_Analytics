# 🏥 Meridian Care Network: Diabetic 30-Day Readmission Risk & Staffing Analysis (1999–2008)

**Author:** Daniella Egbuniwe  
**Domain:** Healthcare Operations & Population Health  
**Tools:** Power BI Desktop, DAX, Power Query (M), Microsoft Excel, Microsoft Word  
**Dataset:** [UCI Diabetes 130-US Hospitals Dataset](https://archive.ics.uci.edu/dataset/296/diabetes+130-us+hospitals+for+years+1999-2008)  

---

## 📋 Executive Summary & Live Dashboard

At **Meridian Care Network**, 30-day hospital readmissions among diabetic patients have been rising. Because discharge teams previously treated every diabetic patient the same way at discharge, limited care-coordination time and budget were spread too thin across low- and high-risk patients alike.

By analyzing **99,343 eligible hospital stays** across 130 U.S. hospitals, I built an explainable **4-point Discharge Risk Score** and an interactive two-page **Power BI Dashboard** to help discharge planners spot high-risk patients before they leave the hospital and size care-coordination staffing dynamically.

* **Core Finding:** Targeting the **High-Risk Tier** (patients scoring **2 or higher** out of 4) captures **68.35% of all 30-day readmissions** (**7,733 readmissions**) while narrowing focus to **56.20% of total discharges** (**55,830 stays**).
* **Staffing Impact:** Focusing outreach exclusively on High-Risk discharges reduces care-coordination staffing demand by **~44%** compared to universal follow-up—requiring **7.67 FTEs** (vs. **13.6 FTEs**) at 15 minutes per patient, or **23.0 FTEs** (vs. **40.9 FTEs**) for extended 45-minute post-discharge case management.

🔗 **[Explore the Interactive Power BI Dashboard](https://app.powerbi.com/view?r=eyJrIjoiMzdiZTQ0OTItMWRkZi00ZDJmLWI1NjktMzEzNGQ1NDQ1Njc4IiwidCI6IjZmOTk4NzA1LTMzMGUtNDk4Yi1hZmEwLTJkN2ZjM2M3MTg2YSJ9)**  
📄 **[View Full Data Cleaning Log & Data Dictionary](./Data_Cleaning_Log_Daniella_Egbuniwe.xlsx)**  
📝 **[Read the One-Page Executive Memo](./Executive_Recommendation_Memo_Daniella_Egbuniwe.docx)**  

### 📊 Page 1: 30-Day Readmission Risk Identification
![30-Day Readmission Risk Identification Dashboard](images/dashboard_page1_risk_identification.png)

---

## 🎯 Business Context & Objectives

Hospital systems face financial penalties and strained bed capacity when patients return within 30 days of discharge. The **VP of Population Health** and **Hospital Discharge Planners** needed practical, plain-language answers to five operational questions:

1. **Baseline Performance:** What is our overall 30-day diabetic readmission rate?
2. **Patient Patterns:** How do readmission rates vary by age group, admission type, and length of stay?
3. **Key Risk Markers:** Which patient characteristics are most strongly associated with returning within 30 days?
4. **Simple Triage Rule:** Can we combine those patterns into a transparent High-Risk tier that a discharge planner can use on a busy Tuesday morning?
5. **Staffing & Workload:** How many Care Coordinators do we need if we target only the High-Risk tier instead of every diabetic discharge?

---

## 🧹 Data Overview, Cleaning & Key Variables

The raw dataset contains **101,766 inpatient hospital stays** across 50 variables, paired with a lookup file (`IDS_mapping.csv`) translating numeric codes into plain-English labels.

### Plain-English Data Preparation Summary
* **Counting Hospital Stays, Not Unique Patients:** Each row represents a single hospital visit (~69,960 unique patients averaging 1.42 visits each). Stay-level records were preserved because deduplicating patients would erase repeat hospital stays and distort true 30-day readmission rates.
* **Defining the 30-Day Target:** Only returns marked **`<30` days** were flagged as 30-day readmissions (`1`). Returns after 30 days (`>30`) and non-readmissions (`NO`) were coded as `0` so the rate was not artificially inflated.
* **Removing Ineligible Discharges (-2,423 rows):** Stays ending in death or hospice care (discharge codes `11, 13, 14, 19, 20`) were excluded because those patients cannot medically return for standard hospital readmission. Leaving them in would make the readmission rate look artificially lower.
* **Standardizing Missing & Coded Values:** Question marks (`?`) were replaced with `"Unknown"`, numeric IDs were standardized to whole numbers before joining lookup tables, and whitespace was trimmed to prevent duplicate categories.

### Row Count Reconciliation Table

| Pipeline Step | Starting Rows | Rows Removed | Ending Rows | Business & Technical Justification |
| :--- | :---: | :---: | :---: | :--- |
| **Raw Import** | 101,766 | 0 | 101,766 | Loaded `diabetic_encounter_raw.csv`. |
| **Exclude Deceased / Hospice** | 101,766 | **-2,423** | **99,343** | Removed expired/hospice discharge codes (`11, 13, 14, 19, 20`). |
| **Lookup Joins & Text Cleanup** | 99,343 | 0 | 99,343 | Joined admission/discharge mappings; standardized `?` to `"Unknown"`. |
| **Final Analysis Dataset** | **101,766** | **-2,423** | **99,343** | **100% verified encounter dataset ready for Power BI modeling.** |

### Summary of Core Analytical Variables
*To keep the data model fast and uncluttered, **26 active fields** were retained for reporting and **28 unused/sparse fields** (such as `weight`, `payer_code`, and individual drug dosage columns) were hidden. Full column-level audit rules and definitions are documented in [`Data_Cleaning_Log_Daniella_Egbuniwe.xlsx`](./Data_Cleaning_Log_Daniella_Egbuniwe.xlsx).*

| Field Name | Type | Description & Analytical Role |
| :--- | :--- | :--- |
| `30day_readmission` | Engineered Flag | Binary target (`1` = readmitted `<30` days, `0` = `>30` or `NO`). |
| `Risk Score` | Engineered Score | Additive `0–4` discharge risk rating based on 4 clinical/operational markers. |
| `Risk Tier` | Engineered Group | `High Risk Tier` (`Score >= 2`) vs. `Standard Tier` (`Score < 2`). |
| `number_inpatient` | Numeric | Number of inpatient hospital visits in the preceding year. |
| `time_in_hospital` | Numeric | Length of stay in days (also grouped into `1–2`, `3–6`, and `7+ Days`). |
| `num_medications` | Numeric | Distinct medications administered during the stay. |
| `admission_type_id` | Lookup Dimension | Admission urgency (`Emergency`, `Urgent`, `Elective`, etc.). |
| `discharge_disposition_id` | Lookup Dimension | Post-discharge destination (`Home`, `SNF`, `Home Health`, etc.). |
| `Diagnosis Band` | Engineered Group | Diagnostic complexity (`1–3 Low`, `4–6 Moderate`, `7–8 High`, `9+ Very High`). |

---

## 🚦 How the Discharge Risk Score Works

To keep triage fast and explainable at discharge, patients receive **1 point** for each of four observable risk factors (`0` to `4` points total):

| Risk Factor | Rule (1 Point Each) | Plain-English Rationale |
| :--- | :--- | :--- |
| **1. Prior Inpatient Visits** | `number_inpatient >= 1` | Patients hospitalized recently have the strongest pattern of returning within 30 days (>20% rate). |
| **2. Longer Hospital Stay** | `time_in_hospital >= 5 days` | Stays of 5+ days reflect higher clinical complexity and recovery needs. |
| **3. High Medication Load** | `num_medications >= 15` | Managing 15+ medications increases post-discharge confusion and adherence risk. |
| **4. Emergency Admission** | `admission_type_id = 1` | Unplanned emergency arrivals carry higher clinical instability than scheduled visits. |

* **High-Risk Tier (`Risk Score >= 2`):** Flagged for priority care-coordination outreach at discharge.
* **Standard Tier (`Risk Score < 2`):** Receives standard discharge instructions.

---

## 💡 Key Analytical Findings

1. **Overall Baseline Rate:** Out of **99,343** eligible diabetic stays, **11,314** resulted in a 30-day readmission—an overall baseline rate of **11.39%**.
2. **Age, Stay Length & Admission Type:**
   * **Age:** Readmission rates rise progressively across adult age groups, peaking in the **70–80** (**12%**) and **80–90** (**13%**) brackets.
   * **Length of Stay:** Stays of **5+ days** show a **13.2%** readmission rate, compared to **9.8%** for shorter stays under 5 days.
   * **Admission Type:** **Emergency admissions** carry a **12%** readmission rate and account for the largest total volume of returning patients.
3. **Strongest Individual Marker:** Having **at least one prior inpatient stay** showed the sharpest individual association with 30-day readmissions (exceeding **20%**).
4. **High-Risk Tier Performance:**
   * **High-Risk Tier (Score ≥ 2):** Accounts for **56.20%** of all discharges (**55,830 stays**) and captures **68.35%** of all 30-day readmissions (**7,733 readmissions**), with an elevated readmission rate of **13.85%** (~14%).
   * **Standard Tier (Score < 2):** Accounts for **43.80%** of discharges (**43,513 stays**) with a lower readmission rate of **8.23%** (~8%, **3,581 readmissions**).
5. **Bonus Insights (Diagnosis Complexity & Discharge Destination):**
   * **Diagnosis Depth:** Readmission rates climb steadily with diagnostic complexity—from **7.4%** (1–3 diagnoses) to **10%** (4–6), **11%** (7–8), and **12.6%** (9+ diagnoses).
   * **Discharge Destination:** Even when comparing patients with similar hospital stay lengths, discharges to **Skilled Nursing Facilities (SNFs)** and **Home Health Care** consistently show elevated readmission rates across short, medium, and long stays.

---

## 👩‍⚕️ Care-Coordination Staffing Simulator

Because the dataset does not include nurse outreach times, staffing requirements were modeled dynamically in Power BI using an interactive **Minutes Per Patient** What-If slider (`35 productive coordination hours/week` per FTE):

### 📊 Page 2: Care Coordination Staffing Model
![Care Coordination Staffing Model Dashboard](images/dashboard_page2_staffing_model.png)

| Outreach Scenario (What-If Setting) | Weekly High-Risk Stays | Weekly Hours Needed | Targeted High-Risk FTEs | 100% Coverage Benchmark | Staffing Saved |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Rapid Follow-Up (`15 mins/patient`)** | 1,074 stays/week | 268.42 hrs/week | **7.67 FTEs** | 13.6 FTEs | **~5.9 FTEs (-44%)** |
| **Extended Case Management (`45 mins/patient`)** | 1,074 stays/week | 805.26 hrs/week | **23.0 FTEs** | 40.9 FTEs | **~17.9 FTEs (-44%)** |

*Targeting the High-Risk Tier focuses staff on nearly **7 out of 10 returning patients** while cutting required coordination staffing by **44%** compared to un-stratified outreach.*

---

## ✅ Strategic Recommendations

1. **Embed the 4-Point Risk Flag into Discharge Workflows:** Automatically calculate and display the Risk Score (`0–4`) inside the Electronic Health Record (EHR) discharge summary so discharge planners can identify High-Risk patients before discharge.
2. **Focus Care Coordinators Exclusively on High-Risk Discharges:** Allocate dedicated outreach capacity (~**7.7 FTEs** for 15-minute rapid check-ins, or **23.0 FTEs** for 45-minute comprehensive medication reconciliation, home health scheduling, and 48-hour follow-up calls) to patients scoring **2 or higher**.
3. **Strengthen Post-Acute Handoff Protocols:** Implement structured warm-handoff checklists for discharges to **Skilled Nursing Facilities** and **Home Health agencies**, where readmission rates remain elevated regardless of hospital stay length.

---

## ⚠️ Limitations & Clinical Guardrails

* **Association, Not Causation:** Higher readmission rates in specific groups (such as longer stays or 15+ medications) reflect observed patterns in historical data—they do not prove that those factors directly *caused* the return visit.
* **Operational Triage, Not Diagnosis:** The Risk Score is a workflow prioritization tool designed to support—never replace—physician and nursing judgment. (Note: **31.65%** of 30-day readmissions still occur within the Standard Tier, so clinicians should retain override discretion.)
* **Historical Scope:** Data covers 1999–2008 across 130 U.S. hospitals; local risk cutoffs and outreach minutes per patient should be validated against Meridian Care Network's current EHR data during pilot rollout.

---

<details>
<summary><strong>📐 View Core DAX Measures Used in Power BI</strong></summary>

```dax
// Core KPIs
Total Encounters = COUNTROWS(diabetic_encounter_raw)
30Day Readmissions = SUM(diabetic_encounter_raw[30day_readmission])
30Day Readmission Rate = DIVIDE([30Day Readmissions], [Total Encounters], 0)

// Risk Stratification
Risk Score = 
  IF(diabetic_encounter_raw[number_inpatient] >= 1, 1, 0) +
  IF(diabetic_encounter_raw[time_in_hospital] >= 5, 1, 0) +
  IF(diabetic_encounter_raw[num_medications] >= 15, 1, 0) +
  IF(diabetic_encounter_raw[admission_type_id] = 1, 1, 0)

High Risk Encounters = CALCULATE([Total Encounters], diabetic_encounter_raw[Risk Tier] = "High Risk Tier")
High Risk Share % = DIVIDE([High Risk Encounters], [Total Encounters], 0)
High Risk Readmission Rate = CALCULATE([30Day Readmission Rate], diabetic_encounter_raw[Risk Tier] = "High Risk Tier")
% of Readmissions Captured = 
DIVIDE(
    CALCULATE([30Day Readmissions], diabetic_encounter_raw[Risk Tier] = "High Risk Tier"),
    [30Day Readmissions],
    0
)

// Staffing What-If Model
Weekly High Risk Encounters = [High Risk Encounters] / 52
Weekly Coordination Hours = ([Weekly High Risk Encounters] * [Minutes Per Patient Value]) / 60
Required Care Coordinators (FTE) = DIVIDE([Weekly Coordination Hours], 35, 0)
```
</details>

---

## 📁 Repository Structure & Deliverables

* [`README.md`](./README.md) — Executive summary, visual walkthrough, methodology, and recommendations
* [`Executive_Recommendation_Memo_Daniella_Egbuniwe.docx`](./Executive_Recommendation_Memo_Daniella_Egbuniwe.docx) — One-page executive memo for the VP of Population Health
* [`Data_Cleaning_Log_Daniella_Egbuniwe.xlsx`](./Data_Cleaning_Log_Daniella_Egbuniwe.xlsx) — Full Power Query transformation audit and complete 54-field data dictionary
* [`images/dashboard_page1_risk_identification.png`](images/dashboard_page1_risk_identification.png) — Page 1 Power BI dashboard preview
* [`images/dashboard_page2_staffing_model.png`](images/dashboard_page2_staffing_model.png) — Page 2 Power BI staffing simulator preview
* 🔗 **[Live Interactive Power BI Dashboard](https://app.powerbi.com/view?r=eyJrIjoiMzdiZTQ0OTItMWRkZi00ZDJmLWI1NjktMzEzNGQ1NDQ1Njc4IiwidCI6IjZmOTk4NzA1LTMzMGUtNDk4Yi1hZmEwLTJkN2ZjM2M3MTg2YSJ9)**
