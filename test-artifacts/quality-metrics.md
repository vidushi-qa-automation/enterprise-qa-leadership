# Quality Metrics — Definitions and Responsible Use

> All examples are illustrative. Metrics should be calculated from an agreed data source and interpreted in context; none of the example values represent employer results.

## Core metrics

| Metric | Formula / definition | What it helps answer | Caution |
|---|---|---|---|
| Requirement coverage | Requirements with mapped tests / in-scope requirements × 100 | Is planned scope represented in test design? | A mapped test does not guarantee adequate depth |
| Execution completion | Tests with a final execution status / planned tests × 100 | How much planned execution has a result? | Do not count blocked tests as passed |
| Pass rate | Passed tests / executed tests × 100 | What proportion of executed tests passed? | Always show failed, blocked and not-run counts beside it |
| Defect rejection rate | Rejected/invalid defects / total defects triaged × 100 | Is defect reporting actionable? | High or low values need investigation, not blame |
| Escaped defect count | Confirmed defects found after release in a defined period | What escaped pre-release controls? | Normalise by release size and severity where possible |
| Reopen rate | Reopened defects / defects marked resolved × 100 | Are fixes and verification effective? | Segment by component and root cause |
| Mean time to resolve (MTTR) | Average time from triage/acceptance to verified resolution | How quickly are defects resolved? | Segment by severity; averages can hide outliers |

## Illustrative execution snapshot

The following numbers are synthetic and exist only to demonstrate calculation.

| Status | Count |
|---|---:|
| Passed | 72 |
| Failed | 8 |
| Blocked | 5 |
| Not run | 15 |
| Planned total | 100 |

- Execution completion = (72 + 8 + 5) / 100 = **85%**
- Pass rate among executed tests = 72 / (72 + 8) = **90%**
- Blocked tests = **5**, reported separately
- Not-run tests = **15**, reported separately

A 90% pass rate alone is not a release recommendation. The failed scenarios, business criticality, blocked dependencies and residual risks must be reviewed.

## A useful QA status narrative

A concise status update should include:

1. Scope and build/environment tested.
2. Planned, passed, failed, blocked and not-run counts.
3. Open defects grouped by severity and business impact.
4. Critical workflows not covered or not completed.
5. Known environment/data limitations.
6. Residual risks and the decision or action required.

## Metric governance

- Agree definitions and data sources before reporting.
- Compare like-for-like releases and comparable scope.
- Avoid using test counts or pass rate as individual performance measures.
- Do not hide blocked or not-run tests inside a pass percentage.
- Pair quantitative indicators with defect examples and risk context.
- Keep synthetic portfolio data clearly labelled.
