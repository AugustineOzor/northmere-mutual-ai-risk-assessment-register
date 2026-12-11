# 02 · Rating Rationale

Each rating is explained so that a reviewer can check it against the [scales and rules](../01-method/01-risk-scales-and-method.md). Impact is scored on all three dimensions; the highest sets the impact rating.

## Likelihood and impact by risk

| ID | Likelihood | Why | People | Regulatory | Reputation | Impact |
|---|---|---|---|---|---|---|
| R-01 | 4 Likely | Quality testing found wrong answers about excess or limits in 3% of 400 sampled chatbot conversations. No confirmed case yet of a member relying on one and losing out, so not 5 | 3 | 3 (FCA inquiry) | 2 | **3** |
| R-02 | **5 Almost certain** | Already occurring: the September fairness test showed a fast-track ratio of 0.76 for members aged 75+ (rule 3) | 3 | 3 (FCA inquiry on Consumer Duty outcomes) | 3 (trade press) | **3** |
| R-03 | 3 Possible | No complaints pattern yet, but the model has never been tested on Northmere data (rule 6: cannot go below 3) | **4** (payouts delayed after major losses) | 3 | 3 | **4** |
| R-04 | 2 Unlikely | Manual ENBP sample has caught every issue in 6 releases; failure is conceivable but not expected | 2 | **5** (FCA enforcement and redress for pricing rule breaches) | 4 | **5** |
| R-05 | 3 Possible | Postcode data is known to correlate with deprivation; no outcome analysis yet | **4** (refused cover) | 3 | **4** (national coverage) | **4** |
| R-06 | 2 Unlikely | Pilot is paused and cannot restart without HR Director approval and a bias test (rule 5) | **4** | **4** (equality or data protection investigation) | 3 | **4** |
| R-07 | 2 Unlikely | Feature disabled on 16 October; vendor updates are now reviewed, but a default re-enable is conceivable | 3 | **4** (investigation by a data protection authority) | 3 | **4** |
| R-08 | 4 Likely | Never validated (rule 6), voice models commonly underperform for accents and speech impairments, and 420 agents rely on flags | **4** (vulnerable members miss support) | 3 | 3 | **4** |
| R-09 | 4 Likely | Vendor documentation confirms heavy weighting of night driving; Northmere has 2 complaints from shift workers, but neither upheld yet | 3 | 3 | 2 | **3** |
| R-10 | 3 Possible | Vendor holds ISO 27001; breach not expected within a year, but indefinite retention of sensitive data increases exposure over time | 4 | **5** (ICO enforcement: location data of 38,000 people, no retention limit) | 4 | **5** |
| R-11 | 3 Possible | 6 referrals to HR from insider risk alerts in 2026; none yet based on a score alone | **4** (unfair disciplinary action) | 3 | 2 | **4** |
| R-12 | 3 Possible | Launch is 9 months away; project plan has no AI approval step today | 2 | **3** (Central Bank inquiry) | 2 | **3** |
| R-13 | 2 Unlikely | Authentication limits data to the logged-in member, but no prompt injection test has been run | 3 | **4** (ICO investigation) | 3 | **4** |
| R-14 | 3 Possible | Override rate of 1.2% suggests rubber-stamping, but QA sampling has not shown wrong outcomes | 3 | 3 | 2 | **3** |
| R-15 | 2 Unlikely | Supplier has 99.9% availability; underwriters can refer cases manually | **2** | 1 | 1 | **2** |
| R-16 | 3 Possible | Happens a few times a year at month end | **2** | 1 | 1 | **2** |

## Calibration changes

At the calibration session on 24 November 2026, ratings were compared across systems. Four were changed:

| Risk | Draft | Final | Reason |
|---|---|---|---|
| R-02 | L4 × I3 = 12 | **L5 × I3 = 15** | The September fairness test showed the event is already occurring. Rule 3 requires likelihood 5. This moved the risk from Treat to **Escalate** |
| R-08 | L2 × I4 = 8 | **L4 × I4 = 16** | Owner rated likelihood 2 because "no one has complained". Complaints are a poor signal for missed vulnerability: members who were not helped rarely know. With no validation (rule 6) and known accuracy issues in voice models, 4 is consistent |
| R-04 | L2 × I4 = 8 | **L2 × I5 = 10** | Owner rated regulatory impact as "investigation". Breaches of the pricing practices rules have led to FCA enforcement and redress elsewhere in the market, so 5 is consistent with the scale |
| R-16 | L3 × I3 = 9 | **L3 × I2 = 6** | Security rated "limited harm". A query about normal activity is an inconvenience to a few staff, which is 2 on the scale. R-11 covers the more serious case of unfair action |

## Consistency checks

| Check | Result |
|---|---|
| Every score equals L × I | ✔ 16 of 16 |
| Every response matches the score band | ✔ 16 of 16 |
| Risks with evidence of occurrence rated 5 | ✔ R-02 only |
| Unvalidated systems rated 3 or above for errors affecting people | ✔ R-03, R-08 |
| Similar harms rated the same across systems (refused cover, delayed payouts, unfair staff action all rated impact 4) | ✔ R-03, R-05, R-11 |

<!-- nav -->
---

[← AI Risk Register: Tier 1 Systems](01-ai-risk-register.md) · [Home](../README.md) · [Treatment Plans →](../03-treatment/01-treatment-plans.md)
<!-- /nav -->
