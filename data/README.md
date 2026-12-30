# Data acquisition and preparation

**Start with [Download and access guide](DOWNLOAD_GUIDE.md).** It contains direct/alternative source links and the data readiness gate.


**Official dataset:** [ONS Business Insights and Conditions Survey](https://www.ons.gov.uk/economy/economicoutputandproductivity/output/datasets/businessinsightsandimpactontheukeconomy)

Download Wave 159 (2 July 2026) XLSX; use the AI technology use questions and corresponding response/base tables. Read the companion article https://www.ons.gov.uk/businessindustryandtrade/business/businessservices/articles/artificialintelligenceinukbusinesses/2023to2026 .

**Required scope:** Wave 159 only; UK businesses within survey coverage; industries with a common size base, plus all covered businesses on the same base. Do not combine size margins with industry margins.

**Fields to locate:** industry; business size/base; answer category; weighted estimate (%); response count or suppression flag; survey wave. These are semantic labels unless literal column names are given; record the actual headings and source sheet in the manifest.

## Steps
1. Open publisher landing page, select the specified file and edition using its title; download locally.
2. Confirm the licence notice and read the publisher notes. Place only local unmodified files in raw/.
3. Fill [source manifest](metadata/SOURCE_MANIFEST.md) with source URL, edition, exact filename, sheet/table, actual field mapping, size, hash, acquisition date and licence.
4. Open preview; document grain, types, missingness, exclusions and units. Follow the approved scope and keep quality counts.
5. Save cleaned data locally in processed/; export summary and quality evidence to outputs/. Do not guess missing fields or substitute an unrelated dataset.

## Data governance
ONS Crown copyright / OGL 3.0 unless otherwise stated; cite ONS, wave and article; no respondent microdata. Do not commit downloaded raw data unless Mettelo has separately verified the file-level licence and permission. No personal data, scraping behind access controls or claimed client endorsement.

## Key validation
- Weighted rates stay in 0–100
- no missing or suppressed estimate becomes zero
- compare only identical question and base
- check three values against the workbook
- no summed or unweighted sector benchmark.