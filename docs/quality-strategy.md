# Quality Strategy — Fictional Order Management System

**Version:** 0.1  
**Status:** Draft portfolio artefact  
**System:** Fictional Order Management System (OMS)

## 1. Purpose

Define a proportionate, risk-based test approach for an order lifecycle that spans customer, catalogue, inventory, order, payment and fulfilment services.

This is a working strategy for a fictional portfolio scenario. It is not a production test plan or evidence of testing a real employer system.

## 2. Quality objectives

- Verify that critical order journeys work end to end.
- Detect data consistency and integration failures between services.
- Protect financial and inventory integrity.
- Check that validation, authorisation and error handling are predictable.
- Provide stakeholders with evidence-based release information.

## 3. Scope

### In scope

- Customer creation and validation
- Product search and price retrieval
- Inventory availability checks
- Order creation, amendment and cancellation
- Payment approval and decline handling
- Fulfilment status transitions
- Return initiation and refund status
- Role-based access to key actions
- API and UI integration behaviour

### Out of scope for the initial increment

- Performance benchmarking and capacity certification
- Penetration testing or formal security certification
- Real payment-provider certification
- Production data migration validation

Out-of-scope items require separate ownership and planning before a real production release.

## 4. Test levels and types

| Level / type | Intent | Example |
|---|---|---|
| Component | Validate an individual service or rule | Price calculation boundary values |
| API / integration | Validate contracts and service interactions | Order service handles inventory rejection |
| UI / end-to-end | Validate user-visible business journeys | User places an order and sees confirmation |
| Regression | Protect previously working critical behaviour | Re-run order and cancellation journeys |
| Exploratory | Investigate uncertain or high-risk behaviour | Retry after a payment timeout |
| Access-control checks | Verify role restrictions | Read-only user cannot cancel an order |

## 5. Risk-based prioritisation

**P0 — Critical:** Could cause financial loss, incorrect order state, material data corruption or a complete blocker to the core journey. Requires explicit test evidence and resolution or documented business acceptance.

**P1 — High:** A major workflow or integration is impaired, but a controlled workaround may exist. Must be reviewed at triage and release assessment.

**P2 — Medium:** Limited impact, edge-case issue or non-critical workflow degradation. Fix or defer with an owner and rationale.

**P3 — Low:** Cosmetic or low-impact issue with no material workflow consequence. Track and prioritise appropriately.

Severity describes impact; priority describes the order in which the team plans to address an issue. They should not be treated as interchangeable.

## 6. Test design approach

For each requirement or workflow:

1. Identify the user, business outcome and system boundary.
2. Map the normal journey and relevant state transitions.
3. Add negative, boundary, permission and recovery scenarios.
4. Identify data setup and dependencies.
5. Link scenarios to risks and requirements.
6. Define expected results before execution.

Use equivalence partitioning, boundary-value analysis, decision tables and state-transition testing where appropriate.

## 7. Test data and environments

- Use synthetic customer, product and payment data only.
- Keep test data identifiable and repeatable.
- Record environment, build/version and configuration for each execution cycle.
- Confirm service availability and integration dependencies before execution.
- Never place credentials, tokens or personal customer data in this repository.

## 8. Defect management

A useful defect report includes:

- Concise title and affected workflow
- Environment and build
- Preconditions and test data reference
- Reproducible steps
- Expected versus actual result
- Evidence with sensitive data removed
- Impact, severity, priority and workaround (if any)

Triage should confirm reproducibility, business impact, ownership, target fix and retest scope. Reopened defects should retain their history and be reassessed.

## 9. Entry and exit considerations

### Entry

- Scope and acceptance criteria are understood.
- Test environment and required integrations are available.
- Build is deployed and basic smoke checks pass.
- Test data and access are prepared.
- Known blockers and dependencies are documented.

### Exit

- Planned critical scenarios have execution results.
- Critical and high defects are resolved or have explicit documented disposition.
- Failed and blocked tests have owners and impact assessments.
- Regression scope is completed to the agreed level.
- Residual risks, limitations and workarounds are communicated.
- Business/release owner makes the final release decision.

A percentage pass rate alone is not sufficient evidence of release readiness.

## 10. Reporting

A concise quality update should include:

- Scope planned, executed, passed, failed and blocked
- Open defects by severity and age
- Critical journey coverage
- Environment/build details
- Key dependencies and residual risks
- Recommended next action and decision owner

Do not report synthetic or illustrative figures as actual execution results.

## 11. Assumptions and open questions

- Which system is the source of truth for inventory?
- Is payment authorisation synchronous or asynchronous?
- What are the allowed order state transitions?
- How are duplicate requests and retries handled?
- What are the refund and cancellation business rules?
- Which roles can amend, cancel or refund an order?

These questions must be resolved with product and engineering stakeholders before a real project test plan is baselined.
