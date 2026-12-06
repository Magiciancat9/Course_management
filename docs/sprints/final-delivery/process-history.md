# Part B engineering process and contributions

**Issue #131.** The two reviewed chains below cover Sprint 2 and Sprint 3.
Review and merge times are in ICT. Both members' contribution statements
are drafts for their confirmation.

## Release history

| Sprint | Release and source | Evidence to embed |
| --- | --- | --- |
| 1 | `v1.0.0-sprint1` at `5979f5870e8e28277996dc3045cbf4be5f7236ad` | Original auth/team/proposal scope, followed by the relevant reviewed Lab 6 fixes and the approved Lab 7 review rule. [Release and change history](../deliverable-2/continuity-and-status.md) |
| 2 | `v1.1.0-sprint2` at `07ffd8f31c3d61d8d13d5217a1fde39628c6649a`, PR #119 | Main integration of milestones, submissions and grading with accepted release evidence. [Sprint 2 release](../sprint-2/accepted-release.md) |
| 3 | Combined RC `dd9d85ac9f0f6b21f9503c1031173992fb69ce35` via PR #123. Assessed candidate `c0ce30634df6dea5cc61c34e108c188287834078` via PR #133 on 4 December 2026. | F-07 entered the combined RC. F-08 entered main in #133 and was deployed on Cloud Run revision `course-pms-00016-t6m`. On 5 December, #134 reconciled the report specifications and evidence with that release. [Final release record](https://github.com/Magiciancat9/Course_management/issues/129) · [Documentation review](https://github.com/Magiciancat9/Course_management/pull/134) |

## B-01 · Sprint 2 F-04 milestones

| Stage | Recorded evidence |
| --- | --- |
| Requirement and contract | [Issue #94](https://github.com/Magiciancat9/Course_management/issues/94) covers FR-06, S2-F04-AC01–08. Pawarit approved the contract in PR #107 on 22 November at 18:46. The contract merged as `8eea6f0` before implementation. [Contract review](https://github.com/Magiciancat9/Course_management/pull/107#pullrequestreview-6012046519) |
| TDD RED | Test-only commit `18a1c0a` from 25 November at 13:08 contained nine milestone integration cases. The ledger records nine expected HTTP 404 failures because the endpoints were absent. The tests cover the draft/publication workflow and authorization, for example Instructor draft creation and rejection of Student writes. [F-04 contract and execution history](../sprint-2/f04-milestones.md) |
| GREEN and PR | On 25 November at 13:14, Pawarit's `2ccc0a3` added the milestone implementation. The final PR head `62c78847b3e54f664f5c14eb37924ea91869efcf` passed 54 backend, 26 frontend, and four browser tests in CI run 45562339654, starting 13:40. Branch `feat/94-f04-milestones`. [PR #116](https://github.com/Magiciancat9/Course_management/pull/116) · [GREEN CI](https://github.com/Magiciancat9/Course_management/actions/runs/45562339654) |
| Substantive review | Tatchakorn approved the final head at 13:44 on 25 November, with Codex assistance identified in the review. He recorded resolution of course-switch handling, conflict-version reconciliation, pagination, and Asia/Bangkok formatting. [Approval and findings](https://github.com/Magiciancat9/Course_management/pull/116#pullrequestreview-6053027540) |
| Integration and release | #116 merged to Sprint 2 staging at 13:46 on 25 November as `1b2f487c2c83103055fa3017e3a353befa2eba3f`. PR #119 brought milestones, submissions, and grading to the accepted Sprint 2 tag `v1.1.0-sprint2`. F-04 remained in the assessed candidate `c0ce306`. [Accepted Sprint 2 release](../sprint-2/accepted-release.md) |

## B-02 · Sprint 3 F-07 confidential peer evaluation

| Stage | Recorded evidence |
| --- | --- |
| Requirement and contract | [Issue #101](https://github.com/Magiciancat9/Course_management/issues/101) covers FR-10, S3-F07-AC07–12. The F-07 contract, including completion and confidentiality criteria, was reviewed in PR #107 before implementation and merged as `8eea6f0`. [Contract review](https://github.com/Magiciancat9/Course_management/pull/107#pullrequestreview-6012046519) |
| TDD RED | Test-only commit `bb32e5982cf916a1102c557087c15c02cf199c74` on 25 November at 20:03 specified the peer API behavior. The run recorded 179 existing backend passes and seven new failures for absent peer behavior. [RED CI 45619704492](https://github.com/Magiciancat9/Course_management/actions/runs/45619704492) |
| GREEN and PR | The first implementation `70beb09d0a190949ea4e914fc84a31195d828b4f` passed 192 backend, 63 frontend, and nine browser tests. Final head `57045b5f3490ff55e181c1ac0e8db9cdaacb69b9` passed 192 backend, 64 frontend, and nine browser tests on 25 November. Tatchakorn drove branch `feat/101-f07-peer-evaluation`. [First GREEN](https://github.com/Magiciancat9/Course_management/actions/runs/45621350347) · [Final-head CI](https://github.com/Magiciancat9/Course_management/actions/runs/45622442379) · [PR #122](https://github.com/Magiciancat9/Course_management/pull/122) |
| Substantive review | Pawarit approved the final head at 21:09 on 25 November after checking populated migration safety, eligible pairs, confidentiality, conflict recovery, and stale response isolation. The review records local disposable database verification separately from CI. [Approval and technical review](https://github.com/Magiciancat9/Course_management/pull/122#pullrequestreview-6059135358) |
| Integration and release | #122 merged to Sprint 3 staging at 21:10 on 25 November as `c35714dc7e9d7ca4e88ae5ab1d65fd3a8707c312`. PR #123 promoted the combined RC, and F-07 remained in the reviewed #133 assessed release. [F-07 execution ledger](../sprint-3/f07-peer-execution-evidence.md) · [Final candidate checks](evidence-map.md#part-d--qa-and-independent-uat) |

## Contribution statements and AI-use declaration

| Member | Contribution and AI use |
| --- | --- |
| **Tatchakorn Thamnimitr** | **Draft for confirmation.** I led the F-07 confidential peer evaluation work in #101 and PR #122, covering eligibility, saved outgoing feedback, and role-based visibility. I reviewed Pawarit's F-04 PR #116 and coordinated the FastTrack handoff and return for Final Delivery. I used Codex to assist with F-07 engineering, evidence organization, and the recorded reviews of #116 and #133. |
| **Pawarit Wongdaeng** | I led F-04 milestone management in #94 and PR #116, including the database migration, draft and publish workflow, and role checks. I reviewed the F-07 peer evaluation changes in PR #122, handled final release verification in #129, and reconciled the System-Level SDS and F-04/F-06/F-08 evidence in PR #136. I used AI assistance to organize the release evidence and cross-check the Part B references against the linked PRs and CI runs. [Statement confirmed in PR #135](https://github.com/Magiciancat9/Course_management/pull/135#issuecomment-7453440351) |

**AI-use declaration for team confirmation.** Codex assisted with F-07
engineering, recorded automated verification and evidence work, and the
marked review activities. GitHub Actions supplied the CI outcomes. The two
PRs record the reviewers, approved heads, and review dates. FastTrack's UAT
report and dated decision are identified separately in Part D. [F-07 execution ledger](../sprint-3/f07-peer-execution-evidence.md)
· [Codex-assisted final release review](https://github.com/Magiciancat9/Course_management/pull/133#pullrequestreview-6183288419)

## Closure checks

- [ ] Each member confirms their own contribution and AI-use wording.
- [ ] Each member checks the other member's attributed work and the Part B evidence before the PDF is frozen.
