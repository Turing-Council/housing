# Turing Housing: plan overview

Turing Housing tells a DTU international or exchange student, in plain English, where they can live, what it really costs, what to do when, and how not to get scammed. Every fact is sourced and dated, and the guide works from a browser or from the student's own AI assistant.

This file is the entry point to the plan. It fixes the scope, the names and the roadmap; the numbered documents go into detail. When documents disagree, this file and the [ADRs](../decisions/README.md) win, and you fix the other document.

## Why this exists

- Housing information for DTU's international students is split between dtu.dk and BDTU (Boligfonden DTU), a separate foundation. KKIK and PKS kollegier aren't mentioned, and the entry points are hard to find ([research](../research/hku-benchmark-and-dtu-today.md)).
- There are no prices on dtu.dk, BDTU shows "from" prices only, and nobody gives a timeline, a cost estimate, a comparison, a "no offer" fallback, or the contract → CPR → MitID → bank chain in one place.
- The private market around Copenhagen is where students lose deposits to scams.
- The University of Hong Kong solved the same problem with a static, data-driven housing guide (CEDARS Housing Guides). A student team can build that, and add agent access.

## Scope (V1)

1. **Guide and routing.** A "Start where you are" router by student type (exchange, full-degree MSc, PhD or guest, short stay) and situation, with short paths per type and a "No offer yet?" fallback. Site search. "Report a problem" on every page.
2. **Residence finder.** Residences from BDTU, PKS and KKIK: filters, residence pages with links to the provider, a table of commute times to Lyngby, Ballerup and Risø, and a comparison of the three routes (DTU-allocated, kollegium waiting list, private market).
3. **Planning tools.** A personal timeline with .ics export, a cost calculator (upfront and monthly), and an arrival checklist in dependency order, with progress kept in the browser.
4. **Private market and safety.** A private-market guide with indicative rent by area, scam patterns and a red-flag checklist, tenant rights in plain English (checked by an outside expert before the beta), and a Danish→English glossary.
5. **Agent access (MCP).** One public, read-only endpoint with the same data and tools, plus a `plan_my_move` prompt.
6. **Content governance.** Sources and `verified_on` dates on every fact, a stale-content bot, a public freshness page, review badges, and an edit flow for non-developers.

### Out of V1 (see [ideas backlog](05-ideas-backlog.md))

A map, an interactive listing checker, a sublet or room-swap board, dorm reviews, resident videos, live vacancy data, a full arrival guide beyond housing, a Danish UI, a PWA and push notifications.

## Principles

1. **Sourced, dated, our own words.** Every fact links to its source and shows when we last checked it. We link out to providers and never republish their text ([ADR-002](../decisions/002-sourced-dated-facts.md)).
2. **Static first.** It is a guide, not an app. Pages are prerendered from content in git, and a PR is a content change with review ([ADR-001](../decisions/001-static-astro-no-database.md)).
3. **Nothing about you on our server.** No accounts, no cookies, no third-party scripts. Your checklist lives in your browser ([ADR-003](../decisions/003-no-accounts-no-server-personal-data.md)).
4. **Agent-first, AI-free on our side.** Everything a page shows, an MCP tool returns. The student's assistant does the talking ([ADR-004](../decisions/004-one-public-read-only-mcp.md)).
5. **Partner, don't compete.** The guide is student-run and labelled that way, and the International Office and the providers are invited to review the content ([ADR-005](../decisions/005-student-run-review-invited.md)).

## Architecture in one picture

```
 Browser ─┐
 AI agent ┼─► Cloudflare ─► one container (Astro + @astrojs/node)
 (MCP)    ┘                 │  prerendered pages · /mcp (on demand) · /healthz
                            ▼
              src/lib (pure TS: filters, timeline, costs, text search over content)
                            ▼
              src/content (Markdown + YAML in git, zod-validated, sourced and dated)
```

- `src/content/`: providers, residences, guide pages, timelines, glossary terms, scam patterns. Shapes are in [02-content-model.md](02-content-model.md).
- `src/lib/`: framework-free TypeScript, unit-tested. Pages, islands and MCP tools all call it.
- `src/pages/`: Astro pages; small islands only where interaction is needed (finder filters, calculator, checklist).
- `src/pages/mcp.ts`: Streamable HTTP, stateless, read-only. See [03-mcp.md](03-mcp.md).
- Search: Pagefind, built at build time, with no server.
- Commute: a dated table per residence with a link to Rejseplanen. No map in V1 (third-party tiles would break the no-tracking promise).
- Hosting: an image built in GitHub Actions and pushed to GHCR; Dokploy deploys test on merge and production on a release tag. Hostnames are `housing.turingcouncil.com` and `housing-test.turingcouncil.com`.

### Not used yet, and when to add it

| Tool | Add when |
|---|---|
| Database | Students submit content (sublet board, reviews), which is V2 |
| Keycloak (council login) | The same V2 features. It is shared with Study and Careers |
| A CMS (Pages CMS, Decap) | The M1 spike (ADR-007) shows that the GitHub web editor is too hard for International Office staff |
| Cookieless analytics | The council's shared instance is live. Until then, page-view counts from Cloudflare or access logs only |
| Any AI call on our side | Never in V1 |

## Names (use these everywhere)

| Term | Meaning |
|---|---|
| **Provider** | An organisation that allocates or rents rooms: BDTU, KKIK, PKS, a private landlord type |
| **Residence** | One building or complex (a kollegium or a BDTU property) with its room types |
| **Room type** | A unit type within a residence (single room with shared kitchen, studio, and so on) with a price range |
| **Student type** | `exchange`, `msc`, `phd_guest`, `short_stay` |
| **Situation** | `exploring`, `admitted`, `applied`, `offer`, `no_offer`, `arriving` |
| **Route** | One of three ways to find housing: `allocated` (BDTU via DTU), `waiting_list` (kollegium lists such as KKIK), `private` |
| **Fact** | Any value a student acts on (price, date, rule, eligibility, commute). It always has `sources` and `verified_on` |
| **Fresh / stale** | A fact is stale when `verified_on` is older than its review interval (default 120 days) |
| **Reviewed** | A page signed off by its provider or the International Office (`reviewed_by`, `reviewed_on`) |
| **Campus** | `lyngby`, `ballerup`, `risoe` |

Requirement ID prefixes in [01-requirements.md](01-requirements.md): `GUI` guide and routing, `FND` finder and commute, `TML` timeline, `CST` costs, `CHK` checklist, `SAF` private market and safety, `MCP` agent access, `CNT` content governance, `OPS` operations, `PRV` privacy and security, `OUT` outreach, `NFR` non-functional.

## Documents

| Doc | What's in it |
|---|---|
| [01-requirements.md](01-requirements.md) | Every requirement with ID, priority and milestone |
| [02-content-model.md](02-content-model.md) | Content collections, the fact rules, freshness, review |
| [03-mcp.md](03-mcp.md) | MCP tools, the prompt, limits, safety |
| [04-ux.md](04-ux.md) | Information architecture, journeys, pages, accessibility, copy |
| [05-ideas-backlog.md](05-ideas-backlog.md) | Ideas beyond V1 and why each one waits |
| [../research/](../research/README.md) | HKU benchmark and DTU today |

## Roadmap

The dates follow the housing calendar: BDTU opens fall applications on 1 March and allocates in May.

| Milestone | Dates | Exit criteria |
|---|---|---|
| M0 Foundations | 1 Dec 2026 – 10 Jan 2027 | Astro scaffold with tokens, CI as a required check, content schemas with sources enforced, 3 providers and 5 residences seeded, site shell, `/mcp` with `list_residences` and `get_residence` callable from Claude on test, deploy on merge. Kept small: it overlaps December exams. |
| M1 Public beta | 11 Jan – 28 Feb 2027 | Router and paths, finder, residence pages, comparison, timeline with .ics, cost calculator, checklist, private market, scams and red-flag checklist, rights, glossary, search, all public MCP tools, report a problem, edit-flow spike, a11y and security checks in CI, privacy notice, outside expert check of rights/costs/scams and BDTU check of its facts, pitch to the International Office with the working beta. Live before 1 March. |
| M2 International Office pilot | 1 Mar – 15 Apr 2027 | Content review with the International Office and BDTU (review badges), stale-content bot and freshness page, page-view counts, cross-links with the council apps, usability test with 5 international students, feedback from spring exchange students. |
| M3 Launch | 16 Apr – 31 May 2027 | Accessibility audit (0 serious axe violations on key routes), "use it from your AI assistant" guide, links from DTU and BDTU requested, v1.0.0 before BDTU's May allocation. |

## Process

See [CONTRIBUTING.md](../../CONTRIBUTING.md) and [AGENTS.md](../../AGENTS.md): one issue = one agent run = one small PR, CI is the gate, and every PR is reviewed by someone other than its author. Work is tracked on the org's **Turing Housing** GitHub Project and in milestones.
