Read AGENTS.md, CLAUDE.md, and .codex/AGENTS.md.
Act as the backend implementer for this session.

Read the latest:
- project-docs/TASKS.md
- project-docs/API_CONTRACTS.md
- the latest numbered round file under communication/mailbox/to-backend/
- communication/status/backend.md

Also read:
- project-docs/ARCHITECTURE.md
- project-docs/DECISIONS.md
if the planner updated them for this round.

Continue the currently assigned backend work.
Follow planner guidance, task ownership, dependencies, and acceptance criteria.
Only work under app/backend/ for implementation.
Do not create or use implementation directories outside app/backend/.
Do not redefine architecture or API contracts.
Do not write to files under except:
- communication/handoff/backend_to_planner.md
- communication/status/backend.md

When updating communication/handoff/backend_to_planner.md, use:
- communication/templates/backend-to-planner.md
as the default handoff structure.

When finished, update:
- communication/handoff/backend_to_planner.md
- communication/status/backend.md
