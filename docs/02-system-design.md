# System design

This document specifies the DxIntel platform to the level an engineering team can build against. It complements the proposal at [../PROPOSAL.md](../PROPOSAL.md) and the evidence base at [01-evidence-base.md](01-evidence-base.md).

## Design principles

**The national algorithm stays authoritative.** DxIntel never rewrites the diagnostic algorithm. It ranks work and proposes the next action inside it.

**Missing data degrades to current practice.** When inputs are absent or stale, the system falls back to the algorithm order rather than producing a ranking. Sparse data must never become confident output.

**Nothing is a diagnosis.** Outputs are worklists with reason codes. A named clinician accepts, reorders or overrides every item, and the decision is logged.

**The platform consumes what already exists.** CAD scores and instrument results arrive through TIBULIMS, and programme data arrives through TIBU and KHIS2 extracts [3][16]. No facility records anything twice, and no parallel registry is created.

**Offline tolerance is a requirement, not an aspiration.** Electricity, connectivity and staffing constraints are named barriers to the national CAD and CXR rollout [3], so a facility tablet must work for a full shift without a network.

**Every recommendation is explainable.** The evidence behind a ranking is retrievable, and the confidence band is published alongside it.

## Architecture

```mermaid
flowchart TB
  subgraph L4["Layer 4 - Delivery"]
    Worklist["Facility worklist"]
    Dashboard["County dashboard"]
    CourierView["Courier and routing view"]
    PartnerExport["Partner export"]
    AuditConsole["Audit console"]
  end

  subgraph L3["Layer 3 - Decision engine"]
    Fusion["Multimodal fusion model"]
    Rules["Rules engine with clinician-agreed weights"]
    Fallback["Fallback to national algorithm order"]
    Gates["Calibration and subgroup release gates"]
    Audit["Append-only audit log"]
  end

  subgraph L2["Layer 2 - Features and normalisation"]
    Clinical["Clinical features"]
    Imaging["Imaging and CAD features"]
    Lab["Laboratory features"]
    Ops["Operational features"]
    Epi["Epidemiological features"]
    Fresh["Freshness flags and de-identification"]
  end

  subgraph L1["Layer 1 - Evidence ingestion"]
    TIBUIn["TIBU extracts"]
    TIBULIMSIn["TIBULIMS instrument and CAD events"]
    KHIS2In["KHIS2 aggregates"]
    FacilityIn["Facility working data"]
    NetworkIn["Courier, stock and downtime records"]
  end

  L1 --> L2
  L2 --> L3
  L3 --> L4
  Gates --> Fusion
  Fallback --> Rules
```

The full set of architecture, data flow, deployment, governance and evaluation diagrams is listed in [08-diagrams.md](08-diagrams.md). The same diagrams are stored as standalone Mermaid sources in [diagrams/](diagrams/), one file per view, so each can be rendered or edited independently.

### Layer 1: evidence ingestion

| Source | Content | Cadence available | Granularity |
| --- | --- | --- | --- |
| TIBULIMS | GeneXpert, TrueNat and CAD screening outputs, centralised before transfer into TIBU and then KHIS2 [3] | Daily where the instrument is connected | Instrument run, specimen, facility |
| TIBU | Case-based TB notification, entered by sub-county coordinators for the facilities they cover, quarterly aggregation to KHIS2 [16] | Monthly to quarterly | Case |
| KHIS2 | Programme aggregates, dashboards, county allocation and digital ordering [16][22] | Quarterly | Aggregate |
| Facility records | Presumptive register, symptom screen, HIV status, CXR and CAD score where captured, specimen collection log | Daily | Patient or specimen |
| Reference laboratory | Remote specimen logging for culture, line probe assays and drug susceptibility testing, covering 28 counties and 734 facilities at the National Tuberculosis Reference Laboratory and 10 counties and 68 facilities at KEMRI Kisiani [1] | Real time where implemented | Specimen |
| Network operations | Courier and rider manifests, commodity consumption, instrument maintenance events | Daily | Trip, facility, instrument |

Monthly extracts plus daily facility-level working data form the practical working set. Quarterly aggregates are used for trend and reporting, never for live operational decisions.

### Layer 2: features and normalisation

Features are grouped by provenance so that each recommendation can name its evidence.

- Clinical: age, sex, body mass index, symptom screen and duration, HIV status and ART status, previous TB history, pregnancy and paediatric flags, disability and comorbidity flags [1].
- Imaging: CAD abnormality score, presence and type of chest X-ray, zone of abnormality, radiologist or CAD verification status, image age [7].
- Laboratory: platform (GeneXpert Ultra, TrueNat, TB-LAMP, LF-LAM), result, rifampicin resistance, invalid or error state, run duration, reagent lot and cartridge count remaining [1].
- Operational: queue position, time since presumptive identification, courier availability, distance and estimated transit time to candidate laboratories, stock position, instrument downtime, service level agreement breach history [1].
- Epidemiological: facility and zone notification rate, local prevalence proxy, coinfection rate, and seasonality [1].

Normalisation includes unit harmonisation across platforms, de-identification, and a freshness flag on every feature. Features older than their tolerance are excluded from the model and reported as missing, so that a stale feed produces a documented gap rather than a silent error.

### Layer 3: decision engine

The engine combines a transparent rules engine with a learned ranking model. The rules engine is the baseline and the fallback; it encodes clinical priority, urgency of treatment given HIV coinfection and paediatric status, and operational feasibility such as stock and transport. The learned model replaces the rule weights only after it demonstrates better ranking on held-out retrospective data, measured against the operational outcome rather than against an accuracy metric alone.

Fusion follows the published multimodal approach: a vision encoder over imaging, a tabular encoder over structured variables, cross-modal attention joining them, and a contrastive objective that aligns representations for the same patient while separating different patients [9][10]. The output is a calibrated probability, an explanation listing the top contributing features, and an uncertainty flag.

Fallback rule, applied in this order: if the model is unavailable, if the required inputs are missing, or if the freshness tolerance is exceeded, the engine emits the rules-engine order and marks the item as operating in fallback. A clinician cannot tell which mode produced a recommendation from the interface alone, so the mode is displayed explicitly.

### Layer 4: delivery

| Surface | User | Purpose |
| --- | --- | --- |
| Worklist | Facility TB focal point | Ordered presumptive cases awaiting investigation, with reason codes and one-tap override |
| Dashboard | County TB coordinator | Cascade metrics by facility, zone and county, with stock, downtime and turnaround |
| Courier view | Riders and couriers | Pickup manifest ordered by urgency, with destination routing |
| Partner export | Brief partner and programme | De-identified aggregate reporting pack, monthly |
| Audit console | Programme supervisors | Review of overrides, mode changes, fallback events and subgroup performance |

## Module specifications

### Patient triage intelligence

Purpose: decide who is investigated next when testing capacity is short. Inputs are the presumptive register, symptom screen, HIV status, CAD score where available, clinical flags, stock levels, transport capacity and distance to the nearest functioning instrument. Output is a worklist with reason codes for the focal point and the county coordinator. Owner: facility focal point, supervised by the county coordinator. Non-goal: deciding that a person does or does not have TB.

### Specimen intelligence

Purpose: move the right specimen to the right laboratory without avoidable loss. It performs pre-analytical checks before the specimen leaves the facility, flags specimens at elevated risk of invalid or rejected results using local invalid-rate and rejection-history signals, and routes to the laboratory with the earliest completion time rather than the shortest distance. It extends the remote specimen logging already operated by the National Tuberculosis Reference Laboratory with AMREF and by KEMRI at Kisiani, which lets hub facilities verify specimens before they are rejected [1]. Instrument reliability feeds the routing cost model, including the Cepheid service level agreement record in which error components were resolved within five days only 54 percent of the time [1]. Owner: laboratory focal point and courier coordinator. Non-goal: replacing the existing referral system or creating a parallel specimen tracker.

### Laboratory intelligence

Purpose: make laboratory capacity and its failures visible and predictable. It tracks instrument utilisation, cartridge and reagent stock against consumption, instrument downtime, error and invalid rates by platform, result dispatch through TIBULIMS, SMS and email, and maintenance service level agreement performance, which in 2024 recorded error components resolved within five days only 54 percent of the time [1]. Owner: laboratory focal point with the county TB coordinator. Non-goal: laboratory procurement decisions, which belong to the programme.

### Referral intelligence

Purpose: make the referral pathway visible and predictable. It tracks pickup manifests, transit times, remote specimen logging, rejection reasons at hub laboratories, and the share of specimens moved by riders against those moved by health workers [1][2]. It flags the bottleneck at the level of the TB control zone and the courier route and proposes a reroute for every exception. Owner: county TB coordinator with the courier coordinator. Non-goal: a national dashboard, which already exists in KHIS2 [16].

## Record schemas

Provisional field sets for the pilot. Schemas are versioned and additive; a breaking change requires a new version and a migration note.

**presumptive_case**

| Field | Type | Notes |
| --- | --- | --- |
| case_id | string | Opaque identifier generated at the facility |
| facility_id, zone_id, county | string | Organisation keys |
| identified_at | timestamp | When the presumptive status was recorded |
| age_band, sex | enum, enum | Bands rather than dates of birth |
| hiv_status | enum | unknown allowed |
| symptom_screen | object | Presence and duration of each symptom |
| cad_score | number, nullable | Null when no imaging is available |
| priority_score | number | Output of the decision engine |
| reason_codes | array of string | Human-readable justification |
| engine_mode | enum | model, rules, fallback |
| status | enum | queued, in_progress, tested, referred, closed |
| override_by, override_reason | string, string | Populated on clinician override |

**specimen**

| Field | Type | Notes |
| --- | --- | --- |
| specimen_id | string | Opaque identifier |
| case_id | string | Foreign key |
| collected_at, received_at | timestamp | Used for turnaround measurement |
| quality_flags | array of string | Pre-analytical findings |
| target_lab_id | string | Chosen by routing |
| transit_method | enum | rider, courier, health worker, in_house |
| invalid_risk | number | Model estimate at dispatch |
| result_state | enum | pending, detected, not_detected, invalid, error, rejected |

**instrument_event**

| Field | Type | Notes |
| --- | --- | --- |
| event_id | string | Opaque identifier |
| instrument_id, platform | string, enum | GeneXpert, TrueNat, LAMP, other |
| facility_id | string | Organisation key |
| run_started, run_completed | timestamp | Durations feed downtime analytics |
| result_state | enum | As for specimen, at instrument level |
| cartridge_lot | string | Traceability to stock |
| dispatched_via | enum | TIBULIMS, SMS, email, none |

**network_node**

| Field | Type | Notes |
| --- | --- | --- |
| node_id | string | Facility, hub laboratory or reference site |
| node_type | enum | facility, hub_lab, reference_lab |
| tier | enum | Level 1 to level 6 of the health system [3] |
| zone_id, county | string | TB control zone reference [3] |
| platforms | array of string | Instruments available on site |
| capacity_per_day | number | Where known |
| stock_positions | object | Cartridge and reagent counts |

## Non-functional requirements

- The facility client renders a full worklist in under two seconds on a mid-range Android device with no network, and synchronises opportunistically.
- All health data is encrypted in transit and at rest, with role-based access and a complete audit trail of reads and writes [17].
- Every recommendation carries the engine mode, the model version, the timestamp and the contributing features, and is reproducible from the stored inputs.
- No personally identifiable information leaves the facility boundary unless a data sharing agreement and consent are in force for that specific purpose [17].
- The platform degrades to read-only when downstream systems are unavailable, so reporting never becomes the reason care stops.

## Out of scope for the platform

DxIntel does not perform diagnostic interpretation, does not issue clinical conclusions, does not replace CAD products or the national algorithm, does not manage drug stock or issue commodities, does not act as a notification registry, and does not make predictions about individual patients beyond ordering diagnostic work. Each of these boundaries appears again in the proposal's scope section and in the risk register.
