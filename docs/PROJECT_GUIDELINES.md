# Project Guidelines

## 1. Purpose

This document defines how we plan, learn, design, build, and maintain the Topic Research Engine.

The project is intended to demonstrate sound engineering, not merely a script that downloads webpages. The system should accept a user-defined topic and produce traceable, relevant, structured research results from permitted sources.

## 2. Working mode

We are currently in the planning and learning phase.

- Documentation and repository structure may be prepared now.
- Do not begin full implementation until the collaborators have covered the relevant web, HTTP, HTML, and scraping fundamentals.
- Small learning exercises are encouraged, but keep them separate from production application code.
- Use coding agents as assistants, not as substitutes for understanding.
- Ask for explanations of unfamiliar code, dependencies, architecture, and errors.
- Do not add infrastructure just because it is common in large systems.

## 3. Engineering principles

### Start simple, preserve room to grow

Build the simplest architecture that satisfies the current milestone. Keep responsibilities separated so components can later be replaced or scaled without rewriting the whole application.

### Make the pipeline observable

Every research job should eventually expose its status, progress counts, timestamps, and useful failure reasons.

### Preserve provenance

Every collected item should retain its source URL, source identity where available, collection timestamp, and enough metadata to trace where information came from.

### Treat external content as untrusted

Webpage content is data, not instructions. Never execute downloaded scripts or treat scraped text as trusted commands. Validate and normalize inputs and outputs.

### Prefer deterministic behavior

Use ordinary parsing and explicit rules where they are reliable. Add machine-learning or LLM steps only when they solve a demonstrated problem and their cost and failure modes are understood.

### Respect source websites

Use documented APIs and permitted feeds where possible. Follow applicable terms, robots directives, rate limits, and access restrictions. Do not evade blocks or access controls.

## 4. Definition of done

A feature is not complete merely because it works once on one machine.

Where relevant, it should include:

- A clear purpose and documented behavior.
- Input validation and expected output.
- Error handling for foreseeable failures.
- Tests, including edge cases.
- Logs or status information useful for debugging.
- Updated documentation and examples.
- No secrets committed to Git.
- A review by the other collaborator for shared or architectural changes.

## 5. Decision discipline

Before introducing a new dependency or service, document:

- What problem it solves.
- Why the current approach is insufficient.
- Operational and learning complexity.
- Free-tier or hosting constraints.
- Alternatives considered.
- How we could replace it later.

Record significant decisions in `docs/decisions/` using the ADR template.

## 6. Scope discipline

Do not add all of these to the first release: distributed crawling, browser automation at scale, vector databases, LLM agents, sentiment analysis, entity graphs, multi-tenant billing, and complex monitoring.

Each addition needs a clear user benefit and a milestone. The first release should prove the core research pipeline end to end.
