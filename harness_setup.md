## Harness Setup (Draft Version)

### Organizing the Repo as Memory

1. Reorganize the repository documentation to prepare for future changes without modifying any application code.

Recommended prompt:
```
- **Relocate work item docs:** Any `intent.md` and `plan.md` files should be relocated into `docs/work_items/${JIRA_TICKET_ID}/`.
- **Update product specification:** Rewrite `docs/spec.md` so it describes the entire product as it stands today, establishing it as the single source of truth for future changes.
- **Update agent instructions (`AGENTS.md`):**
  - Specify that `docs/spec.md` is the first file to read.
  - Document that each change lives in `docs/work_items/${JIRA_TICKET_ID}/` with its own `intent.md` and `plan.md`.
  - Instruct the agent to read **only** the folder for the current change.
- **Update review guidelines:** Add a rule to `docs/REVIEW.md` to flag any code that is not described in `docs/spec.md`.
- **Scope constraint:** Do not change any source code.
```

2. Enforce your standards:

Write docs/STANDARDS.md yourself. Say how you want code written in this repo: what you like, what you won't accept, and what good looks like to you. A short file in your own words is fine.

Recommended prompt:
```
- **Point to docs/STANDARDS.md from AGENTS.md, and add a line to docs/REVIEW.md to check changes against it.**
- **Don't change docs/STANDARDS.md.**
```

3. (Recommended) Formatting and unit tests unification

Recommended prompt:
```
Add `npm run check`, which runs all of these and fails if any of them fail:
  - Prettier and ESLint for the frontend, using the recommended TypeScript, React Hooks and accessibility rules
  - A maximum cyclomatic complexity of 15 per function, using ESLint's complexity rule
  - gitleaks across the repo, allowing the git-ignored .env
  - npm test, with unit test coverage of at least 80%
Add `npm run check:quick`, which runs the same checks without the end-to-end tests.
Add `npm run format` to fix the formatting.
Fix what the checks find, without weakening any rule. If a rule doesn't suit this project, ask me first.
Add npm run check to AGENTS.md, run it, and show me the output.
```

How to test the correctness:
**TBD**

4. Harness self-improvement

Recommended prompt:
```
Create docs/IMPROVE.md with exactly this text, and add a line to AGENTS.md to follow it at Deploy, after the review fixes and before the merge.

# Improve the harness

Run this at Deploy, after the review fixes and before the merge.

1. Look at what went wrong on this change: the review's findings, what the person corrected, and what the checks caught.
2. For a mistake that has happened twice, add the correction to AGENTS.md or docs/REVIEW.md, or suggest a change to docs/STANDARDS.md for the person to make. If a tool can catch it, add it to the checks instead.
3. Remove anything out of date.
4. Improve this file, so that the next round makes a better change. Keep this as the last step.
```

