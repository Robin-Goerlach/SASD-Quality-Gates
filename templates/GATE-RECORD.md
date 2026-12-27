# SQG decision record template

[Deutsch](GATE-RECORD.de.md) · [Gate model](../STANDARD.md)

**Status: informative template for the candidate.** Put the record in an existing issue, PR or release record. Link evidence and approvals already maintained elsewhere. Record only the fields needed to identify the decision, justify it and revisit it reliably.

## Short form

```text
Gate and subject (A/B/C, issue revision, integration or release candidate), use and scope:
Applicable rule/acceptance references and evidence links (criterion → result/limits):
Open or failed criteria, justified N/A, material residual risk or applicable exception reference:
Decision (PROCEED/HOLD/STOP), human decision owner and date, next step or recheck trigger:
```

For a step outside the actual workflow, record the reason it is inapplicable. If the approval is pending, record HOLD and name the expected decision owner. Keep recommendations and actual decisions distinguishable.

## Detail where needed

| Criterion and authority (source, revision and obligation) | Applicability and reason | Evidence (reference, method, exact state, environment, observed result and limits) | Status and disposition (PASS / FAIL / OPEN / N/A, owner and next step) |
| --- | --- | --- | --- |
| | | | |

- Decision scope and identity of the candidate. For reuse, link the prior evidence and record any relevant equivalence. Name any change that requires a recheck.
- Link the exception record under the governing rule, if applicable. It identifies criterion, scope, approval, safeguards and their evidence, residual risk, expiry or review trigger and follow-up. Keep the actual criterion status.
- Link the authorized human decision and required review. Record separately any pending release, deployment or other execution authorization.
