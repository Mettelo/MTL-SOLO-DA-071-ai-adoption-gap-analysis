# Acceptance criteria

| Test | Pass condition | Evidence |
|---|---|---|
| T1 | Weighted rates stay in 0–100 | Record actual value, expected condition and evidence; pass/fail/blocked |
| T2 | no missing or suppressed estimate becomes zero | Record actual value, expected condition and evidence; pass/fail/blocked |
| T3 | compare only identical question and base | Record actual value, expected condition and evidence; pass/fail/blocked |
| T4 | check three values against the workbook | Record actual value, expected condition and evidence; pass/fail/blocked |
| T5 | no summed or unweighted sector benchmark. | Record actual value, expected condition and evidence; pass/fail/blocked |

| Gate | Pass condition |
|---|---|
| A1 | Approved public source edition and licence notice recorded; real data, no fabricated rows. |
| A2 | Exact cohort and field mappings documented; analysis reruns from original data and yields the same summary. |
| A3 | Required summary CSV includes `industry,base,wave,adoption_pct,benchmark_pct,gap_pp,suppression_flag` (unsupported optional values null with reason). |
| A4 | A ranked gap bar chart and a separate size breakdown or barrier chart; annotate base and suppression. Report figures agree with summary; charts label scope, periods and measures. |
| A5 | Three workshop discovery priorities with gap, uncertainty and proposed question; do not infer AI skill shortages or adoption causes from survey correlations. |
| A6 | Final submission and contribution disclosure complete; no raw or personal data published without permission. |

Failed material gates prevent sign-off. Blocked tests must state why; revise or constrain conclusion accordingly. Do not mark tests as passed in advance.