# Requirements Traceability Matrix — Fictional OMS

**Version:** 0.1 | **Status:** Initial design traceability; execution status not assessed

| Requirement | Priority | Scenario IDs | Detailed test cases | Coverage note |
|---|---|---|---|---|
| FR-01 Customer eligibility | High | TS-001, TS-002, TS-003 | TC-001, TC-002 | Positive, inactive customer and mandatory data |
| FR-02 Product availability | High | TS-004, TS-005 | To be designed | Sellable and discontinued product |
| FR-03 Price calculation | Critical | TS-006, TS-007, TS-008, TS-009 | To be designed | Totals, promotion eligibility and boundaries |
| FR-04 Inventory validation | Critical | TS-010, TS-011, TS-012 | TC-003 | Available stock, oversell and concurrency |
| FR-05 Order creation | Critical | TS-013, TS-014 | TC-001 | Valid and invalid order submission |
| FR-06 Payment authorisation | Critical | TS-015, TS-016, TS-017 | TC-004 | Approval, decline and timeout |
| FR-07 Duplicate submission | Critical | TS-018, TS-019 | TC-005 | Idempotency and retry |
| FR-08 Order amendment | High | TS-020, TS-021 | To be designed | Eligible and prohibited states |
| FR-09 Order cancellation | High | TS-022, TS-023 | To be designed | Cancellation and lifecycle restriction |
| FR-10 Fulfilment progression | High | TS-024, TS-025 | TC-008 | Valid and invalid state transition |
| FR-11 Returns | High | TS-026, TS-027, TS-028 | TC-007 | Eligibility and partial return |
| FR-12 Refund processing | Critical | TS-029, TS-030 | TC-007 | Refund reconciliation and upper bound |
| FR-13 Role permissions | High | TS-031, TS-032 | TC-006 | Authorised and read-only user |
| FR-14 Audit history | High | TS-033 | To be designed | Change attribution and traceability |
| FR-15 Error handling | Critical | TS-034 | To be designed | No partial/orphan records after failure |
| NFR-01 Reliability | High | TS-035 | To be designed | Recovery after dependency failure |
| NFR-02 Data integrity | High | TS-012, TS-017, TS-019, TS-029, TS-034 | TC-003, TC-004, TC-005, TC-007 | Cross-service consistency |
| NFR-03 Access control | High | TS-031, TS-032 | TC-006 | UI and API permission enforcement |
| NFR-04 Observability | Medium / confirm | TS-033, TS-035 | To be designed | Correlation and diagnostic evidence |
| NFR-05 Usability | Medium / confirm | TS-003, TS-008, TS-016, TS-034 | TC-002, TC-004 | Validation and error messaging |
| NFR-06 Compatibility | To be confirmed | Not yet designed | To be designed | Requires agreed browser/device matrix |
| NFR-07 Performance expectations | To be confirmed | Not yet designed | To be designed | Requires measurable targets and separate test plan |

## Coverage interpretation

- **Scenario mapped:** At least one test scenario is linked to the requirement.
- **Detailed test case mapped:** A detailed procedure exists for at least one scenario.
- **To be designed:** Scenario exists, but detailed test case has not yet been written.
- **To be confirmed:** Requirement needs measurable acceptance criteria or stakeholder clarification.

## Traceability limitations

This matrix demonstrates design traceability only. It does not claim test execution, pass/fail status, defect closure or release approval. Update it as requirements change and detailed cases are added.
