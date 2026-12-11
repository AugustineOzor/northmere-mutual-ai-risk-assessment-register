# 01 · Treatment Plans

Every risk scoring 8 or more has one primary treatment, a named owner and a due date. Escalated risks (15+) have a proposed plan that the AI Governance Committee will confirm.

## Treatment plans

| ID | Score | Primary treatment | Key actions | Owner | Due | Target (L × I) |
|---|---|---|---|---|---|---|
| R-02 | 15 | **Mitigate** *(proposed to AIGC)* | Add claim complexity features so age is not a proxy; interim rule that claims from members aged 75+ get a handler review within 2 working days; re-test fairness in March | Director of Claims | AIGC 14 Jan 2027; re-test 31 Mar 2027 | 2 × 3 = 6 |
| R-08 | 16 | **Mitigate** *(proposed to AIGC)* | Accuracy test on 500 calls reviewed by trained staff, including accent and speech-impairment samples; agents prompted to ask a vulnerability question on every call until the test passes; DPIA and member notice | Director of Member Services | AIGC 14 Jan 2027; test by 31 Mar 2027 | 2 × 4 = 8 |
| R-10 | 15 | **Mitigate** *(proposed to AIGC)* | Contract variation: delete trip data after 12 months; encrypt at rest; audit right; breach notice within 24 hours. Delete existing data older than 12 months | Head of Motor Underwriting | AIGC 14 Jan 2027; contract by 28 Feb 2027 | 1 × 5 = 5 |
| R-01 | 12 | Mitigate | Ground answers in the member's own policy schedule; block the chatbot from confirming whether a claim is covered; monthly accuracy test of 100 conversations | Director of Member Services | 31 Mar 2027 | 2 × 3 = 6 |
| R-03 | 12 | Mitigate | Independent validation on 3 years of Northmere claims; referral rates compared by postcode deprivation decile | Head of Counter-Fraud | 28 Feb 2027 | 2 × 4 = 8 |
| R-05 | 12 | Mitigate | Outcome analysis of refusals and loadings by area deprivation; add property-level flood data where available; referral to an underwriter before any refusal | Head of Home Underwriting | 30 Apr 2027 | 2 × 4 = 8 |
| R-09 | 12 | Mitigate | Ask the vendor to reduce the weight on time of day; let drivers declare shift work; cap the price increase from the score at 15% | Head of Motor Underwriting | 31 Mar 2027 | 2 × 3 = 6 |
| R-11 | 12 | Mitigate | Staff notice; written rule that no HR action is taken on a score alone; analyst must document independent evidence before referral; DPIA | CISO | 31 Jan 2027 | 1 × 4 = 4 |
| R-04 | 10 | Mitigate | Automated ENBP check on 100% of renewal quotes before each pricing release, with release blocked on any breach | Chief Underwriting Officer | 31 Jan 2027 | 1 × 5 = 5 |
| R-12 | 9 | Mitigate | Add AI approval, DPIA and Central Bank engagement as gated milestones in the Ireland launch plan | Chief Underwriting Officer | 31 Mar 2027 | 1 × 3 = 3 |
| R-14 | 9 | Mitigate | Lower volume targets on flagged claims; monthly QA of 50 accepted recommendations; training on when to override | Director of Claims | 30 Apr 2027 | 2 × 3 = 6 |
| R-06 | 8 | **Avoid** | Keep the pilot paused. Restart only after a bias test, DPIA, recruiter review of every application and vendor confirmation of EU AI Act plans. If these are not met by 31 Jan 2027, end the contract | HR Director | 31 Jan 2027 | 1 × 4 = 4 |
| R-07 | 8 | **Avoid** | Ask the vendor to remove the agent emotion scoring module from Northmere's licence entirely; lock the setting; check after every vendor release | Director of Member Services | 28 Feb 2027 | 1 × 4 = 4 |
| R-13 | 8 | Mitigate | Prompt injection red-team test; restrict retrieval to the logged-in member's records at the data layer, not in the prompt | Director of Member Services | 28 Feb 2027 | 1 × 4 = 4 |
| R-15 | 4 | Accept | Monitor at routine review | Head of Home Underwriting | – | 2 × 2 = 4 |
| R-16 | 6 | Accept | Monitor at routine review; tune month-end rules | CISO | – | 3 × 2 = 6 |

## Why these treatments

| Decision | Reasoning |
|---|---|
| **Avoid for R-06 and R-07** | Both involve uses Northmere has decided it does not need (CV ranking, agent emotion scoring). Removing the activity is simpler and more certain than building controls around it |
| **Transfer rejected for R-10** | Cyber insurance could cover some costs of a vendor breach, but it would not prevent harm to drivers or move Northmere's accountability as data controller. Insurance remains a secondary measure, not the primary treatment |
| **Mitigate, not avoid, for R-02 and R-08** | Claims triage and vulnerability flags both help members when they work. The problem is how well they work for some groups, which controls can fix |
| **Accept for R-15 and R-16** | Both score below 8, are within appetite, and have workable manual fallbacks |

## Risk profile before and after treatment

| Response band | Current | After treatment |
|---|---|---|
| Escalate (15+) | 3 | 0 |
| Treat (8–14) | 11 | 3 (R-03, R-05, R-08 at 8) |
| Monitor (below 8) | 2 | 13 |

The three risks left at 8 are those where harm to people stays "major" even with good controls. They stay under treatment with quarterly monitoring.

<!-- nav -->
---

[← Rating Rationale](../02-register/02-rating-rationale.md) · [Home](../README.md) · [Escalation to the AI Governance Committee →](../04-escalation/01-ai-governance-committee-escalation.md)
<!-- /nav -->
