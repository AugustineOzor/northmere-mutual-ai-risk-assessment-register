<p align="center">
  <img src="assets/northmere-ai-risk-register-banner.jpg" alt="Northmere Mutual: AI risk assessment and risk register" width="100%">
</p>

# Northmere Mutual · AI Risk Assessment and Risk Register

The third Northmere Mutual project. It assesses the main risks of the insurer's 10 highest-tier AI systems, writes each risk as cause, event and consequence, rates likelihood and impact on a 5×5 scale, sets the response level, chooses a primary treatment and escalates the risks that cross the committee threshold.

![NIST AI RMF](https://img.shields.io/badge/NIST-AI%20RMF%20MAP%20%C2%B7%20MANAGE-1f3a5f)
![ISO/IEC 42001](https://img.shields.io/badge/ISO%2FIEC-42001%20%C2%A76.1-2d6a4f)
![ISO/IEC 23894](https://img.shields.io/badge/ISO%2FIEC-23894-2d6a4f)
![Consumer Duty](https://img.shields.io/badge/FCA-Consumer%20Duty-6b2d5c)
![Risks](https://img.shields.io/badge/Risks-16-444)

> **Fictional case study.** Northmere Mutual, its people, vendors, systems and figures are invented. Laws and frameworks are real. Nothing here is legal advice.

**Series:** [1 · AI Policy and Accountability Matrix](https://github.com/AugustineOzor/northmere-mutual-ai-policy-accountability-matrix) → [2 · AI System Inventory and Classification](https://github.com/AugustineOzor/northmere-mutual-ai-system-inventory-classification) → **3 · AI Risk Assessment and Risk Register**

---

## What was delivered

| # | Step | Document | Result |
|---|---|---|---|
| 1 | Write good risk statements | [Writing risk statements](01-method/02-writing-risk-statements.md) | Cause–event–consequence format, weak vs strong examples, checklist |
| 2 | Rate the risks | [Risk scales and method](01-method/01-risk-scales-and-method.md) · [Rating rationale](02-register/02-rating-rationale.md) | 8 rating rules; every rating explained; 4 changed at calibration |
| 3 | Choose treatments | [Treatment plans](03-treatment/01-treatment-plans.md) | 12 mitigate, 2 avoid, 2 accept; transfer considered and rejected |
| 4 | Complete the register | [AI risk register](02-register/01-ai-risk-register.md) | 16 risks across 10 Tier 1 systems, each with owner, date and target score |
| 5 | Escalate correctly | [AI Governance Committee paper](04-escalation/01-ai-governance-committee-escalation.md) | 3 risks escalated (scores 15, 16, 15), with interim controls |

## The scales

| Score (L × I) | Response |
|---|---|
| 15 or more | **Escalate** to the AI Governance Committee |
| 8 to 14 | **Treat**, with an owner and a date |
| Below 8 | **Monitor** |

Impact is rated on the highest of three dimensions: people, regulatory and reputation.

## Results

| Response | Current | After treatment |
|---|---|---|
| Escalate | 3 | 0 |
| Treat | 11 | 3 |
| Monitor | 2 | 13 |

## Example risk

> **Because** the triage model was trained on historical claims in which older members' claims were more complex, **there is a risk that** members aged 75+ continue to be fast-tracked less often than others, **leading to** longer waits for settlement, possible indirect age discrimination and poor outcomes for members who may be vulnerable.

| Likelihood | Impact | Score | Response | Treatment |
|---|---|---|---|---|
| 5 (already occurring) | 3 | **15** | **Escalate** | Mitigate |

The draft rating was 4 × 3 = 12. At calibration it moved to 5 because a fairness test showed the problem was already happening, which took it over the escalation threshold.

## Repository structure

| Folder | Contents |
|---|---|
| `01-method` | Scales, response levels, treatment options, rating rules, risk statement guide |
| `02-register` | AI risk register and rating rationale |
| `03-treatment` | Treatment plans with owners, dates and target scores |
| `04-escalation` | AI Governance Committee escalation paper |

**Start here:** the [risk scales and method](01-method/01-risk-scales-and-method.md), then follow the "next" link at the bottom of each document.

## Skills demonstrated

- Writing risk statements as cause, event and consequence
- Consistent likelihood and impact rating with documented rules and calibration
- Choosing between mitigate, avoid, transfer and accept
- Setting owners, due dates and target scores
- Escalating by threshold, with interim controls and clear decisions requested

## Author

**Augustine Ozor** · AI Governance and GRC
[LinkedIn](https://www.linkedin.com/in/augustinetettehozor/) · [Portfolio](https://augustineozor.github.io)
