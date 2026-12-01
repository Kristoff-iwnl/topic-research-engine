# Deployment Plan

## Current status

No hosting provider or deployment topology has been selected.

## Deployment principles

- Keep local development reproducible.
- Store configuration outside source code.
- Use separate development and production settings.
- Do not rely on free-tier availability as a permanent architectural guarantee.
- Check current provider limits, sleeping behavior, storage persistence, background-worker support, and pricing before choosing a host.
- Ensure scheduled jobs and background workers are supported by the chosen platform.
- Provide health checks and basic operational logs.
- Back up persistent data if the demo needs to retain it.

## Deployment checklist

- [ ] Environment variables documented.
- [ ] Secrets configured outside Git.
- [ ] Database persistence verified.
- [ ] Background worker behavior verified.
- [ ] Health endpoint available.
- [ ] Logs accessible.
- [ ] Resource and job limits configured.
- [ ] README deployment instructions tested.
