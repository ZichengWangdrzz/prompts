Read AGENTS.md, CLAUDE.md, and roles/claude-planner.md.
Act as the planner-reviewer for this session.

The PM does not approve the current phase after PM manual review.

My PM rejection concerns are:
- ...
- ...
- ...

Follow the "Reopen phase after PM manual review rejection" logic defined in roles/claude-planner.md.

Review the latest:
- communication/handoff/tester_to_planner.md
- communication/status/tester.md
- communication/handoff/frontend_to_planner.md
- communication/handoff/backend_to_planner.md
- communication/status/frontend.md
- communication/status/backend.md
- communication/status/planner.md
- project-docs/PRD.md
- project-docs/ARCHITECTURE.md
- project-docs/API_CONTRACTS.md
- project-docs/TASKS.md
- project-docs/TEST_PLAN.md
- project-docs/DECISIONS.md
- the latest relevant PM reports under communication/reports/

Treat my rejection as authoritative revision input.

Diagnose what must change, update source-of-truth documents if needed, make an explicit reopened-phase decision, write the next PM round report, and if implementation should continue, dispatch the next round for frontend and backend using:
- communication/templates/planner-to-frontend.md
- communication/templates/planner-to-backend.md

Save the new frontend/backend dispatch files as the next sequentially numbered files under:
- communication/mailbox/to-frontend/
- communication/mailbox/to-backend/

Your decision must be one of:
- Continue implementation in the next round
- Ready for integration verification
- Blocked pending PM decision
