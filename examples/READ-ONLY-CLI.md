# Worked example · read-only CLI

[Deutsch](READ-ONLY-CLI.de.md) · [Decision record](../templates/GATE-RECORD.md)

**Status: illustrative dry run.** Issue, PR, revision labels, results and human decisions below are fictional. No utility was implemented or executed for this example.

An existing internal Python CLI counts exact `OK` lines in a local UTF-8 test report. The change adds support for reports with CRLF line endings. There is one maintainer, disposable fixtures, no network, no privileged access and no input writes. The repository has an existing issue, PR and test log. Its acceptance criteria govern this example. No SDS or RDS conformance is claimed.

## What goes in the existing records

**A · Issue example-12.** The maintainer authorizes CRLF support on Python 3.13 on Debian. Given `OK`, `ERROR`, `OK` with CRLF endings, expect count 2. Preserve count 2 with LF, exit nonzero with a diagnostic for a missing file, and leave the input untouched. Scope excludes new options, formats, supported platforms and distribution. The issue records expected behavior, risk and authorization. Illustrative decision on day 1: maintainer **PROCEED** for this change.

**B · Existing PR example-4, illustrative short record on day 2.**

```text
Scope: example-12, head cli-r2 on integration state cli-i2, Python 3.13/Debian.
Evidence: existing PR test log and diff review. Exact CRLF and LF counts both 2,
missing-file exit 1 with diagnostic and input bytes unchanged (PASS).
One maintainer reviewed scope and read-only behavior. Data migration N/A:
no persisted format or data changes. No open required checks,
exceptions or material residual risks within the stated test-report use.
Decision: PROCEED for this merge, maintainer, day 2. Recheck if the candidate changes.
```

**C · Inapplicable for this increment.** The work ends at merge in the internal repository. There is no package distribution, rollout or installation decision in scope. Any verification required before actual use remains relevant.

## Decision dry run

| Variation | Criterion status | Decision and next step |
| --- | --- | --- |
| The exact CRLF check was never run and the LF regression is green. | CRLF **OPEN**, LF **PASS** | **HOLD** B. Run the required CRLF check on the candidate. |
| The required CRLF check returns a count of 0. | CRLF **FAIL** | **HOLD** B. Fix, repeat the affected tests, and retain the original result. |
| Tests pass on cli-i2. An assistant posts a merge recommendation and the maintainer has yet to decide. | **PASS** for the listed tests | **HOLD** B. Await the human decision. |
| The authenticated maintainer approves cli-i2 under the existing rules. | **PASS** for the applicable criteria | **PROCEED** B for cli-i2. This changes neither scope nor authority for any later release. |

The existing issue and PR carry the scope, acceptance, evidence and decision. The SQG addition is the short reference to what was checked, for which state and who authorized the merge. If this were an expressly adopted RDS R1 pilot, the actual CORE/R1 pair would additionally govern the work and its delivery.
