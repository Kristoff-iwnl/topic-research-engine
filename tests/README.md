# Tests

Tests will be introduced with the first implemented component.

Suggested future structure:

- `unit/` — isolated functions and classes.
- `integration/` — component and database boundaries.
- `e2e/` — complete research-job flows.
- `fixtures/` — small, permitted or locally authored test inputs.

Do not add tests that depend on scraping live websites on every run. Prefer saved fixtures or controlled test servers for repeatability.
