# Product Scope

## Product statement

A user enters a research topic. The platform discovers a bounded set of permitted sources, collects and processes relevant content, and presents traceable results.

## Intended user journey

1. User submits a topic.
2. User optionally selects supported source types, date range, and result limit.
3. The platform creates a research job.
4. The platform discovers candidate URLs.
5. Candidate URLs are normalized, deduplicated, and prioritized.
6. Fetching and extraction take place within configured limits.
7. Content is cleaned, validated, and assessed for topic relevance.
8. Accepted records and job statistics are stored.
9. User views results, filters them, opens original sources, and exports data.

## First release: proposed scope

The first release should be intentionally narrow:

- One clearly defined topic category or a small set of controlled categories.
- A small number of permitted and predictable sources.
- Bounded page count and execution time per job.
- Basic title, URL, source, publication date when available, extracted text, and collection timestamp.
- Basic relevance scoring with explainable rules.
- Persistent storage.
- A simple way to inspect job status and results.

The exact category and source list are decisions still to be made.

## Not in the first release

- Unbounded crawling of the public web.
- Circumventing paywalls, logins, CAPTCHAs, or anti-bot controls.
- Guaranteed extraction from every website.
- Real-time web-wide monitoring.
- User billing or public multi-tenant service.
- Complex agentic browsing.
- Sentiment analysis, knowledge graphs, or advanced trend prediction.
- Vector search or RAG unless a later milestone justifies it.

## Success criteria

The first release is successful when a user can submit a supported topic and receive a useful, traceable set of relevant results, with clear job status and understandable failure handling.

Measure quality, not just volume:

- Relevant results among accepted results.
- Duplicate rate.
- Extraction success rate.
- Percentage of records with usable source attribution.
- Job completion rate.
- Processing time and pages processed per minute under a defined test.
