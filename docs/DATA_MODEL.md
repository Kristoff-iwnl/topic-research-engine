# Data Model

## Status

Conceptual draft. Agree on names, types, constraints, and ownership before implementation.

## Core entities

### ResearchJob

Represents one user-submitted research request.

Candidate fields:

- `id`: stable unique identifier.
- `topic`: original topic text.
- `status`: current lifecycle state.
- `options`: bounded user-selected settings.
- `created_at`, `started_at`, `finished_at`.
- `discovered_count`, `fetched_count`, `accepted_count`, `failed_count`.
- `error_summary`: safe, human-readable summary when applicable.

### Source

Represents a website, feed, API, or publisher from which content can be obtained.

Candidate fields:

- `id`.
- `name` or domain.
- `source_type`: API, RSS, sitemap, webpage, or other supported type.
- `base_url` or feed endpoint.
- `policy_notes` and configured request limits.
- `enabled` state.

### PageRecord

Represents a discovered or fetched URL and its processing state.

Candidate fields:

- `id`, `job_id`, `source_id`.
- `original_url`, `normalized_url`.
- `discovered_at`, `fetched_at`.
- `http_status` when applicable.
- `processing_status`.
- `content_hash` for duplicate detection.
- `failure_code` and safe failure detail.

### ExtractedDocument

Represents content extracted from a page.

Candidate fields:

- `id`, `page_record_id`.
- `title`, `author` when available.
- `published_at` when available.
- `canonical_url`.
- `clean_text` or a reference to stored content.
- `language` when detected.
- `extraction_method` and `extraction_version`.
- `collected_at`.

### RelevanceAssessment

Represents why a document was or was not considered relevant.

Candidate fields:

- `id`, `document_id`, `job_id`.
- `score`.
- `method` and `method_version`.
- `decision`: accepted, rejected, or review.
- `reason` or explainable signals.

## Data rules

- Keep the original URL as well as a normalized URL.
- Preserve source attribution and collection timestamps.
- Do not silently invent missing publication dates or authors.
- Distinguish unknown values from empty strings where practical.
- Keep raw, extracted, and derived information conceptually separate.
- Track the version of extraction and relevance logic so records can be interpreted later.
- Avoid collecting personal data unless a clearly justified, lawful requirement exists; the initial project should avoid it.

## Decisions still required

- Relational schema and exact field types.
- Whether documents are stored in the database or external file/object storage.
- Retention and deletion policy.
- Duplicate scope: within a job, across jobs, or both.
- Whether one URL can have multiple extracted versions over time.
