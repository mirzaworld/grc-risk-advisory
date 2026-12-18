# Capital One Leadership Brief — Presentation Script

*Spoken script: 909 words · designed for a sub-10-minute delivery with room for visual pauses.*

## 1. Opening — Recommendation and assumptions (0:00–0:45)

Good morning. My recommendation is simple: Capital One should not retreat from cloud. It should make material cloud-risk decisions provable. I am briefing leadership as a GRC advisor using public-source evidence, including later OCC enforcement findings to evaluate the accountability issues that followed. I assume Capital One remains cloud-first and I do not assume access to internal AWS configurations, board minutes, or privileged audit workpapers. The question is not only how the attacker got in, but why the governance system did not interrupt the path sooner.

## 2. What happened (0:45–1:40)

On March 22 and 23, 2019, unauthorized access and data exfiltration occurred. Capital One says an external researcher reported the vulnerability July 17, the bank determined unauthorized access July 19, and public disclosure followed July 29. About 100 million people in the United States and 6 million in Canada were affected. The data included application and credit information, about 140,000 Social Security numbers, 80,000 linked bank account numbers, and about one million Canadian Social Insurance Numbers. DOJ described the intrusion as occurring through a misconfigured web application firewall. That is the entry point. The GRC question is why risk assessment, cloud controls, monitoring, and escalation did not contain or surface it sooner.

## 3. Why it matters from a GRC perspective (1:40–2:25)

Cloud shared responsibility is the first concept that matters. A provider can operate foundational infrastructure, but the bank remains accountable for its applications, identities, configurations, data, logging, and monitoring. The FFIEC and OCC make the same point: financial institutions must understand and manage the division of cloud responsibilities. So the assurance question is not simply, “was AWS secure?” It is whether Capital One could show, with evidence, that each material customer-side control had an owner, a standard, an evidence source, an exception path, and a metric leadership could act on.

## 4. Governance failures (2:25–3:25)

The strongest governance evidence is the OCC’s 2020 consent order. It found ineffective risk assessment before significant cloud migration and weaknesses in network security, data loss prevention, and alert disposition. It also found that Internal Audit failed to identify numerous cloud-control weaknesses and did not effectively elevate them to the Audit Committee. Finally, the Board failed to hold management accountable for certain control gaps. Those are direct governance findings. My diagnosis is a broken accountability chain across the three lines: operational ownership, independent risk challenge, and audit assurance did not combine to give leadership timely visibility. The issue was not one bad configuration. It was the failure to convert cloud risk into ownership, evidence, challenge, and escalation.

## 5. Risk management concerns (3:25–4:10)

Risk management should reduce both likelihood and blast radius. The objective is not “never misconfigure anything.” It is to make one mistake difficult to exploit, easy to detect, and quick to remediate. That requires risk assessment before material changes, least privilege, data-loss prevention, continuous configuration monitoring, effective alert handling, and time-bound remediation. The OCC later required threat-aware risk assessments, current control inventories, risk-based testing, and explicit remediation or risk acceptance. Good risk management therefore produces a repeatable decision system with evidence, not merely a policy.

## 6. Compliance and accountability (4:10–5:05)

Compliance and accountability follow directly. The OCC assessed an \$80 million civil money penalty and found noncompliance with 12 CFR Part 30, Appendix B, the Interagency Guidelines Establishing Information Security Standards. Those standards require Board involvement, risk assessment, risk controls, service-provider oversight, program adjustment, and Board reporting. The later order also required stronger Board transparency and management accountability for untimely remediation. Consumer consequences extended further: the class action settlement created a \$190 million settlement fund. So “we fixed the configuration” is not an adequate GRC response. Leadership must show that the control environment changed and that the change is sustainable.

## 7. Decided course of action — CCAP (5:05–6:15)

My course of action is a Cloud Control Accountability Program, or CCAP. First, OWN: every material cloud control has a named first-line owner, a second-line challenger, and an Internal Audit assurance role. Second, EVIDENCE: each control has a defined evidence source, such as configuration state, IAM records, access logs, alert disposition, or remediation records. Third, CHALLENGE: risk and compliance test whether design and residual risk remain acceptable, while Internal Audit independently tests coverage and effectiveness. Fourth, ACT: material exceptions have deadlines; unresolved issues require explicit executive risk acceptance and escalation above appetite. This aligns closely with the OCC’s corrective requirements for control inventories, testing, remediation tracking, audit coverage, and Board transparency. Do not slow cloud innovation. Make material cloud-risk decisions provable.

## 8. 90-day and 12-month implementation plan (6:15–7:10)

Implementation should be short-cycle and measurable. In the first 30 days, confirm sensitive-data scope, close known exposure paths, publish the cloud-control ownership map, and define Board metrics. By day 90, implement continuous configuration monitoring, complete a least-privilege review for material identities, establish evidence for sensitive-data access, and launch a monthly cloud-risk dashboard. Over three to twelve months, Internal Audit should test the control inventory, red teams should test realistic cloud abuse paths, and risk appetite should define when an exception becomes an executive decision. Keep the Board dashboard to six measures shown here, with owners and aging visible.

## 9. Lessons learned and leadership decision (7:10–8:10)

Three lessons should guide the decision. First, cloud migration is a governance event, not only an engineering project. Second, a control without evidence is an assumption, not assurance. Third, accountability must be visible across the three lines and up to the Board. My ask is to approve CCAP and require monthly Board reporting until high-risk gaps are closed or formally accepted. Trust is rebuilt by showing customers, regulators, and leadership that risks are owned, controls are tested, exceptions are time-bound, and unresolved risk is consciously accepted. The cloud did not erase accountability. It made accountability more dependent on evidence.

## Sources used for factual and regulatory claims

- Capital One Financial Corp., “Capital One Announces Data Security Incident,” July 29, 2019.
- U.S. Department of Justice, United States v. Paige Thompson case summary and July 29, 2019 release.
- Office of the Comptroller of the Currency, News Release 2020-101, August 6, 2020.
- Office of the Comptroller of the Currency, Consent Order 2020-037, August 5, 2020.
- OCC Bulletin 2020-46 / FFIEC, Joint Statement on Security in a Cloud Computing Environment, April 30, 2020.
- 12 CFR Part 30, Appendix B, Interagency Guidelines Establishing Information Security Standards.
- Capital One Data Breach Settlement, Court-approved Notice.

## Assumptions

Public-source case analysis; no internal AWS configuration, Board minutes, or privileged audit workpapers. Capital One remains cloud-first. Later OCC findings are used retrospectively to assess the accountability issues that followed.
