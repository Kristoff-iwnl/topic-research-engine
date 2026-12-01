# Security Notes

## Secrets

- Keep credentials and API keys in environment variables or a secret manager.
- Commit only `.env.example` with placeholder values.
- Never commit `.env`, tokens, cookies, or private keys.
- Rotate a credential immediately if it is accidentally exposed.

## Input and network safety

- Validate topic text, options, URLs, and size limits.
- Treat discovered URLs as untrusted.
- Protect against server-side request forgery (SSRF): restrict private, loopback, link-local, and internal network destinations; re-check redirects and resolved addresses.
- Restrict supported URL schemes to HTTP and HTTPS.
- Set connection/read timeouts and response-size limits.
- Avoid executing downloaded files or scripts.
- Keep dependencies updated and review new packages.

## Application safety

- Apply authentication and authorization before exposing private jobs or data in a public deployment.
- Avoid leaking stack traces or infrastructure details through API responses.
- Add request/job limits to prevent abuse and runaway costs.
- Separate user-supplied content from system instructions if AI features are added.
- Treat scraped text as untrusted data, including prompt-injection attempts.

## Review

Security requirements must be revisited before public deployment. The initial portfolio demo should use bounded access and contain no real user secrets.
