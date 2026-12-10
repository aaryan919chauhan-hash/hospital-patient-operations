# Hospital Patient Operations — Interactive Excel Dashboard

An interactive, chart-first Excel analytics dashboard designed to track hospital patient interactions, departmental workloads, SLA response thresholds, clinical communication styles, and patient sentiment across 100 structured clinical records.

![Dashboard Preview](assets/dashboard-preview.png)

## Key Features

* **Dynamic Multi-Filter Control Bar:** Filter the entire dashboard simultaneously by **Responsible Department**, **Quarter** (`Q1`–`Q4`), **Shift** (`Morning`, `Afternoon`, `Evening`), and **Priority Level** (`High`, `Medium`), or select `All` for full-dataset visibility.
* **Live KPI Scorecards:** Six formula-driven KPI cards automatically recalculate **Total Interactions**, **High Priority Cases**, **Negative Experience %**, **Avg Target SLA (Min)**, **Avg Dialogue Words**, and **Handover Compliance**.
* **8 Interactive Visual Charts:**
  1. **Department Workload by Priority Level:** Stacked horizontal bar chart comparing High vs. Medium priority cases across 9 hospital departments.
  2. **Monthly Interaction & Sentiment Trajectory:** Multi-series line chart tracking Total, Negative, and Neutral/Operational encounters from January to December.
  3. **Patient Experience Sentiment Share:** Doughnut chart displaying the share and count of Negative vs. Neutral experiences.
  4. **Priority Level Split:** Pie chart illustrating High vs. Medium urgency distribution.
  5. **Shift Workload Comparison:** Clustered column chart contrasting Morning, Afternoon, and Evening shift loads.
  6. **Day-of-Week Volume & Sentiment:** Clustered column chart highlighting Monday–Sunday interaction patterns.
  7. **Nurse Opening Styles:** Horizontal bar chart comparing total encounters against negative sentiment across communication opening styles.
  8. **Target Response SLA Across 20 Clinical Domains:** Full-width benchmark chart ranking all 20 clinical domains by target SLA minutes.
* **Decoupled Calculation Engine:** Separates raw data (`Patient_Data`), dynamic `COUNTIFS`/`AVERAGEIFS` aggregation tables (`Chart_Data_Engine`), dropdown lookup lists (`Lookup_Lists`), and the presentation layer (`Visual_Charts_Dashboard`) for clean maintainability.
* **Structured Excel Table & Conditional Formatting:** Formatted as a native Excel Table (`tblPatientData`) with frozen panes, filter dropdowns, priority/sentiment color rules, and SLA data bars—ready for native Excel Slicers.

## Workbook Architecture

| Worksheet | Purpose |
| :--- | :--- |
| `Visual_Charts_Dashboard` | Executive presentation layer featuring interactive dropdown filters, 6 live KPI cards, and 8 dynamic charts. |
| `Chart_Data_Engine` | Formula-driven aggregation engine (`COUNTIFS` / `AVERAGEIFS`) linking filter selections to chart data ranges. |
| `Patient_Data` | Source dataset (100 patient interaction records across 29 clinical, operational, and NLP attributes) formatted as an Excel Table. |
| `Lookup_Lists` | Hidden validation lists powering the interactive filter dropdown menus. |

## Dataset Overview

* **File:** `Hospital_100_Patients_ML_Dataset.csv`
* **Scope:** 100 patient interaction records (`PAT-001` to `PAT-100`) spanning 2026 (`Q1`–`Q4`), 9 hospital departments, 20 clinical domains, and 20 operational scenarios (e.g., *Delayed medication administration*, *Patient call-bell response*, *Fall-risk precautions*, *Handover information gap*).
* **Core Metrics:** `Priority_Level`, `Target_SLA_Minutes`, `Patient_Experience_Signal`, `Target_Is_Negative`, `Nurse_Opening_Style`, `Doctor_Opening_Style`, `Dialogue_Word_Count`, and `Structured_Handover_Flag`.

## Repository Structure

```text
├── Hospital_Patients_Visual_Charts_Dashboard-v2.xlsx   # Primary interactive Excel dashboard
├── Hospital_100_Patients_ML_Dataset.csv                # Raw hospital interaction dataset
├── hospital_dashboard_prompt_doc.pdf                   # Documentation, prompt & visual walkthrough
├── assets/
│   ├── dashboard-preview.png                           # Full dashboard screenshot
│   └── scenarios-table.png                             # Clinical scenarios filter preview
└── README.md
