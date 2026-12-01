# Architecture

## Status

Initial conceptual architecture. This is a design direction, not a final technology decision or a commitment to distributed infrastructure.

## System overview

```text
User
  |
  v
Topic Intake (UI / API)
  |
  v
Research Job Manager
  |
  v
Source Discovery
  |
  v
URL Frontier (normalize, deduplicate, prioritize)
  |
  v
Fetcher Workers
  |
  v
Content Extraction
  |
  v
Cleaning + Validation
  |
  v
Relevance Assessment
  |
  v
Persistence
  |
  +------> Search / Results API ------> Dashboard
  |
  +------> Optional intelligence layer (later)
```

## Component responsibilities

### Topic intake

Accept and validate the user's topic and bounded options. It should not perform crawling itself.

### Job manager

Create a research job, track its lifecycle, apply limits, and coordinate the pipeline.

### Source discovery

Find candidate sources using approved discovery mechanisms such as documented search APIs, RSS/Atom feeds, sitemaps, public APIs, and carefully bounded link following.

Discovery providers should be replaceable. Do not scrape search engine result pages when their terms prohibit it.

### URL frontier

Maintain candidate URLs waiting to be processed. Normalize URLs, remove duplicates, track status, and prioritize work. Initially this may be a simple database-backed table; a dedicated queue can be introduced when justified.

### Fetcher

Retrieve permitted pages with timeouts, request pacing, bounded retries, and per-domain limits. Prefer ordinary HTTP fetching. Use browser rendering only for pages that genuinely require it and are permitted.

### Extraction

Extract the main content and metadata. Use layered strategies: structured metadata, general article extraction, then explicit per-source rules for important sources. Generic extraction will not work perfectly on every site.

### Cleaning and validation

Normalize text and dates, validate required fields, detect empty or malformed records, and preserve provenance.

### Relevance assessment

Estimate whether a collected page matches the user's topic. Start with transparent keyword or lexical scoring; evaluate more advanced methods against a labelled test set before adopting them.

### Persistence

Store job metadata, source records, extracted content, and processing outcomes. Consider retaining raw HTML only where permitted, necessary, and practical. Define retention limits.

### Results API and dashboard

Expose job status and results. Show original sources, timestamps, relevance information, and why records were skipped where feasible.

### Optional intelligence layer

Summaries, entity extraction, clustering, trends, and retrieval-based Q&A are later capabilities. Keep them downstream of the core collection pipeline.

## Scaling strategy

Start with a modular single application and one worker. Separate responsibilities in code and data contracts before introducing separate services.

Potential evolution:

1. One application process and a database-backed job table.
2. Concurrent fetching with strict per-domain limits.
3. Dedicated queue and multiple workers if throughput or isolation requires it.
4. Separate browser-rendering workers if JavaScript-heavy sources justify them.
5. Independent scaling of API, fetch, extraction, and intelligence workloads when measurements show a bottleneck.

Do not claim the system is scalable solely because it uses Redis, Docker, or multiple services. Demonstrate behavior with repeatable benchmarks.

## Open architecture questions

- Which topic categories are supported first?
- Which discovery providers and source types are permitted?
- Is raw HTML necessary, and what retention period is appropriate?
- What is the initial page/time budget per job?
- Which database is appropriate for the first release?
- What evidence would justify a dedicated queue?
- What is the expected deployment environment and budget?
