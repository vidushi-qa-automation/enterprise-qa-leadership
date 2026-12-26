# Enterprise QA Leadership Toolkit

A practical portfolio project demonstrating how I would organise quality assurance for a fictional enterprise Order Management System (OMS).

> **Scenario notice:** The application, workflows, risks, sample defects, metrics and execution data in this repository are fictional and use synthetic examples. They do not contain employer or customer information.

## What this project demonstrates

- Translating business workflows into testable scope and acceptance criteria.
- Risk-based test planning across UI, API, integration and business-process boundaries.
- Requirement-to-test traceability and defect governance.
- Root-cause analysis using 5 Whys, contributing factors and corrective/preventive actions.
- Quality metrics that support decisions rather than reward test volume.
- Release-readiness communication with explicit risks, assumptions and exit criteria.

## Fictional system scope

The OMS covers customer management, catalogue and pricing, inventory, order placement, payment, fulfilment and returns. Failures at integration boundaries can affect revenue, customer experience and downstream operations.

| Area | Example capability | Example risk |
|---|---|---|
| Customer | Create and maintain customer accounts | Invalid or duplicate customer data |
| Catalogue | Search products and retrieve prices | Stale or incorrect pricing |
| Inventory | Check available-to-promise quantity | Overselling or incorrect stock |
| Order | Create, amend and cancel orders | Duplicate or inconsistent orders |
| Payment | Authorise or decline payment | Incorrect payment/order state |
| Fulfilment | Allocate, dispatch and track orders | Orders stuck or dispatched incorrectly |
| Returns | Initiate return and process refund | Incorrect refund or inventory adjustment |

## Project artefacts

### Strategy and analysis
- [Quality strategy](docs/quality-strategy.md)
- [Requirements analysis](docs/requirements-analysis.md)

### Test design and governance
- [Risk register](test-artifacts/risk-register.md)
- [Test scenarios](test-artifacts/test-scenarios.md)
- [Detailed test cases](test-artifacts/detailed-test-cases.md)
- [Requirements traceability matrix](test-artifacts/requirements-traceability-matrix.md)
- [Release-readiness checklist](test-artifacts/release-readiness-checklist.md)

### Leadership and continuous improvement
- [Defect RCA example — 5 Whys and CAPA](test-artifacts/defect-rca-example.md)
- [Quality metrics and interpretation](test-artifacts/quality-metrics.md)

## Working principles

1. Start with business-critical journeys, dependencies and failure impact.
2. Separate confirmed facts from assumptions and open questions.
3. Link requirements to risks, tests, defects and release decisions.
4. Record build, environment and evidence so results are reproducible.
5. Prioritise defects by customer/business impact, not by who found them.
6. Escalate unresolved critical risks before release decisions.
7. Treat release approval as a documented business decision informed by QA evidence—not as a guarantee of zero defects.

## Status

The repository contains strategy, analysis, test design, traceability and leadership artefacts. Additional examples are labelled as illustrative. No execution results are presented as real product test outcomes.

## Next improvements

- Add a small synthetic defect dataset and calculate selected quality metrics.
- Add an example test execution report with clear pass/fail/blocked definitions.
- Add API contract and idempotency scenarios.
- Review artefacts for consistency and maintainability.
