# 05 · AI Approval Process

| Field | Value |
|---|---|
| Document ID | ARC-PRC-AI-004 |
| Supports | AI Governance Policy, section 7 |
| Owner | Head of AI Governance |

## 1. The gates

Every AI system passes through the same gates. What each gate requires depends on the tier.

```
G0 Intake ─► G1 Classify ─► G2 Assess ─► G3 Approve ─► G4 Go-live ─► G5 Monitor & change ─► G6 Retire
```

| Gate | What happens | Who | Output |
|---|---|---|---|
| **G0 Intake** | Requester submits the AI intake form: purpose, users, data, vendor, countries | Requester (business owner) | Intake record |
| **G1 Classify** | Confirm it is AI; set tier; check for prohibited uses; add to inventory | AI governance lead | Tier and inventory entry |
| **G2 Assess** | Complete the assessments the tier requires (table below) | Business owner, with reviewers | Assessment pack |
| **G3 Approve** | Decision at the authority for the tier; conditions recorded | See section 2 | Approval record |
| **G4 Go-live** | Confirm conditions due at go-live are met; train users; switch on | Technical owner; AI governance lead checks | Go-live checklist |
| **G5 Monitor and change** | Run monitoring; re-approve material changes; periodic review | Business owner | Monitoring reports; change approvals |
| **G6 Retire** | Switch off; delete or return data; update inventory | Business owner; technical owner | Retirement record |

## 2. Approval authority

| Tier | Approver | Who recommends | Turnaround target |
|---|---|---|---|
| Prohibited | **Cannot be approved** | – | Rejected at G1 |
| High | **Executive accountable** | AI Governance Committee | 30 working days from a complete pack |
| Medium | Head of AI Governance | AI governance lead | 10 working days |
| Low | Business owner | – (registered by AI governance lead) | 5 working days |

## 3. What each tier needs at G2

| Requirement | High | Medium | Low |
|---|---|---|---|
| AI impact assessment | ✔ Full | ✔ Short form | – |
| DPIA (if personal data) | ✔ | ✔ | – |
| Bias assessment (if it affects people) | ✔ Independent audit for recruitment | ✔ Internal check | – |
| Vendor AI due diligence (if bought) | ✔ | ✔ | Supplier check |
| Security review | ✔ | ✔ | ✔ |
| Legal review (employment, consumer, sector rules) | ✔ | If needed | – |
| Human oversight design | ✔ | ✔ | – |
| Monitoring plan with thresholds | ✔ | ✔ | – |
| Fallback process if the system is suspended | ✔ | – | – |
| User training plan | ✔ | ✔ | – |

## 4. Material changes

These changes need re-approval at the original approval level **before** they go live:

| Change | Example |
|---|---|
| New or retrained model | HireMatrix releases "HM-Match v4" |
| New data source | Adding test scores from REC-04 into REC-01 ranking |
| New use or user group | Using REC-01 for internal promotions |
| New country | Extending REC-03 to the US |
| Changed thresholds or rules | Raising a pass mark |
| Newly enabled vendor feature | Switching on video interview analysis |

Minor changes, such as bug fixes with no change to outputs, need only a record in the change log. The AI governance lead decides whether a change is material.

## 5. Worked example: re-approving REC-01

REC-01 went live in 2025 without approval. Under this policy it is treated as a new High-tier approval.

| Gate | Status |
|---|---|
| G0 Intake | Record created from the step 1 inventory ✔ |
| G1 Classify | High tier; EU AI Act high-risk (Annex III 4(a)); auto-rejection identified as **prohibited** under policy 6.3(c) and switched off ✔ |
| G2 Assess | AI impact assessment ✔ (step 2); DPIA updated ✔; independent bias audit **in progress**; vendor due diligence **in progress** |
| G3 Approve | **Interim approval** by the Chief People Officer, 18 Dec 2026, for ranking only, with 5 conditions. Full approval due after the bias audit (target March 2027) |
| G4 Go-live | Recruiter training on AU-R01 to AU-R09 by 31 Jan 2027 |
| G5 Monitor | Quarterly adverse impact monitoring; impact ratio below 0.80 triggers investigation |

## 6. Records

Every approval record must include: system ID, tier, approver, date, assessments relied on, conditions with owners and dates, and next review date. Records are kept for the life of the system plus 3 years.

<!-- nav -->
---

[← AI System Ownership Standard](04-system-ownership-standard.md) · [Home](README.md) · [AI Accountability Requirements →](06-accountability-requirements.md)
<!-- /nav -->
