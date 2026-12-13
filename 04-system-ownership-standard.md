# 04 · AI System Ownership Standard

| Field | Value |
|---|---|
| Document ID | ARC-STD-AI-003 |
| Supports | AI Governance Policy, section 5 |
| Owner | Head of AI Governance |

## 1. Ownership roles

Every AI system has these roles. One person can hold more than one role on a Low-tier system, but **the business owner and the people who check the system must always be different**.

| Role | Who | Responsible for | Required for |
|---|---|---|---|
| **Executive accountable** | Executive Committee member | Answers to the Board and regulators for the system's outcomes; approves High-tier systems | High tier |
| **Business owner** | Senior manager whose results the system changes | Day-to-day accountability: approves changes, reviews results, can suspend the system | All tiers |
| **Technical owner** | IT, HR systems or data team lead | Runs, configures and changes the system; keeps logs | All tiers |
| **Data owner** | Owner of the main data sets used | Data quality, lawful use, retention | Medium and High |
| **Vendor manager** | Procurement | Contract, due diligence, vendor changes | Bought or embedded systems |
| **Independent reviewers** | AI Governance, DPO, Legal, Internal Audit | Challenge and check; **never** owners | High tier |

## 2. Business owner duties

| # | Duty | Frequency |
|---|---|---|
| O-01 | Keep the inventory record accurate | Quarterly confirmation |
| O-02 | Get approval before use and before any material change | Each time |
| O-03 | Review performance, fairness and complaint data against agreed thresholds | Monthly (High); quarterly (Medium) |
| O-04 | Report to the AI Governance Committee | Quarterly (High) |
| O-05 | Make sure users are trained and follow the acceptable use rules | Ongoing |
| O-06 | Make sure people affected can get an explanation and a human review | Ongoing (High) |
| O-07 | Report incidents within 2 working days | Each incident |
| O-08 | Suspend the system if it is causing harm, and keep a fallback process ready | When needed; fallback tested yearly (High) |
| O-09 | Retire the system safely, including data deletion | At end of life |

## 3. Handover

When a business owner changes role, the executive accountable names a new owner **before** the old owner leaves. A system without an owner for more than 30 days is reported to the AI Governance Committee and may be suspended.

## 4. Ownership register: recruitment AI

| ID | System | Tier | Executive accountable | Business owner | Technical owner | Data owner | Vendor manager |
|---|---|---|---|---|---|---|---|
| REC-01 | AI Recruitment Assistant | High | Chief People Officer | Head of Talent Acquisition | HR Systems Manager | Head of HR Operations | Head of Procurement |
| REC-02 | Job advert writer | Medium | – | Head of Talent Acquisition | IT Workplace Manager | – | – |
| REC-03 | Sourcing recommendations | High | Chief People Officer | Head of Talent Acquisition | HR Systems Manager | Head of HR Operations | Head of Procurement |
| REC-04 | Aptitude test scoring | High | Chief People Officer | Head of Talent Acquisition | HR Systems Manager | Head of HR Operations | Head of Procurement |
| REC-05 | Video interview AI insights | Prohibited | Chief People Officer | Head of Talent Acquisition | HR Systems Manager | – | Head of Procurement (removing from licence) |

## 5. Ownership register: other Arcadia AI

| ID | System | Tier | Executive accountable | Business owner |
|---|---|---|---|---|
| OPS-01 | Route optimisation | Low | – | Head of Transport Planning |
| OPS-02 | Demand forecasting | Low | – | Head of Warehouse Operations |
| OPS-03 | Driver fatigue camera | High | Chief Operating Officer | Head of Fleet Safety |
| ENT-01 | Microsoft 365 Copilot | Medium | – | Chief Technology Officer |

## 6. Why the Head of Talent Acquisition owns all recruitment AI

All five recruitment systems shape who Arcadia hires. One owner can see how they interact, for example how an advert written by REC-02 affects who applies and how REC-01 then ranks them. A **Talent Acquisition AI lead** (a senior recruiter, 40% of their time) supports the owner day to day.

<!-- nav -->
---

[← AI Acceptable Use Standard](03-acceptable-use-standard.md) · [Home](README.md) · [AI Approval Process →](05-approval-process.md)
<!-- /nav -->
