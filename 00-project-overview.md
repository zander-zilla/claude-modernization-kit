# Project Overview

**Modernizing a Real .NET + SQL Server Workload to DynamoDB with Zero-Downtime Cutover**

This document gives Claude the big picture: what we are building, why, and the non-negotiable constraints.

---

## The Business Problem

Many organizations have valuable, battle-tested .NET applications running on Microsoft SQL Server (often on Windows). These systems are:

- Business-critical
- Difficult to change
- Expensive to scale and operate at cloud scale
- At risk due to licensing, skills availability, and modernization debt

The challenge is **not** to rewrite everything in the cloud. The challenge is to move the data platform and access patterns to a modern, scalable, cost-effective database (DynamoDB) while keeping the application running and allowing incremental replacement of components.

---

## The Target Pattern

We treat the existing .NET + SQL Server application as the **legacy system** and introduce a new data platform and new code paths alongside it using the **Strangler Fig** pattern.

Core elements of the end state:

- **Data platform**: Amazon DynamoDB (single-table / hybrid design)
- **New application code**: .NET 8 services and/or updated ASP.NET Core paths that talk to DynamoDB
- **Coexistence layer**: Dual-write + shadow reads controlled by feature flags
- **Data movement**: AWS DMS (Full Load + Change Data Capture) for reliable synchronization
- **Traffic transition**: Strangler Fig router (feature flag, percentage, or composite strategies) with shadow execution for safe validation
- **Safety**: CorrelationId everywhere, compensation logic, outbox patterns, continuous validation, and explicit rollback runbooks

The result is a **live, low-risk cutover** rather than a big-bang migration.

---

## The Specific Reference Case

This kit is derived from a complete working reference implementation using:

- **Legacy application**: [Azure-Samples/AdventureWorks.Web](https://github.com/Azure-Samples/AdventureWorks.Web) (ASP.NET Core MVC + EF Core over `SalesLT` schema)
- **Legacy environment**: Windows Server 2022 + SQL Server 2022 Standard, deployed via AWS CDK (TypeScript)
- **Source data**: AdventureWorks OLTP (lightweight but realistic schema with customers, orders, products, BOMs, employees, etc.)
- **Target data model**: Locked 2-table hybrid DynamoDB design (AdventureWorks-Core + AdventureWorks-Party) with 7 GSIs, materialized hierarchies (Path / PathPrefix), time-aware GSI6 for active BOMs, heavy denormalization, and TransactWriteItems for strong consistency on order writes

The reference implementation includes:
- Full CDK stacks for legacy environment, modern DynamoDB tables, and DMS
- Production-grade C# data loader (CsvHelper + low-level DynamoDB SDK, hierarchy builders, denormalization service, validation)
- Dual-write layer with feature flags and compensation
- Strangler Fig abstractions + shadow executor
- Complete DMS + CDC configuration samples
- Detailed cutover runbooks (pre-cutover, day-of, rollback decision matrix, communication plan)

---

## Core Principles (Non-Negotiable)

1. **Locked designs are sacred**
   - Once a data model, access pattern, or key architectural decision is locked, it stays locked unless a formal change is approved and recorded.

2. **Idempotency + CorrelationId on every write path**
   - Every write operation must be safe to retry and traceable end-to-end.

3. **Feature flags control all risky behavior**
   - Dual-write, new read paths, routing decisions, and compensation are all behind feature flags.

4. **Observability and rollback are first-class deliverables**
   - You do not complete a phase until you can observe what is happening and reverse it.

5. **Validation is continuous and brutal**
   - Structured Pass/Fail reports, row counts, denormalization checks, and shadow execution comparisons are mandatory.

6. **Phase handoffs are explicit and minimal**
   - Each phase ends with a crisp handoff note so the next phase (often in a fresh Claude context) has exactly what it needs.

---

## High-Level Architecture

```
┌─────────────────────┐
│   Legacy .NET App   │
│ (Windows + SQL 2022)│
└──────────┬──────────┘
           │ Dual-Write (feature-flagged)
           ▼
┌─────────────────────┐         ┌─────────────────────┐
│   AWS DMS (CDC)     │◄────────│  New .NET Services  │
└──────────┬──────────┘         │  (DynamoDB paths)   │
           │                    └──────────┬──────────┘
           ▼                               │
┌─────────────────────┐                    │ Shadow Reads
│ DynamoDB (2-table   │◄───────────────────┘
│ hybrid design v1)   │
└─────────────────────┘
```

Traffic is gradually moved from the legacy read/write paths to the new paths using the Strangler Fig router. At cutover time, the legacy system is decommissioned in a controlled way.

---

## What Success Looks Like

- The existing .NET application continues to function throughout the project.
- New read and write paths to DynamoDB are proven in production (via shadow execution) before any customer traffic is moved.
- Data is kept in sync using DMS CDC with measurable lag and validation.
- Cutover is executed using documented runbooks with clear go/no-go gates and rollback procedures.
- The organization ends up with a repeatable pattern (this kit) for future modernizations.

---

## Scope Boundaries (What This Kit Does NOT Cover)

- Full lift-and-shift of the entire monolith to containers / serverless
- Analytics / data warehouse modernization (although the DynamoDB design is analytics-friendly)
- Complete replacement of all business logic in one phase
- Migration of on-prem SQL Server without a cloud landing zone

This kit focuses on the **data platform modernization + safe live cutover** of a transactional .NET workload.

---

## How to Use This Document

Claude should treat this document as the "north star." When in doubt about direction, re-read this overview before proposing solutions. Every phase brief and every piece of generated code must be traceable back to the principles and architecture described here.
