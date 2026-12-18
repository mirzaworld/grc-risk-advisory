# Capital One 2019 Cloud Breach: GRC Leadership Brief
> Ten-slide leadership brief, written as a GRC advisor, that reframes the 2019 Capital One breach (106M people; $80M OCC penalty; $190M settlement fund) as a failure of the accountability chain, and recommends a Cloud Control Accountability Program (CCAP) with a 90-day / 12-month plan and a six-measure board dashboard.

| | |
|---|---|
| **Domain** | GRC: cloud governance, regulatory compliance (banking), board reporting |
| **Format** | 10-slide executive deck with speaker notes and a sub-10-minute scripted delivery ([presentation-script.md](presentation-script.md)). A recorded video walkthrough is available on request. |
| **Sources** | Capital One disclosure (29 Jul 2019); DOJ, *U.S. v. Paige Thompson*; OCC News Release 2020-101; OCC Consent Order 2020-037; OCC Bulletin 2020-46 / FFIEC cloud statement; 12 CFR Part 30 App. B; court-approved settlement notice |
| **Frameworks** | Cloud shared-responsibility model, Three Lines Model, 12 CFR Part 30 Appendix B (Interagency Guidelines Establishing Information Security Standards, which implement GLBA §501(b)), FFIEC cloud guidance, risk appetite and formal risk acceptance |

## Executive summary
**Recommendation up front:** do not retreat from cloud; make material cloud-risk decisions provable. The technical entry point (per DOJ) was a misconfigured web application firewall. The governance question is why risk assessment, cloud controls, monitoring and escalation did not interrupt the path sooner. The OCC's 2020 consent order answers it: an ineffective risk assessment before cloud migration, an internal audit function that missed cloud-control weaknesses and did not escalate them, and a board that did not hold management accountable. The brief diagnoses a broken loop between ownership, independent challenge, assurance and escalation, and proposes CCAP to close it.

## Case summary (slide by slide)
| # | Slide | Key content |
|---|---|---|
| 1 | Title & recommendation | 106M people (100M U.S., 6M Canada) · $80M OCC civil money penalty · $190M consumer settlement fund · public-source assumptions stated up front |
| 2 | What happened | 22–23 Mar 2019 access and exfiltration → 17 Jul external researcher report → 19 Jul unauthorised access confirmed → 29 Jul disclosure; ~140K SSNs, 80K linked bank accounts, ~1M Canadian SINs |
| 3 | Why it matters (GRC) | Shared responsibility: the provider secures *the* cloud; the bank owns IAM, WAF configuration, data access/DLP, logging, escalation and evidence of control operation |
| 4 | Governance failures | OCC findings mapped to three accountability breaks: risk assessment and cloud controls (1st/2nd line), internal audit (3rd line), board accountability |
| 5 | Risk management concerns | Objective: make a single control failure hard to exploit, easy to detect and time-bound to remediate (change → access → config → detect → treat) |
| 6 | Compliance & accountability | 12 CFR Part 30 App. B duties (board involvement, risk assessment, service-provider oversight, board reporting); leadership test: Own · Test · Report · Act |
| 7 | Course of action: CCAP | **Own** (named 1st-line owner, 2nd-line challenger, audit role) · **Evidence** (config state, IAM records, access logs, alerts, remediation) · **Challenge** (risk/compliance + internal audit testing) · **Act** (deadlines, explicit risk acceptance, escalation above appetite) |
| 8 | Execution plan | 0–30 days stabilise · 31–90 days prove · 3–12 months institutionalise |
| 9 | Lessons & decision | Approve CCAP; monthly board reporting until high-risk gaps are closed or formally accepted |
| 10 | Sources & assumptions | Primary-source trail for every factual and regulatory claim |

## Key findings: accountability-chain failures
| Line | OCC finding | Risk | Required response |
|---|---|---|---|
| 1st / 2nd line: risk assessment & cloud controls | Ineffective risk assessment before significant cloud migration; weaknesses in network security, DLP and alert disposition | Critical | Threat-aware cloud risk assessments; current control inventory; testing on material change |
| 3rd line: internal audit | Failed to identify numerous cloud-control weaknesses and to escalate them to the Audit Committee | High | Expanded audit coverage; validated control inventory; better Audit Committee reporting |
| Board | Did not hold management accountable for certain control gaps | High | Board transparency; scrutiny of remediation; accountable executive ownership |

## Recommendations: CCAP execution plan
| Horizon | Actions |
|---|---|
| 0–30 days (stabilise) | Confirm sensitive-data scope; close known exposure paths; publish cloud-control ownership map; define board metrics |
| 31–90 days (prove) | Continuous configuration monitoring; least-privilege review of material identities; sensitive-data access evidence; monthly cloud-risk dashboard |
| 3–12 months (institutionalise) | Internal audit tests the control inventory; cloud abuse-path red teaming; risk appetite drives acceptance; independent reporting to the board |

**Board dashboard (six measures):** critical misconfiguration age · high-risk IAM exceptions · sensitive-data access paths · alert and investigation time · overdue remediation by owner · residual risk above appetite.

## Framework alignment
- **12 CFR Part 30 Appendix B / GLBA safeguards:** board-approved information security programme, risk assessment, service-provider oversight, programme adjustment, annual board reporting.
- **FFIEC / OCC Bulletin 2020-46:** cloud shared-responsibility management.
- **Three Lines Model:** ownership (1st), challenge (2nd), independent assurance (3rd), board oversight.
- **NIST CSF 2.0 (supporting):** GV.RR (roles and accountability), GV.RM (risk appetite), PR.PS (configuration), DE.CM (monitoring).

## Lessons learned
- Cloud migration is a governance event, not only an engineering project.
- A control without evidence is an assumption, not assurance.
- Accountability has to be visible across all three lines and up to the board. Fines are the cost signal; the regulator's real judgment is on whether the programme is effective.

## Skills demonstrated
Cloud governance, shared-responsibility model, banking regulation (OCC, 12 CFR Part 30, GLBA), consent-order analysis, Three Lines Model, board reporting and KRIs, risk appetite, remediation programme design, executive presentation and scripting
