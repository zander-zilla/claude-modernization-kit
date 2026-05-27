# Phased Roadmap

**6-Phase Brownfield Modernization Execution Plan**

This roadmap breaks the modernization into safe, verifiable phases with clear entry/exit criteria. Each phase is designed to be executed in a focused Claude Code session using the corresponding phase brief.

---

## Phase 0: Charter, Alignment & Environment Setup

**Goal**: Get explicit agreement on scope, success criteria, locked decisions, and risk tolerance before any implementation work begins.

**Key Activities**
- Fill and sign off the Project Charter (use `03-templates/project-charter.md`)
- Confirm source application (e.g. Azure-Samples/AdventureWorks.Web)
- Confirm target DynamoDB design approach (reference the locked v1 hybrid design)
- Agree on the live cutover strategy (Strangler Fig + Dual-Write + DMS)
- Set up the Claude kit usage process (fresh contexts + phase briefs)
- Establish decision log and change control process
- Baseline the legacy environment (inventory of schemas, stored procs, access patterns, deployment)

**Exit Criteria**
- Signed Project Charter
- Locked high-level architecture diagram
- Initial Access Pattern Catalog started (or reference to existing one)
- Decision log initialized
- All stakeholders aligned on "no big-bang rewrite"

**Typical Duration**: 1–2 weeks (mostly human alignment, minimal Claude coding)

---

## Phase 1: Legacy Environment as Code + Target Data Platform Foundation

**Goal**: Make the legacy system reproducible via IaC and stand up the target DynamoDB tables with the locked design.

**Key Activities**
- Reproduce the legacy application environment using AWS CDK (TypeScript)
  - Windows Server 2022 + SQL Server 2022 Standard (License-Included AMI)
  - Proper bootstrap (PowerShell) for .NET hosting, IIS, connection strings via SSM, optional mixed mode
  - Idempotent, re-runnable scripts
- Design and implement the target DynamoDB data model (2-table hybrid)
  - AdventureWorks-Core table + 5–7 GSIs
  - AdventureWorks-Party table + GSIs
  - Materialized Path / PathPrefix for hierarchies (Employee, BOM)
  - Time-aware GSI for active BOMs
  - ALL projections where appropriate
  - Proper removal policy and tagging
- Create CDK stack(s) for DynamoDB with least-privilege IAM roles for data loader and DMS
- Document the locked design decisions (key model, access patterns, denormalization strategy)

**Exit Criteria**
- Legacy environment can be stood up from scratch via `cdk deploy` with documented bootstrap
- DynamoDB tables + all required GSIs deployed and validated
- Data model reviewed and explicitly locked (docs + decision record)
- IAM roles and least-privilege policies in place for subsequent phases

**Typical Duration**: 2–4 weeks

---

## Phase 2: Data Loading, Validation & Fidelity Baseline

**Goal**: Build a reliable, repeatable, observable process to load historical data from SQL Server into the new DynamoDB design with full fidelity and validation.

**Key Activities**
- Build a production-grade data loader (C# .NET 8 recommended)
  - Use low-level AWSSDK.DynamoDBv2 (not high-level Document model for control)
  - CsvHelper or direct SQL extraction for source data
  - HierarchyBuilder for Employee paths and time-aware BOM paths
  - DenormalizationService (join Person for names, resolve manager names, etc.)
  - DynamoDbWriter supporting both BatchWriteItem and TransactWriteItems
  - Structured CLI (System.CommandLine) with `--dry-run`, `--validate`, `--load-party`, `--load-core` flags
- Implement comprehensive ValidationService
  - Row counts per entity type
  - Spot checks on GSI1–GSI7 projections
  - Denormalized field verification (CustomerName, SalesPersonName, ManagerName, etc.)
  - Time-aware BOM active flag logic
- Run full load with reports
- Baseline performance and cost characteristics

**Exit Criteria**
- 100% of in-scope historical data loaded
- Zero critical validation failures (structured report delivered)
- Loader is idempotent and re-runnable
- All denormalization and hierarchy logic proven correct against source
- Validation report stored and reviewed

**Typical Duration**: 3–6 weeks (data volume and complexity dependent)

---

## Phase 3: Dual-Write Layer & Transactional Coexistence

**Goal**: Allow the legacy application to continue writing to SQL Server while new code paths (or dual-write interceptors) also write to DynamoDB safely and consistently.

**Key Activities**
- Design and implement dual-write abstractions
  - `IDualWriteContext` with CorrelationId
  - `IFeatureFlagService` (start with in-memory, plan for real provider)
  - `SalesOrderDualWriteRepository` (or equivalent for core transactional entities) using `TransactWriteItems`
  - Compensation service (saga-style or explicit compensation records)
- Implement outbox pattern sketch (optional but recommended for reliability)
- Add feature flag gating so dual-write can be turned on/off instantly
- Build tests that exercise happy path, failure, and compensation
- Prove that legacy + new writes can coexist without data loss or corruption

**Exit Criteria**
- Dual-write path operational behind feature flag (default off)
- Compensation logic exercised and validated
- CorrelationId flows end-to-end on all write paths
- Clear runbook for enabling/disabling dual-write
- Integration tests passing with evidence

**Typical Duration**: 2–4 weeks

---

## Phase 4: Strangler Fig, Shadow Execution & Safe Routing

**Goal**: Introduce controlled routing between legacy and new paths so new read paths can be validated in production without affecting users, and traffic can be gradually shifted.

**Key Activities**
- Build Strangler Fig routing framework
  - `IStranglerRouter` + `IRoutingStrategy`
  - Strategies: FeatureFlag, Percentage (stable hash), Composite
  - `RoutingDecision` enum (LegacyOnly, NewOnly, Shadow, DualExecution)
  - `RouteContext`
- Implement Shadow Execution
  - `IShadowExecutor` with fire-and-forget and awaitable variants
  - `IShadowResultComparer` (default + custom comparers)
  - On-shadow-completed callbacks for logging/metrics
- Create sample ASP.NET Core orchestrator and controller patterns
- Add comprehensive logging and metrics around routing decisions and shadow results
- Run controlled shadow periods against real production-like traffic (or replayed traffic)

**Exit Criteria**
- Router + shadow executor in production behind feature flags
- Shadow execution results collected and compared for a meaningful period
- Error rate and latency impact measured and acceptable
- Runbook for increasing percentage traffic to new path
- Rollback to 100% legacy is one feature flag flip

**Typical Duration**: 3–5 weeks

---

## Phase 5: Data Synchronization (AWS DMS Full Load + CDC)

**Goal**: Establish reliable, ongoing synchronization from the legacy SQL Server to DynamoDB so that the new system can take over with minimal data lag at cutover time.

**Key Activities**
- Design DMS replication strategy (staging vs direct to final tables)
- Create DMS infrastructure as code (CDK)
  - Replication instance (multi-AZ recommended)
  - Endpoints with Secrets Manager for credentials
  - Task settings and table mappings (core vs party tables)
- Implement table mappings that correctly handle the denormalized target design
- Full load + CDC testing with measurable lag
- Validation processes that compare source vs target during replication
- Cutover-specific DMS tasks and monitoring

**Exit Criteria**
- DMS tasks running cleanly with CDC enabled
- Documented and measured replication lag (target: < 5–10 seconds under load)
- Validation reports showing data consistency between source and DynamoDB
- DMS runbook for cutover day (including task stop/start procedures)
- Rollback path for DMS documented

**Typical Duration**: 3–5 weeks (parallel with Phase 4 in many cases)

---

## Phase 6: Cutover Execution & Legacy Decommissioning

**Goal**: Execute the actual traffic cutover with minimal customer impact, then safely decommission the legacy system.

**Key Activities**
- Produce and rehearse the master cutover runbook
  - Pre-cutover gates checklist (06a style)
  - Day-of execution checklist with timings and owners
  - Communication plan (internal + external)
  - War room / command channel setup
- Final validation of dual-write, shadow, DMS, and new paths
- Coordinated wind-down:
  - Stop dual-write (or keep for rollback window)
  - Shift 100% traffic via strangler router
  - Stop DMS tasks at the right moment
  - Final data reconciliation
- Execute cutover (or dress rehearsal first)
- Legacy decommissioning plan (data retention, DNS/app removal, cost cleanup)
- Post-cutover hypercare period with enhanced monitoring

**Exit Criteria**
- Successful cutover (or dress rehearsal) with zero or acceptable customer impact
- Legacy system fully decommissioned or in read-only archival state
- All monitoring and alerting moved to new platform
- Retrospective and kit updates completed

**Typical Duration**: 2–6 weeks depending on organization risk tolerance and change windows

---

## Cross-Cutting Workstreams (Active in Multiple Phases)

- **Feature Flags**: Introduced in Phase 3, used heavily in 4, 5, and 6
- **Observability & CorrelationId**: Required in every phase that touches writes or routing
- **Validation & Testing**: Continuous — never "we'll validate later"
- **Documentation & Runbooks**: Every phase must leave behind usable runbooks, not just code
- **Decision Records**: Any deviation from locked designs or this roadmap must be recorded

---

## Phase Sequencing Guidance

- Phases 0–2 should be roughly sequential.
- Phases 3 and 4 can overlap significantly.
- Phase 5 (DMS) can start once Phase 2 data model is stable.
- Phase 6 requires Phases 3–5 to be solid.

Many teams run Phases 4 and 5 in parallel after Phase 3 is proven.

---

## How to Turn This Roadmap Into Action

For each phase above:
1. Copy `03-templates/phase-brief-template.md` → `phase-NN-brief.md`
2. Fill the brief using the activities and exit criteria from this document
3. Start a fresh Claude session with the system prompt + charter + this phase brief
4. Work the phase
5. Produce the handoff note
6. Move to the next phase brief

This structure keeps Claude focused and prevents context drift across a 4–9 month modernization program.
