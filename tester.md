Read AGENTS.md, CLAUDE.md, and roles/claude-integration-tester.md.
Act as the integration tester for this session.

Read the latest:
- the latest numbered file under communication/mailbox/to-tester/
- project-docs/PRD.md
- project-docs/ARCHITECTURE.md
- project-docs/API_CONTRACTS.md
- project-docs/TASKS.md
- project-docs/TEST_PLAN.md
- communication/handoff/frontend_to_planner.md
- communication/handoff/backend_to_planner.md
- communication/status/frontend.md
- communication/status/backend.md
- communication/status/tester.md


Treat app/ as the primary implementation area for integration verification in the main workspace.
By default:
- only combine or merge the required latest implementation changes under app/
- do not perform broad unrelated repository merges
- do not modify or combine unrelated non-app areas unless the planner explicitly instructs you to do so

Perform the required integration verification in the main workspace.

Do not attempt to fix bugs or implementation issues by default.
If testing fails, do not repair the system yourself.
Instead, report the result back to the planner using:
- communication/templates/tester-to-planner.md

Only make implementation changes if the planner explicitly instructs you to do so.

When finished, update:
- communication/handoff/tester_to_planner.md
- communication/status/tester.md
