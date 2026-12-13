# 07 · Compliance Checklist and Framework Mapping

## 1. How each policy section is tested

Internal Audit and the Head of AI Governance use these tests. Each gives a pass or fail from evidence.

| Policy section | Test | Evidence | Pass when |
|---|---|---|---|
| 2 Scope | Reconcile the AI inventory with procurement, software admin settings and expenses | Reconciliation report | No AI in use is missing from the inventory |
| 4 Risk tiers | Check every inventory entry has a tier with reasons | Inventory | 100% tiered |
| 5 Ownership | Check every system has one named business owner; High tier has an executive accountable | Ownership register | 100% |
| 6.1–6.2 Acceptable use | Web filtering, DLP and sample reviews | Monthly reports | No unapproved tool use with personal data |
| 6.3 Prohibited uses | Check vendor settings for emotion analysis; check rejection logs for rejections with no recruiter | Admin settings; rejection report | Zero prohibited features on; zero rejections without a recruiter |
| 7.1–7.3 Approval | Sample 5 systems: approval record before first use, with required assessments | Approval records | 5 of 5 |
| 7.4–7.5 Material change | Sample 10 changes from change logs and vendor releases | Change log | All material changes approved before release |
| 8.2 Reporting | Check quarterly reports for all High-tier systems | Committee papers | 100% on time |
| 8.3 Records | Sample High-tier systems against the records list | Record set | All required records present |
| 8.4 Rights of people affected | Test the human review route with a dummy request | Request log | Answered within 10 working days |
| 8.5 Training | Training completion | LMS report | ≥ 95% of users |
| 10 Exceptions | Check every exception has CRO approval and an end date | Exceptions log | 100% |

## 2. Mapping to frameworks and regulation

| Policy section | Microsoft Responsible AI principles | NIST AI RMF | ISO/IEC 42001 | EU AI Act |
|---|---|---|---|---|
| 1–2 Purpose and scope | – | GOVERN 1.1 | 4.3, 5.2 | Art. 3(1) definition |
| 3 Principles | All six principles | GOVERN 1.2 | 5.2, A.2.2 | – |
| 4 Risk tiers | Accountability | GOVERN 1.3, MAP 1.5 | 6.1.2 | Art. 5, 6, Annex III |
| 5 Ownership | Accountability | GOVERN 2.1, 2.3 | 5.3, A.3.2 | Art. 26(2) |
| 6 Acceptable use | Privacy and security; Fairness | GOVERN 1.4 | A.9.2, A.9.4 | Art. 4, 5 |
| 7 Approval | Accountability; Reliability and safety | GOVERN 1.3, MAP 1.1, MANAGE 1.1 | 8.2, 8.3, A.6.2.5 | Art. 26(1), 26(9) |
| 8 Accountability | Transparency; Accountability | GOVERN 2.1, 4.3, 5.1 | 9.1, A.6.2.8, A.8 | Art. 26(5), 26(6), 26(11), 86 |
| 9 Governance bodies | Accountability | GOVERN 2.3 | 5.1, 5.3 | – |
| 10–11 Exceptions and breaches | Accountability | GOVERN 4.3, MANAGE 4.3 | 10.2 | Art. 73 (serious incidents, provider duty; deployer informs) |
| Inventory and third parties | – | GOVERN 1.6, 6.1 | A.4.2, A.10.3 | Art. 26(1) |
| Inclusiveness rules (adjustments) | Inclusiveness | MAP 5.1 | A.5.4 | – |

## 3. How the policy fixes the step 1 and 2 findings

| Finding | Policy response |
|---|---|
| 51,000 automatic rejections a year | Prohibited by section 6.3(c) and AU-R01; monitored monthly |
| Threshold set by a vendor consultant | Material change rule (7.4); AU-R02; D-07 |
| Emotion analysis module licensed | Prohibited by 6.3(a); vendor features off until approved (7.5) |
| 4 of 5 systems with no owner | Section 5; ownership register |
| Impact ratios below 0.80 | Bias audit before High-tier approval (7.3); D-10 limits how long a low result can be accepted |
| Recruiters using unapproved tools | AU-01, AU-02; monthly checks; training |
| Candidates not told about AI | Section 8.4; AU-R09 |

<!-- nav -->
---

[← AI Accountability Requirements](06-accountability-requirements.md) · [Home](README.md)
<!-- /nav -->
