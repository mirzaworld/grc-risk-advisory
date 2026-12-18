**To:** Chief Risk Officer

**From:** Security Governance Analyst

**Date:** June 22, 2026

**Subject:** Risk Assessment Framework for Northstar Health Systems

# Northstar Health Systems: Framework Recommendation and 90-Day Plan

| Recommended Model | Top Regulatory Driver | Key Operational Shift | Cultural Target | Rollout Horizon |
|---|---|---|---|---|
| **NIST-led Hybrid** | **HIPAA/ ePHI** | **Telemedicine & Cloud** | **Consistent Scoring** | **90 Days** |


## Recommendation

Adopt a **NIST-led hybrid**. The NIST Risk Management Framework[^1] becomes Northstar’s single, standing process for how risk is identified, scored, owned, and documented across all three states. It uses SP 800-30 as the assessment method and SP 800-66 to map ePHI safeguards to the HIPAA Security Rule. **OCTAVE**[^2] workshops add the clinical-workflow context that technical inventories miss, and **FAIR**[^3] is reserved for the few high-dollar funding, insurance, or risk-acceptance decisions where a probable-loss range would change your call. Northstar is not short of opinions about risk; it is short of one defensible process that turns those opinions into owners, scores, evidence, and decisions. That gap only grows harder to defend as telemedicine and cloud migration widen our ePHI exposure.

**Three decisions are needed now:**

- **Approve one NIST-based register and a single 1–5 scoring scale** (SP 800-30) for every ePHI system, vendor, and critical workflow, retiring the inconsistent local methods. ***Owner: CRO**.*

- **Authorize OCTAVE workshops** to surface workflow risk in referrals, telemedicine visits, identity checks, and vendor handoffs not just technical inventory. ***Owner: Risk + IT/Security.***

- **Reserve FAIR for the top exposures** such as telemedicine outage, cloud misconfiguration of ePHI, major vendor breach, reporting probable loss in dollars only where it changes a funding, insurance, or acceptance decision. ***Owner: Cyber Risk Council.***

This fits within the quarter, costs little beyond a controlled register and one analyst trained in FAIR, and is the process HHS, auditors, and insurers expect from a HIPAA-covered provider.

## Why this fits Northstar Health Systems

- **Regulatory.** HIPAA requires an accurate, thorough, and repeatable risk analysis[^4] of ePHI with documented treatment decisions, not a generic heat map. NIST is the framework HHS and the Office for Civil Rights point to, and SP 800-66 Rev. 2 maps directly to the Security Rule, so a NIST-based assessment is what auditors and state regulators expect from a U.S. provider.

- **Operational.** Telemedicine expansion, cloud migration, legacy systems, and vendors create risk in the handoffs between care delivery, IT, privacy, and third parties. NIST is tiered and scalable with no licensing cost; OCTAVE’s workshops reach the workflow risks that technical inventories miss; FAIR is applied selectively, so the workload stays within the staff and data we have.

- **Cultural.** Leadership has named the gap, risk work that is inconsistent and overly qualitative. The first quarter fixes consistency: defined scoring, owners, evidence, and escalation. Deeper quantification with FAIR follows only once the data is credible. It is an upgrade, not a rip-and-replace.

## How it works in practice

- **One risk record per asset:** every ePHI system, cloud service, vendor, and critical clinical workflow gets one record, scenario, ePHI data flow, owner, current controls, likelihood, impact, residual risk, treatment choice, due date, and evidence.

- **Ownership follows authority:** the leader who can fund, prioritize, or change a process owns the risk; Security and Compliance challenge the rating, and Internal Audit tests the evidence rather than self-attestation.

- **Scoring matures with the data:** start with defined 1–5 likelihood and impact scales (SP 800-30) so every team rates consistently, then move the top residual risks to semi-quantitative values or FAIR loss ranges once the data supports it.

## 90 day rollout and dependencies

<table>
<thead>
<tr>
<th><p><strong>Horizon</strong></p></th>
<th><p><strong>What we roll out</strong></p></th>
<th><p><strong>Key dependencies</strong></p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><strong>Days 0–30</strong></p>
<p><strong>Stand up the method</strong></p></td>
<td><ul>
<li><p>Approve the NIST / OCTAVE method, 1–5 scoring rules, risk appetite, and RACI.</p></li>
<li><p>Define the single risk-record template; set the pilot scope.</p></li>
<li><p><strong>Owner:</strong> CRO (method approved and every critical risk category has an owner.)</p></li>
</ul></td>
<td><ul>
<li><p><strong>Tooling:</strong> a controlled register or GRC workflow.</p></li>
<li><p><strong>Governance:</strong> your sponsorship and named first-line owners.</p></li>
<li><p><strong>Data:</strong> agreed risk-appetite thresholds.</p></li>
</ul></td>
</tr>
<tr>
<td><p><strong>Days 31–60</strong></p>
<p><strong>Run the first pass</strong></p></td>
<td><ul>
<li><p>Inventory pilot ePHI systems, vendors, and cloud services; map ePHI data flows.</p></li>
<li><p>Run OCTAVE workflow workshops; score risks on the common scale.</p></li>
<li><p><strong>Owner:</strong> Risk + IT/Security (100% of pilot assets and vendors mapped to ePHI flows and owners).</p></li>
</ul></td>
<td><ul>
<li><p><strong>Data:</strong> asset/vendor inventory, ePHI flow maps, control and access evidence.</p></li>
<li><p><strong>Staffing:</strong> workshop facilitation and analyst time.</p></li>
<li><p><strong>Tooling:</strong> vulnerability and cloud configuration data.</p></li>
</ul></td>
</tr>
<tr>
<td><p><strong>Days 61–90</strong></p>
<p><strong>Quantify and decide</strong></p></td>
<td><ul>
<li><p>Review top residual risks; run FAIR where dollars change the decision.</p></li>
<li><p>Approve mitigation or formal acceptance; stand up the monthly Cyber Risk Council.</p></li>
<li><p><strong>Owner:</strong> Cyber Risk Council (every high residual risk has an owner, decision, due date, and evidence).</p></li>
</ul></td>
<td><ul>
<li><p><strong>Staffing:</strong> one analyst trained in FAIR.</p></li>
<li><p><strong>Data:</strong> industry loss data for proxies.</p></li>
<li><p><strong>Governance:</strong> Council cadence and board reporting template.</p></li>
</ul></td>
</tr>
</tbody>
</table>

## Driving accountability and consistency across teams

A single NIST-based register and one scoring scale make risk mean the same thing across every state and team, with **you owning the register end to end**, so every top risk has a named owner, a treatment decision, and a due date. A monthly Cyber Risk Council reviews the register and signs off on mitigation or formal acceptance, and you track a short scorecard: percent of ePHI systems and vendors inventoried, percent of high residual risks with treatment plans, average age of open high-risk actions, accepted risks outside appetite, and FAIR analyses completed for the top exposures. Security and Compliance challenge the ratings while Internal Audit tests the evidence, which keeps scoring consistent and defensible.

[^1]: NIST SP 800-37 Rev. 2 (Risk Management Framework) and SP 800-30 Rev. 1 (Guide for Conducting Risk Assessments) provide a structured, repeatable process; NIST SP 800-66 Rev. 2 (Feb. 2024) applies it to the HIPAA Security Rule.

[^2]: OCTAVE (Operationally Critical Threat, Asset, and Vulnerability Evaluation), from Carnegie Mellon’s Software Engineering Institute, is an asset- and operations-driven, workshop-based risk-assessment method.

[^3]: FAIR (Factor Analysis of Information Risk), standardized as Open FAIR, expresses risk as a range of probable financial loss so it can be compared against other enterprise risks.

[^4]: The HIPAA Security Rule requires covered entities to conduct an accurate and thorough risk analysis of ePHI (45 CFR §164.308(a)(1)(ii)(A)).
