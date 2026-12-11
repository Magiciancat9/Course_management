# Final Delivery — F-04, F-06 and F-08 workflow evidence (work item 128)

Prepared 6 Dec 2026 ICT for Parts A/C. This handoff adds verified evidence
references and reconciles the [System-Level SDS](../../system-sds.md);
it does not change requirements, fixtures, or runtime code. The [original 3 Dec fixture plan](https://github.com/Magiciancat9/Course_management/blob/e28319874ec805b3386fab7ef853e775e4b9749f/docs/sprints/final-delivery/workflow-evidence.md) remains available as planning history, not execution evidence.

## Release and evidence identity

- **Reviewed staging:** F-08 was independently reviewed in [PR 124](https://github.com/Magiciancat9/Course_management/pull/124) and staged at `14178f1`. Those are implementation/history results, not final Cloud Run results.
- **Assessed source:** `c0ce30634df6dea5cc61c34e108c188287834078`, deployed on `course-pms-00016-t6m`. [Exact-source main CI](https://github.com/Magiciancat9/Course_management/actions/runs/47292004208) recorded 207 backend, 74 frontend and 10 browser checks passing. [Release evidence](https://github.com/Magiciancat9/Course_management/issues/129) records deployment and separate saved-team readback.
- **Independent results.** FastTrack accepted the assessed source with limitations. The run covered 35 deployed browser subchecks and seven same-source local PostgreSQL backend subchecks. The [final evidence map](evidence-map.md#part-d--qa-and-independent-uat) records the case-to-evidence mapping and the attribution of Supapanya and Atip from [#137](https://github.com/Magiciancat9/Course_management/issues/137).
- **Later serving build:** On 6 Dec 2026 at 10:26 ICT the public health response identified `9047723f311ba8dab44b6cbf637bd7054cfa2f3e` following [PR 134](https://github.com/Magiciancat9/Course_management/pull/134) and [its green deployment run](https://github.com/Magiciancat9/Course_management/actions/runs/47543905591). The [compare](https://github.com/Magiciancat9/Course_management/compare/c0ce30634df6dea5cc61c34e108c188287834078...9047723f311ba8dab44b6cbf637bd7054cfa2f3e) was documentation only. The public health check is not an authenticated data readback or an independent retest on the later revision.

## Selected workflow evidence for Part A

| ID | Role, setup and action | Verified result and boundary | Evidence |
| --- | --- | --- | --- |
| A-128-01 / F-04 | Instructor starts with a draft course milestone, reloads it, then publishes; Student checks the same course before and after publication. | FastTrack observed draft persistence, hidden draft for Student, and published visibility. Direct permission results are local, not Cloud Run. Main CI retained lifecycle, versioning and visibility tests. | FR-06; AC01–08; S2-F04-T07/T11; FD-UAT-04 E-05–06 (live), E-27 (local); [contract](../sprint-2/f04-milestones.md) |
| A-128-02 / F-06 | Instructor saves a grade/feedback draft for an existing submitted version, publishes explicitly; owning Student reloads, with foreign-team visibility checked separately. | FastTrack observed persisted draft for Instructor, visible published grade for the owner and no foreign-team grade. Main CI covered published-only visibility and stale-version behavior without claiming every role denial was independently tested on Cloud Run. | FR-08/BR-06; AC04–07/09; S2-F06-T04–T07/T10; FD-UAT-06 E-20/E-23 (live); [contract](../sprint-2/f06-grading.md) |
| A-128-03 / F-08 | Instructor selects CPE334 in Analytics & Export; capture the saved baseline before UAT writes; compare dashboard totals and downloaded gradebook with published grades. | Deployed baseline: 4 teams, 1 published milestone, 1 submission (25%), 1 graded and 0 ungraded submissions. Gradebook had four team/milestone rows: team 1 score 95, teams 2/3/5 blank (no saved submission or grade, not numeric zero). CI covers zero as a valid published grade separately. The direct endpoint denials were same-source local checks. | FR-11/FR-12; S3-F08-T04/T06–T09/T12; FD-UAT-09 E-09–11 (live), E-31 (local); [baseline handoff](https://github.com/Magiciancat9/Course_management/issues/130#issuecomment-7414416042); [contract](../sprint-3/f08-analytics-export.md) |

**Sprint 1 cross-check:** The [Final evidence map](evidence-map.md#selected-part-a-evidence) and
[traceability matrix](../../traceability.md) distinguish FastTrack sign-in/logout (FD-UAT-01),
team creation/roster reload (FD-UAT-02), and proposal transition/foreign denial
(FD-UAT-03). The browser full-team guard is not a direct server rejection;
the direct capacity check belongs to the same-source local run (E-26).

## Test files and evidence IDs for PDF assembly

- **F-04 / FD-F04-01–02:** [milestone integration](../../../server/tests/milestones.integration.test.ts), T01/T07, and [browser workflow](../../../e2e/sprint2-milestones.spec.ts), T11.
- **F-06 / FD-F06-01–02:** [grading integration](../../../server/tests/grading.integration.test.ts), T05/T07, and [browser workflow](../../../e2e/sprint2-grading.spec.ts), T10. [S2-F06-T02](https://github.com/Magiciancat9/Course_management/blob/c0ce30634df6dea5cc61c34e108c188287834078/server/tests/grading.integration.test.ts#L145) is the automated score-boundary check: it accepts scores 0 and 100 and verifies rejected values do not change saved data. The valid zero is a CI fixture, not the observed FastTrack grade of 95.
- **F-08 / FD-F08-01–03:** [analytics/export integration](../../../server/tests/analytics-export.integration.test.ts), T04/T06/T07/T09/T10, and [browser workflow](../../../e2e/sprint3-analytics.spec.ts), T12. The original planned three-team fixture is not the observed four-team baseline; FD-F08-03 remains open for interactive desktop import.
- For figures, the [Sprint 2 program artifact](https://github.com/Magiciancat9/Course_management/actions/runs/47292004208/artifacts/15820392116) and [Sprint 3 program artifact](https://github.com/Magiciancat9/Course_management/actions/runs/47292004208/artifacts/15820461052) are exact-source CI captures on synthetic data, not FastTrack or production screenshots.

## Part C integration and pending items

- Embed the [System-Level SDS](../../system-sds.md) and the F-04/F-06/F-08
  contracts referenced above. Keep the stable evidence IDs and use final PDF
  page numbers only after export, not the working draft's pagination.
- **Desktop CSV.** Pawarit's [Calc 25.2.3.2 GUI check](https://github.com/Magiciancat9/Course_management/issues/129#issuecomment-7455379678)
  passed on synthetic CSV from the assessed exporter. It covered 14-column
  alignment, Thai text, quoted punctuation/CRLF, formula-like text, and zero
  versus blank. [#129](https://github.com/Magiciancat9/Course_management/issues/129)
  separately records the automated Calc 26.8.3.1 import for the live export and
  the synthetic file.
- FastTrack's two findings were resolved by fixture correction or verification
  on the same assessed source, not a runtime fix. Do not mark a new-candidate
  UAT/retest as performed.
- Keep work item 128 open for independent evidence review and PDF embedding.
