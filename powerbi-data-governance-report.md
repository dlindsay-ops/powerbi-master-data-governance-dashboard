# Material & Vendor Master Data Quality Dashboard (Power BI)

## Overview
An executive-ready Power BI dashboard built to monitor **Material & Vendor Master Data** health in a Canadian manufacturing and supply chain context. It gives a Data Governance Council an instant view of data quality across domains and provides Data Stewards with an actionable remediation queue—without overwriting raw audit records.

![Dashboard Overview](screenshots/dashboard_overview.png)

## Business Problem
Poor master data (duplicate SKUs, missing vendor assignments, invalid country codes, and stale records) leads to duplicate purchasing, ERP migration delays, customs holds, and unreliable spend analytics. This dashboard translates raw data-quality issues into clear accountability and prioritized cleanup.

## Data-Quality Rules Applied (Power Query)
Raw columns (`Country_Raw`, `Material Name_Raw`) are preserved for full audit traceability while automated flag columns evaluate every record across 5 governance dimensions:
- **Completeness:** Required fields (`Material Name`, `Vendor ID`, `Country`, `Unit of Measure`, `Data Owner`) must not be null or blank.
- **Uniqueness:** `Material ID` must be unique across active master records.
- **Validity:** `Country` must adhere to 2-letter ISO codes (`CA`, `US`, `MX`, `DE`, `CN`).
- **Standardization:** Trimmed whitespace, removed non-printing characters, and standardized capitalization across `Unit of Measure`, `Status`, and `Material Name`.
- **Timeliness:** Records not updated within the last 2 years are flagged for stewardship review.

## Key KPIs Tracked (DAX)
- **Overall Data Quality Score (`80%`):** Composite average across Completeness, Uniqueness, Validity, and Timeliness.
- **Completeness Rate (`83%`):** Share of records containing all required fields.
- **First-Time-Right % (`41.79%`):** Share of records passing all governance checks without intervention.
- **Duplicate Record Count (`40`):** Total rows sharing a non-unique `Material ID`.
- **Records Missing Data Owner (`18`):** Accountability gaps requiring immediate assignment.

## Dashboard Features
- **Executive KPI Banner:** At-a-glance scorecard for leadership reviews.
- **Data Owner Breakdown:** Clustered bar chart comparing *First-Time-Right* vs. *Flagged* records by owner.
- **Freshness Trend:** Clustered column chart highlighting technical debt by last updated year.
- **Interactive Filtering:** Top-right `Is_Flagged` tile slicer to isolate clean vs. flagged records dynamically.
- **Remediation Queue:** Actionable bottom table displaying exact `Material ID`, vendor, owner, and error flags for immediate follow-up.

## Screenshots
- **Executive Overview:** `screenshots/dashboard_overview.png`
- **Power Query Profiling (Optional):** `screenshots/power_query_profiling.png`
- **Filtered Flagged Queue (Optional):** `screenshots/filtered_view.png`

## Connection to Master Data Governance (SAP / MDG & GRC)
- **ERP / SAP S/4HANA & MDG Readiness:** Clean, standardized master data is a core prerequisite for SAP MDG migrations and automated procure-to-pay workflows. Unassigned records and repeat duplicates are escalated during Data Governance Council reviews, while routine defects are routed directly to domain Data Stewards.
- **GRC & Data Integrity:** Preserving raw audit columns alongside standardized reporting mirrors **CIA Triad (Integrity)** and audit-trail controls found in NIST and ISO 27001 frameworks—ensuring every critical asset has an assigned owner and verifiable lineage.

## Repository Contents
- `Master_Data_Quality_Dashboard.pbix` — Interactive Power BI Desktop report
- `canadian_master_data_messy.csv` — Sample dataset (280 rows with injected real-world quality issues)
- `screenshots/` — Dashboard screenshots
