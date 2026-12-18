# HGA Quantitative Security Risk Assessment (NIST SP 800-30 / RMF)
> Quantitative, asset-based risk assessment of a federal payroll agency, from FIPS 199 categorisation through threat/vulnerability scoring to a costed, ROI-ranked treatment recommendation.

| | |
|---|---|
| **Domain** | GRC: security risk assessment, risk treatment, cost-benefit analysis |
| **Subject** | Hypothetical Government Agency (HGA), the NIST SP 800-12 Chapter 20 case study: a distributed-LAN payroll and time-and-attendance agency with ~1,000 staff, an interagency X.25 WAN and a shared mainframe |
| **Tools** | Excel quantitative risk model (threat/vulnerability matrices, residual-risk and ROI calculations), vendor pricing research (Duo, AWS, Microsoft Marketplace) |
| **Frameworks** | NIST SP 800-30 Rev. 1, SP 800-37 (RMF), SP 800-53 control families, SP 800-12 (HGA case), FIPS 199/200, FISMA, OMB A-130, Privacy Act of 1974 |

Full deliverable: [report.md](report.md) (~1,800 lines, including the full matrices and worked calculations).

## Executive summary
HGA moves U.S. Government funds to individuals, so payroll integrity and availability are its most important properties. I categorised the system as **FIPS 199 High**, valued nine information assets (total **$380,000**; critical subset A1, A2, A4 and A7 = **$350,000**), and scored ten NIST threat categories against ten vulnerability groups. The **initial modelled asset risk is $1,995,500**. I then costed three treatment strategies. A **response (resilience) strategy** of a redundant server and a mirror site, plus the missing MOT controls, gave the largest risk reduction (**$356,900**) for the smallest budget (**$18,000 a year**), an ROI of **19.8×**. I recommended it as the primary strategy, with prevention controls (2FA, VPN, DMZ) added as budget allows.

## Scope & approach
1. **Categorise the system.** I set CIA ratings per asset (financial resources and procurement documents are High for confidentiality and integrity; system components are High for integrity and availability), recorded the system boundary (the external WAN and mainframe are outside HGA's control) and listed the applicable laws and frameworks.
2. **Inventory and value the assets.** I listed A1–A9, from financial resources ($95K) to employee confidence ($5K), and justified each value against external loss benchmarks (FBI IC3 2023 BEC losses, IBM Cost of a Data Breach).
3. **Identify threats and vulnerabilities.** I used threats T1–T10 (payroll fraud, payroll errors, interruption of operations, disclosure/brokerage of information, network attacks, misuse by authorised users, theft of equipment and others, from SP 800-12 §20.3) and vulnerabilities V1–V10 with sub-items (falsified time sheets, weak contingency planning, dial-in restriction weaknesses and others, from §20.5).
4. **Score the threat/vulnerability pairs.** I built likelihood matrices (0–100) for each T×V pair and an asset-impact matrix showing which assets each pair touches.
5. **Calculate risk.**
   `Risk(Ai) = AssetValue × Σ(T/V scores where Ai occurs) / 100` and
   `Risk(Vi) = Σ(asset values exposed to Vi) × Σ(Vi row) / 100`
6. **Analyse control coverage.** I mapped current HGA controls and the controls proposed by the new CISO to the management/operational/technical (MOT) control set, and drew histograms to show which MOT controls were still missing.
7. **Model and compare the treatment strategies.** I re-scored the matrices after each strategy, recalculated residual risk, and compared reduction against cost.

## Key findings

### Current control posture (SP 800-53 families)
| Control family | Observation | Status |
|---|---|---|
| Contingency Planning (CP) | Backup and recovery plan exists, but testing and cross-department awareness lag | In progress |
| System & Communications Protection (SC) | Router packet filtering in place; no end-to-end encryption or link monitoring | In progress |
| Access Control (AC), Identification & Authentication (IA) | RBAC and password standards in place, but access-control weakness remains the top vulnerability (90%) | Implemented, not effective |
| Personnel Security (PS), Configuration Management (CM), Incident Response (IR), Physical & Environmental Protection (PE) | Screening, change approval, an IR procedure and badge/CCTV controls exist | Implemented |

### Highest risks
| Risk driver | Assets exposed | Likelihood | Initial risk | Treatment mapping |
|---|---|---|---|---|
| Improper access controls (unauthorised access, falsified time sheets, unauthorised modifications) | A1 Financial resources, A2 System components | 90% | A1 $541,500 / A2 $670,500 | AC-2, AC-6, IA-2 (2FA), AU-6 |
| Insufficient audit logging and review | A1, A2, A4, A7 | 85% | (feeds every asset) | AU-2, AU-6, SI-4 |
| Inadequate security awareness training (payroll fraud, accidental disclosure) | A4 Procurement docs, A7 Business docs | 70% | A4 $331,500 / A7 $452,000 | AT-2, AT-3, PS-6 |
| Continuity weaknesses (contingency planning, virus prevention) | A2, A7 | High | (included above) | CP-2, CP-4, CP-6/7, SI-3 |

### Strategy comparison
| Strategy | Controls | Annual cost | Residual risk | Risk reduction | ROI |
|---|---|---|---|---|---|
| Baseline | Current controls | – | $1,995,500 | – | – |
| Prevention | 2FA (Duo, 200 users, $7,200) + site-to-site VPN ($12,000) + DMZ firewall ($500) + missing MOT controls | $19,700 | $1,855,500 | $140,000 | 7.1× |
| **Response (recommended)** | Redundant server ($8,000) + mirror/DR site ($10,000) + missing MOT controls | **$18,000** | **$1,638,600** | **$356,900** | **19.8×** |
| Mixed | Prevention + response package | $37,700 | $1,838,000 | $157,500 | 4.2× |

## Recommendations
1. **Adopt the response strategy first.** It removes the most expected loss per dollar because A2 (system components) carries the largest single asset risk and the redundant server acts on it directly.
2. **Layer prevention controls next:** MFA on all payroll and time-and-attendance access, an encrypted VPN for remote and dial-in users, and a DMZ in front of the email-only router.
3. **Close the missing MOT controls:** audit-log review (AU-6), contingency-plan testing (CP-4), awareness training focused on payroll fraud, and least-privilege reviews.
4. **Accept and monitor the residual risk.** Even under the best strategy, about $1.64M of modelled risk remains. That residual needs an explicit acceptance by the Authorizing Official and a periodic reassessment under the RMF "Monitor" step.
5. **Build workforce capability:** a designated risk management officer, annual fraud-prevention certification for payroll users, SIEM-trained log reviewers and a cross-department security steering committee.

## Framework alignment
- **NIST RMF (SP 800-37):** Categorize (FIPS 199 High) → Select (SP 800-53 families) → Assess (control coverage gaps) → Authorize (residual risk for the AO) → Monitor.
- **NIST SP 800-30:** threat sources and events, vulnerabilities, likelihood, impact and risk determination, all quantified.
- **FISMA / OMB A-130 / Privacy Act:** federal system obligations and protection of personnel and payroll PII.

## Lessons learned
- In a quantitative model, ROI depends heavily on which asset a control touches. A cheap resilience control on the highest-value asset beat a broader prevention package.
- A "mixed" strategy is not automatically optimal. Combining packages raised cost faster than it reduced modelled risk.
- Asset valuation has to be defensible. Tying each value to a published loss benchmark made the results explainable to non-technical stakeholders.

## Skills demonstrated
Quantitative risk assessment, NIST SP 800-30, NIST RMF, FIPS 199 categorisation, NIST SP 800-53, threat and vulnerability analysis, risk treatment strategy, cost-benefit and ROI analysis, residual risk, control gap analysis, federal compliance (FISMA), executive reporting
