# Testing Strategy

## Testing goals

Prove that the pipeline returns useful, traceable data and behaves predictably when sources fail or change.

## Test layers

### Unit tests

Test small units independently:

- URL normalization.
- Duplicate detection.
- HTML extraction from saved fixtures.
- Text cleanup.
- Date parsing.
- Relevance scoring.
- Input validation.
- Job state transitions.

### Integration tests

Test component boundaries:

- Discovery output enters the URL frontier correctly.
- Fetch results are recorded.
- Extraction output matches the agreed data contract.
- Relevance decisions are persisted.
- API responses match the documented contract.

### End-to-end tests

Use a small permitted test source or local fixture server to verify a complete job from topic submission to visible result.

### Failure tests

Test:

- Timeout.
- DNS or connection failure.
- 404, 403, 429, and 5xx responses.
- Empty or malformed HTML.
- Changed page structure.
- Duplicate URLs and duplicate content.
- Missing metadata.
- Worker interruption.
- Job cancellation.

## Fixtures

Keep representative, legally reusable or locally authored HTML fixtures under `tests/fixtures/`. Avoid committing large copyrighted page copies. Record the fixture origin and permitted use.

## Benchmarks

When the pipeline is stable, record:

- Test environment and hardware.
- Number of URLs and domains.
- Worker/concurrency settings.
- Pages attempted and completed.
- Pages per minute.
- Error and retry counts.
- CPU and memory usage where relevant.
- Relevance quality against a small manually labelled set.

Compare one worker with multiple workers under the same controlled conditions. Do not benchmark against websites in a way that burdens them.
