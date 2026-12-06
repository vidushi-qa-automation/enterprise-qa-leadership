# Test Scenarios — Fictional Order Management System

**Version:** 0.1 | **Status:** Initial design; not executed

> Scenarios are designed against synthetic portfolio requirements. They are not execution results.

| Scenario ID | Requirement | Scenario | Type | Priority |
|---|---|---|---|---|
| TS-001 | FR-01 | Place order using active customer with complete details | Positive | P1 |
| TS-002 | FR-01 | Prevent order placement for inactive customer | Negative | P1 |
| TS-003 | FR-01 | Validate missing mandatory customer details | Negative | P1 |
| TS-004 | FR-02 | Display active product with current catalogue details | Positive | P1 |
| TS-005 | FR-02 | Prevent purchase of discontinued or non-sellable product | Negative | P1 |
| TS-006 | FR-03 | Calculate total with item price, tax and shipping | Positive | P0 |
| TS-007 | FR-03 | Apply eligible discount and calculate final total | Positive | P1 |
| TS-008 | FR-03 | Handle invalid, expired or ineligible promotion | Negative | P1 |
| TS-009 | FR-03 | Validate quantity and monetary rounding boundaries | Boundary | P1 |
| TS-010 | FR-04 | Place order when quantity is within available stock | Positive | P0 |
| TS-011 | FR-04 | Prevent order when quantity exceeds available stock | Negative | P0 |
| TS-012 | FR-04 | Handle two concurrent requests for the final available unit | Concurrency / integration | P0 |
| TS-013 | FR-05 | Create order with valid customer, line item and delivery details | End-to-end | P0 |
| TS-014 | FR-05 | Prevent order creation when cart has no valid line items | Negative | P1 |
| TS-015 | FR-06 | Progress order after successful payment authorisation | Integration | P0 |
| TS-016 | FR-06 | Keep order from confirmed state after payment decline | Negative / integration | P0 |
| TS-017 | FR-06 | Handle payment timeout without inconsistent order state | Recovery | P0 |
| TS-018 | FR-07 | Repeat submission with same idempotency key | Idempotency | P0 |
| TS-019 | FR-07 | Retry after client timeout and verify order/charge uniqueness | Recovery | P0 |
| TS-020 | FR-08 | Amend eligible order before fulfilment begins | Positive | P1 |
| TS-021 | FR-08 | Prevent amendment after prohibited lifecycle transition | Negative / state | P1 |
| TS-022 | FR-09 | Cancel eligible order and verify inventory/payment effects | End-to-end | P1 |
| TS-023 | FR-09 | Prevent cancellation after dispatch when policy disallows it | Negative / state | P1 |
| TS-024 | FR-10 | Verify valid allocation, dispatch and delivery transitions | State transition | P1 |
| TS-025 | FR-10 | Reject invalid or out-of-sequence status transition | Negative / state | P1 |
| TS-026 | FR-11 | Create return for eligible delivered item | Positive | P1 |
| TS-027 | FR-11 | Prevent return for ineligible order or item | Negative | P1 |
| TS-028 | FR-11 | Process partial return where only one line item is returned | Boundary / business rule | P1 |
| TS-029 | FR-12 | Verify refund amount and status for approved return | Integration | P0 |
| TS-030 | FR-12 | Prevent refund exceeding refundable amount | Negative / boundary | P0 |
| TS-031 | FR-13 | Verify authorised role can perform allowed order action | Access control | P1 |
| TS-032 | FR-13 | Verify read-only role cannot amend or cancel an order | Access control | P1 |
| TS-033 | FR-14 | Verify audit record for order and payment status changes | Auditability | P1 |
| TS-034 | FR-15 | Verify validation errors do not create partial or orphan records | Negative / integrity | P0 |
| TS-035 | NFR-01 / NFR-02 | Recover after dependent service becomes temporarily unavailable | Resilience / integration | P1 |

## Execution status

No scenarios in this document have been executed. Status is intentionally not shown as Pass or Fail until a real test environment, build and evidence are available.

## Test design coverage

The set includes happy-path and negative coverage, boundary and business-rule checks, state transitions, access control, integration, retry, idempotency, data consistency and auditability.

## Next refinement

Convert highest-risk scenarios into detailed test cases with preconditions, test data, numbered steps and expected results. Confirm open business rules before finalising expected behaviour.
