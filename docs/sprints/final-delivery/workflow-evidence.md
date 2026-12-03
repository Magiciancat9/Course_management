# Final Delivery workflow evidence

Prepared 3 December 2026 (Asia/Bangkok) for [#128](https://github.com/Magiciancat9/Course_management/issues/128).
[PR #133](https://github.com/Magiciancat9/Course_management/pull/133) promotes
reviewed staging `bf4c05a` with a test-only fixture clock fix at `653ad3c`.
The [#129 release handoff](https://github.com/Magiciancat9/Course_management/issues/129)
will identify the serving commit, app URL, image digest and Cloud Run revision.
All deployed observations and screenshots below are pending.

## Synthetic setup

Use an isolated synthetic course with an instructor, a student on an approved
team and a student on a second team. Use only verified fixture accounts. Share
login details privately. Record the date/time, tester, serving commit and Cloud
Run revision for each observation. Retain screenshots and a brief expected
versus actual record by evidence ID. Redact credentials, tokens and identifiers
unrelated to the synthetic course.

| Evidence ID | Role and starting state | Actions and expected result | Planned capture |
| --- | --- | --- | --- |
| FD-F04-01 | Instructor, synthetic course, no test milestone | Save a draft with a future deadline, reload and retrieve it, then publish. The owning student can read the published milestone after a fresh sign-in. | Draft readback, published milestone and student view. |
| FD-F04-02 | Student and anonymous session, existing draft | Check that the student cannot retrieve the draft or write a milestone. Verify anonymous access is denied. | HTTP 404 draft read, 403 student write and 401 anonymous read. |
| FD-F06-01 | Instructor and owning student, a submitted version | Save an evaluation with score 0. Check that the student cannot read the draft, then publish and reload as the student. The published zero and feedback persist on that version. | Draft/publication states and student readback. |
| FD-F06-02 | Foreign-team student, published evaluation | Request the selected submission's evaluation. The backend denies access without returning feedback. | HTTP 403 with safe error response. |
| FD-F08-01 | Instructor, saved F-04 and F-06 fixtures, second current submission ungraded | Open the course analytics, reconcile totals, progress and the ungraded queue with the saved records, then download the gradebook. The published zero is a grade and the ungraded score stays empty. | Dashboard, underlying record counts and redacted CSV comparison. |
| FD-F08-02 | Student, same course | Check both analytics and gradebook endpoints. The service denies each request and returns no analytics or CSV. | HTTP 403 for both routes. |
| FD-F08-03 | Instructor export with synthetic Thai text, commas, quotes, line breaks and formula-like text | Import the same export in a named desktop spreadsheet app. Verify field boundaries, text rendering, formula neutralization and the distinction between zero and blank. | Application and version, import options, screenshot and actual outcomes. |

## FastTrack handoff for #129 and #130

**Status on 3 December 2026 at 23:20 Asia/Bangkok:** Final UAT setup is pending.
The [existing app](https://course-pms-859617270560.asia-southeast1.run.app/)
reported `dd9d85ac9f0f6b21f9503c1031173992fb69ce35` and database readiness.
Cloud Run reported `course-pms-00015-lrr` receiving 100% of traffic.
That is the Deliverable 2 candidate before F-08. [PR #133](https://github.com/Magiciancat9/Course_management/pull/133)
has passed regression and awaits independent review. Verify URL, source SHA or
tag, revision and traffic again after the new deployment.

| Fixture | Required verification on the serving candidate |
| --- | --- |
| Three unassigned Students | Verify fresh login, STUDENT role and no membership in the same designated synthetic course for each account. Reserve them for team-creation and membership cases. The previously used S1–S3 are excluded from this cohort. |
| Fourth unassigned Student | Verify the same starting state for a distinct fourth account if testing the three-member capacity limit. Without a fourth verified account, record capacity as SKIPPED and run the agreed duplicate-member rejection case separately. |
| Instructor and foreign-team Student | Verify both can sign in and see the designated course. Record the Instructor role and the foreign Student's distinct team. Confirm scope with the actual test records. |
| Peer Evaluation | Record the IDs of a published milestone at or past its deadline, a saved submission on the selected team, and at least two current teammates. Confirm both teammates can sign in and identify the same eligible milestone. |
| Analytics and CSV | Record the course and milestone IDs and the baseline timestamp. Sign in as Instructor, open **Analytics & Export**, and select the verified course. Count saved teams, published milestones, current submissions and published grades independently before comparing the dashboard and CSV. |

The shared handoff should contain the verified fixture aliases, roles, course
and starting memberships. Send login details separately in private. The course
name, milestone, account list and observed metrics are filled only after
verification on the serving release.

### Planned analytics baseline

For a course with exactly three teams and one published milestone, use one
current submitted version with published score 0, one current submission with
no published score, and one team with no submission. Expected values for that
fixture are 2/3 teams submitted (66.67%), one graded and one ungraded
submission, and three CSV data rows plus one header. Team A has score 0.
Team B has submission data and a blank score. Team C has blank submission and
score cells. Count CSV records with a parser or spreadsheet import so embedded
line breaks stay within their cells.

Capture the recorded starting values before FastTrack changes any data. If
the starting records differ from the proposed fixture, calculate new expected
counts from the actual saved records before comparing the dashboard and file.

### Proposed scope for write cases

Before inviting FastTrack to start write cases, confirm the exact synthetic
course and the record IDs they may change. Preserve the baseline records
used for peer and analytics checks. Let FastTrack create separately named
synthetic teams, proposals, milestones, submissions, grades and task updates
only in the named course and on fixture records explicitly listed in that
handoff. Use the peer-evaluation fixture for the designated peer case only.
After each successful write, reload or sign in again and verify the persisted
result. Record the case ID, affected record IDs, expected and actual result,
tester and serving release. Write-case authorization remains pending until
the course and allowed records are identified.

## Automated evidence for #127

| Feature | Contract | Tests to cite alongside deployed observations |
| --- | --- | --- |
| F-04 | [Milestone contract](../sprint-2/f04-milestones.md) | `server/tests/milestones.integration.test.ts` (S2-F04-T01 and T07), `e2e/sprint2-milestones.spec.ts` (T11). |
| F-06 | [Grading contract](../sprint-2/f06-grading.md) | `server/tests/grading.integration.test.ts` (S2-F06-T05 and T07), `e2e/sprint2-grading.spec.ts` (T10). |
| F-08 | [Analytics and CSV contract](../sprint-3/f08-analytics-export.md) | `server/tests/analytics-export.integration.test.ts` (S3-F08-T04, T06, T07, T09 and T10), `e2e/sprint3-analytics.spec.ts` (T12). |

Use [PR #133 checks](https://github.com/Magiciancat9/Course_management/pull/133/checks)
for pre-merge execution. Record final main regression and post-deploy checks
with their own run links and tested SHA. Link separately dated FastTrack UAT
and retests through [#130](https://github.com/Magiciancat9/Course_management/issues/130).
