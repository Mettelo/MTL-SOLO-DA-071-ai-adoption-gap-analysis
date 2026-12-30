# Project brief — MTL-SOLO-DA-071

## Objective
Which three covered industries merit initial discovery workshops, based on reported AI uptake and the available evidence about barriers?

## Scope and data
**Official dataset:** [ONS Business Insights and Conditions Survey](https://www.ons.gov.uk/economy/economicoutputandproductivity/output/datasets/businessinsightsandimpactontheukeconomy)

Download Wave 159 (2 July 2026) XLSX; use the AI technology use questions and corresponding response/base tables. Read the companion article https://www.ons.gov.uk/businessindustryandtrade/business/businessservices/articles/artificialintelligenceinukbusinesses/2023to2026 .

**Required scope:** Wave 159 only; UK businesses within survey coverage; industries with a common size base, plus all covered businesses on the same base. Do not combine size margins with industry margins.

**Fields to locate:** industry; business size/base; answer category; weighted estimate (%); response count or suppression flag; survey wave. These are semantic labels unless literal column names are given; record the actual headings and source sheet in the manifest.

## Business questions
1. Which industries report the lowest comparable adoption?
2. How far below the common benchmark are they?
3. Which workshop discovery questions follow from available barrier evidence?

## Required output grain
`industry_adoption.csv`: industry,base,wave,adoption_pct,benchmark_pct,gap_pp,suppression_flag. Use one row per explicitly defined comparison group/period; add source sheet or record reference where needed. Include missingness and count reconciliation in a separate quality output.

## Analytical workflow
1. Extract only the AI question and matched base.
2. Record wording and weighted estimates. Filter eligible industry rows and same base.
3. Keep suppressed cells null. Compute pp gap, rank without averaging percentages.
4. Extract size breakdown separately if available. Compare barrier categories only on their own stated respondent base..

## Metrics
- adoption rate = published weighted percentage reporting use of at least one AI technology
- gap (pp) = comparable overall rate minus industry rate
- eligible industry count
- barrier rate only where the relevant question and denominator are published

## Required visualisations and decision
A ranked gap bar chart and a separate size breakdown or barrier chart; annotate base and suppression.

Three workshop discovery priorities with gap, uncertainty and proposed question; do not infer AI skill shortages or adoption causes from survey correlations.

## Out of scope
Production deployment, predictive modelling, collecting personal records, expanding to additional years without a documented need, or claiming causation. Wave 159 only; UK businesses within survey coverage; industries with a common size base, plus all covered businesses on the same base. Do not combine size margins with industry margins.

See [deliverables](DELIVERABLES.md) and [acceptance](ACCEPTANCE_CRITERIA.md).