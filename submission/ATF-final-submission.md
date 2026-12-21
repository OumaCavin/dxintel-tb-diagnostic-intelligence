# ATF final MVP submission

Team: DxBridge AI. Stage: 6, build and submit. The stage opened on 2026-12-21 when the stage 5 assessment was published, with ninety days to the team deadline of 2027-03-21 14:32 UTC. The cohort MVP deadline of 30 April 2027 still applies, with judging in May 2027 and Demo Days in June 2027 [21].

This is the working record of what the final form asks for, what is already true, and what is still open. It is updated as each item closes.

## What the final form asks for

| Field | Requirement | State |
| --- | --- | --- |
| GitHub repository | One repository, added on the team page, already public | The MVP has its own public repository, https://github.com/OumaCavin/dxintel-mvp, which is the repository to add on the team page |
| MP4 demo video | Required, maximum 100 MB | Not started. Script and shot list to be written once the application runs |
| PowerPoint slides | Required | Not started. Drafted alongside the evaluation report |
| Supporting documents | Optional, up to 10 files, 25 MB each, in PDF, Office document, TXT or CSV | Candidates are the evaluation report, the model card, the user-testing record and the data access document |
| Licence confirmation | The form states: "We confirm the submitted code is under Apache 2.0" | The MVP repository is licensed under Apache 2.0 from its first commit, with a NOTICE file and conventional commits, so the confirmation is accurate |

## The licence

The confirmation is a statement about the submitted code, so the repository licence has to match it. The MVP repository therefore carries the Apache 2.0 licence from its first commit, with a NOTICE file recording the attribution, the citation metadata set to Apache-2.0 and the licence badges in the README. The proposal repository and the warm-up repository keep the MIT licence they were created under and evaluated with.

Apache 2.0 carries one obligation that MIT does not: section 4(b) requires modified files to carry prominent notices stating the change, and section 4(d) requires the NOTICE file to travel with any derivative work. Conventional commits with an unbroken history satisfy the change-notice obligation at project level, and the NOTICE file satisfies 4(d).

## Backward plan from 2027-03-21 14:32 UTC

| Date | Milestone | Exit condition |
| --- | --- | --- |
| 2026-12-21 | Stage 5 assessment published, stage 6 opens. Mentor session 1 at 19:00 | The two evaluation questions are settled |
| 2026-12-31 | Partner context call held with Futurelife and the county TB coordinators | The four referral network questions answered, the data access route named with an owner and a date |
| 2027-01-15 | Permissions lodged, offline imaging validation running, rules baseline running on public and synthetic data | Data sharing agreement drafted, IRB submission lodged, baseline reproducing the published cascade within tolerance |
| 2027-02-15 | Retrospective cascade replay, specimen routing prototype, TIBULIMS ingestion, county baselines agreed | Replay identifies at least one plausible failure mode per module |
| 2027-02-28 | Dashboard built, pilot facilities confirmed, training material ready | The county sees the worklist and agrees the wedge order |
| 2027-03-05 | Shadow mode running, no live decisions | Overrides and reason codes being logged |
| 2027-03-12 | Demo video recorded, slides and model card drafted, evaluation report drafted | A full run-through with no page or console errors |
| 2027-03-18 | Final review: repository public, licence confirmed, supporting documents attached, file sizes checked | Every field on the form is filled and every constraint verified |
| 2027-03-21 14:32 UTC | MVP submitted | Repository, MP4 video, slides and supporting documents uploaded |
| 2027-03-22 to 2027-04-30 | Live pilot continues, evaluation report and model card published | Cohort deadline of 30 April 2027 met, ready for judging in May |

## The open problem: the pilot does not fit the window

The validation sequence in [../docs/04-evaluation-plan.md](../docs/04-evaluation-plan.md) specifies four weeks of shadow mode followed by twelve weeks of live operation in the stepped-wedge pilot. That is sixteen weeks, and it runs from about the start of month three, so it cannot complete before 2027-03-21 even if nothing goes wrong. The permissions are the reason: the retrospective replay cannot start until the data sharing agreement, the IRB submission and the NACOSTI licence are through, and none of those is under the team's control.

The submission therefore has to be built on evidence that exists inside the window, and the choice is what to stand behind:

1. **Offline imaging validation and the retrospective replay.** These need no permissions for the imaging half, and the replay needs only the de-identified programme extracts. The claim they support is that the ordering reproduces and improves on the published cascade.
2. **A shortened shadow period.** Two weeks instead of four gives clinician feedback on the worklist, the reason codes and the override path without a live decision.
3. **Early live data.** Only possible if the permissions clear in January, and it cannot be promised to reviewers in advance.

This is the first item for the mentor session on 2026-12-21, because the answer changes what the build starts with. The fallback if the permissions slip is that the MVP is submitted on options one and two, with the live pilot reported as running at the cohort deadline of 30 April 2027.

## Build requirements carried into the stage

The stage description requires the MVP to be built with mentor support and tested with users. Mentor support is the session series, the first of which is booked. User testing is the shadow period with the county TB coordinators and focal points, with the override pattern and the reason codes recorded, and the user-testing record is one of the supporting documents.

## Repository

The MVP has its own public repository, https://github.com/OumaCavin/dxintel-mvp, licensed under Apache 2.0. It is the repository to add on the team page. The application keeps the data access layer separate from the decision engine so that the two can be evaluated independently, as planned in [../docs/06-roadmap-and-team.md](../docs/06-roadmap-and-team.md), and it carries a traceability matrix that maps every binding requirement in the approved proposal to the artefact that implements it and to the test that exercises it.

The proposal stays in this repository and the warm-up application stays in its own repository, where it was evaluated. Three repositories, three licences, three audiences.
