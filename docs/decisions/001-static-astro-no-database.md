# ADR-001: One static-first Astro app, content in git, no database

- **Status:** Accepted
- **Date:** 2026-12-01
- **Related Issue / Requirement:** OPS-01, CNT-01

## Context

Turing Housing is a guide: structured facts and pages that change a few times a semester. HKU's housing guide, the benchmark, is a static site driven by one data file. The council's other apps (Study, Careers) use a Next.js monorepo with Postgres because they hold accounts and user data; this one doesn't. The council website is Astro.

## Decision

One Astro app in the repo root. Pages are prerendered at build time. One on-demand route serves `/mcp` (and `/healthz`) through `@astrojs/node`, all shipped as one container. Content is Markdown and YAML under `src/content/`, validated by zod content collections. Pure logic is in `src/lib/`. Search is Pagefind, built at build time. No database, no worker.

## Alternatives Considered

- **Study/Careers stack (Next.js + Postgres monorepo):** consistent with the siblings, but a database, migrations and backups for data that fits in git.
- **Pure static (GitHub Pages or Cloudflare Pages) + MCP as a separate Worker:** cheapest hosting, but two deploy targets and outside the council's Dokploy path.
- **A page inside the council website repo:** less setup, but mixes ownership and blocks the MCP endpoint.

## Consequences

Content changes are PRs with review and history. Deploys rebuild the site, so a content fix ships in minutes. Anything that needs user input stored on a server (V2 sublet board, reviews) needs a new ADR.

## Revisit Trigger

A V2 feature needs to store user-submitted data, or rebuild time exceeds 5 minutes.
