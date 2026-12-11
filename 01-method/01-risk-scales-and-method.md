# 01 · Risk Scales and Method

> **Fictional case study.** Northmere Mutual, its people, vendors, systems and figures are invented for this portfolio. Laws and frameworks referenced are real. Nothing here is legal advice.

| Field | Value |
|---|---|
| Assessment date | November – December 2026 |
| Prepared by | AI Risk Analyst (author of this repository) |
| Reviewed by | Head of AI Governance |
| Scope | The 10 Tier 1 AI systems in the [AI system inventory](https://github.com/AugustineOzor/northmere-mutual-ai-system-inventory-classification) |
| Aligned to | NIST AI RMF (MAP 5, MEASURE 1, MANAGE 1), ISO/IEC 42001 clauses 6.1.2 and 6.1.3, ISO/IEC 23894 |

## 1. Likelihood scale

| Rating | Label | Description |
|---|---|---|
| 5 | Almost certain | Expected to occur, or already occurring |
| 4 | Likely | Will probably occur within a year |
| 3 | Possible | Could occur within a few years |
| 2 | Unlikely | Not expected, but conceivable |
| 1 | Rare | Only in exceptional circumstances |

## 2. Impact scale

Rate on the **highest** dimension affected.

| Rating | Label | People | Regulatory | Reputation |
|---|---|---|---|---|
| 5 | Severe | Serious harm to many people | Enforcement action or ban | Sustained national coverage |
| 4 | Major | Significant harm to some people | Regulatory investigation | National coverage |
| 3 | Moderate | Limited harm to some people | Regulatory inquiry | Regional or trade coverage |
| 2 | Minor | Inconvenience to a few people | Routine regulator contact | Local or social media mentions |
| 1 | Negligible | No noticeable harm | None | None |

## 3. Response levels

**Score = likelihood × impact**

| Score | Response | What happens |
|---|---|---|
| **15 or more** | **Escalate** | Reported to the AI Governance Committee, which decides the treatment; CRO accountable (decision D-05) |
| **8 to 14** | **Treat** | Treatment plan with a named owner and a due date |
| **Below 8** | **Monitor** | Reviewed at the system's routine review; no new action required |

```
              Impact →
            1    2    3    4    5
L  5 |      5   10   15   20   25
i  4 |      4    8   12   16   20
k  3 |      3    6    9   12   15
e  2 |      2    4    6    8   10
↓  1 |      1    2    3    4    5

   Below 8 = Monitor   8–14 = Treat   15+ = Escalate
```

## 4. Treatment options

Each risk has **one primary treatment**. Secondary actions may support it.

| Treatment | Meaning | Use when |
|---|---|---|
| **Mitigate** | Add or strengthen controls to reduce likelihood or impact | The AI use is worth keeping and controls can bring the risk down |
| **Avoid** | Stop, pause or remove the activity or feature | The risk cannot be reduced enough, or the benefit does not justify it |
| **Transfer** | Shift the financial consequence to another party (insurance, contract) | The main harm is financial. **Transfer does not move accountability** for harm to people or regulatory breaches |
| **Accept** | Take the risk as it is, with monitoring | The score is within appetite (below 8), or the cost of treatment outweighs the benefit and the right person has accepted it |

## 5. Rating rules (for consistency)

These rules were agreed at a calibration session with the business owners on 24 November 2026.

1. **Rate current risk.** Rate with existing controls as they actually operate today, not as designed or planned.
2. **Rate the event with its stated consequence.** Likelihood is the chance that the event happens and leads to the consequence written in the statement.
3. **Already happening means 5.** If there is evidence the event is occurring now, likelihood is 5.
4. **Highest impact dimension wins.** Score each of People, Regulatory and Reputation, and record the highest. The register shows which dimension set the score.
5. **Paused and planned systems** are rated for the next 12 months, taking the pause or launch plan into account.
6. **Unknown accuracy is not low risk.** Where a system has never been validated, likelihood cannot be rated below 3 for errors affecting people.
7. **Financial loss is out of scope.** The scale has no financial dimension. Purely financial AI risks (for example underpricing) go to the enterprise risk register.
8. **Target risk** is the expected score after the primary treatment is complete. It is rated with the same rules.

## 6. Steps followed

| Step | Activity | Output |
|---|---|---|
| 1 | Workshops with each Tier 1 business owner (60–90 minutes) | 41 raw risk ideas |
| 2 | Merge duplicates, remove non-AI risks and purely financial risks | 16 risks |
| 3 | Write each risk as cause, event and consequence | [Risk statement guide](02-writing-risk-statements.md) |
| 4 | Rate likelihood and impact using the rules above | [Rating rationale](../02-register/02-rating-rationale.md) |
| 5 | Calibration session to compare ratings across systems | 4 ratings changed |
| 6 | Choose primary treatment, owner and date | [Treatment plans](../03-treatment/01-treatment-plans.md) |
| 7 | Escalate risks scoring 15 or more | [Escalation paper](../04-escalation/01-ai-governance-committee-escalation.md) |

<!-- nav -->
---

[Home](../README.md) · [Writing Good Risk Statements →](02-writing-risk-statements.md)
<!-- /nav -->
