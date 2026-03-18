Read AGENTS.md, CLAUDE.md, and roles/claude-planner.md.
Act as the planner-reviewer for this session.

Here is my PM input for the project:
- [write product goal]
- [write target users]
- [write MVP scope]
- [write priorities]
- [write constraints such as time, budget, maintainability, deployment, region]

I want to start the first implementation round.

Please:
1. translate my PM input into a concrete engineering plan
2. propose the recommended implementation/codebase structure for this project within the fixed skeleton:
   - app/frontend/
   - app/backend/
3. create or update:
   - project-docs/PRD.md
   - project-docs/ARCHITECTURE.md
   - project-docs/API_CONTRACTS.md
   - project-docs/TASKS.md
   - project-docs/TEST_PLAN.md
   - project-docs/DECISIONS.md if needed
4. write frontend dispatch using:
   - communication/templates/planner-to-frontend.md
   and save it under:
   - communication/mailbox/to-frontend/round-001.md
5. write backend dispatch using:
   - communication/templates/planner-to-backend.md
   and save it under:
   - communication/mailbox/to-backend/round-001.md

For all later rounds, always use sequential numbering when naming new round files.

The top-level implementation skeleton is fixed:
- app/frontend/
- app/backend/

Do not redefine this top-level structure.
Only refine structure inside those roots.

Make the architecture, contracts, implementation structure, and task ownership concrete enough for frontend and backend to work independently without guessing.
