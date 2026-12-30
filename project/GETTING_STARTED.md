# Getting started — guided walkthrough

## Day 1: establish your workspace and decision
Read the [business case](BUSINESS_CONTEXT.md) and [brief](PROJECT_BRIEF.md). Create a delivery repository and clone it using GitHub Desktop or `git clone <your-delivery-repo-url>`. Copy the master templates without overwriting your existing work. Write one sentence answering what decision your analyst will support.

**Official dataset:** [ONS Business Insights and Conditions Survey](https://www.ons.gov.uk/economy/economicoutputandproductivity/output/datasets/businessinsightsandimpactontheukeconomy)

Download Wave 159 (2 July 2026) XLSX; use the AI technology use questions and corresponding response/base tables. Read the companion article https://www.ons.gov.uk/businessindustryandtrade/business/businessservices/articles/artificialintelligenceinukbusinesses/2023to2026 .

**Required scope:** Wave 159 only; UK businesses within survey coverage; industries with a common size base, plus all covered businesses on the same base. Do not combine size margins with industry margins.

**Fields to locate:** industry; business size/base; answer category; weighted estimate (%); response count or suppression flag; survey wave. These are semantic labels unless literal column names are given; record the actual headings and source sheet in the manifest.

Save the files locally in `data/raw/`. Open a small preview first; do not try to load a huge file into a spreadsheet. Record filename, URL, release, date acquired, original column headings, unit, and licence in [source manifest](../data/metadata/SOURCE_MANIFEST.md). If a source is revised, select the specified edition or document the replacement and compare scope before continuing.

## Days 2–3: profile and prepare
Use Excel/LibreOffice with pivot tables or Python pandas. Read publisher notes, inspect rows, identify header/footer and total rows (for published tables), create a field mapping for industry; business size/base; answer category; weighted estimate (%); response count or suppression flag; survey wave. Record the row grain and choose exactly the stated cohort. Keep the raw source unchanged and separate from your cleaned working table. Create a quality table with original, eligible, excluded and missing counts; for published tables count source cells/rows, not respondents.

## Days 4–5: compute your metrics
1. Extract only the AI question and matched base.
2. Record wording and weighted estimates. Filter eligible industry rows and same base.
3. Keep suppressed cells null. Compute pp gap, rank without averaging percentages.
4. Extract size breakdown separately if available. Compare barrier categories only on their own stated respondent base..

Pause and calculate one metric manually before charting. Illustrative: overall 35%, sector 22% gives a 13 percentage-point gap, not a 13% relative gap. Work from the actual data rather than the example.

## Day 6: build the charts
A ranked gap bar chart and a separate size breakdown or barrier chart; annotate base and suppression. Export the table to `outputs/industry_adoption.csv` with columns industry,base,wave,adoption_pct,benchmark_pct,gap_pp,suppression_flag. Provide titles, units, dates, denominator and labels; avoid visual ranking of suppressed/unsupported cells. A dashboard is optional; a clearly labelled editable analytical report is sufficient.

## Day 7: validate
1. Weighted rates stay in 0–100.
2. no missing or suppressed estimate becomes zero.
3. compare only identical question and base.
4. check three values against the workbook.
5. no summed or unweighted sector benchmark..

Complete [validation log](../docs/03-validation/test_results.csv) with actual and expected results. Re-run your calculations starting from the acquired files. If a required source is blocked, preserve the error and notify the reviewer rather than switching datasets without agreement.

## Days 8–10: communicate and submit
Three workshop discovery priorities with gap, uncertainty and proposed question; do not infer AI skill shortages or adoption causes from survey correlations.

For each finding state measure, period, comparison, source row/table, caveat and next step. Finish the [submission template](../submission/FINAL_SUBMISSION.md) and tag your final work. Ask a reviewer to reproduce one result from the instructions.

## Troubleshooting
- Blank or suppressed values are not zero: leave null and report exclusions.
- If a workbook has merged headings, inspect the table notes, then select the actual header row; do not import summary totals as detail.
- If totals disagree, check dimensions, duplicate keys, units, missingness and publisher rounding before presenting a result.
- If required denominators are unavailable, use the bounded fallback in the brief, and describe conclusions that are not supported.
- For Excel alternatives use [LibreOffice Calc](https://www.libreoffice.org/discover/calc/); for Python use [pandas IO](https://pandas.pydata.org/docs/user_guide/io.html), for SQL see [DuckDB import](https://duckdb.org/docs/stable/data/overview).