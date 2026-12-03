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
