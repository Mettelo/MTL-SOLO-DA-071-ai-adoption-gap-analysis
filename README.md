# Business AI Adoption Gap Analysis

**MTL-SOLO-DA-071 · Mettelo Solo Project · Data Analytics · Beginner–Intermediate · 7–10 days (15–25 hours) · One participant**

## 1. What you are building

A regional business-support programme has capacity for three AI-readiness workshops but has no evidence of which sectors are least equipped to adopt AI.

**Decision owner:** Digital transformation programme manager at a fictional organisation.

**Commissioned decision:** Which three covered industries merit initial discovery workshops, based on reported AI uptake and the available evidence about barriers?

This is a simulated professional engagement using public data, not a real client commission. No paid tools, AI model or team is required. You are responsible for analysis, validation and recommendations; no production deployment.

## 2. Start here: get the data

**Download first:** [Data download and access guide](data/DOWNLOAD_GUIDE.md) — direct file links, alternate publisher routes, exact file choices, large-file handling and first data check.

- [Wave 159 XLSX (1.5 MB)](https://www.ons.gov.uk/file?uri=%2Feconomy%2Feconomicoutputandproductivity%2Foutput%2Fdatasets%2Fbusinessinsightsandimpactontheukeconomy%2Fbicswave159%2Fbicswave1592final.xlsx)
- [ONS dataset edition selector](https://www.ons.gov.uk/economy/economicoutputandproductivity/output/datasets/businessinsightsandimpactontheukeconomy)



**Official dataset:** [ONS Business Insights and Conditions Survey](https://www.ons.gov.uk/economy/economicoutputandproductivity/output/datasets/businessinsightsandimpactontheukeconomy)

Download Wave 159 (2 July 2026) XLSX; use the AI technology use questions and corresponding response/base tables. Read the companion article https://www.ons.gov.uk/businessindustryandtrade/business/businessservices/articles/artificialintelligenceinukbusinesses/2023to2026 .

**Required scope:** Wave 159 only; UK businesses within survey coverage; industries with a common size base, plus all covered businesses on the same base. Do not combine size margins with industry margins.

**Fields to locate:** industry; business size/base; answer category; weighted estimate (%); response count or suppression flag; survey wave. These are semantic labels unless literal column names are given; record the actual headings and source sheet in the manifest.

**Licence and attribution:** ONS Crown copyright / OGL 3.0 unless otherwise stated; cite ONS, wave and article; no respondent microdata. Do not commit downloaded raw data unless Mettelo has separately verified the file-level licence and permission. No personal data, scraping behind access controls or claimed client endorsement.

Read [data guidance](data/README.md) and [Getting started](project/GETTING_STARTED.md). Raw files are not included in this master repository.

## 3. Questions your work must answer

1. Which industries report the lowest comparable adoption?
2. How far below the common benchmark are they?
3. Which workshop discovery questions follow from available barrier evidence?

## 4. How to complete it

1. Extract only the AI question and matched base.
2. Record wording and weighted estimates. Filter eligible industry rows and same base.
3. Keep suppressed cells null. Compute pp gap, rank without averaging percentages.
4. Extract size breakdown separately if available. Compare barrier categories only on their own stated respondent base..

**First checkpoint:** A populated source manifest, a small filtered preview with field mapping and a manually calculated metric from the approved data. Tools: Excel/LibreOffice with pivot tables or Python pandas. See [local setup](project/LOCAL_BUILD_GUIDE.md).

## 5. What you must submit

| ID | Artifact | Required evidence |
|---|---|---|
| D1 | `data/metadata/SOURCE_MANIFEST.md`, `docs/01-discovery/requirements.md` | Exact files, source dates, scope, unit, cohort inclusion/exclusion, field mapping, licence, business question and stakeholder. |
| D2 | `analysis/analysis.sql`, `analysis/analysis.ipynb` or `analysis/analysis.xlsx` | Editable, repeatable preparation and calculation; retain raw data unmodified; document excluded and missing records. |
| D3 | `outputs/industry_adoption.csv`, `outputs/data_quality.csv`, `outputs/report.pdf` or editable report | Summary columns: industry,base,wave,adoption_pct,benchmark_pct,gap_pp,suppression_flag. Quality table: check, input count, retained count, excluded/missing count, reason, unit. A ranked gap bar chart and a separate size breakdown or barrier chart; annotate base and suppression. |
| D4 | `docs/03-validation/test_results.csv` | All 5 scenario-specific tests recorded with actual/expected, evidence and disposition. At least five traceable source spot checks; resolve material failures or explicitly block affected conclusions. |
| D5 | `docs/04-handover/recommendation.md` | Three workshop discovery priorities with gap, uncertainty and proposed question; do not infer AI skill shortages or adoption causes from survey correlations. Each recommendation links to a figure/table, scope, proposed next step, owner and measure to evaluate. |
| D6 | `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md` | Exact commit/tag, artifact links, reproduction instructions, limitations, assistance disclosure. |

## 6. How you know you have finished

- adoption rate = published weighted percentage reporting use of at least one AI technology
- gap (pp) = comparable overall rate minus industry rate
- eligible industry count
- barrier rate only where the relevant question and denominator are published

- Weighted rates stay in 0–100.
- no missing or suppressed estimate becomes zero.
- compare only identical question and base.
- check three values against the workbook.
- no summed or unweighted sector benchmark..

**Example (invented solely to demonstrate calculation):** Illustrative: overall 35%, sector 22% gives a 13 percentage-point gap, not a 13% relative gap.

Success means transparent, reproducible evidence, not a predetermined finding or achieved operational benefit. If a metric is unsupported, explain why and use the bounded fallback in the brief rather than fabricate results.

## 7. Detailed project pack

| Stage | Documents |
|---|---|
| Start | [Getting started](project/GETTING_STARTED.md) · [Business case](project/BUSINESS_CONTEXT.md) · [Project brief](project/PROJECT_BRIEF.md) |
| Data | [Data guide](data/README.md) · [Source register](data/SOURCE_REGISTER.md) · [Manifest](data/metadata/SOURCE_MANIFEST.md) |
| Build | [Build guide](project/LOCAL_BUILD_GUIDE.md) · [Deliverables](project/DELIVERABLES.md) · [Repository structure](project/REPOSITORY_STRUCTURE.md) |
| Review | [Acceptance criteria](project/ACCEPTANCE_CRITERIA.md) · [Success metrics](project/SUCCESS_METRICS.md) · [Rubric](project/ASSESSMENT_RUBRIC.md) · [Traceability](project/REQUIREMENTS_TRACEABILITY.md) |
| Submit | [Submission guide](submission/SUBMISSION_GUIDE.md) · [Final template](submission/FINAL_SUBMISSION.md) |

## 8. Submit your own work

Create a personal delivery repository named `MTL-SOLO-DA-071-<your-handle>` or the assigned Mettelo repository. Follow the [contribution standard](CONTRIBUTIONS.md). Invite the designated reviewer if required; do not publish restricted materials. Tag your reviewed commit `v1.0-mettelo-submission` and submit the URL. Do not submit work to this master challenge repository.

---
**Mettelo — Built for What's Next**
