# Project Charter Template

**Brownfield Modernization — .NET + SQL Server to DynamoDB with Live Cutover**

Use this template at the very beginning of the engagement (Phase 0). The filled and signed version becomes the single source of truth for scope, success, constraints, and risk tolerance.

---

## 1. Project Identification

**Project Name:** {{e.g. AdventureWorks-to-DynamoDB Modernization}}

**Organization / Business Unit:** {{ }}

**Charter Version:** 1.0  
**Date:** {{YYYY-MM-DD}}  
**Prepared By:** {{ }}  
**Approved By:** {{List names and roles — this document is not valid without signatures}}

---

## 2. Executive Summary (One Paragraph)

{{Write a clear, non-technical paragraph that a VP or CTO could read and understand the "why" and the intended outcome in 30 seconds.}}

---

## 3. Business Drivers & Objectives

**Primary Drivers** (ranked):
1. {{e.g. Reduce SQL Server licensing and operational costs at scale}}
2. {{e.g. Improve write and read scalability for seasonal peaks}}
3. {{e.g. Reduce time-to-market for new product features that require flexible data models}}
4. ...

**Success Outcomes** (measurable):
- {{e.g. 40% reduction in database operating cost within 18 months post-cutover}}
- {{e.g. Ability to handle 3x peak traffic without vertical scaling}}
- {{e.g. New feature delivery time reduced from 6 weeks to 2 weeks for data-intensive capabilities}}

---

## 4. Scope

### In Scope
- Modernization of the following applications / modules: {{list}}
- Data platform migration from SQL Server to DynamoDB for the in-scope entities
- Live cutover using Strangler Fig + dual-write + shadow execution + AWS DMS
- Reproducible legacy environment via IaC (if not already present)
- Production-grade data loading + validation tooling
- Feature flag governance and operational runbooks for the cutover

### Explicitly Out of Scope
- {{e.g. Full rewrite of all business logic into microservices}}
- {{e.g. Migration of the data warehouse / analytics platform}}
- {{e.g. On-premises to cloud lift of the entire monolith without data platform change}}
- {{e.g. Mobile / external API layers not directly tied to the core transactional data}}

---

## 5. Current State (Legacy Baseline)

**Application(s):**
- Name / Repo: {{e.g. Azure-Samples/AdventureWorks.Web}}
- Technology: {{ASP.NET Core MVC + EF Core 2.1 / 3.1 / 6 / 8}}
- Database: Microsoft SQL Server {{version}} on {{Windows / Linux}}
- Hosting: {{On-prem / EC2 / Other}}

**Key Characteristics:**
- Number of tables in scope: {{ }}
- Transactional volume (orders / day, peak): {{ }}
- Current pain points (performance, cost, agility, risk): {{ }}

---

## 6. Target State

**Data Platform:** Amazon DynamoDB (single-table / hybrid design)

**Reference Design:** Locked 2-table hybrid model (Core + Party) with:
- 7 GSIs (or the number appropriate for this project)
- Materialized paths for hierarchies
- Heavy but intentional denormalization
- TransactWriteItems for strong consistency on critical writes

**Application Layer Changes:**
- Existing .NET application remains functional throughout
- New read/write paths introduced incrementally behind feature flags
- Strangler Fig router controls traffic between legacy and new paths

**Cutover Model:** Zero-downtime live cutover using dual-write, shadow execution, and DMS CDC.

---

## 7. Key Constraints & Locked Decisions

**Non-Negotiable Constraints:**
- The legacy application must remain available and correct for customers throughout the project.
- No big-bang cutover. Traffic must be movable gradually with instant rollback.
- The DynamoDB data model must be explicitly locked before Phase 2 data loading begins.

**Currently Locked Decisions** (add/remove as needed):
- [ ] Use of AWS CDK (TypeScript) for all infrastructure
- [ ] Specific DynamoDB table design (reference document: {{ }})
- [ ] Feature flag provider: {{LaunchDarkly / AWS AppConfig / In-memory for now / Other}}
- [ ] DMS must be used for ongoing synchronization (not custom CDC)
- [ ] CorrelationId must flow on every write path from day one

**Decisions Still Open** (must be closed before the relevant phase):
- {{ }}

---

## 8. Success Criteria (Overall Program)

| Criterion                        | Target                                      | Measurement Method                     | Owner |
|----------------------------------|---------------------------------------------|----------------------------------------|-------|
| Successful cutover with minimal customer impact | < 5 minutes of degraded experience for < 1% of users | Post-cutover analysis + customer tickets | {{ }} |
| Data fidelity at cutover         | 100% of critical entities validated         | Final reconciliation report            | {{ }} |
| Cost reduction (database tier)   | {{X%}} within 12 months post-cutover        | AWS Cost Explorer + legacy invoices    | {{ }} |
| Performance (key transactions)   | p99 latency within 20% of legacy baseline   | Shadow execution + production metrics  | {{ }} |
| Team confidence / runbook quality| All major runbooks tested in dress rehearsal| Sign-off from operations + engineering | {{ }} |

---

## 9. Risk Appetite & Guardrails

**Risk Tolerance:**
- We will **not** accept changes that require a full production outage window longer than {{X}} minutes.
- We will accept moderate performance risk in shadow periods if rollback is instantaneous via feature flag.
- We require explicit rollback procedures tested before any production dual-write or routing change.

**Mandatory Guardrails:**
- Every dual-write and routing change must be behind a feature flag.
- Every write path must carry CorrelationId.
- No phase is complete without a validated rollback path.
- Any deviation from locked designs requires a recorded decision + re-approval.

---

## 10. Team & Governance

**Core Team:**
| Role                        | Name / Team          | Responsibilities |
|-----------------------------|----------------------|------------------|
| Executive Sponsor           | {{ }}                | Final go/no-go authority |
| Technical Lead              | {{ }}                | Architecture + design lock |
| Delivery Lead               | {{ }}                | Phase sequencing + risk management |
| Claude Operator (primary)   | {{ }}                | Day-to-day execution with this kit |
| Platform / DevOps           | {{ }}                | CDK, DMS, observability |
| QA / Validation             | {{ }}                | Data fidelity, shadow comparison |

**Decision Rights:**
- Changes to locked designs → Requires {{sponsor + tech lead}} approval + written record
- Phase exit criteria → Can be adjusted by Delivery Lead + Technical Lead with written justification
- Cutover go/no-go → Requires Executive Sponsor + at least two other core team members

---

## 11. High-Level Timeline & Phase Budget (Indicative)

| Phase | Focus                              | Target Duration | Key Exit Artifact                     |
|-------|------------------------------------|-----------------|---------------------------------------|
| 0     | Charter + Alignment                | 1–2 weeks       | Signed Charter + Decision Log         |
| 1     | Legacy IaC + DynamoDB Foundation   | 2–4 weeks       | Deployed legacy env + locked DynamoDB design |
| 2     | Data Load + Validation             | 3–6 weeks       | 100% data loaded + clean validation report |
| 3     | Dual-Write Layer                   | 2–4 weeks       | Feature-flagged dual-write in prod    |
| 4     | Strangler Fig + Shadow Execution   | 3–5 weeks       | Router + shadow results acceptable    |
| 5     | DMS Full + CDC                     | 3–5 weeks       | CDC running with low lag + validation |
| 6     | Cutover Execution & Decommission   | 2–6 weeks       | Successful cutover + legacy retired   |

**Total Program:** {{6–12 months}} depending on scope, data volume, and organizational change windows.

---

## 12. Sign-Off

This charter is the controlling document for the modernization program.

| Role                        | Name                  | Signature / Date     | Comments |
|-----------------------------|-----------------------|----------------------|----------|
| Executive Sponsor           | {{ }}                 |                      |          |
| Technical Lead              | {{ }}                 |                      |          |
| Delivery Lead               | {{ }}                 |                      |          |
| Operations / Platform Lead  | {{ }}                 |                      |          |

---

**Once this charter is signed, all subsequent phase briefs and work must be traceable back to it.**

**Version History**
- v1.0 — Initial signed version ({{date}})
