# Local build guide

Recommended route: Excel/LibreOffice with pivot tables or Python pandas.

### Spreadsheet route (where suitable)
Download source; open in Excel or free LibreOffice Calc; make separate Raw, Mapping, Clean, Metrics and Checks tabs; filter the approved cohort; use named ranges/pivots or SUMIFS/COUNTIFS, calculated columns and explicit denominators. Save editable workbook to analysis/. Export CSV and PDF. For Parquet or large sources, use SQL first and import only the aggregate CSV.

### Python route
Install Python 3.11+ if needed; create virtual environment `python -m venv .venv`; activate on Windows `.venv\Scripts\activate` or macOS/Linux `source .venv/bin/activate`; `python -m pip install pandas openpyxl odfpy pyarrow matplotlib duckdb jupyter`. Use `pandas.read_excel(..., sheet_name=..., header=...)` (inspect header first) or `read_csv`, or DuckDB read_parquet. Record installed versions. Save notebook or script with relative file paths and execution order; avoid loading unnecessarily large inputs.

### SQL route
Use free DuckDB locally (CLI or Python package). Import appropriate CSV/Parquet with verified types; for XLSX/ODS export the selected table to CSV first while preserving the original. WHERE-filter scope before aggregating; use NULLIF for zero denominators. Export comparable grain to CSV. See https://duckdb.org/docs/stable/data/overview .

### Required steps
1. Extract only the AI question and matched base.
2. Record wording and weighted estimates. Filter eligible industry rows and same base.
3. Keep suppressed cells null. Compute pp gap, rank without averaging percentages.
4. Extract size breakdown separately if available. Compare barrier categories only on their own stated respondent base..

### Reproduce
Record exact command or workbook refresh sequence, source filenames, selected sheet/headers, environment, expected output paths and reconciled row count. A second person should be able to regenerate `outputs/industry_adoption.csv` without guessing.