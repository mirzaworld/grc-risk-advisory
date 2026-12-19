# GitLab Inc. Enterprise Security Risk Management Plan & Executive Briefing
> Control-by-control risk assessment of a public, remote-first DevSecOps company across six security domains, ending in a $547K costed prevention-and-response programme and an executive comparison with HGA.

| | |
|---|---|
| **Domain** | GRC: enterprise risk assessment, control gap analysis, security programme design, executive reporting |
| **Subject** | GitLab Inc. (public company, FY2024 10-K): ~2,600 employees, globally distributed, cloud-hosted (GCP), Okta-centred identity |
| **Tools** | draw.io (defense-in-depth topology), Excel (sampling/margin of error, NICE workforce mapping), vendor pricing research, PowerPoint (12-slide executive briefing) |
| **Frameworks** | NIST SP 800-30, NIST CSF, NIST SP 800-53, ISO/IEC 27001/27002, COBIT, SOX, GLBA, PCI DSS, GDPR, CCPA/CPRA, NICE Framework (SP 800-181), MITRE ATT&CK (detection mapping) |

**Report (PDF, 113 pages):** [gitlab-security-risk-management-plan.pdf](gitlab-security-risk-management-plan.pdf)

Full report: [report.md](report.md) (control inventories, vulnerability/threat/risk tables per domain, workforce plan, cost-benefit analysis).
Diagram source: [diagrams/gitlab-defense-in-depth-topology.drawio](diagrams/gitlab-defense-in-depth-topology.drawio)

## Executive summary
GitLab's value sits in source code, CI/CD pipelines, customer trust and about **$1.29B of listed critical assets** (cash $227.6M, short-term investments $764.7M, receivables $264.6M, PP&E, goodwill and intangibles). Working from public security documentation and the 10-K, I compiled the controls GitLab already runs across six domains (access, network infrastructure, network management, database, application, wireless). I compared them with a reference implementation-control set, and turned the gaps into asset-linked vulnerabilities, threats and risks. The top exposures are **weak segmentation and monitoring of remote/VPN paths (70% likelihood)**, **insufficient logging and alert correlation across cloud and CI/CD (80%)** and **weakly controlled privileged engineering environments (80%)**. I recommended a **$547,030 programme** ($331,720 prevention, $215,310 response), led by context-aware Zero Trust access and SIEM expansion. It reduces modelled risk from ~$5.2M to ~$3.85M, a projected **$1.35M benefit (2.47× ROI)**.

## Scope & approach
1. **Organisation profile:** business model, remote-first operations, identity stack (Okta SSO, SCIM, device trust/MFA), and hosting on GCP (Kubernetes, Gitaly/Praefect, PostgreSQL/Patroni).
2. **Network topology:** I designed a six-zone defense-in-depth architecture (figure below).
3. **Control inventory:** I compared required implementation controls with controls evidenced at GitLab for each domain (for example: identification credentials, authentication, authorisation; enclave protection, firewalls, routers; PPS, device management, AAA; database authentication, confidentiality; application data handling, cryptography; WLAN/WPAN/WWAN).
4. **Risk analysis:** I wrote missing controls → vulnerabilities on critical assets → threat agents → asset risks, and ranked the top three asset risks and top three vulnerability risks per domain.
5. **Treatment:** I selected prevention (hardening) and response (resilience) controls and policies, priced them against vendor list prices, and compared total cost with risk-reduction benefit.
6. **Workforce:** I mapped NICE specialty areas, work roles and tasks to the gaps and set a sampling plan (margin of error at chosen confidence levels) for staff assessment.
7. **Executive communication:** I produced a 12-slide, 10-minute board briefing comparing HGA and GitLab ([summary below](#executive-briefing-deck-12-slides)).

![GitLab network topology - six-zone defense-in-depth](assets/gitlab-defense-in-depth-topology.png)
*Figure: Six-zone defense-in-depth topology (identity, endpoint access, edge/DMZ, application & CI/CD, database & repository, monitoring/logging/backup). I drew it in draw.io from GitLab's public infrastructure documentation.*

## Key findings

### Top asset risks by domain
*Percentages are the modelled exploitation probabilities for the top three vulnerabilities. Ratings without a percentage are qualitative summaries of the per-domain risk tables in the report.*

| Domain | Top risk | Asset | Likelihood | Rating | Key missing controls |
|---|---|---|---|---|---|
| Access control | Privileged or over-permissioned identity reaches source code, secrets or treasury approvals | A6 Intangibles, A1 Cash | High (80%) | Critical | ABAC, JIT privileged access (PAM), adaptive authentication, entitlement reviews |
| Network infrastructure | Weak east-west segmentation lets an attacker move laterally into repositories and finance systems | A6, A3 Receivables | High (70%) | High | Zero-trust micro-segmentation, IDS/IPS depth, NAC/device compliance, internal segmentation firewalls |
| Network management | Weak VPN/AAA/NIDS monitoring and configuration drift leave intrusions undetected | A6, A5 Goodwill | High (80%) | High | VPN session alerting, port audits, ATT&CK detection mapping, SOAR playbooks |
| Database | Silent misuse or exfiltration of billing and platform data | A3, A6 | Medium-High | High | DLP, file integrity monitoring, UEBA maturity, backup validation |
| Application | Application-layer compromise exposes code, CI/CD logic and customer data | A6, A5 | Medium-High | High | Data masking/tokenisation, field-level encryption, centralised key rotation, IaC/CSPM, patch automation |
| Wireless (remote-first) | Compromised home-Wi-Fi, Bluetooth or mobile endpoints become an entry path | A6, A1 | Medium | Medium | WPA3/AES-CCMP governance, rogue-association controls, mobile-device separation |

### Recommended programme (annual cost)
| Type | Control | Cost |
|---|---|---|
| Prevention | Context-aware Zero Trust access (Cloudflare ZT) | $216,720 |
| Prevention | ABAC / JIT / entitlement-review governance uplift | $45,000 |
| Prevention | Data protection: masking, tokenisation, field-level encryption | $40,000 |
| Prevention | System hardening and configuration-baseline programme | $30,000 |
| Response | SIEM / detection and correlation expansion (Microsoft Sentinel) | $108,040 |
| Response | DR / mirrored recovery (Azure Site Recovery) | $30,000 |
| Response | Redundant recovery server | $12,270 |
| Response | Incident response and forensic-readiness programme | $40,000 |
| Response | Tabletop, crisis-coordination and recovery validation | $25,000 |
| **Total** | | **$547,029.94** |

| Metric | HGA | GitLab |
|---|---|---|
| Initial modelled risk → residual | $1,995,500 → $1,838,000 | ~$5,200,000 → $3,850,000 |
| Total security budget | $37,700 | $547,030 |
| ROI (risk reduction ÷ budget), mixed package | 4.18× | 2.47× |
| Budget ÷ critical assets | 10.77% | 0.042% |
| Budget per employee | $37.70 | $207.13 |

## Recommendations
1. **Zero Trust priority programme:** continuous user, device and context validation in front of production, finance and engineering systems.
2. **Centralised monitoring and recovery readiness:** SIEM correlation across cloud, CI/CD, endpoint and identity; forensic readiness; tested mirrored recovery.
3. **Harden privileged engineering and CI/CD paths:** ABAC, just-in-time admin, entitlement recertification, secrets and key management, internal segmentation.
4. **Reduce data exposure:** masking, field-level encryption, KMS rotation and CSPM across application and database layers.
5. **Workforce readiness (NICE-aligned):** detection engineering, digital forensics, access-governance reviewers, 24/7 MDR coverage and recurring tabletop exercises.

## Framework alignment
- **NIST CSF:** Identify (asset valuation, risk ranking) · Protect (ZT, ABAC/JIT, data protection) · Detect (SIEM, UEBA, ATT&CK mapping) · Respond/Recover (IR readiness, DR, tabletops).
- **ISO/IEC 27001/27002:** ISMS scope and Annex A themes (access control, cryptography, logging and monitoring, supplier relationships).
- **COBIT:** links control investment to business objectives and board visibility.
- **SOX:** access, change and segregation-of-duties weaknesses affect ICFR over cash, investments and receivables.
- **PCI DSS / GLBA-style safeguards:** billing and payment workflows.
- **GDPR / CCPA-CPRA:** global customer and employee personal data; California headquarters.

## Executive briefing deck (12 slides)
I compressed the full report into a 10-minute executive briefing (final version, April 2026):

| # | Slide | Message |
|---|---|---|
| 1 | Cover | Two organisations, one framework: HGA (centralised payroll agency, ~$350K modelled critical assets) vs GitLab (global DevSecOps platform, ~$1.29B) |
| 2 | Business need | Protect DevSecOps assets; remote-first attack surface; broad threat exposure; material assets at stake; risk-informed control spending |
| 3 | Topology & critical assets | Six-zone defense-in-depth; $1,294,928,000 listed critical assets |
| 4 | Threat analysis | Attack tree (steal source code / abuse billing / disrupt cloud) and five threat-agent classes: nation-state, privileged insiders, ransomware, supply-chain/CI-CD, cloud-misconfiguration and proximity attackers |
| 5–6 | Residual risks | Access, network, management, database, application and wireless gaps, with the missing high-priority controls |
| 7 | Top 3 vulnerabilities | 70% / 80% / 80% likelihoods → $331,720 prevention package |
| 8 | Top 3 risk impacts | IP compromise, billing-data exposure, customer-visible outage → $215,310 response package |
| 9 | Residual risk & budget | HGA $37,700 vs GitLab $547,030 |
| 10–11 | ROI analysis | Structural comparison, then ROI, ROA and ROHC ratios with workforce recommendations |
| 12 | Call to action | Five phased priorities; projected $1.35M risk reduction (2.47×) |

## Lessons learned
- Public companies publish enough (10-K, trust centre, handbook) to support a credible outside-in control assessment. Asset values must still be labelled as balance-sheet proxies, not loss estimates.
- Raw ROI ratios are misleading across organisations of very different scale. The comparison only works once industry, topology, asset base and threat environment are set side by side.
- Every vulnerability needs an owner-level control recommendation and a price, or it will not survive budget review.

## Skills demonstrated
Enterprise risk assessment, control gap analysis, Zero Trust architecture, defense-in-depth design, NIST CSF, ISO 27001/27002, COBIT, SOX ITGC awareness, PCI DSS, GDPR/CCPA, NICE workforce framework, security budgeting, cost-benefit/ROI analysis, threat modelling and attack trees, executive presentation, draw.io
