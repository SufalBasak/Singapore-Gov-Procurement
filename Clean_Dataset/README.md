# Clean Dataset — Singapore Government Procurement (GeBIZ)

Generated reproducibly by running [`GeBIZ_Procurement_Cleaning_and_Analysis.ipynb`](../GeBIZ_Procurement_Cleaning_and_Analysis.ipynb) on [`Raw_Dataset/sg_government_procurement_gebiz.csv`](../Raw_Dataset/sg_government_procurement_gebiz.csv).

## Files in This Folder

| File | Rows | Purpose |
|---|---:|---|
| **`gebiz_procurement_awarded_clean.csv`** | **17,821** | **Primary analysis-ready dataset.** Valid awarded contracts only (real supplier, `awarded_amt > 0`, zero nulls, zero `"Unknown"`, zero `$0`, zero duplicates). |
| `gebiz_procurement_clean_all.csv` | 18,464 | Complete standardized dataset retaining every raw record with quality flags, canonical supplier names, ISO dates, and Singapore Fiscal Year features. |
| `gebiz_procurement_excluded_records.csv` | 643 | Audit trail of excluded rows: `639` `"Awarded to No Suppliers"` (`supplier="Unknown"`, `amt=0`) + `4` `"Awarded by Items"` with `$0` recorded, each with an `exclusion_reason` column. |
| `gebiz_data_quality_report.csv` | 14 | Before vs. after data quality metrics summary table. |
| `gebiz_agency_summary.csv` | 112 | Agency-level procurement summary (active agencies with valid awards). |
| `gebiz_supplier_summary.csv` | 6,144 | Canonical supplier-level procurement summary (deduplicated across whitespace/casing/punctuation variants). |

> **Row conservation check:** `17,821` (awarded clean) + `643` (excluded) = **`18,464`** (raw).

## Key Data Quality Findings & Actions Taken

- **Literal nulls / empty strings / exact duplicates:** `0` found in raw data.
- **Uncertain `"Unknown"` supplier + `$0` records (`639` rows):** 100% belong to `tender_detail_status == "Awarded to No Suppliers"`. Relabeled `"No Supplier Awarded"` in `clean_all` and separated into `excluded_records`.
- **Zero-amount real-supplier awards (`4` rows):** `ITE000ETT22000004` (×2), `SFA000ETT23000003`, `SSC000ETT25000002` — moved to `excluded_records` with `exclusion_reason`.
- **Nominal micro-value awards (`1,771` rows with `$0.01–$10`, incl. `1,294` exact `$1`):** Retained in `awarded_clean` (legitimate GeBIZ term/framework/unit-rate contracts) and flagged via `is_nominal_amount=True`. Filter `~df["is_nominal_amount"]` (leaving `16,050` substantive awards) when analyzing contract values or medians.
- **Agency formatting bugs (`396` rows):** Fixed double space in `Government Technology Agency (GovTech)` (`356` rows) and trailing tab `\t` in `Anglo-Chinese School (Independent)` (`40` rows).
- **Supplier whitespace & variants:** Cleaned `5` whitespace anomalies (merging `SUEZ (SINGAPORE) SERVICES PTE. LTD.`) and resolved `4` casing/punctuation variant groups via `supplier_name_canonical` (`6,152` raw → `6,151` cleaned → `6,147` canonical across all rows; `6,144` active in `awarded_clean`).
- **Description formatting & truncation:** Collapsed multiple internal spaces in `670` rows; flagged `5` rows hitting 500 characters (`is_desc_possibly_truncated=True`).
- **Non-standard interface `tender_no` (`709` rows):** `MHA000`/`HTX001` interface records retained and flagged (`is_standard_tender_no=False`).
- **Suspect cap value (`1` row):** `NEA000ETT23000064` (`SGD 999,999,999.00`) retained and flagged (`is_suspect_cap_value=True`).
- **Dates & Fiscal Years:** Converted locale-ambiguous `D/M/YYYY` strings to ISO `YYYY-MM-DD` and derived `singapore_fy` (`FY2021`–`FY2025`, Apr 1 – Mar 31).

## Quick Key Stats (`FY2021`–`FY2025`, Apr 2021 – Mar 2026)

- **Total awarded value:** SGD 123,821,872,771.73 (~SGD 123.82B)
- **Mean award (all valid):** SGD 6,948,087.80
- **Median award (all valid):** SGD 197,000.00 | **Substantive (`> $10`):** SGD 264,107.38
- **Spend concentration:** Top 1% of awards (178 contracts) = **52.12%** of total spend; Top 10% = **92.36%**.

## Column Guide (Row-Level Clean CSVs)

| Column | Type | Description |
|---|---|---|
| `tender_no` | string | Tender reference number |
| `tender_description` | string | Cleaned tender description |
| `agency` | string | Cleaned awarding government agency |
| `parent_agency_group` | string | Parent ministry / agency group (89 active / 90 total) |
| `award_date` | date (ISO) | Award date in `YYYY-MM-DD` format |
| `award_year`, `award_month`, `award_quarter` | int | Calendar date parts |
| `award_year_month` | string | `YYYY-MM` period key |
| `singapore_fy` | string | Singapore Fiscal Year (`FY2021`–`FY2025`, Apr–Mar) |
| `tender_detail_status` | string | GeBIZ award status |
| `supplier_name` | string | Whitespace-cleaned supplier name (`No Supplier Awarded` in `clean_all` for un-awarded rows) |
| `supplier_name_canonical` | string | Deduplicated uppercase canonical supplier name for analytics |
| `awarded_amt` | float | Contract award amount in SGD (2 decimal places) |
| `amount_tier` | string | Contract value band (`Nominal` through `Mega`) |
| `tender_suppliers_count` | int | Number of award rows sharing the same `tender_no` |
| `is_awarded` | bool | `False` for `Awarded to No Suppliers` |
| `has_valid_amount` | bool | `True` when `awarded_amt > 0` |
| `is_nominal_amount` | bool | `True` when `0 < awarded_amt <= 10` |
| `is_standard_tender_no` | bool | `True` for standard `^[A-Z0-9]{6}[A-Z]{3}\d{8}$` format |
| `is_desc_possibly_truncated` | bool | `True` when raw description length == 500 chars |
| `is_high_outlier_iqr` | bool | Linear IQR high outlier flag on substantive awards (> SGD 3.10M) |
| `is_high_outlier_log_iqr` | bool | Log10-IQR high outlier flag on substantive awards (> SGD 139.66M) |
| `is_suspect_cap_value` | bool | `True` for `awarded_amt == 999,999,999` |
| `amount_flag` | string | `substantive_gt_10`, `nominal_lte_10`, `no_award_zero`, `zero_amount_awarded`, or `suspect_cap_value` |
| `exclusion_reason` | string | *(Only in `excluded_records.csv`)* Exact reason row was excluded |

## Recommended Loading Snippet (Python / Pandas)

```python
import pandas as pd

# Primary clean awarded dataset
df = pd.read_csv("Clean_Dataset/gebiz_procurement_awarded_clean.csv", parse_dates=["award_date"])

# Optional: exclude nominal $0.01-$10 term/rate-card contracts for monetary modeling
df_substantive = df[~df["is_nominal_amount"]].copy()
```
