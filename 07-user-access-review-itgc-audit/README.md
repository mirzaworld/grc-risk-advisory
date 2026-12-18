# User Access Review Audit (ITGC: Logical Access, IAM-04)
> Internal-audit report on the design and operating effectiveness of a quarterly user access review across four in-scope systems: four findings in criteria/condition/risk format, an overall rating of **Needs Improvement**, and a management action plan.

| | |
|---|---|
| **Domain** | IT audit: ITGC logical access, SOX-style control testing |
| **Scope** | Control IAM-04 for FinancePro, HRConnect, CloudDrive (SaaS) and AdminPortal; Q1 2026; evidence packet through 29 Apr 2026 |
| **Evidence tested** | UAR procedure, access review package, access removal & remediation log (provided case evidence) |
| **Frameworks** | SOX ITGC (access to programs and data), COSO control design vs operating effectiveness, IIA finding structure (criteria / condition / risk), NIST SP 800-53 AC-2 / AC-6, cloud shared-responsibility model |

Full deliverable: [report.md](report.md)

## Executive summary
IAM-04 sets up a reasonable quarterly process: ownership, review decisions, remediation deadlines and evidence retention. The procedure, however, does not define how populations are validated, how review timing and account-level decisions are evidenced, how late or incomplete reviews are escalated, or how temporary privileged access is governed. The Q1 evidence did not show consistent operation. HRConnect used a listing prepared before quarter-end and excluded contractors. CloudDrive had no dated approval. Separate privileged-access reviews for FinancePro and HRConnect were missing. Remediation records could not be traced to tickets or system proof. Management should revalidate the incomplete Q1 reviews, strengthen the procedure and standardise review and remediation evidence before the next cycle.

## Scope & approach
1. **Criteria:** quarter-end listings within 5 business days; owner sign-off within 10 business days of receipt; contractor review against contract end dates; separate privileged review for FinancePro and HRConnect; exceptions submitted within 3 days and remediated within 10; retention of listings, approvals, tickets and closure evidence.
2. **Procedures:** inspection, date testing, cross-document reconciliation, exception tracing and limited re-performance. All four systems were tested (no system-level sampling). Account-level re-performance was limited because marked listings were not provided.
3. **Evidence attributes evaluated:** completeness, accuracy, consistency, timeliness, traceability, sufficiency.
4. **Out of scope:** interviews, direct system access, evidence outside the packet.

## Key findings
| # | Finding | Condition (summary) | Rating | ITGC / control mapping |
|---|---|---|---|---|
| 1 | Review populations and privileged-access coverage incomplete | HRConnect listing dated 24 Mar (before 31 Mar quarter-end) and excludes contractors; FinancePro/HRConnect privileged reviews not provided; CloudDrive "possible former contractors" not identified | **High** | Completeness of review population (AC-2); privileged access review |
| 2 | Review completion and account-level approval not evidenced | No reviewer receipt dates or marked listings; CloudDrive approval undated and conditional; FinancePro timeliness untestable | Medium | Evidence of review and sign-off (AC-2) |
| 3 | Remediation tracking and closure evidence incomplete | Log period ends 23 Apr but lists 24 Apr completions; no ticket or system proof for FinancePro removals; CloudDrive item has no accounts, date or action; one removal still open (within SLA) | Medium | Timely de-provisioning and closure evidence (AC-2(3)) |
| 4 | Procedure lacks key evidence and escalation requirements | No population reconciliation, receipt-date retention, minimum evidence, escalation or retention period; AdminPortal temporary admins lack expiry and justification, and only one of two is traceable to the log | Medium | Control design; least privilege for temporary access (AC-6) |

## Recommendations (management action plan)
| Recommendation | Owner | Target |
|---|---|---|
| Reconcile each listing to authoritative employee, contractor and privileged-account sources; retrospectively validate incomplete Q1 populations; retain privileged-review evidence | IAM Manager / System Admins | Before Q2 review |
| Controlled review record: receipt and completion dates, reviewer, account-level decisions, exclusions, sign-off, final marked listing | IAM Manager | 30 days |
| Remediation log with issue and due dates, ticket IDs, owners, aging, escalation and system-generated closure evidence | IAM Manager / Service Desk Lead | 30 days |
| Temporary privileged-access standard (approval, maximum duration, expiry, re-approval, exception authority); review current AdminPortal temporary admins | IAM Manager / IT Ops Lead | 45 days |
| Revise IAM-04 (population validation, evidence, escalation, retention), add an IAM quality check before closing each packet, and document the CloudDrive customer/provider responsibility boundary | IAM Manager / Cloud Service Owner / Vendor Risk | 45 days |

Management responses were not provided in the evidence packet, so all items are reported as open with auditor-proposed actions. Internal Audit should retest after a complete evidence package is available for the next cycle.

## Lessons learned
- "Complete with no exceptions" on a stale, partial population is itself an exception. Population completeness is the first thing to test.
- Without the marked listing, a UAR cannot be re-performed, and a control that cannot be re-performed cannot be relied on.
- SaaS does not move access-review accountability to the provider: identity, group membership and approvals remain customer-side controls.

## Skills demonstrated
IT audit, SOX ITGC, user access review testing, control design vs operating effectiveness, audit evidence evaluation, finding write-ups (criteria/condition/risk), privileged access management, de-provisioning, cloud shared responsibility, management action plans
