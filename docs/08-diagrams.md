# Diagrams

Nineteen diagrams are stored in this repository. Four of them, numbered 16 to 19, are print layouts: they carry the same information as their full counterparts but are arranged in horizontal stages so that the text stays legible at A4 width. They are the figures used in the submission documents.

Every diagram in this repository is stored twice: as a standalone Mermaid source file under [diagrams/](diagrams/) that holds pure Mermaid syntax with no markdown wrapper, and rendered inline below so that GitHub displays it directly. The rendered copies are generated from the source files, so editing a source file and regenerating this page keeps the two in step.

| Source | View |
| --- | --- |
| [diagrams/01-system-context.mmd](diagrams/01-system-context.mmd) | System context |
| [diagrams/02-layered-architecture.mmd](diagrams/02-layered-architecture.mmd) | Layered architecture |
| [diagrams/03-container-components.mmd](diagrams/03-container-components.mmd) | Container and component view |
| [diagrams/04-data-flow.mmd](diagrams/04-data-flow.mmd) | End-to-end diagnostic data flow |
| [diagrams/05-triage-workflow-sequence.mmd](diagrams/05-triage-workflow-sequence.mmd) | Triage workflow sequence |
| [diagrams/06-specimen-lifecycle-state.mmd](diagrams/06-specimen-lifecycle-state.mmd) | Specimen lifecycle |
| [diagrams/07-decision-engine-flow.mmd](diagrams/07-decision-engine-flow.mmd) | Decision engine control flow |
| [diagrams/08-governance-access-flow.mmd](diagrams/08-governance-access-flow.mmd) | Data access and governance pathway |
| [diagrams/09-data-model-entity-relationship.mmd](diagrams/09-data-model-entity-relationship.mmd) | Data model |
| [diagrams/10-build-roadmap-gantt.mmd](diagrams/10-build-roadmap-gantt.mmd) | Ninety-day build plan |
| [diagrams/11-deployment-topology.mmd](diagrams/11-deployment-topology.mmd) | Deployment topology and security boundaries |
| [diagrams/12-cascade-leak-analysis.mmd](diagrams/12-cascade-leak-analysis.mmd) | Where the diagnostic cascade leaks |
| [diagrams/13-brief-component-alignment.mmd](diagrams/13-brief-component-alignment.mmd) | Alignment with the four components in the team brief note |
| [diagrams/14-monitor-evaluate-adapt-loop.mmd](diagrams/14-monitor-evaluate-adapt-loop.mmd) | Monitor, evaluate and adapt cycle |
| [diagrams/15-scope-boundaries.mmd](diagrams/15-scope-boundaries.mmd) | Scope boundaries |
| [diagrams/16-cascade-path-print.mmd](diagrams/16-cascade-path-print.mmd) | Cascade path and leaks, print layout |
| [diagrams/17-decision-engine-print.mmd](diagrams/17-decision-engine-print.mmd) | Decision engine and fallback, print layout |
| [diagrams/18-data-access-path-print.mmd](diagrams/18-data-access-path-print.mmd) | Data access pathway, print layout |
| [diagrams/19-end-to-end-path-print.mmd](diagrams/19-end-to-end-path-print.mmd) | End-to-end patient path, print layout |

## System context

How DxIntel sits between the people who generate TB signals, the national information systems that already exist, and the decisions that follow.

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

Source: [diagrams/01-system-context.mmd](diagrams/01-system-context.mmd)

## Layered architecture

The four layers of the platform, from evidence ingestion to the surfaces that a clinician, coordinator or partner actually uses.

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

Source: [diagrams/02-layered-architecture.mmd](diagrams/02-layered-architecture.mmd)

## Container and component view

The deployable units of the platform and the stores behind them, including the offline-first client at the facility.

```mermaid
flowchart LR
  subgraph Edge["Edge at the facility"]
    direction TB
    PWA["Facility PWA<br/>offline-first worklist"]
    Sync["Sync gateway<br/>opportunistic and encrypted"]
  end

  subgraph Services["DxIntel services"]
    direction TB
    Ingest["Ingestion adapters<br/>TIBU, TIBULIMS, KHIS2, facility"]
    FeatureSvc["Feature service<br/>normalisation, de-identification, freshness"]
    EngineSvc["Decision engine<br/>fusion model, rules, fallback"]
    AuditSvc["Audit service<br/>append-only event log"]
    DashSvc["Dashboard service"]
    ExportSvc["De-identified export service"]
  end

  subgraph Stores["Data stores"]
    direction TB
    Raw["Raw landing zone<br/>de-identified extracts"]
    FeatureStore["Feature store"]
    ModelReg["Model registry<br/>versioned model card"]
  end

  PWA --> Sync --> Ingest --> Raw --> FeatureSvc --> FeatureStore --> EngineSvc
  EngineSvc --> AuditSvc
  EngineSvc --> DashSvc
  EngineSvc --> ExportSvc
  ModelReg --> EngineSvc
```

Source: [diagrams/03-container-components.mmd](diagrams/03-container-components.mmd)

## End-to-end diagnostic data flow

The journey of a presumptive case and its specimen, and the feedback loop that returns to the queue.

```mermaid
flowchart TD
  Start["Person presents with TB symptoms"] --> Screen["Screening and presumptive record"]
  Screen --> Queue["Presumptive case enters the triage queue"]
  Queue --> Score{"Decision engine<br/>inputs fresh and complete?"}
  Score -->|"no"| Rules["Rules engine order<br/>same as national algorithm"]
  Score -->|"yes"| Model["Fused priority score with reason codes"]
  Rules --> Work["Prioritised worklist"]
  Model --> Work
  Work --> Clinician{"Clinician accepts<br/>or reorders?"}
  Clinician -->|"override"| Log["Override captured as model signal"]
  Log --> Work
  Clinician -->|"accept"| Collect["Specimen collected<br/>pre-analytical quality check"]
  Collect --> Route["Routing decision<br/>earliest completion, not shortest distance"]
  Route --> Transit["Specimen in transit<br/>rider, courier or health worker"]
  Transit --> Hub["Hub laboratory<br/>remote logging and verification"]
  Hub --> Test["Molecular test<br/>GeneXpert Ultra, TrueNat, TB-LAMP"]
  Test --> Result{"Result state"}
  Result -->|"detected or not detected"| Dispatch["Result dispatch<br/>TIBULIMS, SMS, email"]
  Result -->|"invalid or error"| Recollect["Recollection request with risk explanation"]
  Recollect --> Collect
  Dispatch --> Link["Linkage to treatment"]
  Link --> Outcome["Outcome recorded for evaluation"]
  Outcome --> Monitor["County network intelligence<br/>turnaround, invalidity, stock, dispatch"]
  Monitor --> Work
```

Source: [diagrams/04-data-flow.mmd](diagrams/04-data-flow.mmd)

## Triage workflow sequence

One case, one shift: who does what, in which order, and where the system is silent.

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

Source: [diagrams/05-triage-workflow-sequence.mmd](diagrams/05-triage-workflow-sequence.mmd)

## Specimen lifecycle

Every state a specimen can occupy, including the quality failures and the recollection path.

```mermaid
stateDiagram-v2
  [*] --> Collected
  Collected --> QualityCheck : pre-analytical check at facility
  QualityCheck --> Recollect : quality or volume below standard
  Recollect --> Collected : new specimen collected
  QualityCheck --> Routed : checks passed
  Routed --> InTransit : pickup manifest issued
  InTransit --> Delayed : rider or courier unavailable
  Delayed --> InTransit : courier reassigned
  InTransit --> Received : arrival at hub laboratory
  Received --> Verified : remote logging and hub verification
  Verified --> Rejected : rejection at hub
  Rejected --> Recollect : recollection advised
  Verified --> Tested : accepted for testing
  Tested --> Valid : detected or not detected
  Tested --> Invalid : invalid or error result
  Invalid --> Recollect : recollection with risk explanation
  Valid --> ResultReleased : result dispatch via TIBULIMS, SMS, email
  ResultReleased --> Linked : patient linked to treatment
  Linked --> [*]
```

Source: [diagrams/06-specimen-lifecycle-state.mmd](diagrams/06-specimen-lifecycle-state.mmd)

## Decision engine control flow

The conditions under which the model is trusted, when the system falls back, and how clinician override feeds back into the model.

```mermaid
flowchart TD
  In["Case arrives from the presumptive register"] --> Fresh{"Freshness tolerance met<br/>for every required input?"}
  Fresh -->|"no"| Fallback["Fallback mode<br/>national algorithm order"]
  Fresh -->|"yes"| Missing{"Required inputs present?"}
  Missing -->|"no"| Fallback
  Missing -->|"yes"| Features["Feature assembly<br/>clinical, imaging, laboratory, operational, epidemiological"]
  Features --> Fusion["Multimodal fusion<br/>cross-modal attention and calibrated output"]
  Fusion --> Calib{"Calibration within band?"}
  Calib -->|"no"| Fallback
  Calib -->|"yes"| Subgroup{"Any subgroup more than 5 points<br/>below population sensitivity?"}
  Subgroup -->|"yes"| Fallback
  Subgroup -->|"no"| Output["Ranked worklist<br/>score, reason codes, uncertainty, engine mode"]
  Fallback --> Output
  Output --> Clinician{"Clinician decision"}
  Clinician -->|"accept"| Action["Next diagnostic action"]
  Clinician -->|"reorder or override"| Override["Override logged<br/>treated as model signal"]
  Override --> Features
  Action --> Monitor["Monitor turnaround, invalidity, stock, dispatch"]
  Monitor -->|"weekly cycle"| Features
```

Source: [diagrams/07-decision-engine-flow.mmd](diagrams/07-decision-engine-flow.mmd)

## Data access and governance pathway

Which data category requires which approvals before the team may touch it.

```mermaid
flowchart TD
  Need["Need for programme data"] --> Route{"Which data category?"}
  Route -->|"published statistics and imagery"| Public["Public sources<br/>cited in the repository"]
  Route -->|"de-identified aggregates"| DSA["Data sharing agreement<br/>with the health data controller"]
  Route -->|"personally identifiable information"| Consent["Written data-subject consent<br/>plus data sharing agreement"]
  Public --> NoPi["Permitted immediately<br/>no patient data held"]
  DSA --> IRB["Institutional review board approval<br/>registered under the NACOSTI Act"]
  Consent --> IRB
  IRB --> Licence["NACOSTI licence"]
  Licence --> Controller["Controller approval<br/>Cabinet Secretary for national data<br/>County Executive Committee Member for county data"]
  Controller --> Scope["Approved purpose and scope only<br/>no onward transfer"]
  Scope --> DPIA["Data protection impact assessment<br/>processors under contract, justified retention"]
  DPIA --> Operate["Operate within approved scope<br/>audit log, breach notification, incident response"]
  NoPi --> Operate
```

Source: [diagrams/08-governance-access-flow.mmd](diagrams/08-governance-access-flow.mmd)

## Data model

The four provisional record sets, with the keys that join them.

```mermaid
erDiagram
  PRESUMPTIVE_CASE ||--o{ SPECIMEN : produces
  SPECIMEN ||--o{ INSTRUMENT_EVENT : tested_by
  NETWORK_NODE ||--o{ PRESUMPTIVE_CASE : serves
  NETWORK_NODE ||--o{ INSTRUMENT_EVENT : hosts
  SPECIMEN }o--|| NETWORK_NODE : routed_to

  PRESUMPTIVE_CASE {
    string case_id PK
    string facility_id FK
    string zone_id
    string county
    datetime identified_at
    string age_band
    string sex
    string hiv_status
    string symptom_screen
    float cad_score
    float priority_score
    string reason_codes
    string engine_mode
    string status
    string override_by
  }

  SPECIMEN {
    string specimen_id PK
    string case_id FK
    datetime collected_at
    datetime received_at
    string quality_flags
    string target_lab_id FK
    string transit_method
    float invalid_risk
    string result_state
  }

  INSTRUMENT_EVENT {
    string event_id PK
    string instrument_id
    string platform
    string facility_id FK
    datetime run_started
    datetime run_completed
    string result_state
    string cartridge_lot
    string dispatched_via
  }

  NETWORK_NODE {
    string node_id PK
    string node_type
    string tier
    string zone_id
    string county
    string platforms
    int capacity_per_day
    string stock_positions
  }
```

Source: [diagrams/09-data-model-entity-relationship.mmd](diagrams/09-data-model-entity-relationship.mmd)

## Ninety-day build plan

The indicative 90-day build sequence, with the critical-path items marked.

```mermaid
gantt
  title Indicative 90-day build plan for the pilot
  dateFormat YYYY-MM-DD
  axisFormat %d %b
  excludes weekends

  section Month 1 - Permissions and offline validation
  Data sharing agreement drafted and IRB submission :crit, m1a, 2027-01-04, 28d
  Offline validation on public prevalence survey imagery :crit, m1b, 2027-01-11, 21d
  Rules baseline for triage built and documented :m1c, 2027-01-18, 21d

  section Month 2 - Replay and integration
  Retrospective cascade replay on de-identified extracts :crit, m2a, 2027-02-01, 28d
  Specimen routing prototype with courier integration :m2b, 2027-02-08, 21d
  Instrument event ingestion through TIBULIMS :crit, m2c, 2027-02-15, 21d
  County baseline extraction and agreement :m2d, 2027-02-15, 14d

  section Month 3 - Pilot setup and shadow mode
  Pilot facilities onboarded and trained :crit, m3a, 2027-03-01, 21d
  County dashboard build and instrumented metrics :m3b, 2027-03-01, 28d
  Shadow mode begins, no live decisions :crit, m3c, 2027-03-15, 17d

  section Month 4 - Live operation and evaluation
  Live operation in wedge order with override monitoring :crit, m4a, 2027-04-01, 25d
  Subgroup performance review and endpoint measurement :m4b, 2027-04-01, 25d
  Model card, write-up and demonstration assets :m4c, 2027-04-05, 25d
  Scale decision with the county and submission :crit, m4d, 2027-04-26, 5d
```

Source: [diagrams/10-build-roadmap-gantt.mmd](diagrams/10-build-roadmap-gantt.mmd)

## Deployment topology and security boundaries

Where the software runs, how it reaches the national systems, and where the security boundaries sit.

```mermaid
flowchart TB
  subgraph Zone1["Facility zone - Kisumu and Siaya"]
    direction LR
    Tablet["Facility tablet<br/>offline-first worklist, offline checklist"]
    Local["Local encrypted cache<br/>de-identified, time limited"]
    Gateway["Sync gateway<br/>opportunistic sync when connectivity returns"]
    Tablet --> Local --> Gateway
  end

  subgraph Zone2["County zone"]
    direction LR
    Coord["County coordinator console<br/>dashboard and exception alerts"]
    Courier["Courier and rider handset<br/>pickup manifest"]
  end

  subgraph Zone3["DxIntel platform - Kenya region hosting"]
    direction LR
    API["API gateway<br/>authentication, rate limiting"]
    Svc["Decision and dashboard services"]
    Store["Encrypted data stores<br/>de-identified extracts, feature store"]
    Logs["Audit and security logs<br/>tamper evident, monitored"]
    API --> Svc --> Store
    Svc --> Logs
  end

  subgraph Zone4["National TB systems"]
    direction LR
    TIBULIMS["TIBULIMS"]
    TIBU["TIBU"]
    KHIS2["KHIS2"]
    TIBULIMS --> TIBU --> KHIS2
  end

  Gateway -->|"mutual TLS, encrypted in transit and at rest"| API
  API -->|"event interface, read only where permitted"| TIBULIMS
  Coord --> API
  Courier --> API
  Logs -.->|"breach notification and incident response"| Programme["DNTLD-P and county information leads"]
```

Source: [diagrams/11-deployment-topology.mmd](diagrams/11-deployment-topology.mmd)

## Where the diagnostic cascade leaks

The national cascade with the three loss points that DxIntel is built to address.

```mermaid
flowchart TD
  Workload["Outpatient workload<br/>117,331,065 in 2024"] --> Screen["Screened for TB<br/>35,961,338"]
  Screen -->|"3.3 percent"| Presumptive["Presumptive TB cases identified<br/>1,171,802"]
  Presumptive -->|"49 percent in 2021<br/>62 percent in 2022<br/>61 percent in 2023<br/>50 percent in 2024"| Investigated["Presumptive cases investigated<br/>587,395"]
  Presumptive -.->|"LEAK 1<br/>584,407 never tested"| Untested["Untested presumptive cases<br/>largest single loss"]
  Investigated -->|"12 percent"| Confirmed["Confirmed TB<br/>73,014<br/>74 percent bacteriologically, 26 percent clinically"]
  Confirmed -.->|"LEAK 2<br/>TrueNat invalid rate 18 percent"| Invalid["Invalid and error results<br/>11,573 in 2024 on 61,364 tests"]
  Confirmed -->|"72 percent"| Started["Started on treatment<br/>52,235"]
  Confirmed -.->|"LEAK 3<br/>28 percent not started<br/>93 percent in 2023"| NotStarted["Confirmed cases not started on treatment<br/>verification required with the programme"]
  Started --> Link["Treatment and outcome recorded"]
  Link --> Reach["Missed burden<br/>26 percent of incident cases<br/>about 1,230 cases a year in the two counties"]
```

Source: [diagrams/12-cascade-leak-analysis.mmd](diagrams/12-cascade-leak-analysis.mmd)

## Alignment with the four components in the team brief note

How the four components named in the team brief note map onto the four DxIntel modules and the pilot objectives.

```mermaid
flowchart LR
  Brief["ATF brief: AI-Enabled Multimodal TB Diagnostic Intelligence<br/>complement the national algorithm with measurable decision support"]

  subgraph Note["Four components named in the team brief note"]
    direction TB
    P["Patient triage intelligence"]
    S["Specimen intelligence"]
    L["Laboratory intelligence"]
    R["Referral intelligence"]
  end

  subgraph Mod["DxIntel modules"]
    direction TB
    M1["Module 1<br/>Cascade triage and prioritisation"]
    M2["Module 2<br/>Specimen quality and routing"]
    M3["Module 3<br/>Laboratory intelligence"]
    M4["Module 4<br/>Referral pathway tracking"]
  end

  Brief --> P
  Brief --> S
  Brief --> L
  Brief --> R

  P --> M1
  S --> M2
  L --> M3
  R --> M4

  M1 --> O1["Objective<br/>investigation rate above 50 percent"]
  M2 --> O2["Objective<br/>invalid rate halved, routing to earliest completion"]
  M3 --> O3["Objective<br/>specimen turnaround reduced by 30 percent"]
  M4 --> O4["Objective<br/>treatment initiation at 90 percent"]
```

Source: [diagrams/13-brief-component-alignment.mmd](diagrams/13-brief-component-alignment.mmd)

## Monitor, evaluate and adapt cycle

The cycle that turns measurement into resource allocation, and the gates that decide whether to scale or revert.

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

Source: [diagrams/14-monitor-evaluate-adapt-loop.mmd](diagrams/14-monitor-evaluate-adapt-loop.mmd)

## Scope boundaries

What the platform does and, just as importantly, what it refuses to do.

```mermaid
flowchart TB
  subgraph InScope["In scope for DxIntel"]
    A["Prioritise who is investigated next"]
    B["Check specimen quality before dispatch"]
    C["Route specimens to earliest completion"]
    D["Track the referral pathway to result"]
    E["Show the county where the bottleneck is"]
    F["Every output is a worklist with reason codes,<br/>accepted, reordered or overridden by a clinician"]
  end

  subgraph OutScope["Explicitly out of scope"]
    G["Diagnosing TB"]
    H["Replacing or reinterpreting the national algorithm"]
    I["Re-processing chest X-rays where CAD scores already exist"]
    J["A parallel registry, reporting channel or specimen tracker"]
    K["Patient-identifiable data without IRB approval,<br/>NACOSTI licence, data sharing agreement and consent"]
    L["Dependence on connectivity"]
  end

  Algo["National TB diagnostic algorithm<br/>remains the confirmatory standard"] --> InScope
  InScope -.->|"must not replace"| OutScope
```

Source: [diagrams/15-scope-boundaries.mmd](diagrams/15-scope-boundaries.mmd)

## Cascade path and leaks, print layout

The cascade in three horizontal stages, laid out for the A4 proposal so that the printed text stays legible. It is the print variant of the fuller leak analysis below.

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


## Decision engine and fallback, print layout

The decision engine in three stages, from freshness checks through fusion and calibration to the ranked worklist and the named clinician. The print variant of the full control flow.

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


## Data access pathway, print layout

The data access pathway in three stages, from data categories through agreements and approvals to operation inside the approved scope. The print variant of the full governance flow.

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


## End-to-end patient path, print layout

The path of a presumptive case through the facility, the laboratory and the result, with the point where data enters. The print variant of the full diagnostic data flow.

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
