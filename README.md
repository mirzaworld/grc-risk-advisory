# GRC & Risk Advisory Portfolio
Governance, risk and compliance deliverables: quantitative risk assessments, board-level root cause analyses, regulatory control mappings, an ITGC access-review audit and a regulator-grounded cloud-breach brief, each with findings, evidence and recommendations.

**Author:** Mirza Saad Ali Baig

## Highlights
- Built a quantitative NIST SP 800-30 risk model for a FIPS 199 High federal payroll system ($1.996M initial modelled risk). Three treatment strategies were compared on cost, and the recommended resilience strategy cuts $356,900 of risk for $18,000 a year (19.8× ROI).
- Assessed GitLab Inc. control-by-control across six security domains against a $1.29B critical-asset base, and designed a $547K Zero Trust / SIEM / DR programme projected to reduce risk by $1.35M (2.47×).
- Traced the Equifax 2017 breach to six governance root causes (CISO reporting line, decision rights, board oversight, attestation-only patching, culture, audit assurance). Delivered 12 owner-assigned, metric-backed remediation actions across 30-day, 180-day and 18-month horizons.
- Audited a quarterly user access review (SOX ITGC logical access) across four systems and rated it Needs Improvement, with four findings in criteria/condition/risk format and a management action plan.
- Turned OCC Consent Order 2020-037 into a board-ready Cloud Control Accountability Program for Capital One, with a 90-day / 12-month plan and a six-KRI board dashboard.

## Projects
| # | Project | Focus | Key tools | Frameworks |
|---|---------|-------|-----------|------------|
| 01 | [HGA Quantitative Security Risk Assessment](01-hga-quantitative-risk-assessment/) | Asset valuation, threat/vulnerability scoring, residual risk, strategy ROI | Excel risk model | NIST SP 800-30, SP 800-37 RMF, SP 800-53, FIPS 199/200, FISMA |
| 02 | [GitLab Enterprise Risk Management Plan & Executive Briefing](02-gitlab-enterprise-risk-management-plan/) ([PDF](02-gitlab-enterprise-risk-management-plan/gitlab-security-risk-management-plan.pdf)) | Six-domain control gap analysis, defense-in-depth design, costed programme, board deck | draw.io, Excel, PowerPoint | NIST CSF, ISO/IEC 27001/27002, COBIT, SOX, PCI DSS, GDPR/CCPA, NICE |
| 03 | [Equifax 2017 Governance Root Cause Analysis](03-equifax-governance-root-cause-analysis/) | Board-level RCA and remediation roadmap | Congressional, FTC and academic source analysis | Three Lines Model, COBIT, RACI, NIST CSF ID.GV/ID.AM |
| 04 | [Phishing Simulation CEO Memo](04-phishing-simulation-executive-memo/) | Human-risk metrics, people/process/technology plan | Simulation analytics | DMARC/SPF/DKIM, NIST CSF PR.AT |
| 05 | [Risk Framework Selection: Northstar Health](05-risk-framework-selection-northstar-health/) | Methodology choice and 90-day rollout for HIPAA ePHI risk | Risk register design | NIST RMF, SP 800-30, SP 800-66, OCTAVE, FAIR, HIPAA |
| 06 | [Regulatory-to-Control Mapping](06-regulatory-control-mapping/) | Obligations → controls → evidence → audit tests | Excel | GLBA, HIPAA, NYDFS 500, PCI DSS 4.0.1, NIST 800-53 RA-5 |
| 07 | [User Access Review ITGC Audit](07-user-access-review-itgc-audit/) | Design and operating-effectiveness testing, findings, action plan | Audit evidence testing | SOX ITGC, COSO, NIST 800-53 AC-2/AC-6 |
| 08 | [Capital One Cloud Breach Leadership Brief](08-capital-one-cloud-breach-board-brief/) | Regulatory-findings analysis, cloud accountability programme, board KRIs | PowerPoint, scripted briefing | 12 CFR Part 30 App. B (GLBA), FFIEC cloud guidance, Three Lines Model |
| 09 | [E-commerce Privacy Policy (UrbanHome)](09-ecommerce-privacy-policy-urbanhome/) | Privacy notice with lawful basis, consent, retention and rights | Policy drafting | FTC Act §5, GDPR, CCPA/CPRA, COPPA, 201 CMR 17.00 |

Each project folder has a `README.md` (executive writeup) and, where applicable, the full deliverable converted to Markdown. The skills matrix is in [docs/SKILLS.md](docs/SKILLS.md).

## Skills demonstrated
- **Risk assessment & quantification:** NIST SP 800-30, RMF (SP 800-37), FIPS 199 categorisation, threat/vulnerability analysis, residual risk, cost-benefit and ROI, OCTAVE, FAIR
- **Governance:** board and executive reporting, Three Lines Model, COBIT, RACI and decision rights, risk appetite, root cause analysis, remediation roadmaps
- **Compliance & regulation:** SOX ITGC, GLBA Safeguards Rule / 12 CFR Part 30, HIPAA Security Rule, NYDFS Part 500, PCI DSS 4.0.1, GDPR, CCPA/CPRA, FTC Act §5, OCC/FFIEC cloud guidance
- **Controls & audit:** NIST SP 800-53, ISO/IEC 27001/27002, control design, evidence and test procedures, user access reviews, design vs operating effectiveness, finding write-ups
- **Security architecture & programmes:** Zero Trust, defense-in-depth, cloud shared responsibility, SIEM/detection, DR/resilience, security awareness metrics, NICE workforce planning
- **Tooling:** Excel risk models, draw.io, PowerPoint executive decks, Markdown/pandoc documentation

## Ethics & scope
All analysis uses fictional case organisations (HGA, Northstar, UrbanHome, the IAM-04 audit client) or publicly available sources about real organisations (GitLab 10-K and public security documentation; congressional, FTC, DOJ and OCC records for Equifax and Capital One). No systems were accessed or tested, and no non-public information was used.

## Use
Shared for professional evaluation. All rights reserved; see [LICENSE](LICENSE).
