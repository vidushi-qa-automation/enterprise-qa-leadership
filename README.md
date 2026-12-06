# Enterprise QA Leadership Toolkit

A practical portfolio project showing how I would organise quality assurance for a fictional enterprise Order Management System (OMS).

> **Scenario notice:** The application, workflows, risks and sample artefacts in this repository are fictional and use synthetic examples. They do not contain employer or customer information.

## Problem statement

An enterprise order workflow crosses several business capabilities: customer management, product and pricing, inventory, order placement, payment, fulfilment and returns. A defect at an integration boundary can affect revenue, customer experience or downstream operations.

This project demonstrates a risk-based approach to planning and communicating quality across that workflow.

## Project objectives

1. Translate business workflows into testable scope.
2. Prioritise testing by business impact and likelihood.
3. Make dependencies, assumptions and environment needs visible.
4. Define defect triage and release-readiness practices.
5. Communicate quality status without presenting test execution as a guarantee of zero defects.

## Initial deliverables

- [Quality strategy](docs/quality-strategy.md)
- [Risk register](test-artifacts/risk-register.md)
- [Release-readiness checklist](test-artifacts/release-readiness-checklist.md)

## Fictional system scope

| Area | Example capability |
|---|---|
| Customer | Create and maintain customer accounts |
| Catalogue | Search products and retrieve current prices |
| Inventory | Check available-to-promise quantity |
| Order | Create, amend and cancel orders |
| Payment | Authorise or decline payment |
| Fulfilment | Allocate, dispatch and track orders |
| Returns | Initiate a return and process a refund |

## Working principles

- Start with business-critical journeys and integration risks.
- Separate confirmed facts from assumptions and open questions.
- Use traceability from requirement to risk, test and defect.
- Record evidence and environment/build details for meaningful results.
- Escalate unresolved critical risks before release decisions.
- Treat release approval as a documented business decision informed by QA evidence.

## Current status

**Phase 1 — Foundation artefacts.** The initial scenario, quality strategy, risk register and release checklist are being established. Test cases and execution evidence will be added in subsequent iterations.

## Next increments

1. Add requirement-to-test traceability and detailed test scenarios.
2. Add sample defect reports and a triage workflow.
3. Add a test execution summary with clearly labelled synthetic results.
4. Review the artefacts against feedback and refine the approach.
