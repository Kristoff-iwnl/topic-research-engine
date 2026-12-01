# Topic Research Engine

A topic-driven web research platform built collaboratively as a learning and portfolio project.

A user submits a topic. The system discovers permitted sources, collects relevant pages, extracts and validates useful information, stores the results, and makes them explorable through an API and dashboard.

> Project status: planning and learning phase. This repository is a documentation-first skeleton. Application code intentionally has not been added yet.

## Project principles

1. Learn the underlying concepts before relying on automation or coding agents.
2. Build a small, working vertical slice before adding distributed infrastructure.
3. Keep discovery, crawling, extraction, relevance, storage, and presentation as separate responsibilities.
4. Prefer permitted APIs, RSS/Atom feeds, sitemaps, and openly accessible pages.
5. Be polite to source websites; never bypass logins, paywalls, CAPTCHAs, or access controls.
6. Make decisions explicit in documentation rather than silently locking in tools.
7. Measure reliability, relevance, and throughput instead of claiming scalability without evidence.

## Current goals

- [ ] Agree on the first supported topic category and output.
- [ ] Complete the scraping and web fundamentals learning milestones.
- [ ] Choose the first permitted data sources.
- [ ] Agree on shared data and job contracts.
- [ ] Build the first end-to-end prototype.
- [ ] Add reliability, testing, and a demonstrable scaling experiment.

## Repository map

See [`docs/PROJECT_GUIDELINES.md`](docs/PROJECT_GUIDELINES.md) for the working rules and [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) for the initial system outline.

## Before implementation

Read these in order:

1. `docs/PROJECT_GUIDELINES.md`
2. `docs/PRODUCT_SCOPE.md`
3. `docs/LEARNING_PLAN.md`
4. `docs/ARCHITECTURE.md`
5. `docs/DATA_MODEL.md`
6. `docs/JOB_LIFECYCLE.md`
7. `docs/SOURCES_AND_ETHICS.md`
8. `docs/ROADMAP.md`

Do not treat proposed technologies or example fields as final decisions. Update the relevant document when the team makes a decision.

## Collaboration

Both collaborators should work from the same repository and review changes through branches and pull requests. Before parallel implementation, agree on the data model, job lifecycle, and API contract.

See [`docs/COLLABORATION.md`](docs/COLLABORATION.md).
