# Phishing Simulation Results: CEO Executive Memo
> Plain-language executive memo explaining why a Q4 phishing simulation produced a 57% click rate (officers 61%) and setting out a people/process/technology plan with quarterly targets, written so a CEO can act on it without security background.

| | |
|---|---|
| **Domain** | GRC: human risk management, security awareness, executive communication |
| **Scenario** | 2,400 employees; "unused vacation will expire" lure sent Monday 8:15 a.m. in the last two weeks of the year; 78% open, 57% click, 39% of clicks on mobile; author writes as Manager, Security Awareness Program |
| **Frameworks** | People / process / technology remediation; email authentication (SPF, DKIM, DMARC `p=reject`, S/MIME); NIST CSF PR.AT (awareness & training); KnowBe4 2025 benchmark; Verizon 2025 DBIR |

Deliverable: [memo.md](memo.md)

## Executive summary
| Click rate | Untrained industry baseline | Officer click rate | Clickers who entered credentials | Reported |
|---|---|---|---|---|
| **57%** | 33% | **61%** | 18% | 6% |

The memo explains the result as a convincing message arriving at the perfect moment, not employee carelessness. It flags the business-critical finding: the officers who can move money, approve payments and reach the board were the group most likely to click. It commits to removing the conditions that made the lure work, not simply adding more training.

## Key findings
| Driver | Why it worked | Risk |
|---|---|---|
| Real concern | Expiring leave is a genuine December issue, so the pretext was expected | High: HR-themed lures will recur |
| Loss + urgency | "Act now or lose earned time" short-circuits scrutiny | High: a standard attacker technique |
| Timing and device | Monday-morning inbox triage, 39% of clicks on phones where sender and link cues are hidden | High |
| Officer exposure | Highest-authority accounts clicked most (61%) | Critical: business email compromise and payment-fraud path |

## Recommendations
- **People:** short, focused refreshers starting with officers; recognise employees who report suspicious mail so a click is no longer a quiet failure.
- **Process:** HR pre-announces genuine benefits campaigns through one known channel, so an unexpected HR email is no longer assumed to be real.
- **Technology:** DMARC at `reject` with SPF/DKIM so outsiders cannot send mail that appears to come from the company, and S/MIME-signed HR mail as a verifiable "stamp" (explained in business terms in the memo, technical detail in a footnote).
- **Simulation programme:** rotate themes and difficulty, vary timing, never capture typed passwords (show an immediate teachable moment instead).
- **Metrics (quarterly):** click rate from 57% towards ≤35%, reporting from 6% towards ≥20%, officers back in line with staff, and repeat-clicker rate as the real test of behaviour change.

## Lessons learned
- Simulation data is most useful when segmented by role. The aggregate click rate hid the officer problem.
- Technical controls such as DMARC and message signing remove whole classes of lures; training cannot carry the load alone.
- For a CEO audience the plan has to be told as a story about business exposure. The control detail belongs in footnotes.

## Skills demonstrated
Security awareness programme management, phishing simulation analysis, human risk metrics, email authentication (SPF/DKIM/DMARC), executive communication, KPI design, people-process-technology remediation
