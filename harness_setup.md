## Harness Setup (Draft Version)

### Organizing the Repo as Memory

Reorganize the repository documentation to prepare for future changes without modifying any application code:

- **Relocate work item docs:** Any `intent.md` and `plan.md` files should be relocated into `docs/work_items/${JIRA_TICKET_ID}/`.
- **Update product specification:** Rewrite `docs/spec.md` so it describes the entire product as it stands today, establishing it as the single source of truth for future changes.
- **Update agent instructions (`AGENTS.md`):**
  - Specify that `docs/spec.md` is the first file to read.
  - Document that each change lives in `docs/work_items/${JIRA_TICKET_ID}/` with its own `intent.md` and `plan.md`.
  - Instruct the agent to read **only** the folder for the current change.
- **Update review guidelines:** Add a rule to `docs/REVIEW.md` to flag any code that is not described in `docs/spec.md`.
- **Scope constraint:** Do not change any source code.
