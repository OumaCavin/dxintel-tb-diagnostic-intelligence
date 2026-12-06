# DxIntel

AI-Enabled Multimodal TB Diagnostic Intelligence System for Kisumu and Siaya counties, Kenya.

- **Team:** DxBridge AI - Cavin Otieno Ouma (lead), Sharon Mwangi, Brian Kipyego
- **Programme:** ATF AI Challenge, Stage 3 proposal
- **Partner brief:** Futurelife Research Foundation, "AI-Enabled Multimodal TB Diagnostic Intelligence System (DxIntel)"
- **Status:** Proposal submitted for partner review, team deadline 2026-12-08 14:55 UTC

## What DxIntel is

DxIntel is a decision-support layer for Kenya's tuberculosis diagnostic cascade. It does not replace a diagnostic test and does not overrule the national TB algorithm. It sits between the moment a person is identified as a presumptive TB case and the moment a confirmed result reaches the clinician who must act on it, and at each node it answers one question: who should be served next, and what should be done differently?

The system has four layers - evidence ingestion, feature and normalisation, a multimodal decision engine, and delivery through mobile-first screens, worklists and dashboards - and three operational modules built on that engine: cascade triage and prioritisation, specimen quality and routing, and network and turnaround intelligence. Every output is a ranked worklist with a reason code, served to a named clinician who can accept, reorder or override it. Nothing is a diagnosis.

## The problem in numbers

Kenya has the instruments and the reporting backbone. What it lacks is an intelligence layer that reads the signals together.

- In 2024 Kenya identified 1,171,802 presumptive TB cases but investigated only 587,395 of them, a 50 percent rate, leaving 584,407 people identified as presumptive without a TB test.
- TrueNat, the point-of-care molecular platform scaled to 78 devices nationally, produced an 18 percent invalid rate across 61,364 tests in 2024, up from 8 percent in 2023.
- Siaya and Kisumu carry the highest TB and HIV coinfection rates in the country, 57 and 54 percent against a national 25 percent.

Sources and full citations are in [docs/01-evidence-base.md](docs/01-evidence-base.md) and [docs/references.md](docs/references.md).

## Repository contents

| Path | Contents |
| --- | --- |
| [PROPOSAL.md](PROPOSAL.md) | The Stage 3 proposal submitted to ATF, with the evidence base and the response to the partner's open questions |
| [docs/01-evidence-base.md](docs/01-evidence-base.md) | Kenya TB cascade data, county burden, machine-assisted detection evidence, facility capacity |
| [docs/02-system-design.md](docs/02-system-design.md) | Architecture, the three modules, the decision engine, proposed record schemas |
| [docs/03-data-access-and-ethics.md](docs/03-data-access-and-ethics.md) | Data pathways and latency, access permissions, governance, security duties |
| [docs/04-evaluation-plan.md](docs/04-evaluation-plan.md) | Baselines, validation sequence, pilot thresholds, analysis methods |
| [docs/05-risk-register.md](docs/05-risk-register.md) | Risks, likelihood, mitigation, owners and triggers |
| [docs/06-roadmap-and-team.md](docs/06-roadmap-and-team.md) | ATF stage mapping, 90-day build plan, team roles, dependencies |
| [docs/07-partner-context-call-agenda.md](docs/07-partner-context-call-agenda.md) | Agenda and questions for the brief partner and county coordinators |
| [docs/references.md](docs/references.md) | Annotated source list with URLs and retrieval dates |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Commit format, authorship rules, repository conventions |
| [AUTHORS.md](AUTHORS.md) | Team roles and document ownership |
| [CITATION.cff](CITATION.cff) | Citation metadata for the repository |

## Stage 3 preparation

The programme requires every team member to complete the AI School before a team's proposal can be submitted, and the proposal deadline for this team is 2026-12-08 14:55 UTC. The immediate sequence is:

1. Submit the proposal text from [PROPOSAL.md](PROPOSAL.md) on the team dashboard.
2. Book the partner context call using [docs/07-partner-context-call-agenda.md](docs/07-partner-context-call-agenda.md).
3. Complete all remaining AI School lessons and confirm the learning certificates for all three members.
4. Link this repository to the team record on the ATF dashboard.

After the proposal is accepted, the warm-up exercise is built and deployed as a web application with its public URL and this repository submitted for evaluation. The build phase that follows has 90 days, ending at the cohort MVP deadline of 30 April 2027, with a public repository, demonstration video, slides and supporting documents submitted for judging in May 2027.

## Contribution and authorship conventions

All commits use the conventional format type(scope): description, and are authored under the repository identity, with file authorship attributed to Cavin Otieno Ouma and the DxBridge AI team. Every numeric claim in this repository carries a source citation. English is the only language used. No patient-identifiable data, credentials or tokens are ever committed. The full rules are in [CONTRIBUTING.md](CONTRIBUTING.md).

## Citation

Cite this work using the metadata in [CITATION.cff](CITATION.cff), or as:

> Cavin Otieno Ouma, Sharon Mwangi and Brian Kipyego. DxIntel: AI-Enabled Multimodal TB Diagnostic Intelligence for Kisumu and Siaya. DxBridge AI, 2026. https://github.com/OumaCavin/dxintel-tb-diagnostic-intelligence

## License

Released under the MIT License. See [LICENSE](LICENSE).

## Attribution

Prepared by Cavin Otieno Ouma for the DxBridge AI team, in response to the Futurelife Research Foundation brief. Health data remains under the control of the Ministry of Health, the county governments and the National Tuberculosis, Leprosy and Lung Disease Programme; DxBridge AI acts only as a data processor under an executed data sharing agreement.
