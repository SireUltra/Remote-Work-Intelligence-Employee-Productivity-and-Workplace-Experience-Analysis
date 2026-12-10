# Dataset Wrangling & Standardization

This document provides an overview of the preprocessing, column harmonization, and structural alignment steps executed on the **2020** (`2020_rws.csv`) and **2021** (`2021_rws.csv`) Remote Working Survey datasets.

---

## 1. Objectives & Approach

Both surveys contained similar inquiries regarding remote work trends, demographics, productivity, and daily time allocation, but used highly divergent column-naming structures.

The pipeline was designed to:

1. **Retain Row Integrity:** Ensure no survey responses (rows) were dropped during alignment.
2. **Harmonize Schema Names:** Standardize target variables under concise, semantic names (fewer than 64 characters) across both datasets.
3. **Structurally Align:** Arrange both DataFrames into a mathematically identical sequence of columns, filling fields absent from either dataset with empty cells (`NaN`).

---

## 2. Standardized Schema (23 Key Features)

### Core Demographics & Identifiers

- `year`: Numeric survey indicator (`2020` or `2021`).
- `industry`: Standardized industry category.
- `metro_regional`: Location classification (metro vs. regional).
- `org_size`: Total employees in the respondent's organization.

### Remote Behaviors & Preferences

- `actual_remote_time_pct`: Realized remote working time proportion in the current period.
- `preferred_remote_time_pct`: Preferred remote working time proportion during the survey year.
- `actual_remote_time_last_quarter_2020`: Baseline remote proportion during winter/Q4 2020, critical for longitudinal comparison.
- `preferred_remote_time_post_covid`: Ideal remote work allocation once COVID-19 risk is fully mitigated.
- `worked_hybrid_same_day_past_6_months`: Indicator of splitting hours between office and remote workspaces on the same day.

### Perceptions, Collaboration & Satisfaction

- `productivity_remote_vs_office`: Subjective workspace productivity assessment.
- `recommend_remote_working_policy`: Propensity to recommend the respondent's workspace setup.
- `org_support_remote_work`: Level of support or encouragement received from management.
- `ease_of_collaboration_remote`: Ease of communicating with peers remotely.
- `satisfaction_employer_remote_policy`: Level of satisfaction with corporate remote arrangements.
- `perceived_employer_benefit`: View of whether remote arrangements are positive or negative for the organization.

### Daily Time Allocations (Remote vs. Office Day)

- `family_time_remote_day` / `family_time_office_day`: Daily personal/family time.
- `commute_time_remote_day` / `commute_time_office_day`: Time spent preparing/commuting.
- `work_time_remote_day` / `work_time_office_day`: Time spent working.
- `domestic_time_remote_day` / `domestic_time_office_day`: Domestic/caring responsibilities.

---

## 3. Critical Fixes & Resolutions

- **Duplicate Column Resolution (2020):** The 2020 dataset contained multiple columns matching the substring `industry`. The primary generic categorization was preserved as `industry`, while the secondary detail column was renamed `industry_detailed` to prevent naming conflicts.
- **Temporal Alignment:** The 2021 Q4-2020 reference question was correctly isolated and mapped to `actual_remote_time_last_quarter_2020`.
- **Empty Column Generation:** Structural gaps in the 2020 dataset, including `perceived_employer_benefit` and `satisfaction_employer_remote_policy`, were filled with NumPy `NaN` columns to guarantee a uniform schema.

---

## 4. Final Output Verification

- **Column Matches:** 100% identical column ordering across both standardized datasets.
- **`df1_clean.csv`:** Shape `(1507, 23)`.
- **`df2_clean.csv`:** Shape `(1512, 23)`.

The standardized outputs preserve the original response-row counts while providing a consistent 23-column structure for combined analysis and year-over-year comparison.
