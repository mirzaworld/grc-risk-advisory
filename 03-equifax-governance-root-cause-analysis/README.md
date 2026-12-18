# Equifax 2017 Breach: Governance Root Cause Analysis
> Board-level root cause analysis of why a known, patchable vulnerability (Apache Struts CVE-2017-5638) went unremediated, tracing the 147M-record breach to six reinforcing governance failures and a 30-day / 180-day / 18-month remediation roadmap with owners and metrics.

| | |
|---|---|
| **Domain** | GRC: IT governance, board oversight, three lines model, root cause analysis |
| **Audience** | Board Risk Committee & executive leadership (role-play as external governance consultant) |
| **Sources** | U.S. House Oversight Committee majority staff report (2018), FTC v. Equifax stipulated order (2019), Senate Banking testimony (2017), Kabanov & Madnick, *MIS Quarterly Executive* (2021), Apache S2-045 bulletin |
| **Frameworks** | Three Lines Model (IIA), COBIT governance/management separation, RACI decision rights, NIST SP 800-40 (patch management) and NIST CSF ID.AM / PR.IP / DE.CM concepts, cyber risk appetite |

Full deliverable: [report.md](report.md)

## Executive summary
Equifax had a patch policy, a security team and two board committees with risk mandates, and none of them worked when it mattered. A 48-hour patch directive issued on 9 March 2017 never reached the owner of the ACIS dispute portal, because it went to the wrong distribution list. Nobody verified completion, the scanner meant to catch the gap ran with a certificate that had been expired for 19 months, and internal audit tested documents rather than patch state. The report argues the breach came from **six concurrent governance failures**, not one human error. It sets out **12 prioritised recommendations**, each tied to a root cause, an accountable owner and a measurable success criterion.

## Context: incident timeline
| Date (2017) | Event |
|---|---|
| 7 Mar | Apache discloses CVE-2017-5638 (Struts 2, critical) |
| 9 Mar | US-CERT alert; Equifax issues internal 48-hour patch directive, which misses the ACIS system owner |
| mid-May | Attackers exploit the unpatched ACIS portal and begin months of undetected access |
| 29 Jul | Suspicious traffic detected after the expired inspection certificate is renewed |
| 7 Sep | Public disclosure; ~147M consumers affected |

## Key findings: six root causes
| # | Root cause | Governance failure | Evidence | Control / principle breached |
|---|---|---|---|---|
| I | Structural isolation of security | CSO reported to the Chief Legal Officer, so cyber risk was framed as legal liability and filtered away from the CEO and board | House report; post-breach restructuring put the CISO under the CEO | Independent CISO reporting line; COBIT EDM (direct) |
| II | Ambiguous decision rights | IT (CIO) and Security (CSO) ran as silos; the asset inventory had no single owner; no RACI or escalation protocol | House report p. 62 | RACI, asset ownership (CSF ID.AM) |
| III | Board and executive oversight failure | Audit and Technology Committees had mandates but accepted updates without challenge; no cyber expertise on the board | House report pp. 71–74 | Board oversight, evidence-based reporting |
| IV | Policy without enforcement | Attestation accepted as proof of patching; 19-month expired SSL certificate on the inspection tool; incomplete asset inventory | Kabanov & Madnick p. 115 | Patch verification (SP 800-40), continuous monitoring (DE.CM) |
| V | Culture of complacency | Growth and acquisitions outpaced security investment; known patching weaknesses were not escalated; incentives rewarded uptime | House report pp. 68–69 | Risk appetite, incentive alignment |
| VI | Inadequate independent assurance | Internal audit tested that the process existed, not the control outcome, and lacked technical depth, so it gave the board false assurance | Kabanov & Madnick pp. 110–111 | Third line of the Three Lines Model |

## Recommendations (abridged)
| Horizon | Recommendation | Owner | Success metric |
|---|---|---|---|
| 30 days | CISO reports directly to the CEO (board resolution) | Board Risk Committee / CEO | Effective-dated org chart and board minutes |
| 30 days | End attestation-based patch closure; require scan and ticket evidence | Interim CISO / IT Ops | 100% of critical patches evidence-verified |
| 30 days | Enterprise asset-inventory audit reconciled to network scans | CIO / Interim CISO | >98% inventory completeness |
| 30 days | Certificate-expiry sweep plus automated renewal alerting | IT Security Ops | Zero expired certificates within 14 days |
| 90–180 days | Board cybersecurity subcommittee with ≥2 credentialed members | Board Governance Committee | First cyber board report within 90 days |
| 90–180 days | RACI for all critical security controls | CISO / CIO / CRO | Zero critical controls without an owner |
| 90–180 days | Evidence-based internal audit of patch management | Chief Audit Executive | First technical audit within 90 days |
| 90–180 days | Directive escalation protocol with mandatory closure evidence | CISO / IT Ops | Zero unconfirmed critical directives |
| 6–18 months | Security metrics in executive compensation | Compensation Committee | Metrics in annual reviews |
| 6–18 months | Technical audit capability and methodology | CAE / Audit Committee | ≥2 credentialed IA staff |
| 6–18 months | Enterprise security culture programme | CISO / CHRO | >95% completion; annual board report |
| 6–18 months | Board-approved cyber risk appetite with quantitative thresholds | Board Risk Committee / CISO / CRO | Quarterly posture vs appetite |

## Framework alignment
- **Three Lines Model:** the first line (IT/Security) lacked decision rights, the second line was absent as a challenge function, and the third line (internal audit) provided false assurance.
- **COBIT 2019:** separation of governance (board evaluate-direct-monitor) from management execution; EDM03 (risk optimisation).
- **NIST CSF:** ID.AM (asset management), ID.GV (governance), PR.IP-12 (vulnerability management plan), DE.CM (continuous monitoring).

## Lessons learned
- An attestation is a statement; evidence is a scan result. Most of the remediation here amounts to replacing the first with the second.
- Reporting lines are controls. Where the security leader sits decides which risks reach the board.
- Root cause analysis that stops at "human error" protects the organisation's structure, not its customers.

## Skills demonstrated
IT governance, board reporting, root cause analysis, Three Lines Model, COBIT, RACI and decision rights, patch and vulnerability management governance, internal audit assurance, cyber risk appetite, remediation roadmap, regulatory research (FTC, congressional reports)
