# 02 · Arcadia Freight Group AI Governance Policy

| Field | Value |
|---|---|
| Document ID | ARC-POL-AI-001 |
| Version | 1.0 |
| Policy owner | Chief Risk Officer |
| Approved by | Board of Directors, 15 January 2027 |
| Effective | 1 February 2027 |
| Review | Every 12 months, or after a significant change in law, technology or Arcadia's use of AI |
| Applies to | All employees, contractors and agency workers of Arcadia Freight Group and its subsidiaries in the UK, Ireland, the Netherlands and the United States, and suppliers acting on Arcadia's behalf |

## 1. Purpose

This policy makes sure Arcadia uses artificial intelligence safely, lawfully and fairly. It sets out what AI may be used for, who owns each AI system, how AI systems are approved and who is accountable for their outcomes.

## 2. Scope

2.1 This policy applies to every **AI system** Arcadia builds, buys or uses, including AI features inside software Arcadia already uses and free or trial tools.

2.2 An **AI system** is a system that infers from the inputs it receives how to generate outputs, such as predictions, scores, recommendations, content or decisions, that can influence people, processes or environments. This includes machine learning, deep learning and generative AI. Software that only follows rules written by people is not an AI system under this policy.

2.3 This policy covers the full lifecycle: idea, procurement or development, approval, use, change and retirement.

## 3. Principles

Arcadia's use of AI must follow six principles, based on Microsoft's Responsible AI principles:

| Principle | What it means at Arcadia |
|---|---|
| **Fairness** | AI must not treat people worse because of protected characteristics or their proxies |
| **Reliability and safety** | AI must work as intended for the people and situations it is used for, and fail safely |
| **Privacy and security** | AI must use only the data it needs, lawfully and securely |
| **Inclusiveness** | AI must not shut out people with disabilities or other needs; alternatives must exist |
| **Transparency** | People must know when AI affects them and be able to get an explanation |
| **Accountability** | A named person is answerable for every AI system and every AI decision that affects people |

## 4. Risk tiers

4.1 Every AI system must be given a risk tier before approval.

| Tier | Definition | Examples |
|---|---|---|
| **Prohibited** | Uses Arcadia will not allow anywhere (section 6.3) | Emotion recognition of candidates or employees |
| **High** | Makes or significantly shapes decisions about people's jobs, pay, safety, rights or access to services, or is high-risk under the EU AI Act | AI Recruitment Assistant (REC-01); aptitude test scoring; driver fatigue camera |
| **Medium** | Affects people indirectly or processes personal data at scale without deciding outcomes | Job advert writer; candidate chatbot; Microsoft 365 Copilot |
| **Low** | Internal use with no personal data and no effect on people | Route optimisation; demand forecasting |

4.2 The AI governance lead sets the tier. The business owner may challenge it to the AI Governance Committee.

## 5. System ownership

5.1 Every AI system must have **one named business owner** before it is approved. Shared ownership is not allowed.

5.2 The business owner is the senior person whose business results the system changes and who has the authority to stop using it.

5.3 Every High-tier system must also have a named **executive accountable** at Executive Committee level.

5.4 Ownership roles and duties are set out in the [AI System Ownership Standard](04-system-ownership-standard.md).

## 6. Acceptable use

6.1 Staff may use only **approved AI tools** for Arcadia work.

6.2 Staff must follow the [AI Acceptable Use Standard](03-acceptable-use-standard.md).

6.3 The following are **prohibited** everywhere Arcadia operates:

- (a) AI that infers the emotions of candidates or employees, except for medical or safety reasons approved by the AI Governance Committee;
- (b) AI that categorises people by biometric data to infer race, political opinions, trade union membership, religion or sexual orientation;
- (c) AI that **rejects a job applicant, dismisses or disciplines an employee, or refuses a customer claim without review by a trained person** who can change the outcome;
- (d) entering personal data of candidates, employees or customers into AI tools that are not approved;
- (e) any practice prohibited by Article 5 of the EU AI Act, in any country.

## 7. Approval

7.1 No AI system may be used, including in a pilot, until it has passed the [AI Approval Process](05-approval-process.md).

7.2 Approval authority depends on tier:

| Tier | Approved by |
|---|---|
| High | AI Governance Committee recommends; the **executive accountable** approves |
| Medium | Head of AI Governance |
| Low | Business owner, with registration by the AI governance lead |

7.3 High-tier systems must have, before approval: an AI impact assessment, a DPIA where personal data is used, a bias assessment where the system affects people, vendor AI due diligence where bought, and a monitoring plan.

7.4 Any **material change** (new model, new data, new use, new country, changed thresholds, newly enabled vendor feature) must be approved at the same level as the original approval before it goes live.

7.5 Vendor AI features must stay **switched off** until approved.

## 8. Accountability

8.1 Every decision about an AI system has **one accountable role**, set out in the [Accountability Requirements](06-accountability-requirements.md).

8.2 Business owners of High-tier systems must report each quarter to the AI Governance Committee on performance, fairness results, incidents and complaints.

8.3 Every AI system must keep the records listed in the Accountability Requirements, for at least the life of the system plus 3 years.

8.4 People affected by a High-tier system must be told that AI is used, and must be able to ask for a person to review a decision about them.

8.5 Staff who use AI must complete AI literacy training suitable for their role (EU AI Act Article 4) before use and every year.

## 9. Governance bodies

| Body | Role |
|---|---|
| Board of Directors | Approves this policy; receives an annual AI risk report |
| Executive Committee | Holds executive accountability for High-tier systems |
| AI Governance Committee | Chaired by the Chief Risk Officer. Members: Chief People Officer, Chief Technology Officer, General Counsel, Group DPO, CISO, Head of AI Governance. Meets monthly. Recommends High-tier approvals, approves standards, monitors compliance |
| Head of AI Governance | Runs the AI inventory, approval process and monitoring; reports to the Chief Risk Officer |
| Internal Audit | Tests compliance with this policy each year |

## 10. Exceptions

10.1 Exceptions must be requested in writing with a risk assessment and compensating controls.

10.2 Only the **Chief Risk Officer** can approve an exception, for up to 6 months. Exceptions to section 6.3 (prohibited uses) are **not allowed**.

10.3 All exceptions are reported to the AI Governance Committee.

## 11. Breaches

11.1 Suspected breaches must be reported to the Head of AI Governance within 2 working days.

11.2 Breaches are handled under the Disciplinary Policy and, where personal data is involved, the Data Breach Procedure.

11.3 A business owner or executive accountable may suspend any AI system immediately if it is causing harm. The Chief Risk Officer may order a suspension.

## 12. Related documents

- [AI Acceptable Use Standard](03-acceptable-use-standard.md)
- [AI System Ownership Standard](04-system-ownership-standard.md)
- [AI Approval Process](05-approval-process.md)
- [AI Accountability Requirements](06-accountability-requirements.md)
- Data Protection Policy; Information Security Policy; Equal Opportunities Policy; Procurement Policy

<!-- nav -->
---

[← Policy Context](01-policy-context.md) · [Home](README.md) · [AI Acceptable Use Standard →](03-acceptable-use-standard.md)
<!-- /nav -->
