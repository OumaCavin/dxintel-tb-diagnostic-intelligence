# DxIntel: AI-Enabled Multimodal TB Diagnostic Intelligence for Kisumu and Siaya

**Team:** DxBridge AI - Cavin Otieno Ouma (lead), Brian Kipyego, Sharon Mwangi, Joyrose Achieng, Ferdinand Aywa

**Programme:** ATF AI Challenge, Stage 3 proposal, against the Futurelife Research Foundation brief "AI-Enabled Multimodal TB Diagnostic Intelligence System (DxIntel)" [25]

**Version:** 1.1

**Date:** 8 December 2026

**Implementation setting:** Kisumu and Siaya counties, Kenya

## Abstract

**Background.** Kenya identified 1,171,802 presumptive TB cases in 2024 and investigated 587,395 of them, so more than half a million people were recorded as presumptive and never tested. The point-of-care molecular platform scaled to 78 devices returned an 18 percent invalid rate across 61,364 tests. Kenya owns the instruments and the reporting backbone, but not the layer that reads the signals together and decides who should be served next.

**Broad objective.** To establish, with measurement, whether a rules-first multimodal decision-support layer that ranks presumptive cases, routes specimens, monitors laboratory and referral capacity and explains every recommendation can move the diagnostic cascade in two high-burden counties, without replacing the national algorithm and without automating a clinical decision.

**Methodology.** A mixed-methods diagnostic validation study in three phases. Phase one replays the cascade retrospectively on de-identified extracts from TIBU and TIBULIMS. Phase two runs the system in shadow mode, producing a worklist that no clinician sees. Phase three puts the system into live operation at selected public facilities in wedge order for twelve weeks, with a named clinician accepting, reordering or overriding every recommendation. The population is every presumptive TB episode registered at the pilot facilities during the study window, included consecutively with no sampling, against a retrospective window from 2025. Data collection is routine extracts from TIBU, TIBULIMS and KHIS2, digital radiography and computer-aided detection outputs in DICOM and PNG format, facility and courier records, and structured interviews with clinicians and county coordinators. Analysis is on cascade endpoints as the primary measure, with model calibration and subgroup performance as release gates and thematic analysis of the interviews.

**Utility.** The pilot produces a measured answer to whether coordination, rather than new instruments, is what moves Kenya TB cascade, and it leaves behind a documented evaluation, a model card and a system that any county can switch off. Source citations for every figure in this abstract are given in section 2.

## 1. Introduction

Kenya's tuberculosis cascade does not fail for want of instruments. It fails in the space between the instrument and the decision: a presumptive case is identified and then waits, a specimen is collected and then rejected, a result is released and then does not reach the clinician who must act on it. DxIntel is a decision-support layer for that space. This proposal sets out what the system is, what it will be measured against, and how the pilot in Kisumu and Siaya counties will be run so that the result is a measurement rather than an impression.

DxIntel is a decision-support layer for Kenya's TB diagnostic cascade. It replaces no diagnostic test and overrules no national algorithm. It sits between the moment a person is identified as a presumptive TB case and the moment a confirmed result reaches the clinician who must act on it, and at each node it answers one question: who should be served next, and what should be done differently?

```mermaid
flowchart LR
  Clinician["TB focal point<br/>records presumptive cases, symptom screen, HIV status"]
  Lab["Laboratory officer<br/>specimen log and instrument results"]
  Courier["Rider and courier<br/>pickup manifests and transit times"]
  Programme["DNTLD-P and Ministry of Health<br/>algorithms, thresholds, approvals"]
  NTRL["National TB Reference Laboratory<br/>and KEMRI Kisiani<br/>remote specimen logging"]

  DxIntel["DxIntel<br/>AI-enabled multimodal<br/>TB diagnostic intelligence"]

  Worklist["Facility worklist<br/>prioritised cases with reason codes"]
  Dash["County dashboard<br/>cascade, turnaround, exceptions"]
  Pack["Partner export<br/>de-identified aggregates"]

  Coord["County TB coordinator"]
  Partner["Brief partner<br/>Futurelife Research Foundation"]

  TIBULIMS["TIBULIMS<br/>instrument and CAD middleware"]
  TIBU["TIBU<br/>case-based TB notification"]
  KHIS2["KHIS2<br/>aggregates, dashboards, ordering"]

  Clinician --> DxIntel
  Lab --> DxIntel
  Courier --> DxIntel
  Programme --> DxIntel
  NTRL --> DxIntel

  DxIntel --> Worklist
  Worklist --> Clinician
  DxIntel --> Dash
  Dash --> Coord
  DxIntel --> Pack
  Pack --> Partner

  DxIntel --> TIBULIMS
  TIBULIMS --> TIBU
  TIBU --> KHIS2
```

*Figure 1. DxIntel in context: the actors and systems around Kenya TB diagnostic cascade.*

### 1.1 Purpose and objectives

The purpose of this study is to establish, with measurement, whether a rules-first multimodal decision-support layer can improve the movement of presumptive TB cases through the diagnostic cascade in two high-burden counties, while leaving the national TB algorithm and the national reporting systems untouched. The objectives are:

1. **Investigation rate.** Increase the share of presumptive TB cases at pilot facilities that receive a bacteriological test from the 50 percent national rate recorded in 2024 [1] to at least 65 percent, within twelve weeks of live operation.

2. **Specimen quality.** Reduce the invalid and rejected specimen rate at pilot facilities to below 8 percent, against the 18 percent invalid rate recorded for TrueNat across 61,364 tests in 2024 and the 2 percent error rate recorded for GeneXpert [1], within twelve weeks of live operation.

3. **Turnaround.** Reduce the median specimen-to-result turnaround time at pilot facilities by 30 percent against the facility baseline established in month two, within twelve weeks of live operation.

4. **Treatment linkage.** Increase the share of confirmed presumptive TB cases that start treatment within fourteen days of result release to 90 percent, against the 72 percent recorded nationally in 2024 and flagged for verification with the programme [1], within twelve weeks of live operation.

5. **Evidence.** Deliver, within ninety days of the start of the build, a documented evaluation with a model card, a reproducible public repository and a written recommendation on whether to scale, so that the county decides on evidence.

### 1.2 Research questions

1. **Triage.** Does a rules-first triage worklist, in which a model proposes a ranking and a named clinician can accept, reorder or override it, increase the share of presumptive TB cases tested within 24 hours of registration at the pilot facilities?

2. **Specimens.** Does specimen-level quality checking and routing reduce invalid results and rejected specimens at pilot facilities, without lengthening turnaround?

3. **Model performance.** Can a multimodal fusion model, calibrated on Kenyan data and checked for subgroup performance, hold the sensitivity and specificity of the published computer-aided detection evidence without any subgroup falling more than five points below the population estimate?

4. **Network.** Does laboratory and referral intelligence reduce the share of specimens that exceed the agreed turnaround threshold?

5. **Usefulness.** Do clinicians and county coordinators accept, reorder and override the recommendations often enough, and explainably enough, for the system to be usable in routine practice?

## 2. Literature review and evidence base

The review runs in the order a reader needs: the size of the burden and where the cascade loses people, how tuberculosis is diagnosed and treated in Kenya and what is missing from it, what has been tested in machine-assisted detection and in multimodal fusion, the guidance that bounds the work, and finally what this proposal does differently.

### 2.1 The public burden and where the cascade leaks

Kenya notified 96,865 drug-susceptible TB cases in 2024 against an estimated 124,000 incident cases, a treatment coverage of 78 percent that rose from 68 percent in 2023. Incident cases notified, new and relapse combined, were 88,895, a case detection rate of 74 percent, and the national notification rate was 204 per 100,000 population [1]. A quarter of incident disease is missing from the books. That figure is the visible symptom of a more specific failure: the loss happens in the middle of the pathway, between presumptive identification and investigation.

These figures sit inside a national commitment and a global classification. Kenya's Strategic Plan for Tuberculosis, Leprosy and Lung Health 2023/24 to 2027/28 sets impact targets of an 80 percent reduction in TB incidence against a 2015 baseline and a 90 percent reduction in TB deaths by 2030, with drug-susceptible treatment success rising from 86 percent to 95 percent and drug-resistant case detection from 69 percent to 80 percent [13]. The World Health Organization's Global tuberculosis report 2025 places Kenya in the high burden category of 100 to 299 incident cases per 100,000 population [12]. A quarter of incident disease missing from the books is a material gap against targets of that kind, and the loss has a measurable cause.

The national cascade table below traces where that leak sits. Read the last two columns together: the front door widened while the corridor through the middle narrowed.

| National TB cascade | 2021 | 2022 | 2023 | 2024 |
| --- | --- | --- | --- | --- |
| People screened for TB | 18,239,923 | 25,253,561 | 32,071,871 | 35,961,338 |
| Presumptive TB cases identified | 499,381 | 812,882 | 841,501 | 1,171,802 |
| Presumptive cases investigated for TB | 245,902 (49%) | 502,970 (62%) | 509,419 (61%) | 587,395 (50%) |
| Presumptive cases confirmed to have TB | 26,443 (5%) | 41,733 (8%) | 50,936 (10%) | 73,014 (12%) |
| Confirmed cases started on treatment | 24,414 (92%) | 39,738 (95%) | 47,366 (93%) | 52,235 (72%) |

Source: Division of National Tuberculosis, Leprosy and Lung Disease Program, Annual Report 2024 [1].

Two leaks dominate the picture. The first is the investigation step: 584,407 people identified as presumptive in 2024 never received a TB test, because the proportion investigated fell from 61 percent to 50 percent while the presumptive pool grew 39 percent in a single year [1]. The second is specimen quality and instrument reliability: TrueNat, the point-of-care molecular platform scaled to 78 devices nationally, produced 11,573 error and invalid results across 61,364 tests in 2024, an 18 percent invalid rate against 8 percent in 2023, which the programme itself attributes to training, quality assurance, device maintenance and cartridge handling [1]. A third signal is more ambiguous and must be verified with the programme: of 73,014 confirmed presumptive cases, 52,235 started treatment, 72 percent, against 93 percent in 2023 [1]. A fall of that magnitude in one year may reflect a genuine collapse in linkage or a change in reporting definitions. It is treated here as an open verification item, not a claim.

The two counties are not a generic setting. In 2024 Siaya recorded the highest TB/HIV coinfection rate in Kenya at 57 percent and Kisumu the third highest at 54 percent, against a national rate of 25 percent; in 2023 the same two counties led at 52 and 57 percent respectively, so the pattern is stable rather than a one-year artefact [1][2]. Siaya achieved 100 percent HIV testing among notified TB cases, and Kisumu hosts the KEMRI TB Laboratory at Kisian, one of the national reference sites that receives culture and drug susceptibility testing specimens [1]. Both counties sit in the twelve-county high-burden cohort for the USAID TB ARC II pilot and the TB-LAMP rollout, so both are already inside the donor-supported intensification machinery rather than outside it [1]. The 2019 census gives Kisumu 1,155,574 residents and Siaya 993,183, a combined 2,148,757, and the two counties are contiguous along the Winam Gulf, which makes a shared referral corridor physically plausible [22][23].

```mermaid
flowchart TB
  subgraph R1["Stage 1 - identification and investigation"]
    direction LR
    A1["36,961,338<br/>screened for TB"] --> A2["1,171,802 presumptive<br/>584,407 never investigated"] --> A3["587,395 investigated<br/>50 percent in 2024"]
  end
  subgraph R2["Stage 2 - confirmation and treatment"]
    direction LR
    B1["73,014 confirmed<br/>11,573 invalid results"] --> B2["52,235 started treatment<br/>72 percent in 2024"] --> B3["26 percent of incident<br/>cases never notified"]
  end
  subgraph R3["Where DxIntel acts"]
    direction LR
    C1["Triage the presumptive queue"] --> C2["Route the specimen and the result"] --> C3["Close the referral gap"]
  end
  R1 ~~~ R2
  R2 ~~~ R3
```

*Figure 2. Where the 2024 cascade loses people and where DxIntel intervenes.*

### 2.2 How tuberculosis is diagnosed and treated in Kenya, and what is missing

Kenya already owns the instruments - GeneXpert MTB/RIF Ultra, TrueNat, TB-LAMP, portable digital X-ray with computer-aided detection (CAD), and a national reporting backbone in TIBU, TIBULIMS and KHIS2. What the country does not own is an intelligence layer that reads those signals together and converts them into decisions about who gets tested first, which specimen travels to which laboratory, and where a referral network is quietly failing. DxIntel supplies that layer: a multimodal decision engine, four operational modules built on it, and an evaluation design that measures whether the cascade actually moves. The modules are patient triage intelligence, specimen intelligence, laboratory intelligence and referral intelligence, which are the four components named in the team's own brief note and each of which maps to one stage of the diagnostic pathway.

Kenya's diagnostic pathway is well equipped and unevenly used. A person with cough, fever or weight loss is screened at a health facility, recorded as a presumptive case, and referred for sputum microscopy, chest X-ray or a molecular test. The country runs 208 GeneXpert sites with 219 machines and 78 TrueNat devices, and computer-aided detection is reaching the periphery through 80 ultra-portable digital X-ray units deployed across all 47 counties [1][3]. Treatment follows the national regimen, with notification through TIBU and aggregate reporting through KHIS2 [1][17].

Four gaps sit between that equipment and the people who need it. Results are lost before they are used: TrueNat returned an 18 percent invalid rate on 61,364 tests in 2024, up from 8 percent in 2023, while GeneXpert returned a 2 percent error rate on 427,088 tests [1]. Data arrives too late to steer care, because reporting runs quarterly through TIBU, TIBULIMS and KHIS2 [1][16]. Specimens are rejected rather than recalled, because the hub laboratory has no view of what a facility has already collected and sent. And a large part of the private sector, which holds 50 to 60 percent of the population access to TB services, sits outside the systems that carry the data [16]. None of these gaps is a shortage of instruments. Each is a shortage of coordination, and coordination is what a decision-support layer can supply.

### 2.3 Chest X-ray and computer-aided detection in Kenyan cohorts

The WHO consolidated guidelines on tuberculosis screening, Module 2, issued in March 2021, conditionally recommend that among people aged 15 and older in populations where TB screening is recommended, computer-aided detection software programmes may be used in place of human readers for interpreting digital chest X-rays for screening and triage, with low certainty of evidence [6]. Kenya's own Operational Handbook for CAD and CXR Introduction, published in 2026, restates this position as national guidance and frames CAD as the answer to a radiologist shortage in primary healthcare settings [3]. The same handbook records that Kenya's own Introducing New Tools Project found 30 percent of patients with a CAD4TB score above 60 subsequently confirmed bacteriologically by molecular testing, a materially higher yield than referral on clinical symptoms alone, and that CAD could reduce the number of patients who must be tested to diagnose a case [3].

The strongest Kenyan validation is peer reviewed and independent of vendor claims. Evaluating CAD4TB v6 on chest X-rays from the 2016 Kenya National TB Prevalence Survey, Mungai and colleagues found 61,848 analysable images among 63,050 participants, with 298 bacteriologically confirmed pulmonary TB cases. Median CAD4TB scores were 72 for confirmed cases against 49 for bacteriologically negative participants, and at a threshold of 55 the product met the optimum target product profile, giving 95 percent sensitivity at 83.3 percent specificity [7]. The same survey underpins the prevalence estimate the country still plans against: 305 prevalent bacteriologically confirmed pulmonary TB cases, a weighted prevalence of 558 per 100,000 adults [8].

That study also supplies the honest caveat that belongs in any proposal that promises clinical value: accuracy varied by participant characteristics, with older people and those with previous TB showing the lowest specificity [7]. Kenya is at the same time deploying capacity at speed, with 80 ultra-portable digital X-ray machines with AI being deployed across all 47 counties and approvals from the Nuclear Regulatory Authority in place [5], and the Ministry of Health confirming deployment of molecular diagnostics and ultraportable AI-enabled digital X-ray across all 47 counties in March 2026 [4]. Programme communications describe the machines as spotting TB with 90 percent accuracy even in asymptomatic cases [5]. That figure is a programme communication rather than a validated operating characteristic, and the peer-reviewed specificity of 83.3 percent at 95 percent sensitivity is the number DxIntel will design against [7].

### 2.4 Multimodal fusion results

The clinical case for fusing modalities rather than reading one is quantitative. A 2025 study combining structured symptom surveys, digital chest X-rays and electronic health record clinical variables reported 92.4 percent accuracy, 91.1 percent sensitivity, 93.2 percent specificity and an area under the curve of 0.95, outperforming uni-modal models and reducing false positives [9]. A second 2025 study using a vision transformer for image patches and a tabular transformer for clinical variables, joined by cross-modal attention and contrastive pre-training, lifted area under the curve from roughly 0.72 to 0.78 for the radiologic model alone to 0.84 once clinical scores were appended [10]. A third reports EfficientNetB0 reaching 92 percent accuracy, 89.1 percent sensitivity and 94.5 percent area under the curve on automated sputum smear microscopy [11].

These results come from research cohorts outside Kenya, and DxIntel treats them as feasibility bounds rather than expected performance. The transferable finding is that appending cheap structured variables to an imaging signal is where the gain appears, which is exactly what the Kenyan cascade makes available: HIV status, age, body mass index, symptom screens, stock levels and transport distance are recorded or derivable in most facilities, while radiologist interpretation is the scarce input [3][14].

### 2.5 Guidance status of CAD and AI-assisted TB screening

The regulatory and normative boundary is clear and should be stated plainly to reviewers and partners. WHO endorses CAD for screening and triage, not for autonomous diagnosis, and the Kenyan handbook frames CAD the same way, with threshold validation, licensing, registration and quality assurance as formal chapters [3][6]. Molecular WHO-recommended rapid diagnostic tests remain the confirmatory standard in the national algorithm, with GeneXpert Ultra and TrueNat as the initial tests for detection and rifampicin drug susceptibility testing, LF-LAM for eligible people living with HIV, TB-LAMP as a microscopy alternative, culture and line probe assays for resistance surveillance, and chest radiography with CAD explicitly recommended for particular groups including children and people living with HIV [1][24]. DxIntel therefore operates as a triage and routing instrument. It never issues a diagnosis, and every output is a worklist with a reason code that a clinician can accept, reorder or override.

### 2.6 What this proposal does differently

Five things distinguish DxIntel from the studies cited above and from the tools already in the country. It adds no diagnostic test; it orders the work that existing tests already generate. It is rules-first, so the national algorithm order is both the fallback and the default, and the model only proposes where the data supports a proposal. Every output carries a reason code, an uncertainty flag and the engine mode that produced it, so a clinician can judge why a case was moved. It is measured on cascade movement rather than on model accuracy alone, with calibration and subgroup performance as release gates rather than as reporting lines. And it is designed to be switched off, because every component sits downstream of the national algorithm and the national reporting systems, so removing it leaves care unchanged [1][19].

## 3. Methodology

The methodology below states what will be built, where, in whom, with what data, how much data, and how the result will be analysed, so that a reader can tell before the build starts exactly what would make the pilot a success and what would make it a failure.

### 3.1 Study design and phases

The pilot is a mixed-methods diagnostic validation study. It is not an interventional trial: no participant is randomised, no care is withheld from anyone, and no output of the system is applied to a patient except through a clinician who can accept, reorder or override it. The quantitative arm measures cascade movement against facility baselines. The qualitative arm captures why clinicians and county staff accept, reorder or ignore the recommendations, and what they need in order to use them.

It runs in three phases, in this order, and no phase begins before the one before it has passed its own gate. Phase one is a retrospective cascade replay on de-identified extracts, which establishes the baseline and tests the extraction and the rules engine without touching any patient. Phase two is shadow mode, in which the system produces a worklist that no clinician sees, so that its ranking can be compared against what actually happened. Phase three is live operation in wedge order, where the system serves one facility and then the next, with twelve weeks of live data at each. The sequence and its gates are set out in section 3.8.

### 3.2 System design

The platform is four layers: an evidence ingestion layer, a feature and normalisation layer, a multimodal decision engine, and a delivery layer of mobile-first web screens, worklists and dashboards. It is offline-tolerant by design, because inconsistent electricity, connectivity and human-resource capacity are named as persistent barriers to the CAD and CXR rollout [3], and because facilities in the target counties work in conditions where a tablet must function for a shift without a network.

```mermaid
flowchart TB
  TIBUIn["TIBU extracts"] --> Features
  TIBULIMSIn["TIBULIMS instrument and CAD events"] --> Features
  KHIS2In["KHIS2 aggregates"] --> Features
  FacilityIn["Facility working data"] --> Features
  NetworkIn["Courier, stock and downtime records"] --> Features

  Features["Layer 2 - Features and normalisation<br/>clinical, imaging and CAD, laboratory,<br/>operational, epidemiological<br/>with freshness flags and de-identification"]

  Features --> Engine

  Engine["Layer 3 - Decision engine<br/>multimodal fusion model, rules engine with clinician-agreed weights,<br/>fallback to national algorithm order,<br/>calibration and subgroup release gates, append-only audit log"]

  Engine --> Worklist["Layer 4 - Facility worklist"]
  Engine --> Dashboard["Layer 4 - County dashboard"]
  Engine --> CourierView["Layer 4 - Courier and routing view"]
  Engine --> PartnerExport["Layer 4 - Partner export"]
  Engine --> AuditConsole["Layer 4 - Audit console"]
```

*Figure 3. The four layers of the DxIntel platform.*

#### 3.2.1 Patient triage intelligence

The first module ranks presumptive TB cases awaiting investigation so that scarce molecular testing capacity reaches the cases with the highest probability of TB and the highest consequence of delay. Inputs are the facility's presumptive register, symptom screen, HIV status and ART status where recorded, chest X-ray and CAD score where available, age, body mass index, previous TB history, stock levels of cartridges and reagents, courier capacity, distance to the nearest functioning instrument, and the facility's own turnaround history. The output is a worklist for the TB focal point and the county coordinator, with an explanation for each position and a manual override that is logged. The baseline implementation is a transparent rules engine with weights agreed with clinicians; the learned ranking model replaces the weights only after it beats the rules on held-out retrospective data.

```mermaid
sequenceDiagram
  autonumber
  actor Patient as Patient
  participant Clinician as TB focal point
  participant App as DxIntel worklist
  participant Engine as Decision engine
  participant Courier as Rider or courier
  participant Lab as Hub laboratory
  participant TIBULIMS as TIBULIMS
  participant Coord as County coordinator

  Patient->>Clinician: Presents with cough, fever or weight loss
  Clinician->>Clinician: Record presumptive case, symptom screen, HIV status
  Clinician->>App: Submit presumptive case
  App->>Engine: Request priority using available features
  Engine-->>App: Score, reason codes, uncertainty flag, engine mode
  App-->>Clinician: Worklist position with visible reasoning
  Clinician->>App: Accept, reorder or override with a reason
  App-->>Clinician: Pre-analytical specimen quality checklist
  Clinician->>Courier: Specimen handed over for transport
  Courier->>Lab: Specimen delivered and logged
  Lab->>TIBULIMS: Instrument result published
  TIBULIMS->>App: Result event plus dispatch status
  App-->>Clinician: Result notification with interpretation support
  Clinician->>Coord: Notified case and treatment initiation status
  Engine-->>Coord: Weekly cascade, turnaround and exception report
```

*Figure 4. The triage workflow from presumptive case to ranked worklist.*

#### 3.2.2 Specimen intelligence

The second module operates on the specimen rather than the person. It checks pre-analytical quality against the national collection requirements before a sample leaves the facility, flags specimens at elevated risk of invalid or rejected results using local invalid-rate and rejection-history signals, and routes each sample to the laboratory with the capacity to process it soonest rather than the nearest one. It extends the remote specimen logging already operated by the National Tuberculosis Reference Laboratory with AMREF, which covered 28 counties and 734 facilities, and by KEMRI at Kisiani for 10 counties and 68 facilities, and which gives staff real-time visibility so that hub verification happens before rejection [1]. Instrument-specific signals are used: the Cepheid service level agreement records error components resolved within five days only 54 percent of the time, a fact that belongs in routing logic rather than in a slide [1].

#### 3.2.3 Laboratory intelligence

The third module is the laboratory view. It tracks instrument utilisation, cartridge and reagent stock against consumption, instrument downtime, error and invalid rates by platform, result dispatch through TIBULIMS, SMS and email, and the performance of the maintenance service level agreement, which in 2024 recorded error components resolved within five days only 54 percent of the time [1]. Its output is a forward view of laboratory capacity: where a stockout, an invalid-rate spike or an instrument failure will appear first, and which laboratory should take the next specimen. Machine-specific evidence drives this module rather than general suspicion, because a courier or hub can only be routed to a platform that is working.

#### 3.2.4 Referral intelligence

The fourth module follows the specimen through the referral pathway. It tracks pickup manifests, transit times, the remote specimen logging already used for culture and resistance testing, the reasons specimens are rejected at hub laboratories, and the share of specimens moved by riders against those moved by health workers, with 97 riders supported to strengthen sample networking in 2023 [1][2]. Its output is a bottleneck map at the level of the TB control zone and the courier route, with a reroute proposed for every exception. Together the third and fourth modules produce the weekly picture that county TB programmes currently assemble by hand from quarterly aggregates, and they are what makes the first two modules measurable.

#### 3.2.5 Multimodal decision engine and human oversight

The decision engine fuses the modalities rather than concatenating them, following the cross-modal attention and contrastive pre-training approach that produced the strongest published fusion results [9][10]. Every output carries a calibrated probability, the evidence that drove it, and an uncertainty flag. Two rules govern behaviour. When inputs are missing or stale, the system falls back to the existing national algorithm order rather than inventing a ranking, so that sparse data degrades into current practice instead of into error. And the system never advances a patient into treatment: it proposes the next diagnostic action to a named clinician, and every proposal, acceptance, override and rejection is written to an audit log that the county can review. Behaviour that a clinician consistently overrides is treated as a modelling defect and fed back into the evaluation cycle.

```mermaid
flowchart TB
  subgraph R1["Inputs and freshness checks"]
    direction LR
    A1["Case, imaging, laboratory,<br/>operational and epidemiological inputs"] --> A2{"Fresh, complete<br/>and consistent?"} --> A3["Fallback:<br/>national algorithm order"]
  end
  subgraph R2["Fusion and calibration"]
    direction LR
    B1["Multimodal fusion<br/>cross-modal attention"] --> B2{"Calibrated<br/>within band?"} --> B3["Fallback:<br/>national algorithm order"]
  end
  subgraph R3["Output and human decision"]
    direction LR
    C1["Ranked worklist<br/>score, reason codes, uncertainty"] --> C2["Named clinician<br/>accepts, reorders or overrides"] --> C3["Override logged<br/>as a model signal"]
  end
  R1 ~~~ R2
  R2 ~~~ R3
```

*Figure 5. The decision engine, its fallback path and the human decision.*

### 3.3 Study area and study sites

The pilot runs in Kisumu and Siaya counties, and the choice is not a convenience. In 2024 Siaya recorded the highest TB and HIV coinfection rate in the country at 57 percent and Kisumu the second at 54 percent, against a national rate of 25 percent [1]. Between them the two counties hold 2,148,757 residents on the 2019 census [22][23], and they carry the presumptive caseloads that produce the national cascade figures this proposal is built on.

The counties were also chosen for what can be measured there. Both run public facilities with on-site molecular testing, courier networks that move specimens to hub laboratories, and county TB coordination structures that already consume TIBU and KHIS2 reporting, so the pilot can be evaluated without building anything that does not already exist. The specific facilities are not fixed in this proposal. The county TB coordinator nominates them, and the team confirms each against the facility census to be sure it has a working laboratory or courier link, a focal point able to act on a worklist, and a reporting route that reaches TIBU [14][15]. The facility list is an output of the first partner context call, not an assumption.

### 3.4 Study population, sampling, inclusion and exclusion criteria

The population is presumptive TB episodes rather than people in the abstract. The unit of analysis is a presumptive episode registered in TIBU at a participating facility.

The inclusion criteria are a presumptive TB episode registered in TIBU at a participating facility during the study window, at least one specimen collected for bacteriological confirmation, and the facility written agreement to contribute to the pilot. The exclusion criteria are duplicate registrations for the same episode, episodes with no specimen event, episodes closed as data-quality corrections, and any episode where the clinical information needed for triage is absent, which falls back to the national algorithm order rather than being ranked.

Sampling is consecutive inclusion with no randomisation: every eligible episode at a participating facility enters the analysis. That is deliberate, because the cascade indicators are facility-level proportions and the analysis population is the pilot population rather than a sample of it. For the retrospective phase the window runs from 2025 to the start of live operation, chosen so that seasonal variation is visible on both sides of the comparison.

Consent for the retrospective phase rests on the data sharing agreement with the controller, with de-identification at source and no re-identification key held by the team. For the prospective phase, clinicians and county staff who are interviewed give written informed consent, and patient care is unaffected by participation because the pilot adds no new clinical procedure.

### 3.5 Sample size and analysis plan

The sample size is the number of presumptive episodes the pilot facilities register, because inclusion is consecutive. The design therefore fixes the effect the pilot must be able to detect rather than the number of participants to recruit, and the window is extended if the count falls short. The minimum detectable effect is set at 15 percentage points on the investigation rate, with the facility as the unit of inference and 80 percent power at 95 percent confidence, and the retrospective replay in phase one is used to estimate the expected monthly volume against which that target is checked before live operation begins.

Analysis is a paired comparison of facility-level proportions between the baseline window and the live window, with a mixed-effects model that treats the facility as a random effect, because the facilities differ in baseline and caseload. Secondary analyses cover turnaround, invalidity and the confirmed-to-treatment gap, and every model result is reported with subgroup performance by sex, age band, HIV status and county, because a cascade improvement that hides a subgroup getting worse is not an improvement.

### 3.6 Data collection procedures and data sources

Data arrives from five places and in five formats. Case records come from TIBU as structured extracts. Instrument and computer-aided detection events come from TIBULIMS. Aggregates and facility lists come from KHIS2. Imaging comes from digital radiography as DICOM and from computer-aided detection installations as PNG and JPEG exports. Logistics come from facility registers and courier manifests. The ingestion layer normalises all five, records the source format of every record for audit, and keeps the raw extract beside the normalised record so that any output can be traced back to its source.

Extraction is a documented job rather than a bespoke form: a published data dictionary defines every field the pilot uses, the extract script is versioned in the public repository, and each run writes a log with row counts, null rates and a checksum. Free-text clinical notes are not collected. Reporting latency is the operational problem here rather than a technical one, because national aggregates move quarterly, so the pilot uses the faster operational extracts where they exist and treats the quarterly series as the only comparable baseline.

Where a clean field cannot be obtained, it is not imputed. A missing input is an explicit signal that routes the case to the fallback order, and the rate of missing inputs is itself reported as a pilot indicator.

```mermaid
flowchart TB
  subgraph R1["At the facility"]
    direction LR
    A1["Presumptive case<br/>enters the queue"] --> A2["Ranked worklist<br/>with reason codes"] --> A3["Specimen collected<br/>and quality checked"]
  end
  subgraph R2["In the laboratory"]
    direction LR
    B1["Routing decision<br/>earliest completion"] --> B2["Hub laboratory<br/>remote logging and verification"] --> B3["Molecular result<br/>dispatched through TIBULIMS"]
  end
  subgraph R3["After the result"]
    direction LR
    C1["Result reaches<br/>the clinician"] --> C2["Linkage to treatment"] --> C3["County network intelligence<br/>turnaround, invalidity, stock"]
  end
  R1 ~~~ R2
  R2 ~~~ R3
```

*Figure 6. The end-to-end path of a presumptive case, and where data enters it.*

### 3.7 Data access and integration architecture

The integration architecture has to respect how Kenya's TB information actually moves. TIBU is the web-based Kenya Tuberculosis Surveillance System, launched in 2012, with a mobile application used by sub-county TB coordinators for point-of-care collection of case-based data, supported by TIBU lite at facility level and a web-based Patient Management System for routine data use [16]. TIBULIMS is the middleware that connects instruments that were never designed to talk to each other, centralising GeneXpert, TrueNat and CAD screening outputs before transfer into TIBU and then to KHIS2 [3]. Case-based data is aggregated and uploaded to KHIS2 on a quarterly basis for programme review, and TIBU is hosted on the Kenya country cloud server with data export in JSON and XML and APIs integrated with KHIS2 [16]. Kenya's parliamentary reporting on the same period confirms the integration of KHIS2 with TIBU, the extension of facility-based reporting through TIBU lite to all sub-counties, and the roll-out of remote logging for TB, malaria and HIV samples as a turnaround-time intervention [28].

Two consequences follow. First, the reporting latency of up to a quarter means an intelligence layer cannot depend on KHIS2 aggregates for operational decisions; it must work on the most recent extracts available, roughly monthly, and on the daily working data that facilities and couriers already generate. Second, DxIntel consumes CAD scores and instrument results through TIBULIMS rather than building a parallel image or instrument pipeline, so no facility is asked to record anything twice and no new national registry is created. Data capture happens on the platform that already exists, in the formats that already exist.

The access pathway is a regulated one and is treated as such. Research use of health data in the National Health Data Bank requires approval by a registered Institutional Review Board established under the National Commission for Science, Technology and Innovation Act, a NACOSTI licence, and approval from the health data controller, the Cabinet Secretary for national data and the County Executive Committee Member for county data. Any request involving personally identifiable information additionally requires an executed data sharing agreement and written consent from the data subject [17]. Kenya's Data Protection Act 2019 treats health data as sensitive personal data, and the Office of the Data Protection Commissioner's guidance note on processing health data requires a lawful basis, a documented data protection impact assessment for high-risk processing, processors engaged under contract, justified retention periods, and a data sharing agreement for research [18]. DxIntel therefore opens with fully synthetic and public datasets, adds de-identified aggregate extracts once approvals are in place, and does not request patient-identifiable data at any point.

### 3.8 Evaluation, validation sequence and pilot thresholds

#### 3.8.1 Baseline indicators

The baseline below is national unless stated, because county-level diagnostics data for Kisumu and Siaya are not published and must be extracted with the partner. Where a county figure exists it is used.

| Indicator | Baseline | Source year |
| --- | --- | --- |
| Presumptive cases investigated for TB | 50% | 2024 [1] |
| Confirmed cases started on treatment | 72% | 2024 [1] |
| TrueNat invalid rate | 18% (8% in 2023) | 2024 [1] |
| GeneXpert error rate / positivity | 2% / 10% | 2024 [1] |
| GeneXpert result dispatch via TIBULIMS / SMS / email | 94% / 91% / 66% | 2024 [1] |
| Specimen rejection rate (national target 3%) | 1.3% | 2021 [27] |
| Facilities with radiology available / X-ray service | 11% / 62% | 2023 [14] |
| Facilities offering sputum test for TB diagnosis | 48% | 2023 [14] |
| TB screening documented at clinic visits | 55% | 2024 [15] |
| TB/HIV coinfection, Siaya / Kisumu | 57% / 54% | 2024 [1] |

Two of these baselines deserve comment because they change how the pilot must be judged. The specimen rejection rate of 1.3 percent against a 3 percent national target, last recorded in 2021, shows that pre-analytical rejection is no longer the principal loss; instrument-side invalidity is, with TrueNat at 18 percent in 2024 [1][27]. And with X-ray services available in 62 percent of facilities and sputum testing in 48 percent [14], while TB screening was documented at only 55 percent of clinic visits even though 92 percent of patients had their TB status recorded at the most recent visit [15], the binding constraint in the two counties is likely to be finding, prioritising and routing patients through the instruments that already exist, which is what the system does.

#### 3.8.2 Validation sequence

Validation runs in four stages, and the sequence is chosen so that no clinical use precedes the data permission it depends on. First, offline retrospective validation of imaging and triage models on the public 2016 Kenya National TB Prevalence Survey chest X-ray set, where published CAD4TB v6 performance provides an external reference point of 95 percent sensitivity at 83.3 percent specificity [7][8]. Second, retrospective replay on de-identified programme extracts once the data sharing agreement, IRB approval and NACOSTI licence are in place, using the 2021 to 2024 cascade as the outcome baseline [1]. Third, a prospective pilot in 8 to 12 facilities across Kisumu and Siaya, using a stepped-wedge design so that every facility serves as its own control and the comparison is not confounded by seasonal or outbreak variation. Fourth, an evaluation of the county-level network module against programme dashboards and specimen movement records.

One factor sits outside the team's control and has to be handled explicitly: the Global Fund tuberculosis grant cycle seven is active in the same counties, implemented by World Vision Kenya and AMREF Health Africa, and is deploying AI-enabled digital X-ray, GeneXpert and TrueNat equipment in the same period [26]. The pilot therefore separates programme-level rollout from platform effect by staggering the facilities and recording concurrent equipment placements as covariates.

#### 3.8.3 Pilot success thresholds

The pilot succeeds if, over twelve weeks, participating facilities show a presumptive-case investigation rate at least 10 percentage points above their own pre-pilot baseline, an invalid-result rate reduced by at least half relative to the platform baseline for that facility, a median specimen-to-result turnaround reduced by at least 30 percent, and confirmed-to-treatment-initiation of at least 90 percent. Model-level gates are set separately: calibration error within a defined band, no subgroup, by age, HIV status, sex and previous TB history, performing more than 5 percentage points below the overall population on sensitivity, and every output traceable to the evidence that produced it. The pilot runs in shadow mode for the first four weeks, generating worklists that clinicians see but cannot act on, so that model output can be compared with clinical judgement before it changes anything. If the gates are not met, the deployment reverts to the national algorithm order with no loss of function, and the reasons are published.

```mermaid
flowchart LR
  Sense["Sense<br/>cascade, turnaround, invalidity,<br/>stock, dispatch, downtime"]
  Detect["Detect<br/>exceptions and predicted failures<br/>stockout, invalid spike, courier gap"]
  Prioritise["Prioritise<br/>rank queues by urgency,<br/>stock position and transport"]
  Act["Act<br/>facility and county actions<br/>reallocate stock, reroute specimens"]
  Measure["Measure<br/>endpoints against the<br/>pre-pilot baseline"]
  Learn["Learn<br/>override patterns, model defects,<br/>subgroup performance"]
  Sense --> Detect --> Prioritise --> Act --> Measure --> Learn --> Sense
  Measure -->|"gates met"| Scale["Scale decision with the county"]
  Measure -->|"gates not met"| Revert["Revert to the national algorithm order<br/>publish the reasons"]
```

*Figure 7. The monitor and adapt cycle that governs the pilot.*

#### 3.8.4 The monitor and adapt cycle

The pilot is run as a monitor and adapt cycle rather than as a fixed experiment. The county dashboard reports the cascade, turnaround, invalidity, stock and dispatch indicators to the same weekly cycle as the facility worklist, and the team reviews them with the county TB coordinator. Anything that drifts triggers a defined change: a rule adjustment, a retraining cycle, or a pause. The cycle is what keeps the pilot honest, because it forces the team to act on what the data shows rather than on what the plan assumed.

## 4. Ethical considerations, governance and regulatory compliance

The regulatory framework is treated as design input rather than as an afterthought. Health data is sensitive personal data under the Data Protection Act 2019, and processing requires a lawful basis, a data protection impact assessment, contractual processors and justified retention [18]. Access to the national and county health data banks for research requires IRB approval, a NACOSTI licence and controller approval, with a data sharing agreement and written data-subject consent where personally identifiable information is involved [17]. Health data controllers carry explicit security duties that DxIntel inherits where it operates as a processor: firewalls and intrusion detection, regular patching of software and firmware, encryption of data at rest and in transit, physical controls, user training, breach notification to data subjects, and a documented incident response plan [17]. WHO's guidance on artificial intelligence for health requires governance structures, normative technical guidance and evidence-based adoption, and its 2025 guidance on large multi-modal models adds specific obligations for models that ingest multiple data types [19]. The AI School learning phase is complete for every member of the team, and the team lead's certificate was issued on completion of that phase, marked phase one of two because the full certificate is unlocked by participation in the build phase.

Accountability is written into the operating model rather than left to intent. The Cabinet Secretary, the county health management team and the DNTLD-P remain the controllers of all health data; DxBridge AI acts as a processor under a data sharing agreement and has no standing right to patient data. The partner organisation holds the relationship with the programme and the counties. Every automated recommendation carries an explanation, a confidence band and a named human decision-maker, and every override is retained as training signal and as an audit record. Bias is treated as a monitored property rather than a launch claim: because published CAD performance is weaker in older people and those with previous TB [7], and because the model's inputs include HIV status [1], subgroup performance is reported for every deployment and is a gate for scale-out.

Two consent questions arise and both are answered before any data moves. For the retrospective phase, the pilot asks the institutional review board to waive individual consent, on the basis of the data sharing agreement, the de-identification at source and the purely operational use of the records. That justification is written into the submission, because a statement that no identifiers are retained is not a substitute for one. For the prospective phase, clinicians and county staff who are interviewed give written informed consent, and that consent covers the interviews only: it is a separate activity from the data approval, with its own form and its own consent record.

One risk needs a written protocol rather than a promise. If the system, or a member of the team reviewing its output, notices a finding that suggests active tuberculosis in a person whose record does not reflect it, the finding is escalated to the named clinician on duty at that facility within one working day, through the facility focal point, and the escalation is recorded. The system itself never acts on a finding: it has no channel to a patient, and the escalation runs through people who already hold clinical responsibility.

Three instruments have to exist before live operation, and they are treated as build deliverables rather than paperwork: the data protection impact assessment for the pilot, the record of processing activities, and the data use agreements signed by every processor with access to pilot data, including the cloud provider that hosts the models. All three are listed in the risk register with the build month in which they are due.

Throughout, the non-deployment rule holds: no model output informs a patient care decision except through a named clinician who can act on it, and the system can be switched off without disrupting care.

```mermaid
flowchart TB
  subgraph R1["Data categories"]
    direction LR
    A1["Published statistics<br/>and imagery"] --> A2["De-identified aggregates"] --> A3["Personally identifiable data"]
  end
  subgraph R2["Agreements and approvals"]
    direction LR
    B1["Data sharing agreement<br/>with the health data controller"] --> B2["Institutional review board<br/>under the NACOSTI Act"] --> B3["NACOSTI licence and<br/>controller approval"]
  end
  subgraph R3["Operation inside the approved scope"]
    direction LR
    C1["Data protection impact<br/>assessment and processors"] --> C2["Approved purpose only<br/>no onward transfer"] --> C3["Audit log, breach notification<br/>and incident response"]
  end
  R1 ~~~ R2
  R2 ~~~ R3
```

*Figure 8. The data access pathway and the approvals each data category requires.*

## 5. Delivery roadmap and team

DxBridge AI is a five-member team with two builders counted against a minimum of one, three members from non-computing study backgrounds in mathematics and statistics, business and economics, and medicine and surgery, two female members and members drawn from four institutions. Recruitment is closed, so the team below is the team that will build the system.

| Member | Background | Workstream |
| --- | --- | --- |
| Cavin Otieno Ouma, lead | Computer Science and Public Health Data Science, tertiary student | Proposal and evidence, partner and county relationships, product framing, submissions |
| Brian Kipyego | Computer Science and IT, recent graduate, qualified builder | Front-end and deployment, repository and release management, warm-up application, demonstration assets |
| Sharon Mwangi | Mathematics and Statistics, sector specialist | Data analysis, cascade metrics, evaluation protocol, model card |
| Joyrose Achieng | Business and Economics, marketing management | Impact measurement, cost and benefit case, user research, communications |
| Ferdinand Aywa | Medicine and Surgery | Clinical validation, clinician liaison, user and impact lead for the pilot sites |

The mix is deliberate. The programme guidance calls for a user, a business lead and an impact lead alongside the builders, and this roster supplies all three: Ferdinand Aywa brings the clinical view and the pilot-site relationships, Joyrose Achieng brings the economics and the impact measurement, and Brian Kipyego brings the development, testing and deployment experience the builder requirement asks for. Cavin Otieno Ouma holds product and partner liaison, and Sharon Mwangi owns the analysis and evaluation that the programme will judge the system on.

Every member has completed the AI School learning phase and holds a learning certificate, and the certificate identifiers are recorded in the team and eligibility annex. The lead's certificate was issued on completion of the learning phase and is marked phase one of two, because the full certificate is unlocked by participation in the build phase, which every member has now entered.

The work follows the ATF programme stages. For Stage 3, the proposal is submitted with all AI School learning completed for every member, because the programme requires every member to have finished the AI School before a team may submit [20]. For Stage 4, the warm-up exercise is built and deployed as a web application with its public URL and repository submitted for evaluation. For Stage 5, the proposal and a successful warm-up unlock mentor matching and the compute and API credits that the model work requires. For Stage 6, the 90-day build window runs to the cohort MVP deadline of 30 April 2027, with the public repository, demonstration video, slides and supporting documents submitted, and judging taking place in May 2027 and Demo Days in June 2027 [21]. Within that window the pilot sequence is: data-sharing and ethics paperwork in months one and two; offline model validation and the rules-based triage baseline in month two; shadow mode in month three; live operation with clinician review in months four through six; evaluation, public documentation and a scale-up decision in the final month.

```mermaid
gantt
  title Indicative 90-day build plan for the pilot
  dateFormat YYYY-MM-DD
  axisFormat %d %b
  excludes weekends

  section Month 1
  Data sharing agreement and IRB submission :crit, m1a, 2027-01-04, 28d
  Offline validation on public imagery :crit, m1b, 2027-01-11, 21d
  Rules baseline for triage built :m1c, 2027-01-18, 21d

  section Month 2
  Cascade replay on de-identified extracts :crit, m2a, 2027-02-01, 28d
  Specimen routing prototype with courier link :m2b, 2027-02-08, 21d
  Instrument event ingestion through TIBULIMS :crit, m2c, 2027-02-15, 21d
  County baseline extraction and agreement :m2d, 2027-02-15, 14d

  section Month 3
  Pilot facilities onboarded and trained :crit, m3a, 2027-03-01, 21d
  County dashboard and instrumented metrics :m3b, 2027-03-01, 28d
  Shadow mode begins, no live decisions :crit, m3c, 2027-03-15, 17d

  section Month 4
  Live operation in wedge order :crit, m4a, 2027-04-01, 25d
  Subgroup review and endpoint measurement :m4b, 2027-04-01, 25d
  Model card and demonstration assets :m4c, 2027-04-05, 25d
  Scale decision with the county :crit, m4d, 2027-04-26, 5d
```

*Figure 9. Indicative 90-day build plan for the pilot, with the critical path marked.*

## 6. Risk register

| Risk | Likelihood | Mitigation |
| --- | --- | --- |
| Data approvals (IRB, NACOSTI, data sharing agreement) delay access | High | Start with public and synthetic data; use de-identified aggregates; keep patient-identifiable data out of scope entirely |
| Reporting latency of up to a quarter hides operational reality | High | Operate on monthly extracts and facility-level working data; use TIBULIMS and instrument signals rather than KHIS2 aggregates for live decisions |
| CAD specificity is lower in older people and previous TB cases [7] | Medium | Calibrate thresholds locally, report subgroup performance as a gate, keep human override mandatory |
| Clinicians distrust or ignore recommendations | Medium | Co-design with county TB coordinators and community health volunteers, publish reasoning with every output, treat override patterns as model defects |
| Instruments or commodities unavailable at the moment of need | High | The queue ranks by urgency and stock position, so scarcity changes the order rather than the process |
| Clinical harm from a wrong recommendation | Low | Shadow mode before live use, no diagnostic output, audit log, one-click revert to the national algorithm order |
| Overclaiming what AI can do | Medium | Published non-goals, model card, claims traced to cited sources |
| Team capacity against a 90-day build window | Medium | Staged MVP, rules-based baseline first, mentor support requested early |

The largest risks are permissions and trust rather than modelling. Both are managed by sequencing: obtain and use data permissions early, publish what the system does and does not do, and keep a clinician in charge of every decision.

## 7. Scope boundaries

DxIntel will not replace or reinterpret the national TB diagnostic algorithm, and it will not issue a diagnosis, a treatment decision or a clinical conclusion. It will not replace CAD products already deployed by the programme, and it will not re-process chest X-rays where CAD scores are already available through TIBULIMS [3]. It will not create a parallel registry, a parallel reporting channel or a parallel specimen-tracking system, and no facility will be asked to record data twice. It will not act on patient-identifiable data without IRB approval, a NACOSTI licence, an executed data sharing agreement and the required consent [17]. It will not make claims about individual patients beyond operational prioritisation of diagnostic workflow, and it will not present predictive output as certain. It will not depend on connectivity, because a system that fails when the network does is unusable in the counties where the loss is concentrated.

## 8. Expected patient reach and the Kisumu-Siaya referral network

The brief asks for expected patient reach and for the Kisumu and Siaya referral network to be clarified. The figures below are planning estimates built on published national ratios, stated openly so the partner can correct them during the context call.

On reach, the arithmetic runs as follows. The two counties hold 2,148,757 residents on 2019 census figures, about 4.5 percent of Kenya's population of 47,564,296 [22][23]. Nationally, 1,171,802 presumptive TB cases were identified in 2024 against a workload of 117,331,065, roughly 2.5 percent of the population per year [1]. On that ratio the two counties generate approximately 53,000 presumptive cases a year. If the investigation rate rose from the 2024 national level of 50 percent to 65 percent, which is within the range Kenya has already demonstrated in 2022 and 2023 [1], about 7,900 additional presumptive cases would be investigated each year. At the 12 percent confirmation rate among investigated presumptive cases recorded in 2024, roughly 980 additional TB cases would be confirmed annually, of which about 730 would be bacteriologically confirmed and 250 clinically diagnosed. Set against the missed burden, applying the national 22 percent treatment coverage gap to the two counties gives approximately 1,230 incident cases a year that are currently neither diagnosed nor reported.

The second reach channel is imaging. If the county allocation placed six portable digital X-ray units with AI in the two counties, a fleet of that size working ten screenings a day across 250 working days would produce roughly 15,000 screens a year, and at the national 3.3 percent presumptive rate about 500 additional presumptive cases would be routed into molecular testing, each of them visible to the triage module rather than lost in a register. The unit count is the assumption most in need of partner confirmation, because the national deployment of 80 machines across 47 counties [5] does not publish a county allocation.

On the referral network, what can be stated today is structural. Kenya's health system runs six levels from community services to national referral, divided into 47 counties and 308 TB control zones [3]. Molecular capacity is concentrated in hubs: 208 GeneXpert sites with 219 machines were actively supported and monitored in 2024, with results bundled monthly into TIBULIMS and dispatched automatically by SMS and email, and 78 TrueNat devices were in active use [1]. Specimens needing culture, line probe assays or phenotypic drug susceptibility testing move to the National Tuberculosis Reference Laboratory and to KEMRI at Kisiani through the Integrated Laboratory Specimen Referral System, supported by motorcycle riders, couriers and health workers, with 97 riders supported to strengthen sample networking in 2023 and the review of the 2019 referral guidelines in progress [1][2]. The 2023 diagnostic network assessment found regular stockouts of laboratory commodities, short staffing and high turnover among laboratory and clinical staff, and recommended increasing the 10-colour GeneXpert fleet to 52 machines so that average service distance for XDR testing falls below 50 km with more than 99 percent of the population within 70 km [1][3]. Kit supply is a second constraint on the same pathway: first-line TB commodities take about one month from order to delivery, while drug-resistant regimens have been transferred to KEMSA with a 48 to 72 hour turnaround from notification to commodity delivery [1].

Four questions must be settled with the partner in the context call, and DxIntel should not guess them. How many diagnostic sites does each county operate, and which platform at each, since the county rows of the 2023 census and the diagnostic network assessment are not public. What is the current median specimen-to-result turnaround in each county, which determines whether the pilot targets routing, dispatch or instrument capacity. What share of specimens move by rider against by health worker, since that determines whether the routing module optimises a motorbike network or a human chain. And where the portable X-ray units are sited, in TB clinics or in general radiology, since that determines whether CAD scores arrive with the clinical record or separately.

## 9. Resource request

Four asks make the difference between a proposal and a pilot. A context call with the brief partner and the county TB coordinators of Kisumu and Siaya, to settle the four questions above and to agree the pilot facilities. A named technical contact at the DNTLD-P for the data-sharing pathway, including the TIBULIMS interface and the ethics approvals. A mentor review of the decision engine design and the evaluation protocol, to be requested through the ATF mentoring process when it opens. And the compute and API credits that the programme releases after Stage 5, which the model work depends on and which should be requested early rather than at the point of need.

## References

[1] Ministry of Health, Division of National Tuberculosis, Leprosy and Lung Disease Program, Annual Report 2024. https://nltp.co.ke/wp-content/uploads/2026/11/Annual-Report-2024_Final-Draft-.pdf

[2] Ministry of Health, Division of National Tuberculosis, Leprosy and Lung Disease Program, Annual Report 2023. https://nltp.co.ke/wp-content/uploads/2025/03/2023-Annual-Report.pdf

[3] Ministry of Health, Division of National Tuberculosis, Leprosy and Lung Disease Program, Operational Handbook for CAD and CXR Introduction. https://nltp.co.ke/wp-content/uploads/2026/10/Operational-Handbook-for-Cad-and-Cxr-Introduction.pdf

[4] Ministry of Health, "Kenya Intensifies Push to End TB as Over 90,000 Cases Treated in 2025", 24 March 2026. https://www.health.go.ke/kenya-intensifies-push-end-tb-over-90000-cases-treated-2025

[5] Division of National Tuberculosis, Leprosy and Lung Disease Program, TiBA Newsletter, Edition 16, September 2025. https://nltp.co.ke/wp-content/uploads/2025/09/TiBa-Newsletter-Edition-16_Final_web-1.pdf

[6] World Health Organization, WHO consolidated guidelines on tuberculosis, Module 2: Screening, 22 March 2021. https://www.who.int/publications/i/item/9789240022676

[7] Mungai B. et al., "Accuracy of computer-aided chest X-ray in community-based tuberculosis screening: Lessons from the 2016 Kenya National Tuberculosis Prevalence Survey", PLOS Global Public Health. https://journals.plos.org/globalpublichealth/article?id=10.1371/journal.pgph.0001272

[8] Kenya National Tuberculosis Programme, "Kenya tuberculosis prevalence survey 2016: Challenges and opportunities of ending TB in Kenya". https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6306266/

[9] "Multi-modal AI approach for Early Tuberculosis Detection by combining symptom, imaging, and clinical data", Indian Journal of Tuberculosis, December 2025. https://pubmed.ncbi.nlm.nih.gov/41402023/

[10] "Hybrid deep learning system combining radiological and clinical data for improved tuberculosis diagnosis", Indian Journal of Tuberculosis, December 2025. https://pubmed.ncbi.nlm.nih.gov/41402017/

[11] "Deep learning for automated sputum smear microscopy in tuberculosis diagnosis", Indian Journal of Tuberculosis, December 2025. https://pubmed.ncbi.nlm.nih.gov/41402013/

[12] World Health Organization, Global tuberculosis report 2025. https://www.who.int/teams/global-programme-on-tuberculosis-and-lung-health/tb-reports/global-tuberculosis-report-2025

[13] Ministry of Health, National Strategic Plan for Tuberculosis, Leprosy and Lung Health 2023/24 - 2027/28, Executive Summary. https://nltp.co.ke/wp-content/uploads/2024/01/NSP-Exec-Summary_Final_11_01_2024.pdf

[14] Ministry of Health, Kenya Health Facility Census Report, September 2023. https://www.health.go.ke/sites/default/files/2024-01/Kenya%20Health%20Facility%20Census%20Report%20September%202023.pdf

[15] World Health Organization Regional Office for Africa, Kenya Health Facility Assessment: Quality of Care and Human Resources for Health Report 2024. https://www.afro.who.int/sites/default/files/2026-08/Kenya%20Health%20Facility%20Assessment%20Quality%20of%20Care%20and%20Human%20Resources%20for%20Health%20Report%202024.pdf

[16] Stop TB Partnership, Kenya Digital TB Surveillance System Assessment Report. https://tbassessment.stoptb.org/assets/docs/Digital%20TB%20Surveillance%20System%20Assessment%20All%20Country%20Reports/Kenya%20Digital%20TB%20Surveillance%20System%20Assessment%20Report.pdf

[17] Ministry of Health, The Digital Health (Health Information Management Procedures) Regulations, 2025, Legal Notice 76 of 2025. https://www.dha.go.ke/uploads/The_Digital_Health_Health_Information_Management_Procedures_Regulations_2025_d3437d6834.pdf

[18] Office of the Data Protection Commissioner, Guidance Note on the Processing of Health Data, December 2023. https://www.odpc.go.ke/wp-content/uploads/2024/02/ODPC-Guidance-Note-on-Processing-of-Health-Data.pdf

[19] World Health Organization, Harnessing Artificial Intelligence for Health. https://www.who.int/teams/digital-health-and-innovation/harnessing-artificial-intelligence-for-health

[20] African Technology Forum, ATF AI Challenge frequently asked questions. https://www.atfchallenge.org/faq

[21] African Technology Forum, ATF AI Challenge. https://www.atfchallenge.org/

[22] Kenya National Bureau of Statistics, 2019 Kenya Population and Housing Census, Volume I: Kenya Counties. https://repository.knbs.or.ke/server/api/core/bitstreams/4ec8e85f-c86c-45b0-bb62-6b926e6b5c45/content

[23] County Government of Kisumu, Kisumu County Statistical Abstract 2024. https://www.kisumu.go.ke/wp-content/uploads/FINAL-KISUMU-CSA-2024.pdf

[24] Division of National Tuberculosis, Leprosy and Lung Disease Program, Kenya TB Diagnostic Algorithm. https://nltp.co.ke/wp-content/uploads/2025/10/TB-Dianostic-Algorithm.pdf

[25] Innovation Bridge, Futurelife Research Foundation. https://innovationbridge.info/ibportal/content/futurelife-research-foundation

[26] Kenya News Agency, "Data driven approach best strategy in the fight against TB, says specialist", 11 July 2025. https://www.kenyanews.go.ke/data-driven-approach-best-strategy-in-the-fight-against-tb-says-specialist/

[27] National Tuberculosis and Leprosy Programme, Report of the End-Term Review of the National Tuberculosis, Leprosy and Lung Health Programme, 2022. https://nltp.co.ke/wp-content/uploads/2023/06/Final-Kenya-End-Term-Review-Final-25_9th-April_2022_compressed-1.pdf

[28] Parliament of Kenya, Report on Measures and Progress achieved in Realization of National Values and Principles of Governance 2023/2024. https://www.parliament.go.ke/sites/default/files/2024-11/Report%20on%20Measures%20and%20Progress%20achieved%20in%20Realization%20of%20National%20Values_1.pdf
