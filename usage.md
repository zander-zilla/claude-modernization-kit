# Usage Guide

Simple, practical instructions for using this kit with Claude Code (Anthropic).

---

## 1. First-Time Setup

1. Clone or copy this `claude-modernization-kit` folder to your machine.
2. **Fill the Project Charter**
   - Copy `03-templates/project-charter.md` → `project-charter-filled.md`
   - Complete all sections with your actual system details.
   - Get it reviewed and signed off by stakeholders (this becomes the controlling document).
3. Review and lightly customize `01-phased-roadmap.md` if your phases differ significantly.
4. (Optional) Create a Git repo for this kit so you can version your filled charter and phase briefs.

---

## 2. Starting Work on a New Project (Phase 0)

1. Open a **fresh** Claude conversation (or new Claude Project).
2. Load these files (in this order):
   - `02-prompt-library/system-prompt.md`
   - `00-project-overview.md`
   - Your filled `project-charter-filled.md`
   - `01-phased-roadmap.md`
3. Tell Claude:

   > "We are starting Phase 0. Confirm you have read the system prompt, overview, and charter. Then help me finalize the charter and create the Phase 1 brief."

This is the only time you load the full roadmap.

---

## 3. Normal Per-Phase Workflow (Recommended)

For every phase after Phase 0:

1. **Start a fresh Claude session** (this is important).
2. Load **only** what is needed for this phase:
   - `02-prompt-library/system-prompt.md`
   - Your filled project charter
   - The **filled** `phase-NN-brief.md` for the current phase
   - Small, targeted excerpts from the roadmap (if needed)
   - The handoff note from the previous phase (if one exists)
3. Work the phase following the instructions in the Phase Brief.
4. At the end of the phase, have Claude produce:
   - Updated checklists in the Phase Brief
   - A clean **Phase Handoff Note** (max 2 pages)
5. Review and approve the handoff note.
6. Copy the phase-brief-template and create the next phase brief using the handoff note as input.

### Example for Phase 3:

Load into a new Claude chat:
- system-prompt.md
- project-charter-filled.md
- phase-03-brief.md (you filled this from the template)
- phase-02-handoff-note.md

Then say: "We are now executing Phase 3 per the attached brief."

---

## 4. How to Create a Phase Brief

1. Copy `03-templates/phase-brief-template.md`
2. Rename it to `phase-01-brief.md`, `phase-02-brief.md`, etc.
3. Replace all `{{PLACEHOLDERS}}` using:
   - The corresponding section in `01-phased-roadmap.md`
   - Your Project Charter
   - Real deliverables and risks for your project
4. Keep the brief focused — one phase only.

---

## 5. Best Practices

- **Fresh contexts win.** Long-running chats with 15 phases of history perform worse than focused briefs + new sessions.
- **Small increments.** Ask Claude for plans before letting it write large amounts of code or IaC.
- **Always run the commands.** After any change, have Claude execute `cdk synth`, `dotnet build`, validation reports, etc., and show you the output.
- **Update the brief live.** Make Claude keep the checklists and Success Criteria table current in every major response.
- **Handoff notes are mandatory.** Do not move to the next phase without one.
- **Feature flags and CorrelationId** are non-negotiable on any write or routing work.

---

## 6. File Naming Convention (Recommended)

| File                              | Purpose                              |
|-----------------------------------|--------------------------------------|
| `project-charter-filled.md`       | Your signed charter                  |
| `phase-01-brief.md`               | Filled brief for Phase 1             |
| `phase-01-handoff.md`             | Output from Claude at end of Phase 1 |
| `phase-02-brief.md`               | ...                                  |
| `phase-NN-decisions.md` (optional)| Separate log when decision volume grows |

---

## 7. When Things Go Wrong

- **Claude is drifting or forgetting constraints** → Start a new chat and reload only the system prompt + current phase brief.
- **Too much context** → Trim the roadmap excerpts. The Phase Brief should be the primary source of truth for the current work.
- **Unsure what to do next** → Ask Claude to re-read the "Claude Working Instructions" section of the current Phase Brief.

---

## Quick Reference — What to Load

| Situation                    | Files to Load                                      |
|-----------------------------|----------------------------------------------------|
| Very first session (Phase 0)| system-prompt + overview + charter + full roadmap |
| Normal phase work           | system-prompt + charter + current phase brief + previous handoff |
| Mid-phase continuation      | Same as above (can reuse chat if small)           |
| Reviewing completed phase   | Phase brief + handoff note only                   |

---

Use this kit exactly as described and you will get repeatable, high-quality results from Claude across long modernization programs.
