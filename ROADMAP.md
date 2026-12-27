# SQG roadmap

[Deutsch](ROADMAP.de.md) · [Decision register](DECISIONS.md)

**Status: proposed work packages.** Each package needs its own applicable authorization. Illustrative scenarios exercise the draft logic. Practical adoption requires separate evidence.

| Package | Work and completion criteria | Dependency |
| --- | --- | --- |
| SQG-W01 · Initialization | Submit the bilingual draft, pinned boundary assessment, one usable template and both illustrative cases. Verify language pairs, source links, repository preservation and the PASS/FAIL/OPEN/N/A and decision paths. | Current initialization assignment |
| SQG-W02 · First pilot | Agree one low-risk, read-only CLI change with an existing issue or PR and clearly identified applicable rules. Capture the ordinary record first. Add the shortest SQG record that links that evidence. Stop after the first real integration decision or if its scope changes materially. Record the human decision, added time or effort, any evidence recaptured, and what the SQG record made easier or harder to decide. If an applicable check is unresolved, show the resulting disposition; use a labeled replay for a negative path if the actual change has none. | W01 review and SQG-D04 |
| SQG-W03 · Recovery rehearsal | Use one explicitly authorized change with persistent state and isolated, representative data. Trace existing evidence and test stale candidate evidence, failed or missing recovery and the evidence required to revisit the release decision. A real production deployment is outside this rehearsal. Retain the report, requirements baseline, environment, timings against the applicable thresholds and human disposition. | W02 findings and separate rehearsal authorization |
| SQG-W04 · Disposition | Compare both cases against their existing processes. Identify evidence reused, duplicate steps, missed risks and costs. Preserve useful practices and remove requirements for duplicate records. Record the SQG-D05 decision and, for proposed adoption, a scoped change proposal for review by the affected owners. | W02/W03 records and their review |

**Next package: SQG-W02.** A first pilot succeeds as an evaluation if the owner can see what the added record cost and whether it improved the decision. A decision to simplify or discontinue SQG is a valid result.
