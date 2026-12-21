# DxIntel

![DxBridge AI team mark](assets/dxbridge-ai-logo.png)

**DxIntel** - AI-Enabled Multimodal TB Diagnostic Intelligence System for Kisumu and Siaya counties, Kenya.
*Bridging healthcare data, intelligent diagnostics and timely patient care.*

![Markdown](https://img.shields.io/badge/Markdown-083fa1?logo=markdown)
![Mermaid](https://img.shields.io/badge/Mermaid-19%20diagrams-8A2BE2?logo=mermaid)
![DOCX](https://img.shields.io/badge/DOCX-Open%20XML-2B579A?logo=microsoftword)
![PDF](https://img.shields.io/badge/PDF-A4%2028%20pages-B3261E?logo=adobeacrobatreader)
![GitHub](https://img.shields.io/badge/GitHub-181717?logo=github)
![licence](https://img.shields.io/badge/licence-MIT-green)

**For ATF reviewers:** the submission-ready proposal is in [submission/](submission/) as [Word](submission/DxIntel-proposal.docx) and [PDF](submission/DxIntel-proposal.pdf). The source text is [PROPOSAL.md](PROPOSAL.md), the evidence is in [docs/01-evidence-base.md](docs/01-evidence-base.md), the diagrams are in [docs/08-diagrams.md](docs/08-diagrams.md) and the team and eligibility record is in [docs/10-team-and-eligibility.md](docs/10-team-and-eligibility.md).

- **Team:** DxBridge AI - Cavin Otieno Ouma (lead), Brian Kipyego, Sharon Mwangi, Joyrose Achieng, Ferdinand Aywa
- **Programme:** ATF AI Challenge, Stage 3 proposal
- **Partner brief:** Futurelife Research Foundation, "AI-Enabled Multimodal TB Diagnostic Intelligence System (DxIntel)"
- **Status:** Proposal submitted and awaiting approval; the stage 4 warm-up is deployed and submitted

## What DxIntel is

DxIntel is a decision-support layer for Kenya's tuberculosis diagnostic cascade. It does not replace a diagnostic test and does not overrule the national TB algorithm. It sits between the moment a person is identified as a presumptive TB case and the moment a confirmed result reaches the clinician who must act on it, and at each node it answers one question: who should be served next, and what should be done differently?

The system has four layers - evidence ingestion, feature and normalisation, a multimodal decision engine, and delivery through mobile-first screens, worklists and dashboards - and four operational modules built on that engine: patient triage intelligence, specimen intelligence, laboratory intelligence and referral intelligence. Every output is a ranked worklist with a reason code, served to a named clinician who can accept, reorder or override it. Nothing is a diagnosis.

## The problem in numbers

Kenya has the instruments and the reporting backbone. What it lacks is an intelligence layer that reads the signals together.

- In 2024 Kenya identified 1,171,802 presumptive TB cases but investigated only 587,395 of them, a 50 percent rate, leaving 584,407 people identified as presumptive without a TB test.
- TrueNat, the point-of-care molecular platform scaled to 78 devices nationally, produced an 18 percent invalid rate across 61,364 tests in 2024, up from 8 percent in 2023.
- Siaya and Kisumu carry the highest TB and HIV coinfection rates in the country, 57 and 54 percent against a national 25 percent.

Sources and full citations are in [docs/01-evidence-base.md](docs/01-evidence-base.md) and [docs/references.md](docs/references.md).

## Repository contents

| Path | Contents |
| --- | --- |
| [PROPOSAL.md](PROPOSAL.md) | The Stage 3 proposal submitted to ATF: abstract, introduction with objectives and research questions, literature review, methodology, ethics and governance, roadmap, and the partner's open questions |
| [submission/DxIntel-proposal.docx](submission/DxIntel-proposal.docx) | Submission-ready Word version of the proposal: nine figures, a resolved table of contents, and inline citations that jump to the reference they name |
| [submission/DxIntel-proposal.pdf](submission/DxIntel-proposal.pdf) | Submission-ready PDF version of the proposal, A4, 28 pages, with the same figures and working links |
| [submission/ATF-mentor-session.md](submission/ATF-mentor-session.md) | The mentor session 1 booking, the topic submitted, and what the team sends in advance |
| [submission/ATF-final-submission.md](submission/ATF-final-submission.md) | The stage 6 record: what the final form asks for, the licence confirmation, the backward plan to 2027-03-21 and the open decisions |
| [docs/01-evidence-base.md](docs/01-evidence-base.md) | Kenya TB cascade data, county burden, machine-assisted detection evidence, facility capacity |
| [docs/02-system-design.md](docs/02-system-design.md) | Architecture, the four operational modules, the decision engine, proposed record schemas |
| [docs/03-data-access-and-ethics.md](docs/03-data-access-and-ethics.md) | Data pathways and latency, access permissions, governance, security duties |
| [docs/04-evaluation-plan.md](docs/04-evaluation-plan.md) | Baselines, validation sequence, pilot thresholds, analysis methods |
| [docs/05-risk-register.md](docs/05-risk-register.md) | Risks, likelihood, mitigation, owners and triggers |
| [docs/06-roadmap-and-team.md](docs/06-roadmap-and-team.md) | ATF stage mapping, 90-day build plan, team roles, dependencies |
| [docs/07-partner-context-call-agenda.md](docs/07-partner-context-call-agenda.md) | Agenda and questions for the brief partner and county coordinators |
| [docs/08-diagrams.md](docs/08-diagrams.md) | All 19 architecture, data flow, governance and evaluation diagrams, rendered |
| [docs/diagrams/](docs/diagrams/) | The same 15 diagrams as standalone Mermaid source files |
| [docs/09-brief-alignment.md](docs/09-brief-alignment.md) | How the proposal answers the brief as the team framed it, and where each element lives |
| [docs/10-team-and-eligibility.md](docs/10-team-and-eligibility.md) | The five-member roster, learning certificate identifiers, the eligibility checklist and the profile fields still to complete |
| [docs/12-warmup-application.md](docs/12-warmup-application.md) | The stage 4 warm-up application: deployment, repository, how it meets the exercise, engineering decisions and test coverage |
| [assets/dxbridge-ai-logo.png](assets/dxbridge-ai-logo.png) | DxBridge AI team mark |
| [docs/references.md](docs/references.md) | Annotated source list with URLs and retrieval dates |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Commit format, authorship rules, repository conventions |
| [AUTHORS.md](AUTHORS.md) | Team roles and document ownership |
| [CITATION.cff](CITATION.cff) | Citation metadata for the repository |

## Diagrams

Nineteen diagrams cover the architecture, the data flow, the governance pathway, the pilot design and the scope boundaries: system context, layered architecture, container and component view, end-to-end diagnostic data flow, the triage workflow sequence, the specimen lifecycle, the decision engine control flow, the data access pathway, the data model, the 90-day build plan, the deployment topology, the cascade leak analysis, the alignment with the four components in the team brief note, the monitor and adapt cycle, and the scope boundaries, plus four print layouts numbered 16 to 19 that carry the same information in horizontal stages so the text stays legible at A4 width. Those four are the figures used in the submission documents.

They are stored twice. The rendered versions live in [docs/08-diagrams.md](docs/08-diagrams.md), where GitHub displays them directly. The editable sources live in [docs/diagrams/](docs/diagrams/), one file per view, each holding pure Mermaid syntax with no markdown wrapper so that it renders as a diagram rather than as code. Edit the source file, then regenerate the index. The nine figures used in the submission documents appear in [PROPOSAL.md](PROPOSAL.md) as well, so the written proposal and the printed one show the same views.

## Programme status

The proposal was submitted before the stage 3 deadline of 2026-12-08 14:55 UTC and the platform has recorded it as approved by AI. The stage 4 warm-up was built, deployed and assessed, and the stage 5 assessment was published on 2026-12-21 after all six criteria met the pass mark. Stage 6, build and submit, is in progress with the team deadline of 2027-03-21 14:32 UTC, ninety days from the stage 5 close, ahead of the cohort MVP deadline of 30 April 2027. The first mentor session is booked for 2026-12-21 and recorded in [submission/ATF-mentor-session.md](submission/ATF-mentor-session.md), and the final submission record, including what the form asks for and the backward plan to the deadline, is in [submission/ATF-final-submission.md](submission/ATF-final-submission.md). The stage 6 MVP has its own public repository, [OumaCavin/dxintel-mvp](https://github.com/OumaCavin/dxintel-mvp), licensed under Apache 2.0, and that is the repository to add on the team page.

## Stage 3 preparation

The programme requires every team member to complete the AI School before a team's proposal can be submitted, and the proposal deadline for this team is 2026-12-08 14:55 UTC. The sequence was:

1. Submit the proposal text from [PROPOSAL.md](PROPOSAL.md) on the team dashboard. Done.
2. Book the partner context call using [docs/07-partner-context-call-agenda.md](docs/07-partner-context-call-agenda.md). The one item still open.
3. Complete all remaining AI School lessons and confirm the learning certificates for all five members. Done.
4. Link this repository to the team record on the ATF dashboard. Done.

The build phase that follows has 90 days, ending at the cohort MVP deadline of 30 April 2027, with a public repository, demonstration video, slides and supporting documents submitted for judging in May 2027.

## Stage 4 warm-up

The warm-up exercise is a to-do list web application with user accounts, called Tasklist. Lists and items are held on the server, so a signed-in user sees the same data from any browser and one account can never reach another's. It is deployed and submitted for AI evaluation:

- **Public deployment:** https://dxbridge-warmup.onrender.com/
- **Public repository:** https://github.com/OumaCavin/dxbridge-warmup
- **Test account:** judge@dxbridge.ai / Tasklist!2026
- **Record of the build:** [docs/12-warmup-application.md](docs/12-warmup-application.md)

The warm-up lives in its own repository because the programme allows the warm-up repository to differ from the final MVP repository, and it is evaluated on its own. The deployment builds that repository on every push, so the running service and the committed code are the same files.

## Contribution and authorship conventions

All commits use the conventional format type(scope): description, and are authored under the repository identity, with file authorship attributed to Cavin Otieno Ouma and the DxBridge AI team. Every numeric claim in this repository carries a source citation. English is the only language used. No patient-identifiable data, credentials or tokens are ever committed. The full rules are in [CONTRIBUTING.md](CONTRIBUTING.md).

## Citation

Cite this work using the metadata in [CITATION.cff](CITATION.cff), or as:

> Cavin Otieno Ouma, Sharon Mwangi and Brian Kipyego. DxIntel: AI-Enabled Multimodal TB Diagnostic Intelligence for Kisumu and Siaya. DxBridge AI, 2026. https://github.com/OumaCavin/dxintel-tb-diagnostic-intelligence

## License

Released under the MIT License. See [LICENSE](LICENSE).

## Attribution

Prepared by Cavin Otieno Ouma for the DxBridge AI team, in response to the Futurelife Research Foundation brief. Health data remains under the control of the Ministry of Health, the county governments and the National Tuberculosis, Leprosy and Lung Disease Programme; DxBridge AI acts only as a data processor under an executed data sharing agreement.
