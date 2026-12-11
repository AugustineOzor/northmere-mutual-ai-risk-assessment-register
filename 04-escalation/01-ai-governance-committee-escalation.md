# 01 · Escalation to the AI Governance Committee

| Field | Value |
|---|---|
| To | AI Governance Committee (chair: Chief Risk Officer) |
| From | Head of AI Governance; prepared by the AI Risk Analyst |
| Meeting | 14 January 2027 |
| Classification | Internal |

## 1. Purpose

Three AI risks score **15 or more** on Northmere's risk scales. Under the AI risk method, each must be escalated to this committee, which decides the treatment. The CRO is accountable for accepting any residual risk outside appetite (decision D-05).

## 2. Decisions requested

1. **Approve** the proposed mitigation plans for R-02, R-08 and R-10.
2. **Approve** the interim controls below, which take effect immediately and stay in place until each target score is reached.
3. **Note** the 11 risks being treated by owners and the 2 being monitored.

## 3. Risks escalated

### R-02 · Older members fast-tracked less often (AI-01 Claims triage) · Score 15

| Item | Detail |
|---|---|
| Statement | Because the triage model was trained on historical claims in which older members' claims were more complex, there is a risk that members aged 75+ continue to be fast-tracked less often than others, leading to longer waits for settlement, possible indirect age discrimination and poor outcomes for members who may be vulnerable |
| Rating | Likelihood **5** (already occurring: fast-track ratio 0.76 in September) × Impact **3** |
| Interim control | Claims from members aged 75+ not fast-tracked get a handler review within 2 working days |
| Proposed treatment | Mitigate: add claim complexity features, re-test fairness by 31 March 2027 |
| Target | 2 × 3 = 6 |
| Owner | Director of Claims |

### R-08 · Vulnerable members not flagged (AI-09 Speech analytics) · Score 16

| Item | Detail |
|---|---|
| Statement | Because the vulnerability detection has never been tested for accuracy and voice models are often less accurate for strong accents and speech impairments, there is a risk that vulnerable members are not flagged and do not get extra support, leading to significant harm and a Consumer Duty failure |
| Rating | Likelihood **4** × Impact **4** |
| Interim control | Agents ask a standard vulnerability question on every call; flags treated as a prompt, never as the only check |
| Proposed treatment | Mitigate: accuracy test on 500 calls including accent and speech-impairment samples; DPIA; member notice |
| Target | 2 × 4 = 8 (stays under treatment) |
| Owner | Director of Member Services |

### R-10 · Telematics location data exposed (AI-14 Telematics score) · Score 15

| Item | Detail |
|---|---|
| Statement | Because the vendor keeps GPS trip data with no deletion limit and the contract has no data retention clause, there is a risk that a breach at the vendor exposes the location histories of about 38,000 young drivers, leading to serious harm, ICO enforcement and national coverage |
| Rating | Likelihood **3** × Impact **5** |
| Interim control | No new drivers enrolled in telematics until the contract is varied |
| Proposed treatment | Mitigate: contract variation (12-month deletion, encryption, audit right, 24-hour breach notice); delete data over 12 months old |
| Target | 1 × 5 = 5 |
| Owner | Head of Motor Underwriting |

## 4. Risks not escalated

| Response | Risks | Handled by |
|---|---|---|
| Treat (8–14) | R-01, R-03, R-04, R-05, R-06, R-07, R-09, R-11, R-12, R-13, R-14 | Business owners, with dates in the [treatment plans](../03-treatment/01-treatment-plans.md); progress reported monthly |
| Monitor (below 8) | R-15, R-16 | Routine system reviews |

**For awareness, not escalation:** R-04 (home pricing ENBP breach) scores 10, so it is treated by its owner. Its impact rating is 5, the highest on the scale, so its progress will be reported to this committee each month until the automated check is live on 31 January 2027.

## 5. Escalation rules applied

| Rule | Applied |
|---|---|
| Escalate when score ≥ 15 | R-02 (15), R-08 (16), R-10 (15) |
| Do not escalate 8–14; assign owner and date | 11 risks, all with owners and dates |
| Monitor below 8 | 2 risks |
| Re-escalate if a treated risk's score rises to 15+, or a due date is missed by more than 30 days | Built into monthly tracking |

<!-- nav -->
---

[← Treatment Plans](../03-treatment/01-treatment-plans.md) · [Home](../README.md)
<!-- /nav -->
