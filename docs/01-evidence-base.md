# Evidence base: Kenya TB diagnostics and machine-assisted detection

Reference numbers follow [references.md](references.md). Sources are official programme documents, World Health Organization publications, national statistics and peer-reviewed research, retrieved on 6 December 2026. Where a figure comes from programme communication rather than a validated study, that is stated.

## 1. The national cascade and where it leaks

Kenya notified 96,865 drug-susceptible TB cases in 2024 against an estimated 124,000 incident cases, a treatment coverage of 78 percent that rose from 68 percent in 2023. Incident cases notified, new and relapse combined, were 88,895, a case detection rate of 74 percent, and the national notification rate was 204 per 100,000 population [1]. A quarter of incident disease never reaches the notification system.

The cascade table shows where the loss sits. The front door widened while the corridor through the middle narrowed.

| National TB cascade | 2021 | 2022 | 2023 | 2024 |
| --- | --- | --- | --- | --- |
| People screened for TB | 18,239,923 | 25,253,561 | 32,071,871 | 35,961,338 |
| Presumptive TB cases identified | 499,381 | 812,882 | 841,501 | 1,171,802 |
| Presumptive cases investigated for TB | 245,902 (49%) | 502,970 (62%) | 509,419 (61%) | 587,395 (50%) |
| Presumptive cases confirmed to have TB | 26,443 (5%) | 41,733 (8%) | 50,936 (10%) | 73,014 (12%) |
| Confirmed cases started on treatment | 24,414 (92%) | 39,738 (95%) | 47,366 (93%) | 52,235 (72%) |

Source: Annual Report 2024 [1].

Three leaks follow from this table.

**Investigation is the largest single loss.** 584,407 people identified as presumptive in 2024 never received a TB test, because the proportion investigated fell from 61 percent to 50 percent while the presumptive pool grew 39 percent in one year [1]. This is the leak DxIntel is designed around, and it is the one most amenable to workflow intelligence, because it is a prioritisation problem rather than a technology problem.

**Instrument-side invalidity is the second.** TrueNat, the point-of-care molecular platform scaled to 78 devices nationally, produced 11,573 error and invalid results across 61,364 tests in 2024, an 18 percent invalid rate against 8 percent in 2023. The programme attributes the rise to training, quality assurance, device maintenance and sample or cartridge handling [1]. GeneXpert, on 208 sites with 219 machines actively supported and monitored, ran at a 2 percent error rate and 10 percent positivity in 2024 across 427,088 tests, up 43 percent from 298,763 in 2023 [1]. Result dispatch to clinicians was 94 percent through TIBULIMS, 91 percent by SMS and 66 percent by email [1]. Pre-analytical specimen rejection, by contrast, was 1.3 percent in 2021 against a 3 percent national target, so the loss has moved downstream of collection [27].

**Linkage to treatment needs verification.** Of 73,014 confirmed presumptive cases, 52,235 started treatment, 72 percent, against 93 percent in 2023 [1]. A fall of that size in one year may be a genuine collapse in linkage or a change in reporting definitions. It is carried as an open verification item rather than a claim, and it is one of the four questions for the partner context call [docs/07-partner-context-call-agenda.md](07-partner-context-call-agenda.md).

## 2. The two-county setting

| Indicator | Kisumu | Siaya | National | Source |
| --- | --- | --- | --- | --- |
| TB and HIV coinfection, 2024 | 54% | 57% | 25% | [1] |
| TB and HIV coinfection, 2023 | 57% | 52% | 24% | [2] |
| HIV testing among notified TB cases, 2024 | recorded at 100% in Siaya | 100% | 98% | [1] |
| Population, 2019 census | 1,155,574 | 993,183 | 47,564,296 | [22][23] |
| Diagnostic network assets | KEMRI TB Laboratory at Kisian, a national reference site for culture and drug susceptibility testing | n/a | 308 TB control zones, six levels of care | [1][3] |

Siaya and Kisumu have led the country on TB and HIV coinfection for two consecutive years, so the pattern is structural rather than a one-year artefact [1][2]. Both counties sit in the twelve-county high-burden cohort for the USAID TB ARC II pilot and for the TB-LAMP rollout, which means both are already inside the donor-supported intensification machinery [1]. Both were included in the twenty counties where TB community health actors and champions were trained in 2024 [1].

The two counties are contiguous along the Winam Gulf, which makes a shared referral corridor between them physically plausible and gives the specimen routing module a concrete optimisation to perform [23].

## 3. Machine-assisted detection

**Guidance.** The WHO consolidated guidelines on tuberculosis screening, Module 2, issued on 22 March 2021, conditionally recommend that among people aged 15 and older in populations where TB screening is recommended, computer-aided detection software programmes may be used in place of human readers for interpreting digital chest X-rays for screening and triage, with low certainty of evidence [6]. Kenya's Operational Handbook for CAD and CXR Introduction restates that position as national guidance and frames CAD as the answer to a radiologist shortage in primary healthcare settings, with chapters on licensing, registration, quality assurance and local threshold validation [3]. The national algorithm retains molecular WHO-recommended rapid diagnostic tests as the confirmatory standard, with GeneXpert Ultra and TrueNat for detection and rifampicin resistance, LF-LAM for eligible people living with HIV, TB-LAMP as a microscopy alternative, culture and line probe assays for resistance surveillance, and chest radiography with CAD recommended for particular groups including children and people living with HIV [1][24].

**Kenyan validation.** The strongest independent Kenyan evidence comes from CAD4TB v6 evaluated on chest X-rays from the 2016 Kenya National TB Prevalence Survey. Of 63,050 participants, 61,848 had analysable images and 298 had bacteriologically confirmed pulmonary TB. Median CAD4TB scores were 72 for confirmed cases against 49 for bacteriologically negative participants, and at a threshold of 55 the product met the optimum target product profile, giving 95 percent sensitivity at 83.3 percent specificity [7]. The same survey produced the prevalence estimate the country still plans against: 305 prevalent bacteriologically confirmed pulmonary TB cases, a weighted prevalence of 558 per 100,000 adults, with the programme reporting that about half of TB cases went undetected each year [8][3].

**Operational yield.** Kenya's Introducing New Tools Project found that 30 percent of patients with a CAD4TB score above 60 were subsequently confirmed bacteriologically by molecular testing, a materially higher yield than referral on clinical symptoms alone, with the programme concluding that CAD could reduce the number of patients who must be tested to diagnose a case [3].

**Deployment scale and claims management.** Kenya is deploying 80 ultra-portable digital X-ray machines with AI across all 47 counties, approved by the Nuclear Regulatory Authority, with support from the Clinton Health Access Initiative [5]. The Ministry of Health confirmed the deployment of molecular diagnostics and ultraportable AI-enabled digital X-ray across all 47 counties at the 2026 World TB Day commemorations on 24 March 2026, alongside 90,900 people diagnosed and initiated on treatment in 2025, 81 percent of the estimated TB burden [4]. Programme communications describe the machines as spotting TB with 90 percent accuracy even in asymptomatic cases [5]. That figure is a communication claim, not a validated operating characteristic. The peer-reviewed operating point for a Kenyan cohort is 95 percent sensitivity at 83.3 percent specificity [7], and DxIntel is designed against the peer-reviewed figure, with the 90 percent claim treated as a marketing signal rather than an input.

**Subgroup performance.** CAD4TB v6 in the Kenyan prevalence survey showed lower specificity in older people and in those with previous TB [7]. Because the model's inputs include HIV status [1], subgroup reporting is a release gate rather than a reporting nicety.

## 4. What multimodal fusion is worth

| Study | Design | Reported performance | Source |
| --- | --- | --- | --- |
| Multi-modal AI for early TB detection | Symptoms, digital chest X-ray and electronic health record clinical variables | 92.4% accuracy, 91.1% sensitivity, 93.2% specificity, area under the curve 0.95 | [9] |
| Hybrid radiological and clinical learning | Vision transformer over image patches, tabular transformer over clinical variables, cross-modal attention, contrastive pre-training | Area under the curve rises from roughly 0.72 to 0.78 for the radiologic model to 0.84 once clinical scores are appended | [10] |
| Automated sputum smear microscopy | EfficientNetB0 against other convolutional architectures | 92% accuracy, 89.1% sensitivity, 94.5% area under the curve | [11] |

None of these studies was conducted on Kenyan facility data, so DxIntel treats the results as feasibility bounds rather than expected performance [9][10][11]. The transferable finding is that the gain comes from appending cheap structured variables to an imaging signal, which is precisely what the Kenyan cascade makes available: HIV status, age, body mass index, symptom screens, stock levels and transport distance are recorded or derivable in most facilities, while radiologist interpretation is the scarce input [3][8].

## 5. Facility and workforce capacity

The 2023 Kenya Health Facility Census assessed 12,384 facilities. Radiology services were available in 11 percent of facilities, with X-ray services in 62 percent and ultrasound in 95 percent; readiness was 21 percent for basic, 1 percent for comprehensive and 5 percent for specialised radiology [14]. Sputum testing for TB diagnosis was available in 48 percent of facilities [14]. In the 2024 quality-of-care assessment, TB screening was documented at only 55 percent of clinic visits even though 92 percent of patients had their TB status recorded at the most recent visit, which points to a documentation and workflow gap rather than an absence of clinical attention [15].

The 2023 diagnostic network assessment found limited availability of policies, biosafety performance of 26 percent as a core element, regular stockouts of laboratory commodities, and shortage and high turnover of laboratory and clinical staff [1]. It recommended increasing the 10-colour GeneXpert fleet to 52 machines so that the average service distance for XDR testing falls below 50 km, with more than 99 percent of the population within 70 km [1][3]. Stockouts of GeneXpert cartridges, culture reagents, phenotypic drug susceptibility testing reagents and line probe assay kits are recorded as a driver of reduced resistance testing coverage, alongside low chest X-ray uptake among drug-resistant TB contacts [1].

Read together, these figures point at a system with usable but unevenly distributed capacity. The binding constraint in the two counties is more likely to be finding, prioritising and routing patients through instruments that already exist than acquiring new ones, which is what DxIntel is built to do.

## 6. What this evidence does not establish

Three gaps are carried openly into the proposal rather than filled with assumptions.

County-level diagnostic capacity for Kisumu and Siaya is not published. The county rows of the facility census and the diagnostic network assessment are not available, so the pilot baseline must be extracted with the partner before any target is fixed.

Turnaround time by county is not published. National figures for commodity supply are, with drug-resistant regimens moving from notification to commodity delivery in 48 to 72 hours and first-line commodities taking about one month from order to delivery [1], but the specimen journey is not timed nationally.

The county allocation of the 80 portable X-ray units is not published [5]. The deployment exists at national scale; where it sits locally is a partner question.

Any planning estimate derived from these gaps is labelled as an estimate in the proposal and carries the assumption that produced it, so the partner can correct the input rather than the conclusion.
