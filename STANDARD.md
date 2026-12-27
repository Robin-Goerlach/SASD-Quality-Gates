# SQG gate model

[Deutsch](STANDARD.de.md) · [Boundaries and sources](BOUNDARIES.md) · [Record template](templates/GATE-RECORD.md)

**Status: CANDIDATE.** The identifiers A, B and C denote three decision points in this working draft. Existing project approvals and obligations retain their authority. The model can be exercised on one change at a time and revisited when the scope or evidence changes.

## What each gate decides

| Gate | Decision and subject | Questions for the decision |
| --- | --- | --- |
| A · Before implementation | May the described work start for the agreed use? Identify the issue, work agreement or requirements revision. | Is the objective clear, with explicit scope, exclusions and observable acceptance conditions? Are material architecture choices, interfaces, dependencies, security, privacy and other risks understood enough for this step? Who can authorize the work, and what evidence will the later decisions need? A separately scoped experiment can have its own decision with purpose, isolation, limits and a stop point. |
| B · Before merge | May the reviewed change enter the target branch or integration baseline? Identify the source revision, target and tested integration state whenever that state affects the result. | Does the actual change satisfy the applicable criteria, including failure paths and regressions? Have code, architecture, documentation, affected interfaces, compatibility, security and data changes been reviewed where relevant? Are required repository checks and reviews on the applicable revision present? |
| C · Before release | May the identified release candidate be distributed, installed or deployed in the stated environments? Identify the source and artifact or equivalent immutable deployment input. | Can users and operators install, use and support the candidate in scope? Is the required evidence available for compatibility, dependencies, security, migration and recovery? Do known issues, license information and release notes match what will be delivered? Which channel, audience and environment does the decision cover? |

Use the owning process for existing project-start, operational handover and retirement gates. For an internal one-off with neither integration nor distribution, record why B and C do not apply. Practical verification before intended use still follows the underlying work agreement and applicable rules. Internal distribution or a change to live systems can itself require release or operational approval.

## Choose the depth by change and consequence

Start from the project's applicable baseline. Use the existing SDS quality level and profiles, or the expressly adopted RDS CORE/profile revision where applicable. Keep applicable product, repository and external obligations visible. Consider data integrity and sensitivity, write access and privileges, exposed users and systems, dependencies and compatibility, blast radius, reversibility and the consequences of failure. Identify material uncertainty and resolve it or restrict the authorized scope. A small destructive change can require recovery evidence and independent review.

For a bounded change, a few lines in the existing issue or PR can link the necessary checks and approval. Add detail when the consequences, obligations or uncertainty call for separate evidence, a specialist or a recovery rehearsal. Reassess when scope, intended use, risk or governing rules change. A change in classification preserves existing findings and applicable requirements. SQG proposes no additional profile scale, numerical score or universal test count.

## Assess criteria and evidence separately

Pick each criterion from a named source and revision, including product acceptance criteria. State its authority and relevance to this decision. An informative or candidate check remains advisory unless separately adopted for the relevant scope. If applicable obligations conflict, identify the owners and escalate the affected decision until the conflict is resolved. Keep a recommendation and its rationale visible when it affects residual risk.

| Criterion status | Meaning |
| --- | --- |
| PASS | Sufficient evidence demonstrates the applicable criterion for the identified scope and state. |
| FAIL | Observed evidence shows the applicable criterion was not met. Record the finding and disposition. |
| OPEN | Applicability or sufficient evidence remains unresolved. State the reason, such as not run, blocked, inconclusive, inaccessible or stale, and the next step. |
| N/A | A known applicability condition is false. Record the concrete reason. |

Split a compound criterion when its parts have different results or applicability. Keep any known FAIL visible alongside OPEN subchecks. Track superseded evidence with its prior status. A reviewer can reuse an existing result when the criterion, scope, revision or demonstrated equivalence, environment and evidence remain suitable. A new source or target, rebuilt artifact, materially changed configuration, environment, obligations or expired exception can invalidate the affected evidence or decision. Assess the impact, mark the affected item OPEN when evidence becomes insufficient, and repeat the necessary checks. A successful retry alone is insufficient to resolve a prior unexplained failure.

Distinguish automated checks, manual expert review and empirical validation. Identify the method, tested state and environment, observed result and material limits. A successful CI job covers the checks it actually ran. A mock may suffice for a narrow technical claim, while native accessibility, actual deployment or empirical claims may require different evidence. Use access-controlled references for sensitive results and retain or replace evidence that expires before it is needed.

## Record the decision

Record one outcome for the applicable gate and specific subject:

| Decision | When to record it |
| --- | --- |
| PROCEED | The authorized human has reviewed the record, applicable mandatory criteria are satisfied or covered by valid authorized exceptions, and the remaining risk is acceptable for the recorded scope. |
| HOLD | Evidence, applicability, conflict resolution, remediation or an authorized decision is outstanding. Name the blocker and the next step. A ready recommendation can still await approval. |
| STOP | The authorized human rejects the proposed step or scope. Record the reason and any route to reconsideration. |

An exception is a separate disposition. Keep the actual FAIL or OPEN visible. Establish applicability and assess the known gap and its risk first. An exception can cover that criterion only where the governing rule expressly permits the specific departure and the proper authority approves it for this scope. Link the rule and approval, reason, safeguards and their evidence, residual risk, owner, expiry or review trigger, and planned closure. Required safeguards for the approved scope need sufficient evidence before proceeding. An expired or out-of-scope exception cannot support a decision. A restriction to a safe scope needs an explicit new assessment and preserves the earlier finding.

The responsible human records date, identity or role, subject, decision and bounds. A sole maintainer can decide within their authority if the governing rules allow it and required review conditions are satisfied. Agents and CI may provide evidence and a recommendation. Review and execution remain subject to the applicable approval and operational permissions. If a previously approved subject changes materially before execution, recheck the affected decision.
