# Evaluation plan

This plan defines how DxIntel will be judged, before the pilot starts rather than after the results arrive. It complements [04-evaluation-plan.md](04-evaluation-plan.md) references in the proposal and follows the baseline data in [01-evidence-base.md](01-evidence-base.md).

## 1. Principles

The endpoints are operational, not academic. A model that improves an image classifier while the investigation rate stays at 50 percent has changed nothing for patients, so the primary endpoints are programme indicators, and model metrics are release gates rather than the headline.

Baselines are the country's own figures. Where county-level baselines are not published, they are extracted with the partner before the pilot starts, and every target is recomputed against the extracted value rather than the national one.

Analysis is pre-specified. The analysis plan is registered before the first live week, so that the result cannot be re-specified after the fact.

## 2. Baseline indicators

| Indicator | Baseline | Year | Source |
| --- | --- | --- | --- |
| Presumptive cases investigated for TB | 50% | 2024 | [1] |
| Presumptive cases confirmed | 12%, of which 74% bacteriologically confirmed and 26% clinically diagnosed | 2024 | [1] |
| Confirmed cases started on treatment | 72% | 2024 | [1] |
| TrueNat invalid rate | 18% | 2024 | [1] |
| TrueNat error rate | 2% | 2024 | [1] |
| GeneXpert error rate / positivity | 2% / 10% | 2024 | [1] |
| GeneXpert result dispatch via TIBULIMS / SMS / email | 94% / 91% / 66% | 2024 | [1] |
| Specimen rejection rate, against a 3% national target | 1.3% | 2021 | [27] |
| Facilities with radiology / X-ray service | 11% / 62% | 2023 | [14] |
| Facilities offering sputum test for TB diagnosis | 48% | 2023 | [14] |
| TB screening documented at clinic visits | 55% | 2024 | [15] |
| TB and HIV coinfection, Siaya / Kisumu | 57% / 54% | 2024 | [1] |
| First-line commodity turnaround, order to delivery | about 1 month | 2024 | [1] |
| Drug-resistant regimen turnaround, notification to commodity | 48 to 72 hours | 2024 | [1] |
| Cepheid service level agreement, error components resolved within 5 days | 54% | 2024 | [1] |

Two entries change how the pilot is judged. Pre-analytical specimen rejection at 1.3 percent against a 3 percent target shows the loss has moved downstream of collection [27], so the specimen module targets invalidity and routing rather than rejection. And with the confirmation-to-treatment rate at 72 percent in 2024 against 93 percent in 2023, the linkage endpoint needs its baseline re-verified before it can be used as a target [1].

## 3. Operational definitions

- **Investigation rate**: presumptive cases with a specimen submitted for testing, divided by presumptive cases recorded, per facility per month.
- **Valid result rate**: results that are detected or not detected, divided by all runs completed, by platform.
- **Specimen-to-result turnaround**: time from specimen collection to result availability at the requesting facility, as a median and a 90th percentile.
- **Result dispatch completeness**: results reaching the clinician through any channel, divided by results released.
- **Treatment initiation rate**: confirmed cases starting treatment within the national standard interval, divided by confirmed cases notified.
- **Override rate**: recommendations changed or rejected by a clinician, divided by recommendations made, reported with the reason codes, and treated as a model signal rather than a compliance metric.

## 4. Validation sequence

| Stage | Data | Question answered | Exit criterion |
| --- | --- | --- | --- |
| 1. Offline imaging validation | Public 2016 Kenya National TB Prevalence Survey chest X-rays | Does the imaging component reproduce published performance in a Kenyan population? | Within the published operating envelope of 95% sensitivity at 83.3% specificity, with subgroup reporting for age and previous TB [7][8] |
| 2. Retrospective cascade replay | De-identified programme extracts, 2021 to 2024 | Would the ordering have changed outcomes, and where would it have failed? | Replay reproduces the published cascade figures within tolerance and identifies at least one plausible failure mode per module |
| 3. Prospective pilot | 8 to 12 facilities in Kisumu and Siaya | Does the cascade move in a live workflow? | Thresholds in section 6 met, with no safety event |
| 4. Scale decision | All pilot data plus county-level aggregate | Should the platform extend beyond pilot facilities? | County agreement, subgroup gates passed, and a documented cost and capacity plan |

Stage 1 requires no permissions and can start immediately. Stage 2 depends on the approvals in [03-data-access-and-ethics.md](03-data-access-and-ethics.md) and is the first item at risk of delay, so it is requested at the partner call rather than after it.

## 5. Pilot design

The pilot is a stepped-wedge design: all 8 to 12 facilities begin on the standard algorithm and switch to DxIntel-assisted workflow in sequence, so each facility acts as its own control and seasonal variation affects both arms equally.

| Element | Specification |
| --- | --- |
| Facilities | 8 to 12 in Kisumu and Siaya, covering different levels of the six-tier health system and both public and private providers [3][1] |
| Duration | 12 weeks, of which the first 4 weeks are shadow mode |
| Arms | Within-facility comparison across the wedge step, with concurrent across-facility comparison at any point in time |
| Primary endpoints | Investigation rate, valid result rate, specimen-to-result turnaround, treatment initiation rate |
| Secondary endpoints | Courier utilisation, time from presumptive identification to specimen collection, dispatch completeness, override rate |
| Model gates | Calibration, subgroup sensitivity parity within 5 percentage points, reason-code completeness |
| Data granularity | Run level for laboratory endpoints, case level for cascade endpoints |

Statistical honesty is explicit. The laboratory endpoints are measured at run level, where a pilot of this size produces hundreds of runs per platform per month, and can support a conventional comparison. The cascade endpoints are measured on far fewer cases, so they are reported with confidence intervals and interpreted as programme evidence rather than as a significance claim. With a few hundred presumptive cases per facility over the pilot, a facility-level test of a 15 percentage point difference would be underpowered, and the design therefore relies on the stepped-wedge structure and on continuous endpoints rather than on per-facility hypothesis tests.

Two confounders are named in advance. The Global Fund tuberculosis grant cycle seven is active in the same counties, implemented by World Vision Kenya and AMREF Health Africa, with digital X-ray, GeneXpert and TrueNat equipment deployed in the same period [26]. The pilot therefore separates changes attributable to DxIntel from programme-level rollout by using facilities with staggered wedge steps and by recording concurrent equipment placements as covariates.

## 6. Success thresholds

The pilot succeeds where all four operational thresholds are met across the pilot period and no safety event occurs.

| Endpoint | Threshold |
| --- | --- |
| Investigation rate | At least 10 percentage points above each facility's own pre-pilot baseline |
| Valid result rate | Invalid rate reduced by at least half relative to the facility's own platform baseline |
| Specimen-to-result turnaround | Median reduced by at least 30 percent |
| Treatment initiation | At least 90 percent of confirmed cases start treatment |

Model release gates apply independently: calibrated outputs within a defined error band on the pilot data, no subgroup more than 5 percentage points below the population on sensitivity, a documented reason code on every recommendation, and an audit trail that reconstructs every ranking.

## 7. Shadow mode

For the first four weeks the system runs in shadow mode. It generates worklists that clinicians can see but cannot act on, and it compares its proposed ordering against the actual clinical ordering each day. Shadow mode ends early only if a safety signal appears, which would pause the deployment and trigger review rather than continue it.

Shadow mode answers three questions before anything depends on it: how often the model and the clinician agree, which reasons drive disagreement, and whether disagreement is concentrated in a subgroup such as older people, people living with HIV, or people with previous TB, where published CAD specificity is lowest [7].

## 8. Reporting

Facilities and county coordinators receive a monthly operational report with the four primary endpoints and their own baseline. The brief partner receives the same figures aggregated to county level. The model card, evaluation results and limitations are published in this repository, and the analysis plan is registered before the first live week so that the published result is the result that was pre-specified.
