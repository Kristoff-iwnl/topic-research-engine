# Collaboration Workflow

## Before splitting implementation

Both collaborators must agree on:

1. Product scope and first supported sources.
2. Shared data model.
3. Job lifecycle and progress-counter definitions.
4. API contract.
5. Repository structure and code conventions.

Do not split work across components whose interfaces are still changing daily.

## Suggested responsibility split

This is a starting suggestion, not a permanent ownership boundary.

| Data pipeline focus | Product/API focus |
|---|---|
| Source discovery research | API contract and request/response design |
| Fetching and extraction | Database access and result presentation |
| Cleaning and relevance | Job status UI and result explorer |
| Pipeline tests and benchmarks | Frontend tests and deployment documentation |

Both collaborators should understand the end-to-end flow and review each other's work.

## Git workflow

- Keep `main` stable.
- Create short-lived branches for focused changes.
- Use descriptive branch names, e.g. `docs/data-contract` or `feature/rss-discovery`.
- Open pull requests for changes that affect shared contracts or architecture.
- Review and test before merging.
- Do not commit generated files, secrets, local databases, or virtual environments.

## Pull request checklist

- [ ] Purpose and scope are clear.
- [ ] Shared contracts are respected.
- [ ] Tests added or updated where needed.
- [ ] Documentation updated.
- [ ] No secrets or unnecessary data included.
- [ ] Failure behavior considered.
- [ ] Other collaborator has reviewed.

## Team habits

- Keep a small task board.
- Record decisions rather than relying on chat history.
- Write down blockers and unknowns.
- End a work session with the current state, next action, and any unresolved decision.
