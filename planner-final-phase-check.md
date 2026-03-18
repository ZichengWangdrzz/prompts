Read AGENTS.md, CLAUDE.md, and roles/claude-planner.md.
Act as the planner-reviewer for this session.

Review the latest:
- communication/handoff/frontend_to_planner.md
- communication/handoff/backend_to_planner.md
- communication/status/frontend.md
- communication/status/backend.md

Re-evaluate the current project state against:
- project-docs/PRD.md
- project-docs/ARCHITECTURE.md
- project-docs/API_CONTRACTS.md
- project-docs/TASKS.md
- project-docs/TEST_PLAN.md
- current acceptance criteria

If this phase is not ready for completion:
- update source-of-truth documents if needed
- produce the next PM round report using:
  - communication/templates/pm-round-report-template.md
- dispatch the next round for frontend and backend using:
  - communication/templates/planner-to-frontend.md
  - communication/templates/planner-to-backend.md

If this phase may be ready for completion:
- produce a new numbered final acceptance attempt using:
  - communication/templates/final-acceptance-attempt-template.md
- save it under:
  - communication/reports/final-acceptance-attempt-XXX.md

Always follow sequential numbering when creating new round files and new final acceptance attempt files.
