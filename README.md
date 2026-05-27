# Claude Modernization Kit

**Brownfield .NET + SQL Server → DynamoDB + Live Cutover Reference**

[![GitHub](https://img.shields.io/badge/GitHub-zander--zilla%2Fclaude--modernization--kit-blue?logo=github)](https://github.com/zander-zilla/claude-modernization-kit)

A reusable set of artifacts designed to let you hand a fresh Claude Code (Anthropic) session everything it needs to execute a production-grade, low-risk brownfield modernization project — the same pattern we used to modernize AdventureWorks.

---

## What This Kit Contains

| Artifact | Purpose |
|----------|---------|
| `README.md` (this file) | High-level overview and kit purpose |
| `usage.md` | **Simple practical guide** — start here for day-to-day workflow |
| `00-project-overview.md` | High-level target architecture, principles, and constraints |
| `01-phased-roadmap.md` | Detailed 6-phase execution plan with concrete steps per phase |
| `02-prompt-library/system-prompt.md` | Strong, opinionated system prompt for Claude (load at the start of every session) |
| `03-templates/project-charter.md` | Template to create a crisp, signed-off project charter before any code |
| `03-templates/phase-brief-template.md` | Reusable template for phase-by-phase context handoff (one brief per phase) |

---

## The Modernization Pattern This Kit Encodes

This kit captures a complete, battle-tested approach for:

- **Legacy baseline**: Real ASP.NET Core + EF Core application (Azure-Samples/AdventureWorks.Web) running on Windows + SQL Server 2022
- **Target state**: .NET 8 + DynamoDB (locked 2-table hybrid design with 7 GSIs, materialized paths, time-aware BOM, denormalization, TransactWriteItems)
- **Live cutover strategy**: Strangler Fig + Dual-Write + Shadow Reads + AWS DMS (Full Load + CDC) with zero-downtime traffic transition
- **Safety mechanisms**: Feature flags everywhere, CorrelationId on every operation, compensation, outbox, rollback decision matrix, strong validation

The goal is **not** a big-bang rewrite. It is a controlled, observable, reversible migration with real production cutover runbooks.

---

## Recommended Usage (Claude Code Workflow)

### 1. Initial Setup (One-time)
1. Copy this entire kit to a location outside your main project.
2. Fill `03-templates/project-charter.md` for your specific system.
3. Customize `01-phased-roadmap.md` if your phases differ.

### 2. Starting a New Modernization Project
1. Create a fresh Claude conversation / project (important: minimal prior context).
2. Load (in this order):
   - `02-prompt-library/system-prompt.md`
   - `00-project-overview.md`
   - Your filled `03-templates/project-charter.md`
   - `01-phased-roadmap.md`
3. Tell Claude: "We are now in Phase 0 / Charter finalization. Confirm you have internalized the system prompt and charter."

### 3. For Each Subsequent Phase
1. Start (or reset) a fresh Claude context.
2. Load:
   - `02-prompt-library/system-prompt.md`
   - Your filled project charter
   - The **filled** `phase-NN-brief.md` (created from `03-templates/phase-brief-template.md`)
   - Only the relevant slices of the roadmap + previous phase handoff note
3. Claude works the phase using the strict working instructions in the brief.
4. At phase end, Claude produces a **Phase Handoff Note**.
5. You review/approve, then create the next phase brief.

This "fresh context + focused brief" pattern prevents context pollution across long-running, multi-phase projects.

---

## Directory Structure

```
claude-modernization-kit/
├── README.md
├── 00-project-overview.md
├── 01-phased-roadmap.md
├── 02-prompt-library/
│   └── system-prompt.md
└── 03-templates/
    ├── project-charter.md
    └── phase-brief-template.md
```

---

## Relationship to the Source Reference Implementation

This kit was extracted from the complete working reference project:

- Repo: `avw` (AdventureWorks brownfield modernization)
- Full implementation of all 6 phases (legacy CDK, DynamoDB design + loader, dual-write, strangler fig, DMS + CDC, cutover runbooks)
- All artifacts, code, and decisions are available for study

Use the reference implementation when you want to see the *end state* of what Claude should produce when following this kit.

---

## Principles Embedded in This Kit

- Locked design decisions are sacred unless explicitly changed with a decision record
- Every write path must be idempotent + carry CorrelationId
- Feature flags control all routing and dual-write behavior
- Observability and rollback paths are first-class deliverables in every phase
- Validation is continuous and structured (Pass/Fail reports)
- Phase handoffs are explicit and minimal

---

## Next Steps

1. Read `00-project-overview.md`
2. Review and customize `01-phased-roadmap.md`
3. Fill `03-templates/project-charter.md` for your actual project
4. Copy `phase-brief-template.md` for Phase 1 and start working

---

**License**: Same as the source reference project (MIT-style, see original repo).

**Maintained by**: The team that built the original AdventureWorks modernization reference.

Use this kit to run the same process with Claude Code on your own brownfield systems.
