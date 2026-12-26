# Defect RCA Example — Duplicate Order After Retry

> **Illustrative scenario only.** This is a fictional example using synthetic data, not a defect from an employer or customer system.

## Defect summary

| Field | Example |
|---|---|
| Defect ID | OMS-DEF-014 |
| Severity | High |
| Area | Order submission / payment integration |
| Observed behaviour | A customer receives two order records after retrying a submission that timed out |
| Expected behaviour | A retry of the same logical submission must not create a second order |
| Customer/business impact | Potential duplicate fulfilment and payment reconciliation effort |

## Evidence to collect

- Correlation ID and request timestamps for the original submission and retry.
- Order IDs created by each request.
- Payment authorisation references.
- API response codes and timeout details.
- Application and integration logs around the event.
- Whether the client reused an idempotency key on retry.

## 5 Whys

1. **Why were two orders created?** The retry was processed as a new order request.
2. **Why was it treated as new?** The service did not identify the retry as the same logical transaction.
3. **Why was the retry not identified?** The idempotency key was missing or not consistently enforced.
4. **Why was this not detected before release?** Retry and timeout behaviour was not included in the critical order-submission test scenarios.
5. **Why was that coverage missing?** The integration test design focused on successful and explicit failure responses, but did not sufficiently model ambiguous outcomes such as a timeout after the server had committed the order.

## Root cause and contributing factors

**Likely root cause in this fictional scenario:** Idempotency was not enforced consistently for repeated order-submission requests.

**Contributing factors:**
- Timeout/retry behaviour was not represented in the risk-based test model.
- The test environment did not simulate a response timeout after successful server-side processing.
- Monitoring did not make duplicate logical submissions easy to identify.

The root cause should be confirmed with engineering evidence; the 5 Whys are a hypothesis-building technique, not proof.

## Corrective and preventive actions (CAPA)

| Action | Type | Owner (role) | Verification |
|---|---|---|---|
| Enforce idempotency-key handling at the order API boundary | Corrective | API engineering | Repeated requests with the same key return the same logical order |
| Add timeout-after-commit and retry scenarios | Preventive | QA | Automated integration tests cover ambiguous outcomes |
| Add duplicate-submission monitoring | Preventive | Platform engineering | Alert/dashboard identifies repeated logical submissions |
| Document retry contract for client teams | Preventive | API product owner | Contract and consumer guidance reviewed |

## Regression scenarios

1. Submit an order once with a unique idempotency key; verify one order is created.
2. Submit the same payload again with the same key; verify no second order is created.
3. Retry after a simulated client timeout that occurs after server commit; verify the original order is returned or discoverable.
4. Submit a genuinely new order with a different key; verify a new order is created.
5. Reuse a key with a materially different payload; verify the API follows the documented conflict behaviour.

## Closure criteria

- Root cause is supported by logs/code or a reproducible test.
- Corrective action is deployed and peer-reviewed.
- Regression scenarios pass in the target environment.
- Monitoring and operational guidance are updated.
- Residual risk and release decision are documented.
