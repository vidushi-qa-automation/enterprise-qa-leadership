# Requirements Analysis — Fictional Order Management System

**Version:** 0.1 | **Status:** Portfolio working draft

> Synthetic case study for learning and portfolio demonstration. These are not requirements from an actual employer or customer.

## 1. Business context

The OMS supports a customer placing an order through fulfilment and, where applicable, cancellation or return. The workflow interacts with customer, catalogue, inventory, payment, fulfilment and returns capabilities.

## 2. Stakeholders

| Stakeholder | Primary interest |
|---|---|
| Customer | Accurate order, price and status information |
| Product owner | Business rules and acceptance criteria |
| Order operations | Correct order lifecycle and exception handling |
| Inventory team | Accurate stock reservation and release |
| Payments team | Correct authorisation, capture, void and refund states |
| Fulfilment team | Valid allocation, dispatch and delivery transitions |
| QA | Risk coverage, evidence, defect visibility and release confidence |
| Engineering | Service contracts, resilience and data consistency |

## 3. Functional requirements

| ID | Requirement | Acceptance summary | Priority |
|---|---|---|---|
| FR-01 | Customer eligibility | Only active customers with required details can place orders | High |
| FR-02 | Product availability | Product details and sellable status are shown accurately | High |
| FR-03 | Price calculation | Total reflects item price, discount, tax and shipping rules | Critical |
| FR-04 | Inventory validation | Requested quantity cannot exceed available-to-promise stock | Critical |
| FR-05 | Order creation | Valid submission creates one uniquely identifiable order | Critical |
| FR-06 | Payment authorisation | Approved payment permits progression; declined payment does not | Critical |
| FR-07 | Duplicate submission protection | Repeated request does not create unintended duplicate orders or charges | Critical |
| FR-08 | Order amendment | Permitted changes are accepted only in eligible order states | High |
| FR-09 | Order cancellation | Cancellation follows state and policy rules and updates dependent records | High |
| FR-10 | Fulfilment progression | Status follows valid allocation, dispatch and delivery transitions | High |
| FR-11 | Returns | Eligible delivered items can be returned according to policy | High |
| FR-12 | Refund processing | Refund amount and status correspond to the approved return | Critical |
| FR-13 | Role permissions | Users can perform only actions permitted by their assigned role | High |
| FR-14 | Audit history | Material order and payment changes are attributable and traceable | High |
| FR-15 | Error handling | Failures do not leave inconsistent business state | Critical |

## 4. Non-functional and quality requirements

| ID | Requirement | Verification approach |
|---|---|---|
| NFR-01 | Reliability | Validate recoverable failures, retries and state consistency |
| NFR-02 | Data integrity | Compare related order, inventory and payment states |
| NFR-03 | Access control | Verify role restrictions at UI and API boundaries |
| NFR-04 | Observability | Confirm correlation/reference identifiers are available |
| NFR-05 | Usability | Check validation messages and key workflow clarity |
| NFR-06 | Compatibility | Agree target browser/device matrix before execution |
| NFR-07 | Performance expectations | Obtain measurable service-level targets before validation |

## 5. Business rules to confirm

These are assumptions for scenario design, not confirmed business policy:

1. An order must have at least one valid line item.
2. An order cannot become confirmed until required payment authorisation succeeds.
3. Inventory must be reserved atomically or through a controlled reservation process.
4. Repeated submission with the same idempotency key should not create a second order.
5. Cancellation eligibility depends on current order state and fulfilment progress.
6. Refund value cannot exceed the refundable amount for returned items.
7. Every material state transition should have an audit record.

## 6. Requirement ambiguities and stakeholder questions

| Topic | Question |
|---|---|
| Inventory | Is stock reserved at cart, order submission or payment approval? |
| Pricing | At what point is price locked? How are promotions combined? |
| Tax and shipping | Which jurisdiction and shipping rules determine the total? |
| Payment | Is authorisation synchronous? How are timeouts reconciled? |
| Retry | What is the idempotency-key scope and retention period? |
| Amendment | Which fields can change after confirmation? |
| Cancellation | What is the cut-off after allocation or dispatch? |
| Returns | Are partial returns and exchanges supported? |
| Refunds | Are refunds immediate or asynchronous? |
| Permissions | Which roles can override policy or approve exceptions? |

## 7. QA analysis notes

- Critical requirements are prioritised because failures can affect money, order integrity or the core purchase journey.
- Integration boundaries need explicit negative and recovery testing.
- Acceptance criteria must be clarified before a test case is baselined.
- Requirements, scenarios, test cases, defects and release evidence should remain traceable.
- A test pass rate alone cannot establish release readiness.

## 8. Next step

Convert FR-01 to FR-15 into positive, negative, boundary, permission, integration and recovery scenarios. Refine assumptions with stakeholder answers before treating the test design as final.
