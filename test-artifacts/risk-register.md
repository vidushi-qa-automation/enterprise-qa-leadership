# Initial Risk Register — Fictional OMS

**Version:** 0.1  
**Data:** Illustrative only; no production risks or test results are represented.

Scoring guide: likelihood and impact are each rated 1 (low) to 5 (high). The score is a simple prioritisation aid, not a statistically validated risk model.

| ID | Risk | Likelihood | Impact | Score | Initial response | Owner role |
|---|---|---:|---:|---:|---|---|
| R-01 | Inventory availability is stale when two users order the last item | 3 | 5 | 15 | Test concurrent reservation and stock update behaviour | Inventory / QA |
| R-02 | Payment timeout leaves order and payment states inconsistent | 3 | 5 | 15 | Validate timeout, retry, idempotency and reconciliation paths | Payments / QA |
| R-03 | Duplicate submission creates duplicate orders | 3 | 5 | 15 | Validate idempotency key and repeated-submit behaviour | Order service |
| R-04 | Price or discount is recalculated inconsistently across UI and API | 3 | 4 | 12 | Cover boundary values and compare authoritative totals | Catalogue / QA |
| R-05 | Cancellation is accepted after fulfilment has started | 2 | 4 | 8 | Validate allowed state transitions and role permissions | Fulfilment / QA |
| R-06 | Refund status is not synchronised with return status | 3 | 4 | 12 | Test partial/full returns and delayed refund updates | Returns / Payments |
| R-07 | Restricted user can perform an order amendment | 2 | 4 | 8 | Verify role matrix at UI and API boundaries | Identity / QA |

## Triage notes

- Reassess likelihood and impact when architecture, controls or operational evidence become available.
- Confirm whether a risk is mitigated, accepted, transferred or still open.
- Assign a named accountable owner during a real project; role labels here are illustrative.
- Link each risk to specific test scenarios and defects as the portfolio develops.
- Do not interpret the score as an automatic release decision.

## Next update

Add a linked test-scenario ID, mitigation status, review date and residual-risk rationale for each item in the next iteration.
