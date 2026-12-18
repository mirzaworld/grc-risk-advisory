# E-commerce Privacy Policy Drafting (UrbanHome)
> Consumer-facing privacy policy for a U.S. online furniture retailer, built around purpose limitation, a lawful basis for each processing purpose, opt-in consent, defined retention periods and data-subject rights, and mapped to the FTC Act §5, CCPA, GDPR, COPPA and Massachusetts 201 CMR 17.00.

| | |
|---|---|
| **Domain** | Privacy & data protection: privacy notice drafting, consent management, regulatory compliance |
| **Subject** | UrbanHome, Inc. (case company): e-commerce site collecting account, purchase, payment, browsing and device data |
| **Frameworks** | FTC Act §5 (unfair/deceptive practices), Fair Information Practice Principles (Privacy Act of 1974), ECPA, COPPA, CCPA/CPRA, GDPR (lawful basis, data-subject rights, 72-hour breach notice), Massachusetts 201 CMR 17.00, PCI DSS (payment data) |

Deliverable: [privacy-policy.md](privacy-policy.md) (version 2.0; company contact addresses replaced with `.example` placeholders)

## Executive summary
The policy was written to avoid the patterns the FTC treats as deceptive: vague purposes, pre-checked consent, silent secondary use and undisclosed sharing. Each data category is tied to a named purpose and a lawful basis. Marketing, personalisation and non-essential cookies are strictly opt-in. Third parties are listed by category with the data they receive. Retention periods are explicit, and nine user rights are set out with a 30-day response commitment. Card data never touches UrbanHome servers (PCI DSS-certified processor).

## Key design decisions
| Privacy principle | How the policy implements it | Legal driver |
|---|---|---|
| Notice / transparency | Plain-language sections; "information we do not collect" (SSNs, biometrics, precise geolocation, children under 13) | FTC Act §5, FIPPs, COPPA |
| Purpose limitation & lawful basis | Table of 9 purposes, each with data used and basis (contract, legitimate interest, consent, legal obligation) | GDPR Art. 5–6 |
| Consent | Unticked boxes for account terms and marketing; category-level cookie banner; withdrawal at any time | GDPR Art. 7, ePrivacy practice, FTC |
| Data minimisation & use restriction | Payment data only for transaction and fraud; analytics anonymised; no profiling with legal effect without human review | GDPR Art. 5, 22 |
| Sharing | No sale or rental; processors bound by DPAs (purpose limitation, security, no onward disclosure) | CCPA "do not sell", GDPR Art. 28 |
| Security | TLS 1.2+, AES-256 at rest, MFA-protected and logged access, annual third-party penetration test | 201 CMR 17.00, GDPR Art. 32 |
| Breach response | User notice within 72 hours, website notice, regulator reporting, credit monitoring where financial data is involved | GDPR Art. 33–34, state breach laws |
| Retention | Account data until deletion + 30 days; orders 7 years (tax); support records 3 years; analytics 26 months; consent records until withdrawal + 3 years | Storage limitation, tax law |
| Individual rights | Access, correction, deletion, restriction, portability (CSV/JSON), marketing opt-out, consent withdrawal, non-discrimination, complaint to FTC or state AG | GDPR Ch. III, CCPA/CPRA |
| Change management | Email plus a 30-day homepage notice before material changes; no retroactive application without consent | FTC (retroactive material changes) |

## Lessons learned
- A privacy policy is a legal representation. Every promise (72-hour notice, AES-256, no sale) becomes an enforceable commitment under FTC §5, so security and privacy teams must be able to evidence each one.
- A purpose / data / lawful-basis table is the most useful structure for both regulators and engineers.
- One notice can serve several regimes (CCPA, GDPR, state law) if the rights section is written to the strictest standard.

## Skills demonstrated
Privacy policy drafting, privacy-by-design, consent management, GDPR, CCPA/CPRA, FTC Act §5, COPPA, Massachusetts 201 CMR 17.00, data retention schedules, data-subject rights, breach notification, PCI DSS scoping
