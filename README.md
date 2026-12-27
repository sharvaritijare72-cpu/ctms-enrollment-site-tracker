# ctms-enrollment-site-tracker
End-to-end Clinical Trial Enrollment, Retention &amp; Site Performance Tracker built with Python (pandas/numpy), PostgreSQL (4-table relational schema), and Power BI (Clinical Teal &amp; Warm Amber theme).
# Clinical Trial Enrollment, Retention & Site Performance Tracker

An end-to-end clinical operations analytics project tracking **patient recruitment funnels, screen failure reasons, attrition/dropouts, GCP protocol deviations, and site query resolution SLAs** across a 4-table relational schema (**4 trials, 20 global sites, 2,800 screened subjects, and 650 protocol deviations**).

> **Note on Data:** Because patient-level site performance and protocol deviation logs are proprietary to sponsors and CROs, this project uses a **synthetic 4-table operational dataset** generated in Python (`generate_clinical_trial_data.py`) and modeled after real-world GCP/EDC clinical trial workflows.

---

## Dashboard Preview

### Page 1: Enrollment & Retention
![Enrollment & Retention Dashboard](assets/page1_enrollment_retention.png)<img width="1920" height="1020" alt="Enrollment   Retention" src="https://github.com/user-attachments/assets/64b28d54-dad7-4996-b35a-b4c4e47e51b5" />


### Page 2: Site Performance & Protocol Deviations
![Site Performance & Protocol Deviations Dashboard](assets/page2_site_performance.png)<img width="1920" height="1020" alt="Site Performance   Protocol Deviations" src="https://github.com/user-attachments/assets/bd777f20-4c63-4dd4-b20a-6b2f6614e57f" />


---

## Project Objectives
- **Simulate Relational Trial Data:** Generate realistic study-level, site-level, patient-level, and deviation-level records in Python (`pandas` & `numpy`).
- **Model in PostgreSQL:** Enforce foreign key integrity across `trials`, `sites`, `patients`, and `protocol_deviations` in `clinical_trials_db` with targeted performance indexes.
- **Track Operational KPIs:** Monitor enrollment vs. target, screen failure rate, dropout rate, major/critical deviation rate, and average query resolution turnaround (days).
- **Visualize in Power BI:** Build an interactive 2-page regulatory tracker with conditional formatting scorecards and a custom **Clinical Teal & Warm Amber** theme.

---

## Tech Stack
- **Python (`pandas`, `numpy`):** Synthetic relational dataset generation (`generate_clinical_trial_data.py`)
- **PostgreSQL (`psql` / pgAdmin):** 4-table schema creation, foreign key constraints, indexing, and analytical SQL queries (`create_clinical_schema.sql`, `clinical_trial_queries.sql`)
- **Power BI Desktop:** Star-schema data modeling, `_Measures` DAX table, Page Navigator, conditional formatting, and custom JSON theme (`clinical_teal_theme.json`)

---

## Data Model & Schema
Imported into PostgreSQL (`clinical_trials_db`) and modeled in Power BI with single-direction `1:*` relationships:
- `trials` (`trial_id` PK) `1 ──► *` `patients` (`trial_id` FK)
- `sites` (`site_id` PK) `1 ──► *` `patients` (`site_id` FK)
- `patients` (`patient_id` PK) `1 ──► *` `protocol_deviations` (`patient_id` FK)

---

## Key DAX Measures (`_Measures`)
- **Enrollment % vs Target:** `DIVIDE([Enrolled Patients], [Target Enrollment], 0)`
- **Screen Failure Rate %:** `DIVIDE([Screen Fails], [Total Screened], 0)`
- **Dropout Rate %:** `DIVIDE([Dropped Patients], [Enrolled Patients], 0)`
- **Major Deviation Rate %:** `DIVIDE([Major & Critical Deviations], [Total Deviations], 0)`
- **Avg Query Resolution Days:** Average `DATEDIFF(query_open_date, query_close_date, DAY)` for closed queries

---

## Visual Design System
Styled with a distinct **Clinical Teal & Warm Amber** palette (`clinical_teal_theme.json`):
- **Clinical Teal (`#0D9488`)** — Enrollment volume, positive data bars, on-target SLA
- **Deep Pine (`#134E4A`)** — Header bar, table headers, primary typography
- **Warm Amber (`#D97706`)** — Screen failure rate, moderate deviation risk, watch-zone SLA
- **Alert Rose (`#E11D48`)** — Dropout rate, critical deviations, overdue query SLA
- **Light Slate (`#F8FAFC`)** — Page canvas & alternate table rows

---

## How to Run Locally
1. Run `python scripts/generate_clinical_trial_data.py` to generate the 4 CSV files.
2. Execute `scripts/create_clinical_schema.sql` in PostgreSQL (`clinical_trials_db`) and import CSVs in parent-to-child order: `trials` → `sites` → `patients` → `protocol_deviations`.
3. Run `scripts/clinical_trial_queries.sql` to validate counts and site/trial KPIs.
4. Open `dashboard/clinical_trial_tracker.pbix` in Power BI Desktop and refresh the PostgreSQL connection if prompted.
