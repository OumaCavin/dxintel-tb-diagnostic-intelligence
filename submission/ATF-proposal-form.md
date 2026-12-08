# ATF Stage 3 proposal form answers

Team: DxBridge AI. Brief: AI-Enabled Multimodal TB Diagnostic Intelligence System (DxIntel). Repository: https://github.com/OumaCavin/dxintel-tb-diagnostic-intelligence

## Overview

**Project name** (10 words, limit 30, ok)

DxIntel: AI-Enabled Multimodal TB Diagnostic Intelligence for Kisumu and Siaya

**Project summary: what will you build, for whom, and what will change?** (72 words, limit 100, ok)

DxIntel is a decision-support layer for Kenya TB diagnostic cascade. It ranks presumptive cases, routes specimens, monitors laboratory and referral capacity, and explains every recommendation, for TB focal points and county TB coordinators in Kisumu and Siaya. It replaces no test and automates no diagnosis. What changes: the 584,407 people identified as presumptive in 2024 and never tested, the 18 percent invalid specimen rate, and the confirmed cases who never start treatment.

**What have you learned since choosing the brief?** (81 words, limit 100, ok)

That the loss is coordination, not equipment. Kenya runs 208 GeneXpert sites, 78 TrueNat devices and computer-aided detection X-ray units in all 47 counties, yet in 2024 only 50 percent of the 1,171,802 presumptive cases were investigated and a quarter of incident TB was never notified. We also learned that reporting runs quarterly, so an intelligence layer cannot depend on the national aggregate, and that clinicians ignore systems they cannot interrogate, so every output needs a reason code and an override.

**What will you build, and how will someone use it?** (133 words, limit 200, ok)

Four modules on one decision engine. Patient triage intelligence ranks the presumptive queue so scarce molecular capacity reaches the cases most likely to be tuberculosis and most likely to be lost. Specimen intelligence checks pre-analytical quality at the facility and routes each specimen to the laboratory that can finish it soonest. Laboratory intelligence tracks instrument load, cartridge and stock levels and invalid results. Referral intelligence follows the specimen through pickup, transit and hub receipt. A TB focal point opens a mobile worklist with a ranked order, a reason code, an uncertainty flag and the engine mode that produced it, then accepts, reorders or overrides. Every proposal, acceptance and override is audited. County coordinators get a dashboard of cascade, turnaround, invalidity, stock and dispatch. Nothing reaches a patient except through a named clinician decision.

**Which AI tools or techniques will you use, and what will each do?** (105 words, limit 150, ok)

A rules engine first: the national algorithm order, encoded and clinician-agreed, is the default and the fallback. A multimodal fusion model using cross-modal attention over clinical, imaging, computer-aided detection, laboratory, operational and epidemiological features proposes the ranking, and is used only where inputs are fresh, complete and calibrated. Computer-aided detection is consumed from existing installations, not rebuilt. Calibration and subgroup fairness checks on sex, age band, HIV status and county are release gates. Vision-language models on chest X-ray are evaluated rather than assumed, and only where detection output is unavailable. Every model carries a model card, and overrides are logged and treated as model signal.

**Why is AI needed? What simpler options did you consider?** (82 words, limit 100, ok)

Simpler options were considered and rejected. More cartridges and more machines do not fix a queue that nobody reorders. A dashboard built on the same quarterly national data arrives too late to change a patient. A rules-only triage is what we build first and what the system falls back to, so AI earns its place only where it reorders the queue better than the rules do. Plain SMS result alerts, which the system also sends, do not decide who is seen next.

**Other technologies and development approach** (91 words, limit 100, ok)

An offline-tolerant, mobile-first web application: a facility client that renders a full worklist in under two seconds on a mid-range Android device with no network and synchronises opportunistically, encrypted in transit and at rest with role-based access, a rules-and-model service behind a complete audit trail, and read-only degradation when downstream systems are unavailable. Development is staged: data dictionary and extraction first, retrospective replay second, shadow mode third, live operation in wedge order last. Model training uses the credits released after evaluation, on hosted GPUs, with inference on CPU at the facility.

**Data needed, sources and permission to use it** (84 words, limit 100, ok)

TIBU case records, TIBULIMS instrument and detection events, KHIS2 aggregates, digital radiography and detection exports in DICOM and PNG, facility and courier registers, and county dashboards. Public statistics and imagery are used immediately. De-identified aggregates need a data sharing agreement with the Ministry of Health and the National Tuberculosis, Leprosy and Lung Disease Programme, and with each county. Identifiable data needs ethics registration under the NACOSTI Act, a NACOSTI licence, controller approval and consent or a documented waiver. No data moves before those exist.

**LLM platform requested** (12 words, limit 20, ok)

None for the MVP; compute and API credits for the fusion model.

**How would you use the platform and credits, and roughly how much?** (66 words, limit 75, ok)

The credits fund training and evaluation of the multimodal fusion model: three to four training runs on de-identified retrospective extracts, calibration and subgroup fairness sweeps, and inference during shadow mode. We estimate 40 to 60 GPU-hours for training and a small monthly inference allowance for the pilot window. The rules engine, the worklist and the dashboard need no credits and keep working if none are released.

**What will work by Demo Day, and what are you leaving out?** (65 words, limit 100, ok)

By Demo Day: a deployed web application a clinician can open on a phone, a ranked worklist with reason codes and overrides, the audit trail, the county dashboard, the retrospective replay, and a documented evaluation with a model card. We leave out a national rollout, image interpretation beyond consuming existing detection output, drug stock management, and any write-back into TIBU. The system proposes; people decide.

**How, when and with whom will you test?** (82 words, limit 100, ok)

Three ways. Retrospectively, by replaying de-identified extracts from 2025 onward and comparing the system ranking against what actually happened. In shadow mode, by running it for four weeks at the pilot facilities while clinicians see nothing, then comparing its proposals with real decisions. In live operation, by measuring cascade endpoints at each facility for twelve weeks against that facility own baseline. Testing involves TB focal points, laboratory officers, county TB coordinators and clinicians in Kisumu and Siaya under a data sharing agreement.

**What could stop delivery, and how will you handle it?** (86 words, limit 100, ok)

Three things. Permissions: if the data sharing agreement or the NACOSTI licence slips, the build switches to public and programme aggregates and the retrospective replay, and the pilot dates move rather than the safeguards. People: if clinicians do not use the worklist, we extend shadow mode and fix the reason before going live. Data quality: if inputs are stale or missing, the system falls back to the national algorithm order and says so. Permissions come first in the sequence so nothing else is blocked by them.

**Risks to users and how you will reduce them** (84 words, limit 100, ok)

Wrong prioritisation could delay one patient test while speeding another. We reduce that with a rules-first default, a visible reason code and uncertainty on every recommendation, a clinician who can override in one action, and a hard fallback to the national algorithm order when inputs are stale or uncalibrated. No output reaches a patient without a named clinician. We monitor performance by sex, age band, HIV status and county, and pause scale-out if any subgroup falls more than five points below the population estimate.

**Who benefits directly, and how?** (57 words, limit 75, ok)

TB focal points and laboratory officers in Kisumu and Siaya, who spend their day deciding who is seen next and which specimen moves where; county TB coordinators, who finally get live rather than quarterly numbers; and the patients behind the queue, who are tested sooner and whose results are less often lost, rejected or never acted on.

**Who benefits indirectly, and how?** (57 words, limit 75, ok)

The county health management team and the national programme, which gain a measurement of where the cascade leaks and evidence on what moves it; the reference and hub laboratories, which see fewer rejected specimens; private providers, whose results would enter the same picture; and future patients, if the pilot is what makes a national intelligence layer affordable.

**Next steps after the Challenge, scaling and barriers** (72 words, limit 100, ok)

Next steps are a county decision on scale, a model card and a public evaluation, and a second county if the first works. The scaling barriers are the ones we manage now: a data sharing agreement per county, a NACOSTI licence, clinicians time, and the credibility of a single number. Each is handled by sequencing, by keeping the rules the default, and by publishing what happened, including where it did not work.

**Team skills and gaps** (61 words, limit 75, ok)

Skills: two builders, one an IT graduate with development, testing, deployment and advanced Git; a mathematics and statistics background for cascade metrics and evaluation; business and economics for cost, impact and user research; medicine and surgery for clinical validation and pilot-site relationships; the lead brings computer science and public health data science. Gaps: no radiologist, no data engineer, limited machine-learning depth.

**What mentor support would help most? Explain the support needed** (40 words, limit 50, ok)

Mentors who will review our model and evaluation design honestly, open the door to Kisumu and Siaya county decision-makers, and challenge our costing and our claims. A radiologist reviewer for the detection thresholds would be the single most useful addition.

**Anything else reviewers should know?** (91 words, limit 100, ok)

The proposal, its evidence base and every figure are in the public repository github.com/OumaCavin/dxintel-tb-diagnostic-intelligence, which also holds the formatted proposal in Word and PDF. Two things to know: the 2024 treatment-start figure of 72 percent is flagged for verification with the programme because it fell from 93 percent in 2023; and the team lead learning certificate shows phase 1 of 2 at 50 percent, because the full certificate unlocks at the build phase, while the learning phase is complete for all five members. A three-minute walkthrough video follows at Stage 4.

## Milestones

| Milestone | Target date | Note |
| --- | --- | --- |
| Data sharing agreement executed and ethics submission filed | 15 January 2027 | The county and national agreements in place, the NACOSTI route opened, and the extraction script versioned. |
| Offline validation and rules baseline documented | 5 February 2027 | The national algorithm order encoded, the retrospective replay running, and the model card skeleton written. |
| Shadow mode live in Kisumu and Siaya | 20 March 2027 | The worklist running in the pilot facilities with clinicians not yet seeing it, and its proposals compared with real decisions. |
| Live operation, evaluation and scale decision | 30 April 2027 | Twelve weeks of live data at each pilot facility, the evaluation report and model card published, and the county scale decision recorded. |
## Success indicators


Main aim (dropdown): Social impact

Explain the aim and an example outcome (96 words, limit 100):

The aim is social impact: fewer people in Kisumu and Siaya are identified as presumptive for tuberculosis and then lost before a result reaches the clinician who must act. An example outcome: a woman in Siaya who presents with a cough in month two of live operation is investigated the same day rather than the following week, because the worklist places her ahead of forty other presumptive cases on the strength of her symptoms and X-ray, and a named clinician confirms the order. Nothing about her care was automated; what changed was who was seen first.

| Indicator | Measurement | Target |
| --- | --- | --- |
| Share of presumptive TB cases tested within 24 hours at pilot facilities | TIBU registration and specimen event timestamps per facility, against that facility own baseline | 65 percent or more by 30 April 2027, sustained over twelve weeks of live operation, against the 50 percent national rate recorded in 2024 |
| Invalid and rejected specimen rate at pilot facilities | TIBULIMS instrument results and hub laboratory rejection records per 100 specimens collected | Below 8 percent within twelve weeks of live operation, against the 18 percent invalid rate recorded for TrueNat across 61,364 tests nationally in 2024 |
| Share of confirmed presumptive TB cases starting treatment within 14 days of result release | TIBU result-release and treatment-start timestamps linked by case notification number | 90 percent within twelve weeks of live operation, against the 72 percent recorded nationally in 2024, which is flagged for verification with the programme |

## Mentor support

- **Technical or AI:** Multimodal fusion and calibration on sparse African health data, and fairness testing across subgroups.

- **Product or design:** Worklists a clinician will actually use in a busy clinic, and a simple override path.

- **Sector expertise:** Kenya TB programme practice, county health systems, and the ethics and data approvals in both counties.

- **Business and pitching:** Turning a county pilot into a funded national rollout, and the costing that goes with it.

## Average hours each member can commit per week

| Member | Hours per week |
| --- | --- |
| Cavin Otieno Ouma, lead | 15 |
| Brian Kipyego, builder | 20 |
| Sharon Mwangi, data and evaluation | 10 |
| Joyrose Achieng, impact and communications | 8 |
| Ferdinand Aywa, clinical validation | 8 |

Total: 61 hours per week across five members.

## Declarations

- This proposal is our team's original work: confirm.
- Did you use AI tools to help write this: Yes. An AI writing and code assistant was used to structure, draft and format the proposal and to build the document toolchain; every number, citation and figure was checked against primary sources by the team.
- We accept the Challenge rules and IP terms: confirm.
- ATF may share our proposal with the brief sponsor or contact: confirm.
- We agree to programme surveys, including follow-up at 6 and 12 months: confirm.

## Supporting documents to upload

- submission/DxIntel-proposal.pdf (1.6 MB, 28 pages, A4)
- submission/DxIntel-proposal.docx (1.9 MB, editable)

## Supporting material links

Leave empty for now. The three-minute warm-up walkthrough video is produced at Stage 4.

## Update after submission

Recorded 2026-12-08, after the proposal was filed and the Stage 4 warm-up was deployed.

- **The learning gate is closed.** The team lead's certificate, 6ae4e4d9e3db6e50820bcad8, was issued on completion of the learning phase and is marked phase 1 of 2, because the full certificate is unlocked by participation in the build phase. All five members, the lead included, are now in phase 2 of the challenge. That progression is the programme's own confirmation that the 40-lesson requirement is met for every member, so the point flagged in the answer above is resolved and nothing further is needed from programme staff on the certificates.
- **The Stage 4 warm-up is live.** It is deployed at https://oumacavin.github.io/dxbridge-warmup/ with the source in https://github.com/OumaCavin/dxbridge-warmup, so the three-minute walkthrough video can now be recorded against a running application.
