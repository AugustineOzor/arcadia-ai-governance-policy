# 06 · AI Accountability Requirements

| Field | Value |
|---|---|
| Document ID | ARC-STD-AI-005 |
| Supports | AI Governance Policy, section 8 |
| Owner | Chief Risk Officer |

## 1. Decision rights: one accountable role per decision

R = Responsible, **A = Accountable** (exactly one), C = Consulted, I = Informed

| # | Decision | Board | CRO | Exec accountable | AI Gov Committee | Head of AI Gov | Business owner | Technical owner | DPO | Legal | Procurement | Internal Audit |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| D-01 | Approve the AI Governance Policy | **A** | R | C | C | R | – | – | C | C | – | I |
| D-02 | Approve AI standards (acceptable use, ownership, approval, accountability) | I | C | – | **A** | R | C | – | C | C | C | I |
| D-03 | Set a system's risk tier | – | I | I | I | **A** | C | C | C | C | – | – |
| D-04 | Approve a High-tier system or material change | I | C | **A** | R | R | R | C | C | C | C | I |
| D-05 | Approve a Medium-tier system or material change | – | – | I | I | **A** | R | C | C | – | C | – |
| D-06 | Approve a Low-tier system | – | – | – | – | I | **A** | R | – | – | – | – |
| D-07 | Decide whether a change is material | – | – | I | – | **A** | R | C | – | – | – | – |
| D-08 | Sign off a DPIA | – | – | I | – | C | R | C | **A** | C | – | – |
| D-09 | Approve an AI vendor contract | – | – | C | – | C | R | C | C | C | **A** | – |
| D-10 | Accept a fairness result below threshold for a limited period | – | C | **A** | R | R | R | – | C | C | – | I |
| D-11 | Suspend a system | – | C | I | I | C | **A** | R | C | C | – | – |
| D-12 | Approve a policy exception | – | **A** | C | I | R | C | – | C | C | – | I |
| D-13 | Report an AI incident to a regulator | – | C | C | I | C | C | – | C | **A** | – | – |
| D-14 | Give independent assurance on compliance | I | I | I | I | C | C | C | – | – | – | **A** |

**Notes**
- D-10: for recruitment systems the executive accountable is the Chief People Officer. They must consult Legal and record the reasons and an end date.
- D-11: the Chief Risk Officer can also order a suspension, which the business owner must carry out within 1 working day.
- D-13: Legal decides on notifications to employment, equality and AI regulators. Personal data breach notifications remain with the DPO under the Data Breach Procedure.

## 2. Records every AI system must keep

| Record | High | Medium | Low | Owner |
|---|---|---|---|---|
| Inventory entry (all required fields) | ✔ | ✔ | ✔ | AI governance lead |
| Approval record with conditions | ✔ | ✔ | ✔ | AI governance lead |
| AI impact assessment | ✔ | ✔ | – | Business owner |
| DPIA | ✔ | If personal data | – | Business owner; DPO signs |
| Bias assessment and audit reports | ✔ | If it affects people | – | Business owner |
| Vendor due diligence and model documentation | ✔ | ✔ | – | Vendor manager |
| Decision logs (inputs, outputs, human reviewer, overrides) | ✔ | – | – | Technical owner |
| Monitoring reports | ✔ Monthly | ✔ Quarterly | – | Business owner |
| Change log and change approvals | ✔ | ✔ | ✔ | Technical owner |
| Incident and complaint records | ✔ | ✔ | ✔ | Business owner |
| Training records for users | ✔ | ✔ | – | Business owner |

Retention: life of the system plus 3 years. For the EU AI Act, logs of high-risk systems are kept for at least 6 months (Article 26(6)), and Arcadia's 3-year rule meets this.

## 3. Reporting

| Report | From | To | Frequency | Content |
|---|---|---|---|---|
| System report | Business owner | AI Governance Committee | Quarterly (High) | Performance, fairness, incidents, complaints, condition status |
| AI governance dashboard | Head of AI Governance | AI Governance Committee | Monthly | Inventory, approvals pending, overdue conditions, exceptions, breaches |
| AI risk report | Chief Risk Officer | Board | Annually, and after any serious incident | Risk profile, High-tier systems, compliance, regulatory changes |
| Assurance report | Internal Audit | Audit Committee | Annually | Results of policy compliance testing |

## 4. Rights of people affected

For every High-tier system that affects people, the business owner must make sure:

| Right | Requirement |
|---|---|
| To know | People are told before AI is used on them, in plain language |
| To an explanation | The main factors behind a decision can be explained on request within 10 working days |
| To a human review | Anyone can ask a person to review a decision about them; answered within 10 working days |
| To complain | Complaints about AI are logged and reported in the quarterly system report |

## 5. Training

| Group | Training | When |
|---|---|---|
| All staff using AI | AI literacy: what AI is, limits, acceptable use | Before first use; yearly |
| Users of High-tier systems (for example recruiters) | System-specific: reading scores, automation bias, when to override | Before access; yearly |
| Business owners | Owner duties, monitoring, incident handling | On appointment |
| AI Governance Committee | Regulatory updates | Yearly |

## 6. Consequences

| Situation | Consequence |
|---|---|
| AI system used without approval | System suspended until approved; incident recorded; repeat cases go to the Disciplinary Policy |
| Prohibited use | Immediate suspension; investigation; disciplinary action where appropriate |
| Business owner misses a High-tier condition by more than 30 days | Escalated to the executive accountable and the AI Governance Committee; may lead to suspension |
| Repeated breaches by a vendor | Contract review by Procurement |

<!-- nav -->
---

[← AI Approval Process](05-approval-process.md) · [Home](README.md) · [Compliance Checklist and Framework Mapping →](07-compliance-checklist-and-mapping.md)
<!-- /nav -->
