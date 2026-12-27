# SQG decision register

[Deutsch](DECISIONS.de.md) · [Roadmap](ROADMAP.md) · [Source review](BOUNDARIES.md)

**Status: working register.** The 2026-12-27 choices below define the design of the initialization draft. Adoption requires a separate recorded decision.

| ID | Status | Decision or question | Rationale or evidence needed |
| --- | --- | --- | --- |
| SQG-D01 | Draft choice | Propose a common gate record for three change decisions. Reference the rules and evidence of the owning standards. | SDS already defines phase and release gates, RDS defines delivery criteria, and SHIS has a phase-specific review aid. A duplicate normative catalog or CI gate would create a second source of truth. |
| SQG-D02 | Draft choice | Start from the existing project baseline and adjust depth for the change. Use existing issue, PR or release records. | An additional profile taxonomy would overlap SDS/RDS and could obscure risk. The examples test when a compact record is enough and when it needs supporting evidence. |
| SQG-D03 | Draft choice | Separate criterion status, exceptions and human approval. | Green CI and a missing result need different treatment from an authorized decision or a demonstrated failure. Review the decision paths in both examples before evaluating tool support. |
| SQG-D04 | Owner decision pending | Authorize one bounded pilot, with a specific change, governing revision, human decision owner and explicit end point. | Compare the existing process with an SQG record. Count only incremental work, reused or repeated evidence, and clarification or blockers actually surfaced. |
| SQG-D05 | Owner decision pending | After the pilot, retain SQG as an informative shared record, pursue scoped adoption, or consolidate the material into an owning standard. Decide authoritative language, maintenance owner and precedence only if needed. | Compare evidence of benefit and overlap. Any binding proposal needs explicit scope, revision, effective date, transition, authority and an assessment of effects on the affected standards and products. |

Open issues about cross-standard authority, ownership of shared tooling and naming belong to SQG-D05. The initialization exercise addresses them through source references and a narrow pilot proposal.
