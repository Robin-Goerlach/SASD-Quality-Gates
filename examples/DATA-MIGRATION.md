# Worked example · persistent data migration

[Deutsch](DATA-MIGRATION.de.md) · [Decision record](../templates/GATE-RECORD.md)

**Status: illustrative dry run.** Candidate labels, fixture sizes, timings and decisions describe a fictional scenario. No product, migration, restore or production system was tested.

An application introduces a new unique external identifier. The deployable release changes the schema and backfills existing data. The example's existing product policy requires a documented and successful restore rehearsal for the release candidate on a representative isolated copy. The release scope is one deployment class with writes paused during the change. The service owner must see the exact backup restored, row count and representative record contents checked against the pre-change baseline, and the previous application usable within 15 minutes. New writes are paused before taking that backup.

| Local criterion | Gate and evidence planned |
| --- | --- |
| MIG-01 · Start with a defined migration contract | A · Record source and target schema, data invariants, unsupported upgrade paths, write freeze, abort conditions, operating responsibilities and the recovery plan. Confirm the pre-change application and database versions and how clean, legacy and interrupted states will be exercised. |
| MIG-02 · Safe integration | B · Review migration and deployment instructions. Test a representative copy with 500 synthetic records. Check identifiers and integrity on success, explicit rejection of duplicate legacy values before taking effect, injected interruption and safe retry or stop, as defined by the migration contract. Check app compatibility and obtain the product policy's review. |
| MIG-03 · Release recovery | C · For the identified artifact, rehearse upgrade and failure recovery using the planned backup, restore path and representative environment. Check the restored state independently, restart the previous app and exercise a critical read and write on the isolated copy. Retain the timing and scope limits. |

**A · PROCEED** in the illustrative record. The project owner authorizes implementation and isolated checks under MIG-01. **B · PROCEED** for merge only, under the example policy. The maintainer has accepted MIG-02 for the tested integration state. The merge does not trigger deployment in this example. The release recovery rehearsal remains due.

## Release decision dry run

| Candidate and observed evidence in the scenario | MIG-03 | C decision and disposition |
| --- | --- | --- |
| rc-1. Upgrade tests are green. A backup was created, but recovery was never attempted. | **OPEN** · required evidence missing | **HOLD**; the service owner calls for a restore rehearsal. |
| rc-1. Restore exits successfully, but the independent check shows only 499 of 500 records. | **FAIL** · demonstrated loss in the rehearsal | **HOLD**; preserve the adverse result, investigate and correct the recovery procedure. A successful command exit is insufficient. |
| rc-2. The recovery procedure and packaged migration have changed. The previous upgrade result has yet to be tied to the candidate or repeated. | **OPEN** · candidate has changed; preserve the rc-1 FAIL | **HOLD**; re-run affected migration and recovery checks on rc-2. A change of candidate does not grant clearance. |
| rc-2. In the example rehearsal, upgrade checks pass, all 500 records plus the specified record contents match the pre-change baseline after restore, and the previous app completes the critical read and write within 11 minutes total. | **PASS** · illustrated evidence for this candidate and deployment class | **HOLD** while the service owner reviews the complete C record, including candidate identity, remaining required checks and residual risk. |
| rc-2. The service owner accepts the documented scope and records approval after completing the other applicable release checks. | **PASS** within the stated scope | **PROCEED** for the specified release only. Deployment still follows the separate operating authorization, write freeze and abort procedure. |
| A rollout to a second deployment class is proposed with writes left enabled. The service owner rejects that proposal. | **OPEN** for the proposed class. The isolated write-freeze rehearsal does not cover it. | **STOP** for the proposed wider scope. Any reconsideration needs its own migration design, safeguards and recovery evidence. |

This decision path uses the existing recovery requirement and release record. There is no applicable waiver in the example policy. If the artifact, supported environment or recovery prerequisites change, reconsider the affected evidence before proceeding. A result on synthetic fixtures alone does not establish recovery in every production environment.
