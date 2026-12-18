# Regulatory-to-Control Mapping Worksheet (GLBA, HIPAA, NYDFS 500, PCI DSS, NIST 800-53)
> Turns five regulatory mandates into testable control activities, each with an owner, cadence, evidence artifacts, audit test procedure and risk-if-failed statement: the obligations-to-controls traceability that underpins SOX/ITGC and compliance audits.

| | |
|---|---|
| **Domain** | GRC: compliance mapping, control design, audit readiness |
| **Tools** | Excel ([control-mapping-worksheet.xlsx](control-mapping-worksheet.xlsx), the original workbook) |
| **Frameworks** | GLBA Safeguards Rule (16 CFR Part 314), HIPAA Security Rule (45 CFR §164.308), NYDFS 23 NYCRR Part 500, PCI DSS v4.0.1 Req. 10, NIST SP 800-53 Rev. 5 RA-5 |

## Executive summary
Regulations describe outcomes; auditors test controls. The worksheet connects the two for five mandates across financial services, healthcare and payments. Each row states the obligation in plain language, designs a control activity that would satisfy it, names an accountable owner and cadence, lists the evidence an auditor would request, and specifies the test procedure (population-to-export reconciliation, sampling, ticket tracing). The workbook follows a common template (with a HIPAA EHR access example row) so control owners and auditors read it the same way.

## Control mapping
| # | Mandate | Control activity | Owner | Cadence | Key evidence | Test procedure | Risk if control fails |
|---|---|---|---|---|---|---|---|
| 1 | **GLBA Safeguards Rule**: limit access to customer information to users with a business need | Quarterly access review of customer-information systems; owners confirm business need for active and privileged users, request removals, document time-bound exceptions | System Owner (IT Security Manager oversight) | Quarterly + on role change / termination | User export, review workbook, owner sign-off, removal tickets, exception log | Reconcile review population to system export; sample retained and removed users; trace removal tickets; confirm exceptions are approved and expire | Excessive access exposes customer data, enables fraud, Safeguards Rule findings |
| 2 | **HIPAA Security Rule**: manage vendors that create, receive, maintain or transmit ePHI | Risk-tier vendors before onboarding; ePHI vendors complete security review, provide SOC 2/HITRUST/ISO assurance, sign BAA; gaps tracked to closure | Third-Party Risk Manager / Privacy Officer | Pre-onboarding; annually for high-risk; on material change | Vendor inventory, ePHI data-flow notes, risk tier, questionnaire, assurance report, BAA, remediation tracker | Sample ePHI vendors: inventoried, tiered, reviewed pre-go-live, BAA in place, gaps tracked or formally accepted | ePHI exposure, service disruption, breach-notification duties, contract breach |
| 3 | **NYDFS Part 500**: documented incident response with escalation and notification analysis | IR playbook with severity levels, legal/compliance escalation criteria, notification decision points and post-incident review; annual tabletop | IR Manager / CISO | Per incident; annual playbook review and tabletop | Playbook, incident tickets, severity classification, escalation notes, notification decision record, tabletop materials, after-action tracker | Inspect playbook; sample incidents for classification and escalation; verify notification analysis (even when no notice was required); confirm action items tracked | Missed notification deadlines, regulatory exposure, weak post-event defensibility |
| 4 | **PCI DSS v4.0.1 Req. 10**: log and monitor access and security events in the CDE | CDE systems forward authentication, admin and security logs to SIEM; daily triage of high-risk alerts; monthly log-source coverage check | SOC Manager | Continuous; daily review; monthly coverage | Log-source inventory, SIEM config, alert rules, alert tickets, triage and escalation records, retention settings | Reconcile CDE inventory to SIEM sources; sample alerts for triage and escalation; verify coverage review and retention | Delayed breach detection, failed forensics, PCI non-compliance, acquirer impact |
| 5 | **NIST SP 800-53 RA-5**: vulnerability monitoring, prioritisation, remediation and evidence of closure | Authenticated scans of servers, endpoints, cloud and internet-facing apps; tickets with severity-based SLAs; rescan to confirm; time-bound risk exceptions | Vulnerability Management Lead | Monthly internal, weekly external, ≤72h for critical new threats; rescan after fix | Scan scope, reports, asset inventory, tickets, SLA dashboard, rescan evidence, exception approvals | Verify scope against asset inventory; sample critical/high findings; confirm SLA closure and rescan; inspect exceptions | Exploitable vulnerabilities, breach or outage, audit findings, insurance impact |

## Coverage summary
| Dimension | Coverage |
|---|---|
| Sectors | Financial services (GLBA, NYDFS), healthcare (HIPAA), payments (PCI DSS), cross-sector baseline (NIST 800-53) |
| Control functions | Preventive (access review, vendor due diligence), detective (logging/monitoring, scanning), corrective/responsive (IR playbook, remediation SLAs) |
| CSF 2.0 functions | Govern (GV.SC supplier risk), Identify (ID.RA), Protect (PR.AA), Detect (DE.CM), Respond (RS.MA/RS.CO) |
| ITGC relevance | Rows 1 and 5 correspond directly to the logical-access and vulnerability/change domains tested in SOX ITGC audits |

**Interpretation notes (from the workbook's assumptions column):** each control is designed so that the *evidence proves the outcome*, not just the existence of a tool. Examples: "logging and monitoring" means coverage, rules, triage, escalation and retention, not a SIEM screenshot; HIPAA vendor oversight is a lifecycle control, not a contract-only task; NYDFS compliance requires a documented notification decision even when notice is not ultimately required.

## Lessons learned
- A good control statement already contains its audit test: population, sample, evidence, pass criterion.
- Exceptions are part of the control. Every row requires exceptions to be approved, time-bound and visible to oversight.

## Skills demonstrated
Compliance mapping, control design, audit evidence, test procedures, GLBA, HIPAA, NYDFS 23 NYCRR 500, PCI DSS v4.0.1, NIST SP 800-53 (RA-5), third-party risk management, SOX ITGC, NIST CSF 2.0
