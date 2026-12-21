# Roadmap and team

## 1. Programme stages

| Stage | What the programme requires | Date | Team action | Status |
| --- | --- | --- | --- | --- |
| 1. Form a team | Registered team with confirmed members and a saved builder requirement and non-computing background | Completed | Three confirmed members, two builders, one non-computing background, one female member, three institutions | Complete |
| 2. Choose a problem | Brief assigned and accepted | Completed | Futurelife Research Foundation brief, DxIntel | Complete |
| 3. Submit a proposal | Proposal submitted, and every member has completed the AI School, which the programme requires before a team may submit [20] | Team deadline 2026-12-08 14:55 UTC | Proposal submitted from [../PROPOSAL.md](../PROPOSAL.md) and this repository linked to the team record; the learning gate is closed, with every member holding a certificate | Approved by AI |
| 4. Team warmup | The to-do-list exercise built and deployed as a web application, with the public URL and the repository submitted for evaluation | Team deadline 2026-12-22 21:05 UTC, moved from 2026-12-15 14:29 UTC | Warm-up application with accounts and server-side storage built, tested and deployed at https://dxbridge-warmup.onrender.com/ with the source in https://github.com/OumaCavin/dxbridge-warmup | Awaiting ATF review |
| 5. Pass evaluation | Submitted proposal plus a warm-up that passes AI evaluation, then mentor matching and the release of API credits and compute | Automatic on the review requirements | Mentor session 1 booked for 2026-12-21 and the compute and API credit plan prepared while the warm-up is reviewed | Complete. The assessment was published on 2026-12-21 after all six criteria met the pass mark |
| 6. Build and submit | MVP submitted with the public repository, demonstration video, slides and accompanying documents | Team deadline 2027-03-21 14:32 UTC, ninety days after stage 5 closed on 2026-12-21, ahead of the cohort MVP deadline of 30 April 2027; judging in May 2027 and demo days in June 2027 [21] | Build the MVP in its own public repository, https://github.com/OumaCavin/dxintel-mvp, run the pilot described in [04-evaluation-plan.md](04-evaluation-plan.md), and assemble the submission materials recorded in [../submission/ATF-final-submission.md](../submission/ATF-final-submission.md) | In progress |

The proposal was submitted before the stage 3 deadline and the platform has since recorded it as approved by AI, so stage 3 is complete. The learning gate that the programme applies to the submission is closed: every member has completed the AI School learning phase and holds a learning certificate, and all five are now in phase 2 of the challenge, the build phase [20]. The stage 4 warm-up was built in parallel because it does not depend on the approval: the application is deployed at https://dxbridge-warmup.onrender.com/ and its source is in https://github.com/OumaCavin/dxbridge-warmup, as recorded in [12-warmup-application.md](12-warmup-application.md).

## 2. Ninety-day build plan

| Month | Workstreams | Exit criterion |
| --- | --- | --- |
| 1 | Permissions and data sharing; public-data offline validation; rules-engine baseline for triage; interface contracts agreed with the partner | Data sharing agreement drafted, IRB submission lodged, rules baseline running on synthetic and public data |
| 2 | Retrospective cascade replay on de-identified extracts; specimen routing prototype; instrument event ingestion through TIBULIMS; county baseline extraction | Replay reproduces the published cascade within tolerance; county baselines agreed with the partner |
| 3 | Pilot setup in 8 to 12 facilities; dashboard build; shadow mode begins | Facilities onboarded, training delivered, shadow mode running with no live decisions |
| 4 | Live operation in wedge order; override monitoring; model refinement against shadow findings | Live operation stable, override patterns analysed, fallback events documented |
| 5 | Continued live operation; endpoint measurement; subgroup performance review | Primary endpoints on track against thresholds |
| 6 | Evaluation and write-up; model card; demonstration assets; scale-up decision with the county | Repository, video, slides and supporting documents ready for submission |

The ordering is deliberate. Nothing in months one and two depends on the permissions in month three and four, so a slow approval process does not idle the whole team.

## 3. Team and allocation

| Person | Role | Primary responsibility | Secondary |
| --- | --- | --- | --- |
| Cavin Otieno Ouma | Team lead | Proposal and evidence, partner and county relationships, product framing, submissions | Evaluation protocol, model review, demonstration script |
| Brian Kipyego | Member, builder | Front-end and deployment, repository and release management, warm-up application, dashboards, demonstration assets | Courier and routing workflows, data collection templates |
| Sharon Mwangi | Member, sector specialist | Data analysis, cascade metrics, retrospective replay and validation, evaluation protocol | Shadow-mode analysis, model card |
| Joyrose Achieng | Member | Impact measurement, cost and benefit case, user research and communications | Pilot site feedback loop, outcome narrative |
| Ferdinand Aywa | Member | Clinical validation, clinician liaison, pilot-site relationships, user and impact lead | Clinical review of the triage rules and thresholds |

Recruitment is closed and the team is marked complete with five confirmed members, two builders counted against a minimum of one, three members from non-computing study backgrounds in mathematics and statistics, business and economics, and medicine and surgery, two female members and four institutions. Learning certificate identifiers for all five are recorded in [10-team-and-eligibility.md](10-team-and-eligibility.md). Because the roster is fixed, the allocation above is the working plan rather than a provisional one: the two builders carry the code, while the sector specialist, the business and impact lead and the clinical lead own the parts of the work that decide whether clinicians and county managers trust the system.

## 4. Dependencies

| Dependency | Needed for | Source | Status |
| --- | --- | --- | --- |
| Mentor assignment | Design review of the decision engine and the evaluation protocol | ATF mentoring process [20] | Requested at stage 5 |
| API credits and compute | Model development and the demonstration build | Issued by the programme after stage 5 [21] | Requested at stage 5 |
| TIBULIMS interface access | Instrument and CAD event ingestion | DNTLD-P and the brief partner | To be requested at the partner call |
| De-identified programme extracts | Retrospective replay and county baselines | DNTLD-P, county governments, data sharing agreement | Requested at the partner call |
| IRB approval and NACOSTI licence | Research use of health data | Relevant institutions [17] | To be drafted in month 1 |
| Pilot facilities and staff time | Prospective evaluation | County TB coordinators of Kisumu and Siaya | To be agreed at the partner call |

## 5. Repository conventions for the later stages

The repository is structured so that the warm-up application and the MVP can be added without disturbing the proposal material.

- Proposal and supporting documents stay at the root and in docs/.
- The warm-up application lives in its own public repository, https://github.com/OumaCavin/dxbridge-warmup, because the programme allows the warm-up repository to differ from the final MVP repository and it is evaluated on its own. The application sits at the root of that repository, the deployed service is https://dxbridge-warmup.onrender.com/, and the record of the build is in docs/12-warmup-application.md.
- The MVP application is built in its own public repository, https://github.com/OumaCavin/dxintel-mvp, licensed under Apache 2.0 because the stage 6 submission form asks the team to confirm that the submitted code is under that licence. Its data-access layer is separate from the decision engine so that the two can be evaluated independently, and it carries a traceability matrix that maps every binding requirement in this proposal to the artefact that implements it.
- Public-facing artefacts, the demonstration video, the slides and the model card are added under docs/ and linked from the root README.

## 6. Asks to the programme and the partner

1. A named technical contact at the DNTLD-P for the TIBULIMS interface and the data sharing pathway.
2. A context call with the brief partner and the county TB coordinators of Kisumu and Siaya, using the agenda in [07-partner-context-call-agenda.md](07-partner-context-call-agenda.md).
3. Mentor matching that includes a reviewer who understands clinical AI deployment in a programme setting. The first session is booked for 2026-12-21, and the topic submitted is recorded in [../submission/ATF-mentor-session.md](../submission/ATF-mentor-session.md).
4. Confirmation of the compute and API credit release schedule, so that the model work in month two is not waiting on stage five.
