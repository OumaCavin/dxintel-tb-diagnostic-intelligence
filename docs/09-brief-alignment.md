# Brief alignment and team framing

This document records how the DxIntel proposal answers the brief as the team framed it in its own note, and where the framing is carried in this repository. It exists so that a reviewer comparing the proposal against the brief note can see the correspondence without hunting for it.

## Why this brief was selected

| Field | Entry |
| --- | --- |
| Recommended brief | AI-Enabled Multimodal TB Diagnostic Intelligence System (DxIntel) |
| Partner | Futurelife Research Foundation |
| Sector | Health |
| Geographical focus | Kisumu and Siaya counties, Kenya |
| Fit with team background | AI, health data science, machine learning, healthcare |
| Assessment | Excellent |

The reasoning recorded at selection was that the brief combines AI engineering, machine learning, healthcare data analytics, clinical workflows and public health impact in a single problem, which matches what the team can build and what the programme is able to evaluate. The proposal carries that reasoning forward by treating the brief as an intelligence problem rather than a screening problem: the diagnostic instruments already exist in the target counties, and the gap is the decision between them.

## Brief description and the four components

The brief is described as an AI-enabled platform that connects patient assessment, specimen management, laboratory capacity and diagnostic referrals into one intelligent workflow. That workflow splits into four components, and DxIntel implements them as four modules:

| Component in the brief note | DxIntel module | Primary instrument | Pilot objective |
| --- | --- | --- | --- |
| Patient triage intelligence | Module 1, cascade triage and prioritisation | Presumptive register, symptom screen, HIV status, CXR and CAD score | Investigation rate at least 10 points above the facility baseline |
| Specimen intelligence | Module 2, specimen quality and routing | Collection checklist, local invalid and rejection history | Invalid rate halved, routing to earliest completion |
| Laboratory intelligence | Module 3, laboratory capacity and performance | TIBULIMS instrument events, stock and downtime records | Median specimen-to-result turnaround reduced by 30 percent |
| Referral intelligence | Module 4, referral pathway tracking | Pickup manifests, transit times, remote specimen logging | Confirmed-to-treatment initiation at 90 percent |

The mapping is one to one, and the alignment is drawn in [diagrams/13-brief-component-alignment.mmd](diagrams/13-brief-component-alignment.mmd).

## Guardrails carried into the design

Three constraints from the note are treated as binding design rules rather than as aspirations.

The system complements the existing national TB diagnostic algorithms and never replaces clinical professionals. Every DxIntel output is a ranked worklist with reason codes that a named clinician accepts, reorders or overrides, and the platform falls back to the national algorithm order whenever its inputs are missing or stale.

A complete autonomous TB diagnostic system is out of scope for the challenge. The platform never issues a diagnosis, a treatment decision or a clinical conclusion, and molecular WHO-recommended rapid diagnostic tests remain the confirmatory standard. The scope boundaries are stated in full in [15-scope-boundaries.mmd](diagrams/15-scope-boundaries.mmd).

The deliverable is a working, measurable decision-support prototype rather than a document. That is why the evaluation plan defines operational endpoints, a shadow mode, subgroup release gates and a revert path before the pilot rather than after it, in [04-evaluation-plan.md](04-evaluation-plan.md).

## Team framing

The team operates as **DxBridge AI**, described as a multidisciplinary team focused on building practical, AI-powered healthcare solutions that improve diagnostic efficiency, clinical decision support and patient outcomes. The stated goal is to turn real-world healthcare challenges into practical, scalable and measurable AI-powered solutions.

The recorded tagline is "Bridging healthcare data, intelligent diagnostics and timely patient care."

The team brand asset is the circular DxBridge AI mark in [../assets/dxbridge-ai-logo.png](../assets/dxbridge-ai-logo.png), carrying the lines "Bridging Data, Intelligence & Better Health" and "AI for TB & Public Health Innovation". The written tagline and the line on the mark differ, and the team should settle on one before the pitch; the written tagline is used in this repository.

The team description also records an openness to collaboration with medicine, laboratory sciences, public health, epidemiology, UX/UI design and business strategy, which is directly relevant to the three join requests currently pending on the team record: a clinical or public health perspective would strengthen the design of the triage rules and the evaluation protocol, and a UX and UI perspective would strengthen the facility worklist, which is the surface clinicians will judge the platform by.

## Where each element of the note now lives

| Note element | Location in this repository |
| --- | --- |
| Brief selection and fit assessment | This document, above |
| Four components | [08-diagrams.md](08-diagrams.md) and [02-system-design.md](02-system-design.md) |
| Description of the platform | [PROPOSAL.md](../PROPOSAL.md) |
| Guardrails | [PROPOSAL.md](../PROPOSAL.md), scope boundaries section, and [15-scope-boundaries.mmd](diagrams/15-scope-boundaries.mmd) |
| Team identity and attribution | [../AUTHORS.md](../AUTHORS.md), [../README.md](../README.md), [../assets/dxbridge-ai-logo.png](../assets/dxbridge-ai-logo.png) |
