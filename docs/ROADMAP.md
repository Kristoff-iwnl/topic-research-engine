# Roadmap

Milestones are outcome-based. Dates and technology choices are intentionally not fixed yet.

## Phase 0 — Preparation

- [ ] Create shared repository.
- [ ] Read and review project documentation.
- [ ] Agree on project purpose and first topic category.
- [ ] Complete Python/web/scraping learning checkpoints.
- [ ] Agree on collaboration workflow.

Exit condition: both collaborators can explain the planned pipeline and the first release scope.

## Phase 1 — Discovery proof of concept

- [ ] Select one permitted discovery source (for example, an RSS feed or public API).
- [ ] Submit one topic.
- [ ] Discover a bounded set of candidate URLs.
- [ ] Normalize and deduplicate URLs.
- [ ] Save discovery results for inspection.

Exit condition: a topic produces a repeatable, inspectable list of candidate sources.

## Phase 2 — Fetch and extract

- [ ] Fetch permitted pages with conservative limits.
- [ ] Extract title, URL, source, date when available, and main text.
- [ ] Handle common errors.
- [ ] Save representative test fixtures.
- [ ] Validate extracted records.

Exit condition: a small end-to-end pipeline produces traceable structured records.

## Phase 3 — Jobs and persistence

- [ ] Implement agreed job lifecycle.
- [ ] Persist jobs and results.
- [ ] Add bounded retries and deduplication.
- [ ] Expose job status and results through an API.

Exit condition: jobs survive application restarts and their progress can be inspected.

## Phase 4 — Relevance and user experience

- [ ] Implement baseline relevance scoring.
- [ ] Create a small manually labelled evaluation set.
- [ ] Build a results explorer.
- [ ] Add filters and export.

Exit condition: users can find relevant results and understand their sources.

## Phase 5 — Reliability and measured scaling

- [ ] Add structured logs and useful metrics.
- [ ] Test failure scenarios.
- [ ] Benchmark controlled workloads.
- [ ] Introduce concurrency or a queue only where measurements justify it.
- [ ] Document limits and bottlenecks.

Exit condition: publish reproducible benchmark results and explain the architecture's current limits.

## Phase 6 — Optional intelligence features

Select only features that improve the product:

- [ ] Summaries with source references.
- [ ] Entity extraction.
- [ ] Topic clustering.
- [ ] Trend analysis.
- [ ] Retrieval-based Q&A over collected documents.

Exit condition: evaluate quality, traceability, latency, and cost before presenting an AI feature as reliable.
