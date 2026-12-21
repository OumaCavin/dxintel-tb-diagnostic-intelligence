# ATF mentor session 1

Team: DxBridge AI. Stage: 5, pass evaluation, which covers mentor matching. Recorded on 2026-12-18.

## Booking

| Field | Value |
| --- | --- |
| Session | Session 1, 45 minutes |
| Date | Monday, 21 December 2026 |
| Time | 19:00, the slot shown in the mentor's schedule |
| Delivery | Google Meet, from the calendar invite the mentor receives |
| Requested on | 2026-12-18 |

The slot was taken from the mentor's published availability. It falls before the stage 4 deadline of 2026-12-22 21:05 UTC, so the request does not compete with the warm-up review, and the later slots of 23 and 28 December stay free in case the first request is declined. The platform sends the calendar invite and the Meet link, so the timezone is confirmed there.

## Topic as submitted

We're building DxIntel, an AI decision-support platform for TB diagnosis in Kisumu and Siaya counties, Kenya: four modules (cascade triage, specimen routing, lab capacity, referral tracking) that never issue a diagnosis, only ranked worklists with reason codes that a clinician accepts or overrides. The proposal is approved and the warm-up app is live. Two questions for Session 1: (1) With no patient-identifiable data yet and cascade endpoints underpowered at pilot scale, what evidence would show the triage ordering works in Kenya? Is public chest X-ray validation plus retrospective replay on 2021-24 extracts enough to justify a live pilot, or is a formal prospective validation stage needed? (2) Should the learned triage model come before the rules baseline in the 90-day window, given labelled cascade data is only de-identified extracts? Criteria we can pre-register would help most, and we can send the proposal, risk register and evaluation plan in advance.

## Why this topic

The proposal records the mentor's role as an independent review of the decision engine design, the evaluation protocol and the safety thresholds before the pilot goes live. The two questions are the decisions the team cannot make alone.

The first is evidential. The validation sequence in [../docs/04-evaluation-plan.md](../docs/04-evaluation-plan.md) runs offline imaging validation on the public 2016 Kenya National TB Prevalence Survey chest X-rays, then a retrospective cascade replay on de-identified programme extracts from 2021 to 2024, then the prospective pilot. The replay cannot start until the permissions land, and the cascade endpoints are measured on a few hundred presumptive cases per facility, which is too few for a facility-level significance claim. The team needs to know whether that sequence is what an independent reviewer accepts, or whether a stronger step is expected before a live pilot.

The second is sequencing. The risk register carries team capacity against the 90-day window as a medium risk with the mitigation that the rules baseline comes before the learned model. If the opposite is right, the model's validation evidence in month one is thin, and the fallback path carries the pilot.

## Opening three minutes: the constraint we did not know when we wrote the topic

The topic was written on 2026-12-18. The stage 5 assessment was published on 2026-12-21, which opened stage 6 with a team deadline of 2027-03-21 14:32 UTC, ninety days from that close. The evaluation sequence in the evaluation plan needs four weeks of shadow mode and twelve weeks of live operation, which is sixteen weeks and cannot fit. The retrospective replay cannot start until the data sharing agreement, the IRB submission and the NACOSTI licence are through, and none of those is under the team's control.

So the session opens with one question on top of the two in the topic: given a 21 March submission date, what evidence package is credible to stand behind in March? The three options the team can build on are offline imaging validation, the retrospective replay on de-identified extracts, and a shortened shadow period of two weeks with clinician feedback on the worklist and the reason codes. If the permissions clear in January, early live data joins them. The full analysis is in [ATF-final-submission.md](ATF-final-submission.md).

The mentor's answer changes what the build starts with in January, which is why it is asked first.

## What we send in advance

- The proposal, [../PROPOSAL.md](../PROPOSAL.md), in the submitted Word and PDF versions.
- The evaluation plan, [../docs/04-evaluation-plan.md](../docs/04-evaluation-plan.md).
- The risk register, [../docs/05-risk-register.md](../docs/05-risk-register.md).
- The system design, [../docs/02-system-design.md](../docs/02-system-design.md).
- The final submission record and the backward plan, [ATF-final-submission.md](ATF-final-submission.md).

## What we want out of the session

1. A judgement on the validation sequence, and any pre-registration criteria worth adopting before month one.
2. A judgement on the order of the rules baseline and the learned model in the 90-day window.
3. The mentor's view on the evidence the programme will judge the MVP against, which shapes what we build first.
