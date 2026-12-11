# 02 · Writing Good Risk Statements

Every risk in the register is written in three parts:

> **Because of** [cause], **there is a risk that** [event], **leading to** [consequence].

| Part | What it is | Test |
|---|---|---|
| **Cause** | The condition or weakness that exists today | Is it a fact about Northmere, its data, its controls or its vendors? |
| **Event** | The uncertain thing that might happen | Could it happen or not happen? Is it specific to this AI system? |
| **Consequence** | The effect on people, regulatory standing or reputation | Does it match a dimension on the impact scale? |

A good statement points to its own treatment: fix the cause to lower likelihood, or limit the consequence to lower impact.

## Common mistakes

| Mistake | Weak statement | Why it is weak | Better statement |
|---|---|---|---|
| Naming a topic, not a risk | "Bias in the claims model." | No cause, no event, no consequence | **Because** the claims triage model was trained on historical claims where older members' claims were more complex, **there is a risk that** members aged 75+ are fast-tracked less often than other members, **leading to** longer waits for settlement, indirect age discrimination and poor Consumer Duty outcomes |
| Stating a cause as the risk | "No validation of the fraud model." | That is a control gap (the cause), not what could go wrong | **Because** the fraud model has only been validated on the vendor's data, **there is a risk that** honest claims from some postcodes are wrongly flagged at a higher rate, **leading to** delayed payments and distress for genuine claimants |
| Stating the consequence as the risk | "Regulatory fine." | Every risk could end in a fine. Nothing to manage | Write the event that would cause the fine |
| Too broad | "The chatbot might go wrong." | Cannot be rated or owned | Split into separate risks: wrong cover information (R-01) and data leakage through prompt injection (R-13) |
| Certain, not uncertain | "The vendor does not delete telematics data." | A fact, so it is the cause | **Because** the vendor keeps GPS trip data with no deletion limit, **there is a risk that** a breach at the vendor exposes drivers' location histories, **leading to** harm to drivers and ICO enforcement |
| Technical jargon only | "Model drift on feature X." | Business owners cannot judge impact | Say who is affected and how |

## Checklist used for all 16 risks

- [x] Cause is a current fact
- [x] Event is uncertain and specific to one AI system (or named systems)
- [x] Consequence names who is harmed or what regulatory or reputational effect follows
- [x] One event per risk
- [x] Plain English a business owner can understand
- [x] Linked to a system ID and an owner

<!-- nav -->
---

[← Risk Scales and Method](01-risk-scales-and-method.md) · [Home](../README.md) · [AI Risk Register: Tier 1 Systems →](../02-register/01-ai-risk-register.md)
<!-- /nav -->
