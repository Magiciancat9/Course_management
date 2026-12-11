# Final Project Delivery evidence map — work item #127

**Prepared:** 2 December 2026 (Asia/Bangkok). **Reconciled:** 5 December 2026 (ICT).

**Purpose:** map the existing CoursePMS specifications and recorded execution evidence to the assessed Final Project Delivery PDF.

## Current evidence boundary

The baseline [traceability matrix](../../traceability.md) maps every `FR-01`–`FR-12`, `BR-01`–`BR-08`, and `NFR-01`–`NFR-05`. The [verification register](../deliverable-2/verification-register.md) maps the original Sprint 1 AC and all Sprint 2, Sprint 3, and UI acceptance criteria to named checks. The 26 November [release reconciliation](../deliverable-2/continuity-and-status.md) provides the earlier release history.

The current Final Delivery candidate is the reviewed #133 promotion to main on 4 December, including F-08. The release owner recorded the GCP rollout and matching health response in #129. FastTrack confirmed **Accepted with limitations** for the same commit on 5 December 2026 (ICT). [Release evidence #129](https://github.com/Magiciancat9/Course_management/issues/129) · [FastTrack decision #130](https://github.com/Magiciancat9/Course_management/issues/130#issuecomment-7440874658)

## PDF source and evidence map

| Final Delivery part | Canonical source to embed | Evidence available in the repository | Final-delivery addition / gate |
| --- | --- | --- | --- |
| **A — Final working product (35)** | [SRS](../../srs.md), [feature inventory](../../features.md), [feature contracts](../sprint-1/f01-auth-and-roles.md), [F-02/F-03 contract](../sprint-1/f02-team-and-proposal-workflow.md), [F-04](../sprint-2/f04-milestones.md), [F-05](../sprint-2/f05-submissions.md), [F-06](../sprint-2/f06-grading.md), [F-07](../sprint-3/f07-collaboration.md), [F-08](../sprint-3/f08-analytics-export.md) | A-01–04 use final-commit CI artifacts and identified FastTrack observations across all three sprints. Earlier feature ledgers provide context. | Check figure captions and page references when exporting the submission PDF. |
| **B — Process and team evidence (15)** | [Feature and change history](../../traceability.md#3-approved-changes-log), feature execution ledgers and linked PR/CI records | Issues/PRs #97, #116–#124 and their reviewed commits/run IDs | Select two substantive Issue/PR chains from different sprints; add actual TDD red/green evidence, review/integration/release history, each member's own contribution, and one AI-use declaration. See #131. |
| **C — Requirements and verification (20)** | [SRS](../../srs.md), [features](../../features.md), [System-Level SDS](../../system-sds.md), all feature contracts/AC/STS | [Final FR/BR/NFR matrix](../../traceability.md) and [per-AC register](../deliverable-2/verification-register.md) | Embed the reconciled matrix and source documents. Refresh appendix pagination before PDF submission. |
| **D — QA and Product DoD (20)** | [Part D report text](#part-d--qa-and-independent-uat), [change/defect register](../deliverable-2/change-defect-register.md), [final release evidence #129](https://github.com/Magiciancat9/Course_management/issues/129) | Exact-source CI, deployment, durable-data readback, FastTrack's accepted live and local result scope, and a [passing desktop Calc 25.2.3.2 check on synthetic CSV from the assessed exporter](https://github.com/Magiciancat9/Course_management/issues/129#issuecomment-7455379678) | Embed the summary and distinguish the desktop result, automated import, and FastTrack UAT evidence. |
| **E — Demo video (10)** | [Demo record and timestamp index](demo-record.md) | Joint recording of the assessed application with the student and instructor workflows | Embed the video title, deployed version, URL and timestamps in Part E. Retain the LEB2 receipt under #132. |

## Current assessed candidate from #129

| Field | Final assessed value |
| --- | --- |
| Immutable main commit | `c0ce30634df6dea5cc61c34e108c188287834078` via [PR #133](https://github.com/Magiciancat9/Course_management/pull/133) |
| Deployed application URL | [CoursePMS on Cloud Run](https://course-pms-859617270560.asia-southeast1.run.app/) |
| Cloud Run serving revision and traffic percentage | `course-pms-00016-t6m`, 100% at the 4 December deployment verification |
| Image digest and deployment run | `sha256:5c86816a5532c0a8ae3852616d7cad7a2a32d384283e2e21d42ce81564781886`, [run 47292004208](https://github.com/Magiciancat9/Course_management/actions/runs/47292004208) |
| Post-deployment health/readiness/build checks | Matching commit, database connected, application and Docker builds passed |
| Final regression results | 207 backend, 74 frontend, and 10 browser tests passed in the main deployment run |
| UAT and retest release identity | 35 Cloud Run subchecks on `course-pms-00016-t6m` and seven local backend subchecks on the same source. [FastTrack result record](https://github.com/Magiciancat9/Course_management/issues/130#issuecomment-7440654955) |

Use this commit in the PDF and demo while it remains the assessed candidate. If the release changes, refresh the deployment identity and the evidence for affected checks.

## Parts A and C PDF navigation

The 75-page working PDF after the FastTrack decision has Part A on pages 3–5,
Part C on page 7, and specification appendices S1–S14 on pages 13–75. In that
draft, S13 (baseline traceability) starts on page 61 and S14 (the per-AC
register) on page 67. Use these references for draft review. The assembled
submission should embed the reconciled SRS, inventory and matrix in this PR
and regenerate its navigation table after export.

## Selected Part A evidence

The selected figures come from GitHub Actions run 47292004208 on commit `c0ce30634df6dea5cc61c34e108c188287834078`. They show a synthetic CI database. FastTrack observations on the deployed release are cited independently for each applicable workflow.

| Evidence ID | Workflow and observed outcome | Source |
| --- | --- | --- |
| A-01 | Sprint 1 F-02/F-03, FR-02–05. The CI workflow started with a seeded team, submitted its proposal as Student and approved as Instructor. The figure shows approved status and the review decision. FastTrack independently created its own team and recorded roster and approval persistence plus the foreign proposal denial. | [CI proposal shown in the F-05 artifact](https://github.com/Magiciancat9/Course_management/actions/runs/47292004208/artifacts/15820392116); FastTrack FD-UAT-02/03, E-14–17. |
| A-02 | Sprint 2 F-05, FR-07, S2-F05-T11/T12. An approved team saved v1, reloaded, and saved v2. The figure shows the two retained entries. FastTrack separately observed both versions after reload. The BR-07 automated check rejected non-approved proposals with HTTP 409 and left the saved state unchanged. | [CI submission artifact](https://github.com/Magiciancat9/Course_management/actions/runs/47292004208/artifacts/15820392116); FastTrack FD-UAT-05, Cloud Run E-18 and local E-28. |
| A-03 | Sprint 3 F-07, FR-09, S3-F07-T08. An approved team assigned a task and moved it to Done. The assignee and version 3 survived reload. The CI browser case also checked that the foreign team's reads and write returned 403 and the saved task stayed unchanged. | [CI task artifact](https://github.com/Magiciancat9/Course_management/actions/runs/47292004208/artifacts/15820461052); FastTrack FD-UAT-07, Cloud Run E-21 and local E-29. |
| A-04 | Sprint 3 F-07/F-08, FR-10–12. FastTrack observed persisted outgoing peer evaluation and the instructor-only CSV baseline. Direct analytics role denials are reported in its local integration run. | FastTrack FD-UAT-08/09, Cloud Run E-09–11 and E-22, local E-30–31. [Recorded results](https://github.com/Magiciancat9/Course_management/issues/130#issuecomment-7440654955) |

## Part D — QA and independent UAT

The final candidate passed 207 backend, 74 frontend, and 10 browser tests plus the application and Docker builds on main. In CI, the monotonic timer ran from just before `docker run` to the first valid HTTP 200 response from `/api/health`. It recorded **357.88 ms**, within the NFR-05 limit of **10,000 ms**. After stopping the timer, the script separately checked database readiness at `/api/ready` and verified that `/` served the built client. Both checks passed. [CI startup measurement](https://github.com/Magiciancat9/Course_management/actions/runs/47292004208/artifacts/15820435973)

After rollout, the team recovered the saved synthetic team name, member count, and proposal state from the previous release through the authenticated Teams API. The release record retains automated Calc 26.8.3.1 import evidence for the live export and a synthetic fixture. On 6 December 2026, Pawarit completed the desktop GUI check in Calc 25.2.3.2 on synthetic CSV generated by the assessed exporter. The desktop check passed for 14-column alignment, Thai text, commas, quotes, embedded line breaks, formula-like text, and zero versus blank. FastTrack's independent UAT and retests are recorded below. [Release and automated import evidence](https://github.com/Magiciancat9/Course_management/issues/129) · [Desktop Calc evidence](https://github.com/Magiciancat9/Course_management/issues/129#issuecomment-7455379678) · [Main CI and deployment](https://github.com/Magiciancat9/Course_management/actions/runs/47292004208)

FastTrack returned `evidence_Fasttrack.zip` for the same source commit, dated 5 December 2026 (ICT). The follow-up `04-UAT-Evidence.zip` lists Supapanya and Atip together, and Tatchakorn confirmed that Atip reported participating alongside Supapanya. The findings CSV records Codex assistance for two retests. The 10 case IDs have 42 passing subcheck rows in total. The browser run `FASTTRACK-20261205-01` covers 35 rows on Cloud Run. The separate `FASTTRACK-20261205-BACKEND-01` run covers seven rows using disposable local PostgreSQL fixtures on the same source. Its six integration suites report 73 passing tests. [Original UAT record](https://github.com/Magiciancat9/Course_management/issues/130#issuecomment-7440654955) · [Attribution follow-up](https://github.com/Magiciancat9/Course_management/issues/137)

| Case | Requirement coverage in this return | Selected observed evidence | Source scope |
| --- | --- | --- | --- |
| FD-UAT-01 | FR-01, selected NFR-01 checks | Student and Instructor sign-in worked. Reload after logout returned to sign-in. | Cloud Run E-01–03 and E-13. Anonymous and revoked-session 401 in local E-25. |
| FD-UAT-02 | FR-02–03, full-team guard and duplicate-add observation | Roster persisted through 1/3, 2/3 and 3/3. Duplicate add was rejected. The full-team control was disabled and S4 stayed unassigned. | Cloud Run E-04 and E-13–15. Fourth-member 409 and roster bound (BR-02) in local E-26. |
| FD-UAT-03 | FR-04–05, selected BR-03–06 paths | Incomplete proposal and short feedback were rejected. Revision, resubmission and approval persisted. The foreign team received a proposal denial. | Cloud Run E-04 and E-16–17. |
| FD-UAT-04 | FR-06, selected NFR-01/02 checks | Draft reloaded for Instructor, remained hidden from Student, and appeared after publication. | Cloud Run E-05–06. Direct anonymous and Student restrictions in local E-27. |
| FD-UAT-05 | FR-07, BR-07, selected persistence checks | Both submission versions and their history persisted. The unassigned student saw the team prerequisite. | Cloud Run E-07 and E-18–19. Direct anonymous and unapproved-proposal restrictions in local E-28. |
| FD-UAT-06 | FR-08, selected role visibility | Draft grade and feedback persisted for Instructor. The owning student could read the grade after publication, and the other team could not see it. | Cloud Run E-07, E-20 and E-23. |
| FD-UAT-07 | FR-09, selected ownership and persistence checks | Task assignment, state and history persisted through reload. The foreign team could not select the synthetic team in the UI. | Cloud Run E-21. Forbidden task mutation and unchanged data in local E-29. |
| FD-UAT-08 | FR-10, self-rating portion of BR-08 | The eligible student's outgoing evaluation persisted after reload. Instructor could view it and the foreign student could not. | Cloud Run E-08 and E-22. Direct self-rating and ineligible-target denial in local E-30. |
| FD-UAT-09 | FR-11–12, selected NFR-01/02 checks | Analytics showed 1/4 submissions (25%) and 0 ungraded. Four CSV rows matched the supplied score/blank baseline. | Cloud Run E-09–11. Direct analytics and CSV denials in local E-31. |
| FD-UAT-10 | Supplementary UI checks | Keyboard focus, mobile width, navigation, and visible rejection feedback were observed. | Cloud Run E-04, E-07, and E-12. |

The two earlier verification blockers have passing retest evidence. **UAT-F01** concerned already-assigned starting accounts. With replacement fixtures, team creation and roster readback passed on Cloud Run. **UAT-F02** concerned the missing Analytics/CSV baseline. The baseline passed on the final Cloud Run release, and the direct permission assertions passed in the local run.

**FastTrack decision — Accepted with limitations.** Confirmed 5 December 2026 (ICT) for `c0ce306`. All 42 subchecks and both retests passed across the recorded runs. The CSV comparison found changes only in the Tester fields. The text summary also updated the decision and retained inconsistent sole-tester wording. The 11 December attribution clarification records **Supapanya and Atip as FastTrack testers** based on Tatchakorn's confirmation of Atip's participation. The result counts apply to the run as a whole. [Original acceptance decision](https://github.com/Magiciancat9/Course_management/issues/130#issuecomment-7440874658) · [Dated attribution clarification](https://github.com/Magiciancat9/Course_management/issues/130#fasttrack-tester-attribution-update) · [Evidence follow-up](https://github.com/Magiciancat9/Course_management/issues/137)

The two source archives are retained in the team's evidence folder.

| Archive | SHA-256 |
| --- | --- |
| Original `evidence_Fasttrack.zip` | `191d7ad24504c1991892a34c8efe15abd75bff169bc1c061e6d1280afa4b12c9` |
| Updated `04-UAT-Evidence.zip` | `9e16528e0cabfef577b9cde549ac21639fef4a7fc3268599924facc03308a978` |

## Closure checks for #127

- [ ] Confirm the full matrix still covers every baseline requirement and approved change.
- [ ] Confirm source documents are embedded, with readable page navigation and no link-only substitutes.
- [ ] Record status for F-01–F-08 and attach selected final-version evidence spanning Sprints 1–3, with feature/AC IDs and the exact source/run/release.
- [ ] Compare final NFR evidence with the defined targets. For NFR-05, retain the CI time from before `docker run` to the first valid `/api/health` response against the 10-second target. Use the defined access and persistence checks for the other relevant NFRs.
- [ ] Reconcile every final result with #129 and the independent UAT/retest record in #130.
- [ ] Keep unresolved, failed, skipped, and unexecuted work explicit.
- [ ] Obtain Pawarit's substantive review of the assembled matrix and evidence map.

**Status.** The candidate release, selected exact-commit CI screenshots, FastTrack's dated decision, and the demo record are available. The final PDF and LEB2 receipt are tracked under #132.
