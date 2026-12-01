# Application source

Application code will be added after the learning and design checkpoints.

Proposed future package boundaries (not a requirement to create every package immediately):

- `intake/` — topic submission and validation.
- `jobs/` — job creation and lifecycle.
- `discovery/` — finding candidate sources and URLs.
- `frontier/` — URL normalization, deduplication, and prioritization.
- `fetching/` — HTTP retrieval and request policies.
- `extraction/` — content and metadata extraction.
- `processing/` — cleaning, validation, and relevance.
- `storage/` — persistence and repositories.
- `api/` — API routes and schemas.
- `observability/` — logging and metrics.

Keep boundaries based on responsibilities, not on a desire to create many folders.
