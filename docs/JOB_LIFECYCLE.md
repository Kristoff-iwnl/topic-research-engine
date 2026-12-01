# Research Job Lifecycle

## Purpose

Define a shared vocabulary for job status so the API, worker, dashboard, and both collaborators interpret progress consistently.

## Proposed states

```text
QUEUED
  |
  v
RUNNING
  |
  +----> COMPLETED
  |
  +----> COMPLETED_WITH_ERRORS
  |
  +----> FAILED

QUEUED ----> CANCELLED
RUNNING ---> CANCEL_REQUESTED ---> CANCELLED
```

## State meanings

- `QUEUED`: accepted and waiting to start.
- `RUNNING`: one or more pipeline stages are active.
- `COMPLETED`: job finished within its limits.
- `COMPLETED_WITH_ERRORS`: job finished, but some items failed or were skipped.
- `FAILED`: job could not complete due to a job-level failure.
- `CANCEL_REQUESTED`: cancellation has been requested and is being handled.
- `CANCELLED`: job stopped intentionally.

## Progress counters

Keep counters clearly defined:

- Discovered: candidate URLs recorded.
- Queued: URLs waiting to be fetched.
- Fetched: successful retrievals.
- Extracted: pages from which content was extracted.
- Accepted: records that passed relevance and validation.
- Rejected: records intentionally excluded.
- Failed: records that could not be processed.

Counters should not be added together if stages overlap or retry behavior makes them non-exclusive. Document exact semantics before implementation.

## Job limits

Every job should have explicit limits, such as:

- Maximum candidate URLs.
- Maximum pages fetched.
- Maximum crawl depth.
- Maximum runtime.
- Maximum requests per domain.
- Maximum content size.
- Allowed source types.

Exact defaults are not decided yet.
