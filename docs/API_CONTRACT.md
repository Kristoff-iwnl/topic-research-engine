# API Contract

## Status

Draft interface contract. Endpoint paths and payload fields are examples for discussion, not implemented behavior.

## Candidate endpoints

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/jobs` | Submit a topic and create a research job |
| GET | `/api/jobs/{job_id}` | Retrieve job status and progress |
| POST | `/api/jobs/{job_id}/cancel` | Request cancellation |
| GET | `/api/jobs/{job_id}/results` | Retrieve paginated results |
| GET | `/api/results/{result_id}` | Retrieve one result |
| GET | `/health` | Basic service health |

## Contract principles

- Use stable identifiers.
- Validate request bodies and return actionable validation errors.
- Use pagination for result lists.
- Return timestamps in a consistent documented format, preferably ISO 8601 UTC.
- Distinguish job-level errors from individual page failures.
- Do not expose stack traces, secrets, internal file paths, or sensitive infrastructure details.
- Document pagination, sorting, filtering, and error response formats before frontend implementation.

## Example conceptual job request

```json
{
  "topic": "electric vehicle battery recycling",
  "options": {
    "max_pages": 50,
    "source_types": ["rss", "public_api"],
    "date_from": null,
    "date_to": null
  }
}
```

This is illustrative only. Final fields and limits must be agreed by the team.
