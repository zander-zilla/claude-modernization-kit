# Phase Brief Template

**Version:** 1.0  
**Kit:** Claude Modernization Kit (Brownfield .NET + SQL Server → DynamoDB + live cutover)  
**Purpose:** Provide a focused, self-contained briefing for one roadmap phase. Enables clean context handoff to a fresh Claude session without carrying over the full project history.

---

## How to Use This Template

1. Duplicate this file for each phase: `phase-01-brief.md`, `phase-02-brief.md`, etc.
2. Replace every `{{PLACEHOLDER}}` with concrete content drawn from `01-phased-roadmap.md` and the Project Charter.
3. Keep this brief short and actionable (target 2–4 pages when filled).
4. At the start of work on a phase, start a fresh Claude context and load:
   - `02-prompt-library/system-prompt.md`
   - Your filled project charter
   - The **filled** `phase-NN-brief.md` (created from this template)
   - Only the relevant slices of the roadmap + previous phase handoff note
5. Update the checklists, status, and Success Criteria table in real time as work progresses.
6. At phase completion, produce a short **Phase Handoff Note** (max 2 pages) that becomes the primary input for the next phase brief.

**Golden Rule:** One phase = one focused briefing document. Do not carry unrelated prior-phase chatter into the next Claude session.

---

# Phase Brief: Phase {{N}}: {{Phase Title}}

**Status:** [ ] Not Started [ ] In Progress [ ] Complete  
**Target Window:** {{YYYY-MM-DD}} → {{YYYY-MM-DD}}  
**Primary Human Owner:** {{Name / Role}}  
**Claude Session Reference:** {{Link or ID}}

## Phase Goal

{{Write 2–4 crisp sentences. What does “done” look like at a strategic level for this phase? How does completing it advance the overall modernization outcomes and cutover readiness defined in the Project Charter?}}

**One-sentence success statement:**  
When this phase is complete we will have {{specific outcome}} in a state that allows {{next major activity}} without blocking the cutover timeline.

## Key Deliverables

- [ ] **{{Primary artifact 1, e.g. DynamoDB CDK stack with all 7 GSIs}}**  
  Location: `infra/cdk/modern/...`  
  Verification: `cdk deploy` succeeds, stack outputs captured, console validation

- [ ] **{{Primary artifact 2, e.g. Data loader with Party + Core paths + denormalization}}**  
  Location: `tools/avw-data-loader/...`  
  Verification: Structured validation report with 0 critical failures

- [ ] **{{Primary artifact 3, e.g. Dual-write repository + feature flag integration}}**  
  Location: `src/Avw.DualWrite/...`  
  Verification: Integration tests + sample CorrelationId traces + compensation exercised

- [ ] Validation / Test / Observability Report (structured, reproducible)
- [ ] Decisions log (kept inside this brief or in `phase-{{NN}}-decisions.md`)
- [ ] **Phase Handoff Note** (1–2 page markdown ready for the next phase)

**Artifact Convention:** Place code under the conventional project layout; place runbooks, decisions, and validation reports under `docs/phase-{{NN}}/` or `artifacts/phase-{{NN}}/`.

## Success Criteria

| Criterion                              | Target / Definition of Done                                      | Verification Method                                      | Status |
|----------------------------------------|------------------------------------------------------------------|----------------------------------------------------------|--------|
| {{Infrastructure / Data model}}        | {{e.g. All tables + GSIs deployed via CDK, removal policy correct}} | `cdk synth` + `cdk deploy` clean + AWS CLI / console check + Outputs | [ ] |
| {{Data fidelity / load}}               | 100% rows loaded for in-scope entities; all denormalized fields match source | ValidationService report (Pass/Fail) + spot-check queries + row counts | [ ] |
| {{Dual-write / routing}}               | Feature flag present and off by default; happy path + compensation paths exercised | Test results + CorrelationId traces in logs + compensation service invoked | [ ] |
| {{Observability / rollback}}           | Every write path has CorrelationId + structured logging; rollback steps documented and tested | Log samples + runbook section + executed rollback in test environment | [ ] |
| {{Documentation}}                      | Phase artifacts, decisions, and handoff note complete and reviewed | Human sign-off on this brief + handoff note | [ ] |

**Quantitative targets (if applicable):**  
- {{e.g. Shadow execution error rate < 0.1% during parallel run}}  
- {{e.g. p99 read latency for new path within 20% of legacy baseline}}

## Recommended Starting Prompt (Copy / Paste to Claude)

```
You are now executing Phase {{N}}: {{Phase Title}} of the brownfield modernization project.

Attached context (treat all as binding for this phase):
- The full system prompt from the kit
- The filled Project Charter
- This Phase Brief (current state)
- Relevant sections of the phased roadmap
- Handoff note from the previous phase (if provided)

Primary directives for this phase only:
- Follow the "Claude Working Instructions" section of this brief exactly.
- Treat the Locked Design Decisions and Success Criteria as non-negotiable unless the human explicitly authorizes a change and we log it in the decisions section.
- Work iteratively and in small increments. Show a clear plan or diff before making large changes.
- After every code, IaC, or document change, run the appropriate build / synth / test / validate command and report the clean output immediately.
- Maintain this Phase Brief’s checklists and Success Criteria table as you go. At the end of every response that advances the work, show the current state of the checklists.

Begin by:
1. Confirming you have internalized the Phase Goal and the top 3 risks.
2. Producing a detailed execution plan for the first two major deliverables, including the order of operations and files that will be created or modified.
3. Highlighting any gaps or ambiguities in the attached materials.

Do not start writing or modifying code until the plan is reviewed and approved.
```

## Dependencies

**Completed prior gates:**
- [ ] Phase {{N-1}} marked Complete with accepted handoff note
- [ ] {{Specific prerequisite, e.g. "DynamoDB single-table hybrid design v1 locked and documented"}}

**Required access / environment:**
- AWS account with permissions for {{DynamoDB, CDK, CloudFormation, Secrets Manager, DMS, etc.}}
- Source database (AdventureWorks LT or equivalent) with credentials available via SSM / Secrets Manager
- Local or CI environment capable of running `cdk`, `dotnet build`, data loader CLI, etc.

**Must-load reference materials:**
- Relevant `docs/NN-*.md` locked design documents
- Sections of `01-phased-roadmap.md` for this exact phase
- Any existing code or stacks from prior phases that this phase builds upon

## Risks & Mitigations

| Risk                                              | Likelihood | Impact | Mitigation                                                                 | Owner          | Early Signal / Trigger                     |
|---------------------------------------------------|------------|--------|----------------------------------------------------------------------------|----------------|--------------------------------------------|
| {{e.g. Hot partition on high-cardinality GSI}}    | Medium     | High   | Follow exact HashKey + RangeKey + PathPrefix strategy from locked design   | Claude + Human | Validation shows skewed access patterns    |
| Scope creep into later phases (dual-write, router) | High       | Medium | Strict "Out of Scope" list; park anything early in a Phase {{N+1}} Parking Lot | Human          | First mention of feature flags or routing  |
| {{e.g. DMS CDC lag or schema drift}}              | Medium     | High   | Table-mappings validated against current source schema + test CDC run      | Claude + Human | Row count or CDC latency deviation in test |
| {{Add 1–3 more phase-specific risks}}             | —          | —      | —                                                                          | —              | —                                          |

## Claude Working Instructions (This Phase Only)

**Non-negotiable principles:**
- Idempotency and CorrelationId on every write path and every major operation.
- Observability first: structured logs, correlation, clear success/failure signals on every artifact.
- Rollback-friendly by design: every material change must have a documented (and preferably automated) reverse path.
- Feature flags for anything that can affect production traffic or dual-write behavior.

**Execution rules:**
- Never modify a locked design artifact (DynamoDB key model, access patterns, entity chart, etc.) without an explicit change request logged in the decisions section of this brief.
- After every code or IaC change: run the build/synth/test/validation command and paste clean output.
- Use exact terminology from the roadmap and charter (“Strangler Fig”, “Dual-Write”, “Shadow Execution”, “TransactWriteItems”, “DMS Full + CDC”, “CorrelationId”, “Compensation”, etc.).
- When data modeling or access patterns are involved, re-read the relevant `docs/NN-*.md` files before proposing changes.
- Keep responses actionable. Prefer short plans (“Here are the next three steps with the exact files”) over long essays.
- Update the Success Criteria table and Deliverables checklist in your final response of every major work block.
- If a command fails or validation does not pass, stop and diagnose before moving to the next item.

**Anti-patterns to avoid in this phase:**
- Do not jump ahead and implement dual-write, strangler routing, or cutover logic unless that work is explicitly in scope for this phase.
- Do not assume “it will be fine in production.” Require evidence (tests, CDK outputs, validation reports, sample traces).
- Do not carry history from unrelated earlier phases into implementation decisions.

**Phase-end handoff requirement:**
Produce a concise Phase {{N}} Handoff Note (maximum 2 pages) containing:
- What was actually delivered vs. the original plan
- Key decisions made (with rationale and links to docs or code)
- Open risks, known gaps, or deferred items for the next phase
- Exact commands, locations, and environment state needed to resume
- Recommended focus areas and pitfalls to watch for in Phase {{N+1}}

---

**End of Phase Brief**

**Usage note for the kit maintainer:** After the first few phases are filled, consider adding a lightweight `phase-NN-decisions.md` companion when decision volume grows, while still keeping the primary checklist and status inside this brief for quick context loading.
