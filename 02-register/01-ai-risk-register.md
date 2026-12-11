# 01 · AI Risk Register: Tier 1 Systems

| Field | Value |
|---|---|
| Register ID | NM-REG-AI-001 |
| As at | 11 December 2026 |
| Owner | Head of AI Governance |
| Scales | [Risk scales and method](../01-method/01-risk-scales-and-method.md). L = likelihood, I = impact, Dim = dimension that set the impact (P people, Reg regulatory, Rep reputation) |

## Summary

| Response | Risks |
|---|---|
| **Escalate** (15+) | 3: R-02, R-08, R-10 |
| **Treat** (8–14) | 11 |
| **Monitor** (below 8) | 2: R-15, R-16 |
| **Total** | **16** |

| Primary treatment | Risks |
|---|---|
| Mitigate | 12 |
| Avoid | 2 (R-06, R-07) |
| Accept | 2 (R-15, R-16) |
| Transfer | 0 (considered for R-10 and rejected, see treatment plans) |

## Register

| ID | System | Risk statement | L | I | Dim | Score | Response | Primary treatment | Owner | Due | Target |
|---|---|---|---|---|---|---|---|---|---|---|---|
| R-01 | AI-04 Member chatbot | **Because** the chatbot answers from general policy wording and does not check the member's own policy schedule, **there is a risk that** it tells a member the wrong excess, limit or exclusion and the member relies on it, **leading to** a declined or reduced claim the member did not expect, complaints and a Consumer Duty consumer understanding failure | 4 | 3 | P, Reg | **12** | Treat | Mitigate | Director of Member Services | 31 Mar 2027 | 6 |
| R-02 | AI-01 Claims triage | **Because** the triage model was trained on historical claims in which older members' claims were more complex, **there is a risk that** members aged 75+ continue to be fast-tracked less often than others, **leading to** longer waits for settlement, possible indirect age discrimination and poor outcomes for members who may be vulnerable | 5 | 3 | P, Reg, Rep | **15** | **Escalate** | Mitigate | Director of Claims | AIGC 14 Jan 2027 | 6 |
| R-03 | AI-02 Fraud detection | **Because** the vendor's fraud model has only been validated on the vendor's own data and Northmere cannot see its inputs, **there is a risk that** honest claims from some postcodes are flagged for investigation at a higher rate, **leading to** delayed payouts to genuine claimants after losses such as flood or fire | 3 | 4 | P | **12** | Treat | Mitigate | Head of Counter-Fraud | 28 Feb 2027 | 8 |
| R-04 | AI-03 Home pricing | **Because** pricing model releases are checked against the equivalent new business price (ENBP) only by a manual sample, **there is a risk that** a release charges some renewing members more than the ENBP, **leading to** a breach of the FCA pricing practices rules (ICOBS 6B), redress and FCA enforcement | 2 | 5 | Reg | **10** | Treat | Mitigate | Chief Underwriting Officer | 31 Jan 2027 | 5 |
| R-05 | AI-07 Property risk score | **Because** the flood and subsidence score uses postcode-level data that also tracks area deprivation, **there is a risk that** cover is refused or loaded for homes in some areas beyond their actual risk, **leading to** members being excluded from cover, indirect discrimination concerns and national press coverage | 3 | 4 | P, Rep | **12** | Treat | Mitigate | Head of Home Underwriting | 30 Apr 2027 | 8 |
| R-06 | AI-08 CV screening (paused) | **Because** the vendor's ranking model was trained on past hiring decisions and has not been bias-tested on Northmere data, **there is a risk that** if the pilot restarts it ranks some applicants lower because of sex, age or ethnicity, **leading to** unlawful discrimination under the Equality Act and non-compliance with EU AI Act high-risk duties for Irish hiring | 2 | 4 | P, Reg | **8** | Treat | **Avoid** | HR Director | 31 Jan 2027 | 4 |
| R-07 | AI-09 Speech analytics (agent scoring) | **Because** vendor updates have switched AI features on by default in the past, **there is a risk that** the disabled agent emotion scoring feature is re-enabled by an update, **leading to** a prohibited practice for Irish staff under EU AI Act Article 5(1)(f) and unlawful monitoring of UK staff | 2 | 4 | Reg | **8** | Treat | **Avoid** | Director of Member Services | 28 Feb 2027 | 4 |
| R-08 | AI-09 Speech analytics (member flags) | **Because** the vulnerability detection has never been tested for accuracy and voice models are often less accurate for strong accents and speech impairments, **there is a risk that** vulnerable members are not flagged and do not get extra support, **leading to** significant harm to members in financial difficulty, bereavement or ill health and a Consumer Duty failure | 4 | 4 | P | **16** | **Escalate** | Mitigate | Director of Member Services | AIGC 14 Jan 2027 | 8 |
| R-09 | AI-14 Telematics score | **Because** the vendor's driving score weights night-time driving and urban braking heavily, **there is a risk that** young drivers who work night shifts or drive in cities are priced up for reasons unrelated to how safely they drive, **leading to** poor value, complaints and Consumer Duty fair value concerns | 4 | 3 | P, Reg | **12** | Treat | Mitigate | Head of Motor Underwriting | 31 Mar 2027 | 6 |
| R-10 | AI-14 Telematics score | **Because** the vendor keeps GPS trip data with no deletion limit and the contract has no data retention clause, **there is a risk that** a breach at the vendor exposes the location histories of about 38,000 young drivers, **leading to** serious harm to those drivers, ICO enforcement and national coverage | 3 | 5 | Reg | **15** | **Escalate** | Mitigate | Head of Motor Underwriting | AIGC 14 Jan 2027 | 5 |
| R-11 | AI-16 Insider risk analytics | **Because** staff were not told about behaviour scoring and analysts have no rule against acting on a score alone, **there is a risk that** an employee is investigated or disciplined mainly because of an AI risk score, **leading to** unfair treatment, an employment tribunal claim and an ICO complaint | 3 | 4 | P | **12** | Treat | Mitigate | CISO | 31 Jan 2027 | 4 |
| R-12 | AI-19 Ireland pet pricing (planned) | **Because** the launch plan has no AI approval step for the Irish entity, **there is a risk that** the pet pricing model goes live in Ireland without an approved DPIA or model approval, **leading to** a Central Bank of Ireland inquiry and GDPR non-compliance | 3 | 3 | Reg | **9** | Treat | Mitigate | Chief Underwriting Officer | 31 Mar 2027 | 3 |
| R-13 | AI-04 Member chatbot | **Because** the chatbot can retrieve account details once a member logs in, **there is a risk that** a user manipulates it through prompt injection to reveal another member's policy information, **leading to** a personal data breach and an ICO investigation | 2 | 4 | Reg | **8** | Treat | Mitigate | Director of Member Services | 28 Feb 2027 | 4 |
| R-14 | AI-01 and AI-02 | **Because** claims handlers work to high volume targets and override AI recommendations in only 1.2% of cases, **there is a risk that** handlers accept wrong triage or fraud flags without real review, **leading to** poor claims outcomes and human review that does not meet UK GDPR Article 22 expectations | 3 | 3 | P, Reg | **9** | Treat | Mitigate | Director of Claims | 30 Apr 2027 | 6 |
| R-15 | AI-07 Property risk score | **Because** flood data comes from a single supplier, **there is a risk that** the data feed is unavailable for several days, **leading to** a few members waiting longer for home quotes | 2 | 2 | P | **4** | Monitor | Accept | Head of Home Underwriting | Routine review | 4 |
| R-16 | AI-16 Insider risk analytics | **Because** the behaviour model flags unusual but legitimate activity such as month-end bulk downloads, **there is a risk that** staff are asked to explain activity that turns out to be normal, **leading to** inconvenience for a few staff | 3 | 2 | P | **6** | Monitor | Accept | CISO | Routine review | 6 |

## Distribution

| | Impact 1 | Impact 2 | Impact 3 | Impact 4 | Impact 5 |
|---|---|---|---|---|---|
| **L5** | | | R-02 | | |
| **L4** | | | R-01, R-09 | R-08 | |
| **L3** | | R-16 | R-12, R-14 | R-03, R-05, R-11 | R-10 |
| **L2** | | R-15 | | R-06, R-07, R-13 | R-04 |
| **L1** | | | | | |

## Risks by system

| System | Risks | Highest score |
|---|---|---|
| AI-01 Claims triage | R-02, R-14 | 15 |
| AI-02 Fraud detection | R-03, R-14 | 12 |
| AI-03 Home pricing | R-04 | 10 |
| AI-04 Member chatbot | R-01, R-13 | 12 |
| AI-07 Property risk score | R-05, R-15 | 12 |
| AI-08 CV screening | R-06 | 8 |
| AI-09 Speech analytics | R-07, R-08 | 16 |
| AI-14 Telematics score | R-09, R-10 | 15 |
| AI-16 Insider risk analytics | R-11, R-16 | 12 |
| AI-19 Ireland pet pricing | R-12 | 9 |

<!-- nav -->
---

[← Writing Good Risk Statements](../01-method/02-writing-risk-statements.md) · [Home](../README.md) · [Rating Rationale →](02-rating-rationale.md)
<!-- /nav -->
