# Risk register

Risks are tracked with an owner and a trigger, so that each one has a defined response before it becomes a problem. Items are reviewed at each partner call and at each pilot fortnight.

## 1. Register

| ID | Risk | Likelihood | Impact | Mitigation | Owner | Trigger |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | Data approvals (IRB approval, NACOSTI licence, data sharing agreement) delay access | High | High | Start with public and synthetic data; stage 2 replay is treated as at-risk until approvals land; no patient-identifiable data in scope | Team lead | No signed agreement by week 4 of the build |
| R2 | Quarterly aggregation latency hides operational reality | High | Medium | Operate on monthly extracts and daily facility working data; use TIBULIMS and instrument signals for live decisions | Data workstream | A decision depends on a KHIS2 aggregate |
| R3 | CAD specificity is lower in older people and those with previous TB [7] | Medium | High | Local threshold calibration; subgroup reporting as a release gate; mandatory human override; fallback to the algorithm | Data workstream | Subgroup sensitivity more than 5 points below population |
| R4 | Clinicians distrust or ignore recommendations | Medium | High | Co-design with county TB coordinators and community health volunteers; publish reason codes; treat override patterns as model defects | Team lead | Override rate above 40% for two consecutive weeks |
| R5 | Instruments or commodities unavailable at the moment of need | High | Medium | The queue ranks by urgency and stock position, so scarcity changes the order rather than the process | County coordinator | Cartridge stock below three days of consumption |
| R6 | Clinical harm from a wrong recommendation | Low | High | No diagnostic output; shadow mode before live use; audit log; one-click revert to the algorithm order | Team lead + clinical owner | Any recommendation contradicting a confirmed result |
| R7 | Overclaiming what the system does | Medium | Medium | Published scope boundaries; model card; every claim traced to a cited source | Team lead | Any external claim without a citation |
| R8 | Team capacity against a 90-day build window | Medium | Medium | Staged MVP; rules baseline before the learned model; mentor support requested early; three-person allocation | Team lead | Sprint slips by more than one week |
| R9 | Private-sector cases missed because only 50 to 60 percent of private providers use TIBU [16] | Medium | Medium | Include private facilities in the pilot deliberately; use the private-sector module route; report the blind spot explicitly | Data workstream | Private-provider notification share falls during the pilot |
| R10 | Data quality breaks mid-pilot (stockouts, staffing turnover, instrument faults) | Medium | Medium | Freshness flags and automatic fallback; record outages as covariates rather than hiding them | County coordinator | A source is more than 7 days stale |
| R11 | Partner expectations on delivery timeline diverge from team capacity | Medium | Medium | Agree the pilot scope and the success thresholds in writing at the context call; treat the thresholds as the contract | Team lead | Partner requests a feature outside the proposal |
| R12 | Vendor or platform dependency for imaging scores | Medium | Low | Consume scores through TIBULIMS rather than integrating a specific product; keep the interface contract neutral | Data workstream | A procurement decision favours a single supplier |

## 2. The three risks that determine the outcome

**Permissions decide the sequence.** R1 is the only risk with the power to stop the work, and it is the one most cheaply mitigated. Because the pilot needs no patient-identifiable data, the data request can be narrow and de-identified, which is the fastest route through the IRB and NACOSTI process [17]. The rule the team follows is simple: no request is made before the paperwork is ready, and no stage depends on a stage that has not been permitted.

**Trust decides the clinical value.** R4 is the risk most likely to be underestimated. A worklist that clinicians ignore produces the same outcome as no worklist, while still consuming their time. The mitigation is behavioural rather than technical: the reasoning is visible, the override is one tap and never penalised, and the override pattern is fed back as a model signal. The team treats a high override rate as evidence about the model, not about the clinicians.

**Permissions and trust compound.** Both are managed by the same posture: publish what the system does, publish what it does not do, and keep a named human accountable for every decision. A system that says clearly what it cannot do is more usable in a county clinic than one that claims more.

## 3. Review cadence

The register is reviewed at each partner call, weekly during the shadow period, and fortnightly during live operation. Any risk whose trigger fires is escalated within one working day, and any change to the pilot scope is recorded in the proposal and shared with the brief partner.
