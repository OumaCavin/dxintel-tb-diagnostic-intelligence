# Data access, ethics and governance

This document sets out what DxIntel may read, under whose authority, and with which safeguards. It is the companion to the governance section of the proposal at [../PROPOSAL.md](../PROPOSAL.md).

## 1. How Kenya's TB information moves

| System | Function | Latency | Notes |
| --- | --- | --- | --- |
| TIBU | Kenya Tuberculosis Surveillance System, web-based since 2012, with a mobile application used by sub-county coordinators for point-of-care case-based data | Entry during the reporting cycle, aggregated quarterly to KHIS2 | Supported by TIBU lite at facility level and a web-based Patient Management System for routine data use [16][28] |
| TIBULIMS | Middleware connecting instruments that were not designed to interoperate, centralising GeneXpert, TrueNat and CAD screening outputs before transfer into TIBU and then KHIS2 | Near real time where the instrument is connected | Reduces the number of interfaces that must be connected to TIBU to one, with centralisation done upstream [3] |
| KHIS2 | National aggregate reporting, dashboards, county allocation, online TB medicine ordering | Quarterly for aggregates, on demand for operational data | Data export from TIBU in JSON and XML with APIs integrated with KHIS2; hosted on the Kenya country cloud server [16] |
| Reference laboratory remote logging | Real-time visibility of culture, line probe assay and drug susceptibility testing results, with hub verification before rejection | Real time where implemented | 28 counties and 734 facilities at the National Tuberculosis Reference Laboratory with AMREF, and 10 counties and 68 facilities at KEMRI Kisiani [1] |
| Facility records | Presumptive registers, symptom screens, clinical findings, specimen logs | Daily | The source of the majority of operational intelligence [1] |

The consequence for design is direct. Because national aggregation lags by up to a quarter, operational decisions cannot be made from KHIS2 aggregates. DxIntel operates on monthly extracts and on daily facility and courier working data, and treats KHIS2 as a reporting back end rather than an operational feed.

## 2. Access pathway and permissions

Research use of health data in the National Health Data Bank requires three approvals: an institutional review board approval issued by a board registered under the National Commission for Science, Technology and Innovation Act, a NACOSTI licence, and approval from the health data controller, which is the Cabinet Secretary for national data and the County Executive Committee Member for county data. A request involving personally identifiable information additionally requires an executed data sharing agreement between the controller and the requester, together with written consent from the data subject that demonstrates an understanding of what is being done [17].

| Access type | Requirement | DxIntel use |
| --- | --- | --- |
| Public and published data | None beyond citation | Offline model validation on the 2016 prevalence survey imagery and published performance [7][8] |
| De-identified programme aggregates | Data sharing agreement, IRB approval, NACOSTI licence, controller approval | Retrospective cascade replay and county baselines [17] |
| Facility working data, no identifiers | Facility agreement with the county and the programme | Operational worklists, routing and dashboard metrics |
| Personally identifiable information | All of the above, plus written data-subject consent and a data sharing agreement | Out of scope for the pilot [17] |

The pilot therefore requests no patient-identifiable data at all. Where a workflow needs a clinical detail that could identify a person, the pilot uses an opaque case identifier and a facility-held key.

## 3. Statutory duties

Health data is sensitive personal data under the Data Protection Act 2019, and processing requires a lawful basis within the bounds of law, with consent as one valid basis [18]. The Office of the Data Protection Commissioner's guidance note on processing health data sets out expectations that DxIntel adopts directly: a documented data protection impact assessment for processing that presents high risk, processors engaged under contract with defined scope, justified retention periods that entities must state and defend rather than assume, and rules for sharing or transferring data outside the healthcare institution [18].

Health data controllers carry explicit security duties, and where DxIntel operates as a processor it inherits the same standard: secure network infrastructure with firewalls, intrusion detection and vulnerability assessment; regular software and firmware updates against security vulnerabilities; encryption of data at rest and in transit using strong algorithms; physical security with restricted access; user training on data security, threat awareness and phishing; breach notification procedures aligned to the Data Protection Act; and a documented incident response plan [17].

## 4. Governance model

| Role | Held by | Scope |
| --- | --- | --- |
| Data controller | Ministry of Health, county governments, DNTLD-P | All health data, at national and county level [17] |
| Programme partner | Futurelife Research Foundation | Brief ownership, county relationships, data sharing request sponsorship [25] |
| Processor | DxBridge AI | Limited to the purposes in the data sharing agreement, with no onward transfer [17][18] |
| Clinical decision owner | Facility TB focal point, county TB coordinator | Every recommendation accepted, reordered or overridden, with reason recorded |
| Oversight | County TB programme and programme supervisors | Audit console review, override patterns, subgroup performance, fallback events |
| Independent review | Mentor assigned through the ATF process | Model card, evaluation protocol and safety thresholds before pilot go-live |

Accountability is written into the operating model rather than left to intention. The controller keeps ownership of health data; DxBridge AI has no standing right to it. Every automated recommendation carries an explanation, a confidence band and a named human decision-maker, and every override is retained as both audit evidence and model feedback.

## 5. Fairness and bias monitoring

Published Kenyan CAD performance is weaker in older people and among those with previous TB [7], and the model's inputs include HIV status, which correlates with the two counties' high coinfection rates [1]. Biased performance in these groups would therefore concentrate exactly where the burden is highest.

The mitigation is measurement. Subgroup performance is reported by age band, sex, HIV status, previous TB history and paediatric status for every deployment, and a release gate blocks scale-out when any subgroup falls more than five percentage points below the population on sensitivity. Findings are published to the county, not only to the programme. When the model is operating in fallback, subgroup reporting continues, because fallback removes bias from the model but not from the algorithm it falls back to.

## 6. Alignment with international AI governance

WHO's approach to artificial intelligence for health rests on governance structures, normative technical guidance and standards, and evidence-based adoption that keeps trust and ethical practice at the centre, with specific obligations published in 2025 for large multi-modal models [19]. DxIntel is deliberately narrow on that measure: it consumes imaging and structured signals, produces a ranked worklist, keeps a human decision-maker accountable for every action, and publishes its model card, evaluation results and limitations. It is not a general-purpose clinical chatbot and is not permitted to generate free-text clinical advice.

## 7. Open governance items for the partner call

1. Which entity signs the data sharing agreement, and does it sit at national, county or facility level for the pilot.
2. Whether the pilot uses the existing TIBULIMS interface for instrument data or a separate extract, and who provisions the interface.
3. What ethics route is realistic in the 90-day build window: a research protocol with full IRB review, or an operational deployment under existing programme approvals.
4. Where the county allocation of portable X-ray units sits, and whether CAD scores reach the clinical record at the same time as the image.
