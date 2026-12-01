# Sources, Legal Boundaries, and Responsible Collection

## Default position

Collect only information that the project is permitted to access and process. Publicly viewable does not automatically mean unrestricted for automated collection or reuse.

This document is an engineering policy, not legal advice. Check the current law, terms, licenses, and policies relevant to each source and intended use.

## Preferred source order

1. Official public APIs with documented terms.
2. RSS or Atom feeds.
3. Public sitemaps and explicitly permitted pages.
4. Other publicly accessible pages where automated access is allowed.

## Before enabling a source

Record:

- Source name and owner.
- Relevant terms of service and acceptable-use policy.
- `robots.txt` location and relevant directives.
- API/feed documentation and license, if applicable.
- Rate limits and request pacing.
- Data types collected.
- Retention and attribution requirements.
- Date the source policy was checked.

A robots.txt file is a crawler instruction mechanism, not a substitute for terms, permission, or legal review.

## Required safeguards

- Identify the crawler honestly with a descriptive User-Agent and contact/project page where appropriate.
- Set conservative per-domain request limits.
- Use timeouts, bounded retries, and backoff.
- Respect 403 and 429 responses; do not attempt to evade them.
- Do not bypass authentication, paywalls, CAPTCHAs, or access controls.
- Do not collect sensitive personal information for the initial project.
- Avoid collecting unnecessary personal data.
- Provide source attribution and original links.
- Keep job page/time limits to prevent runaway collection.
- Provide a way to disable a source.
- Keep source-specific policy notes.

## Data handling

- Collect only fields needed for the product.
- Store provenance.
- Define retention and deletion rules.
- Do not republish full copyrighted articles as a substitute for the source.
- Prefer short factual metadata and links; respect licenses and reuse conditions.
- Treat downloaded content as untrusted input.

## Source registry template

| Field | Value |
|---|---|
| Source name | To be completed |
| Owner/domain | To be completed |
| Source type | API / RSS / sitemap / webpage |
| Terms/policy URL | To be completed |
| robots.txt checked | Yes / No / Not applicable |
| Permitted use notes | To be completed |
| Rate limit | To be completed |
| Data collected | To be completed |
| Last reviewed | To be completed |
| Enabled | Yes / No |
