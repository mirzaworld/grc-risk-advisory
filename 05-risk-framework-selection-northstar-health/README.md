# Risk Assessment Framework Selection: Northstar Health Systems
> Decision memo to a healthcare CRO recommending a NIST-led hybrid risk methodology (RMF + SP 800-30, OCTAVE workshops, selective FAIR) for HIPAA ePHI risk, with a 90-day rollout, owners and a scorecard.

| | |
|---|---|
| **Domain** | GRC: risk methodology design, healthcare compliance, risk governance |
| **Scenario** | Multi-state healthcare provider expanding telemedicine and migrating to cloud; current risk work is inconsistent and overly qualitative |
| **Frameworks** | NIST SP 800-37 Rev. 2 (RMF), SP 800-30 Rev. 1, SP 800-66 Rev. 2 (HIPAA Security Rule), OCTAVE (CMU SEI), Open FAIR, HIPAA 45 CFR §164.308(a)(1)(ii)(A) |

Deliverable: [memo.md](memo.md)

## Executive summary
Northstar has plenty of opinions about risk but no single defensible process that turns them into owners, scores, evidence and decisions. The memo recommends **one NIST-based risk register with a 1–5 SP 800-30 scale** for every ePHI system, vendor and clinical workflow. **OCTAVE workshops** capture clinical-workflow risk that technical inventories miss. **FAIR** is reserved for the few high-dollar decisions where a probable-loss range would change the funding, insurance or acceptance call. The cost is low (a controlled register and one FAIR-trained analyst), it fits in a quarter, and it matches what HHS OCR, auditors and insurers expect from a HIPAA-covered entity.

## Framework comparison
| Option | Strength | Limitation for Northstar | Role in recommendation |
|---|---|---|---|
| NIST RMF + SP 800-30 | Regulator-recognised; SP 800-66 maps directly to the HIPAA Security Rule; tiered; no licensing cost | Can become checklist-driven without workflow context | **Backbone:** single process, register and scale |
| OCTAVE | Workshop-based, asset- and operations-driven; surfaces handoff risk (referrals, telemedicine, identity checks, vendors) | Resource-intensive at scale | **Context layer** for critical workflows |
| FAIR | Dollar-denominated loss ranges comparable with enterprise risks | Needs credible loss data; overkill for most risks | **Selective:** top exposures only (telemedicine outage, cloud ePHI misconfiguration, major vendor breach) |

## Recommendations: 90-day rollout
| Horizon | Deliverable | Owner / exit criterion | Dependencies |
|---|---|---|---|
| Days 0–30: stand up the method | Approve method, 1–5 scoring rules, risk appetite, RACI; single risk-record template; pilot scope | CRO: every critical risk category has an owner | Controlled register / GRC workflow; sponsorship; appetite thresholds |
| Days 31–60: first pass | Inventory pilot ePHI systems, vendors and cloud services; map ePHI flows; OCTAVE workshops; common scoring | Risk + IT/Security: 100% of pilot assets mapped to flows and owners | Inventories, flow maps, control evidence, facilitation time |
| Days 61–90: quantify and decide | FAIR on top residual risks; mitigate or formally accept; monthly Cyber Risk Council | Council: every high residual risk has owner, decision, due date, evidence | FAIR analyst, industry loss data, board reporting template |

**Scorecard:** % of ePHI systems and vendors inventoried · % of high residual risks with treatment plans · average age of open high-risk actions · accepted risks outside appetite · FAIR analyses completed.

**Accountability model:** ownership follows authority (whoever can fund or change the process owns the risk); Security and Compliance challenge ratings (second line); Internal Audit tests evidence, not self-attestation (third line).

## Framework alignment
HIPAA Security Rule risk analysis and risk management (§164.308(a)(1)); NIST RMF Prepare/Categorize/Assess/Monitor; SP 800-30 likelihood × impact; Three Lines Model; risk appetite and formal risk acceptance.

## Lessons learned
- Choosing a framework is a change-management decision. The best choice was an upgrade that fixes consistency first and adds quantification only once the data supports it.
- Quantitative methods earn their cost only where the number can change a decision.

## Skills demonstrated
Risk methodology selection, NIST RMF, NIST SP 800-30, SP 800-66, HIPAA Security Rule, OCTAVE, FAIR, risk register design, risk governance, healthcare compliance, executive decision memos, 90-day roadmap planning
