# Observability and Operations

## Purpose

Make it possible to answer: what is the system doing, how far has a job progressed, what failed, and where is the bottleneck?

## Logs

Prefer structured logs with fields such as:

- timestamp
- severity
- component
- job_id
- page_record_id where relevant
- event
- duration_ms
- outcome
- safe error code

Do not log credentials, tokens, private user data, or entire scraped page bodies.

## Metrics to consider

- Jobs created, completed, failed, and cancelled.
- URLs discovered, fetched, extracted, accepted, rejected, and failed.
- Fetch and extraction duration.
- Retry count.
- HTTP status distribution.
- Per-domain request rate.
- Queue depth and oldest queued item.
- Worker utilization.
- Database errors and response time.

## Initial approach

Start with useful application logs and job counters. Add metrics dashboards and monitoring infrastructure only when the system has enough activity to justify them.
