# Detailed Test Cases — Fictional Order Management System

**Version:** 0.1 | **Status:** Designed, not executed

> Expected results follow explicitly stated portfolio assumptions. Adjust them if product owners confirm different business rules.

## TC-001 — Successful order creation

- **Scenario:** TS-013 | **Requirement:** FR-05 | **Priority:** P0
- **Type:** End-to-end / positive

**Preconditions**
- Customer is active and has valid required details.
- Product is sellable and stock is available.
- Payment test service is configured to approve the request.

**Synthetic test data**
- Customer: CUST-1001
- Product: SKU-1001
- Quantity: 1
- Payment profile: PAY-APPROVED

| Step | Action | Expected result |
|---|---|---|
| 1 | Sign in as an authorised customer | Customer session is established |
| 2 | Search for SKU-1001 | Correct product details and sellable status are displayed |
| 3 | Add one unit to cart | Cart contains one unit |
| 4 | Review price, tax and shipping | Breakdown and total are internally consistent |
| 5 | Submit order with valid delivery details | Submission is accepted |
| 6 | Complete approved payment authorisation | Payment status is approved |
| 7 | Open order confirmation | One unique order ID is shown with expected initial status |

**Evidence:** Build/environment, order reference, relevant UI/API response and correlated payment reference. Mask sensitive values.

## TC-002 — Reject inactive customer

- **Scenario:** TS-002 | **Requirement:** FR-01 | **Priority:** P1
- **Type:** Negative

**Precondition:** Customer CUST-INACTIVE-01 exists with inactive status.

| Step | Action | Expected result |
|---|---|---|
| 1 | Use the approved test setup for inactive customer | Access follows configured account policy |
| 2 | Attempt to submit an otherwise valid order | Order placement is rejected |
| 3 | Inspect order records | No confirmed order is created |
| 4 | Inspect response/message | Clear eligibility reason is returned without exposing internal details |

## TC-003 — Reject quantity above available stock

- **Scenario:** TS-011 | **Requirement:** FR-04 | **Priority:** P0
- **Type:** Negative / boundary

**Precondition:** Product SKU-LOW-01 has available-to-promise quantity 2.

| Step | Action | Expected result |
|---|---|---|
| 1 | Add quantity 2 to cart | Quantity is accepted |
| 2 | Change requested quantity to 3 | System identifies insufficient availability |
| 3 | Attempt order submission | Order is not confirmed |
| 4 | Inspect inventory and order state | No oversell or unintended reservation occurs |

## TC-004 — Verify payment decline handling

- **Scenario:** TS-016 | **Requirement:** FR-06 | **Priority:** P0
- **Type:** Negative / integration

**Preconditions:** Valid customer, product and stock are available. Payment test profile returns a controlled decline.

| Step | Action | Expected result |
|---|---|---|
| 1 | Submit a valid order | Order enters configured pending state |
| 2 | Trigger payment authorisation | Payment service returns a decline |
| 3 | Review order status | Order does not become confirmed |
| 4 | Review payment state | Declined state is recorded |
| 5 | Review inventory reservation | Reservation is released or handled per confirmed rule |
| 6 | Review customer message | Failure is communicated without exposing sensitive payment data |

## TC-005 — Prevent duplicate order on repeated submission

- **Scenario:** TS-018 | **Requirement:** FR-07 | **Priority:** P0
- **Type:** Idempotency / integration

**Precondition:** Valid order request is prepared and API contract defines an idempotency key.

**Synthetic key:** IDEMP-PORTFOLIO-0001

| Step | Action | Expected result |
|---|---|---|
| 1 | Submit valid order request with idempotency key | One order is created or accepted |
| 2 | Resubmit identical request with same key | Existing result is returned or duplicate is safely recognised |
| 3 | Query order records using test correlation reference | Only one order exists |
| 4 | Inspect payment test records | No duplicate charge/authorisation is created |

## TC-006 — Restrict order amendment for read-only role

- **Scenario:** TS-032 | **Requirement:** FR-13 | **Priority:** P1
- **Type:** Access control

**Preconditions:** Existing eligible order is available; test user has read-only role.

| Step | Action | Expected result |
|---|---|---|
| 1 | Sign in as read-only user | Session reflects read-only permissions |
| 2 | Open order details | Permitted order information is visible |
| 3 | Attempt amendment through UI | Action is unavailable or rejected |
| 4 | Attempt corresponding API action, if contract permits | Server rejects unauthorised action |
| 5 | Re-read order details | Order remains unchanged |

## TC-007 — Verify refund amount for partial return

- **Scenario:** TS-028 / TS-029 | **Requirement:** FR-11 / FR-12 | **Priority:** P0
- **Type:** Boundary / integration

**Preconditions:** Delivered order has two line items; return policy and proration rules are confirmed; payment test service supports refund simulation.

| Step | Action | Expected result |
|---|---|---|
| 1 | Initiate return for one eligible line item | Return request is created for selected item only |
| 2 | Submit return for approval | Return follows configured approval workflow |
| 3 | Trigger refund processing | Refund is requested for correct refundable amount |
| 4 | Inspect order and return details | Returned quantity and remaining lines are accurate |
| 5 | Inspect payment record | Refund status and amount reconcile with approved return |

**Note:** Exact refund calculation, tax and shipping treatment must be supplied by product owner; no formula is assumed here.

## TC-008 — Reject invalid order state transition

- **Scenario:** TS-025 | **Requirement:** FR-10 | **Priority:** P1
- **Type:** State transition / negative

**Preconditions:** Order exists in a known initial state; valid transition rules have been confirmed.

| Step | Action | Expected result |
|---|---|---|
| 1 | Retrieve current order state | Current state is returned accurately |
| 2 | Submit a transition that skips a prohibited intermediate state | Transition is rejected |
| 3 | Re-read order | Original valid state remains unchanged |
| 4 | Inspect audit/error information | Rejected transition is traceable and history is not corrupted |

## Execution record template

| Field | Value |
|---|---|
| Test case ID | To be filled |
| Build / version | To be filled |
| Environment | To be filled |
| Executed by | To be filled |
| Execution date | To be filled |
| Actual result | To be filled |
| Status | Not Run |
| Evidence reference | To be filled |
| Defect ID, if any | To be filled |

Do not mark a case Pass without execution evidence. Record Blocked separately from Failed and Not Run.
