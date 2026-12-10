## Harness setup for (Draft Version)

### Organizing the Repo as Memory 

Reorganize the repo according to the following instructions:
Reorganize the docs, ready for future changes.
Move docs/intent.md and docs/plan.md into docs/work_items/${JIRA_TICKET_ID}/.
Rewrite docs/spec.md so it describes the whole product as it stands today, and making it the authority for any future change.
Update AGENTS.md: spec.md is the first thing to read, each change has a folder docs/work_items/${JIRA_TICKET_ID}/ with its intent.md and plan.md,
and only the current change's folder gets read. 
Add a line to docs/REVIEW.md to flag code that spec.md doesn't describe. Don't change any code.
