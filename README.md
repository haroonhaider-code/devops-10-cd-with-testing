# 10 — Continuous Delivery with Software Testing

[← All 17 DevOps projects](https://github.com/haroonhaider-code/devops-projects)

A delivery pipeline where automated tests gate every step: unit tests,
integration tests against a throwaway database, a deploy to staging,
smoke tests, then a human approval before production.

## Files

- `Jenkinsfile` — the full CD pipeline with test gates and rollback.

## Prerequisites

- Jenkins with Docker on the agent
- A staging target and a production target you can afford to break in a lab

## Pipeline stages

1. **Unit tests** — fast, no external services.
2. **Integration tests** — app + test database in Docker, real queries.
3. **Deploy to staging** — same artifact that will go to production.
4. **Smoke tests** — hit `/health` and one real user flow.
5. **Approval** — a human clicks deploy; automation did the checking.
6. **Production deploy + verify** — health check again, automatic
   rollback to the previous image tag if it fails.

## What I learned

- Test the artifact you ship. Rebuilding for production means staging
  tested a different binary than users received.
- Smoke tests catch the failures unit tests cannot: wrong config,
  missing migration, bad DNS.
- Rollback must be one step and rehearsed. If rollback needs a hero,
  it is not a rollback plan.

## About this project

This is a hands-on learning build by **Haroon Haider** (Network &
Infrastructure Engineer @ FAST NUCES), created by following the
[techntricks/mdevops-projects](https://github.com/techntricks/mdevops-projects)
project series, with my own starter code, notes, and configuration written
from scratch. It is one of 17 projects in the
[DevOps Projects index](https://github.com/haroonhaider-code/devops-projects).

Replace every placeholder (account IDs, image names, domains, key pairs,
hostnames) with your own lab values before running anything. No real
credentials are stored in this repository.

[Portfolio](https://haroonhaider.cv/) ·
[LinkedIn](https://www.linkedin.com/in/haroonhaider-it) ·
[GitHub](https://github.com/haroonhaider-code)
