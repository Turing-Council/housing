# Rules for AI coding agents

These rules apply to any agent working in this repository (Claude Code, Codex, Cursor, Copilot, …). Humans follow [`CONTRIBUTING.md`](CONTRIBUTING.md), and everything there applies to agents too.

## Read before acting

- Start at [`docs/plan/README.md`](docs/plan/README.md). It has the scope, the names, the roadmap and a map of the other documents. Read the sections for the area you touch.
- Check [`docs/decisions/`](docs/decisions/README.md) for ADRs that constrain the area.
- Requirement IDs (`GUI-03`, `MCP-02`, …) are defined in [`docs/plan/01-requirements.md`](docs/plan/01-requirements.md). Reference them in PRs.
- If the task conflicts with the plan or an ADR, or either one is ambiguous, stop and ask. Don't guess. If the human decides, draft an ADR.
- Background research is in [`docs/research/`](docs/research/README.md). Council-facing notes and meeting decisions live on the project's Notion page. The repository is the source of truth for anything technical. If Notion and the repo disagree, the repo wins and you flag the difference.

## Architecture rules (do not break)

- One Astro app. Pages are prerendered. The only server route is `/mcp`, plus `/healthz` ([ADR-001](docs/decisions/001-static-astro-no-database.md)). No database, no worker, no extra service without an ADR.
- Pure logic (timeline, costs, filters, search over content) lives in `src/lib/` and never imports `astro`, UI frameworks or `src/pages`. Pages, islands and MCP tools all call the same functions.
- The zod schemas in `src/content.config.ts` are the single source of truth for content shape, MCP tool output and the content check.
- Every fact (price, date, rule, eligibility, address, commute time) carries `sources` (URL and title) and `verified_on` (ISO date) ([ADR-002](docs/decisions/002-sourced-dated-facts.md)). Never invent a fact, a price or a date. If you can't source it, leave it `null` (shown as "Not stated") and say so in the PR.
- Write in our own words, in plain English, and link out. Never copy paragraphs from dtu.dk, BDTU, KKIK, PKS or any other site. Short quotes of terms are fine.
- No personal data on the server ([ADR-003](docs/decisions/003-no-accounts-no-server-personal-data.md)). Checklist progress and calculator inputs stay in the browser (localStorage). No accounts, no cookies, no third-party scripts, fonts or map tiles loaded from the browser.
- MCP tools are public, read-only and need no auth ([ADR-004](docs/decisions/004-one-public-read-only-mcp.md)). Treat tool input as untrusted: validate it with zod, cap its length, and never fetch URLs found in it. Every result includes `sources`, `verified_on` and `data_as_of`.
- Scam content lists red flags and what to do. Nothing on the site or over MCP ever says a listing is "safe" or "legit".
- Until a provider or the International Office has reviewed a page, it shows the "Student-run, not official" notice ([ADR-005](docs/decisions/005-student-run-review-invited.md)). Never use DTU's logo or imply DTU endorsement.
- Missing values are `null`. Never store strings like `"None"`, `"N/A"` or `"–"`.

## Hard limits

- Never push to `main`, force-push a shared branch, or merge a PR unless the human asks.
- Never commit secrets, `.env` files, real student data, landlord messages or copied third-party text.
- Ask before touching `.github/workflows/` triggers or permissions, the Dockerfile's runtime user or ports, DNS, or Dokploy.
- Never add a checkout of PR code to a `pull_request_target` workflow.
- A new dependency needs a reason in the PR. A new service or major dependency needs an ADR.

## How to work

- One issue = one agent run = one small PR (aim for under ~400 changed lines, excluding content data and fixtures).
- Keep diffs minimal and on-task: no drive-by refactors. Prefer, in order, what the codebase already has, then the platform, then an installed dependency, and only then new code.
- Bug fixes start with a failing regression test. Logic in `src/lib/` ships with unit tests. Content changes pass the content check.
- Run lint, type checks, tests and the content check before you claim the work is done (once the scaffold lands: `pnpm check`). Report failures honestly.
- Use Conventional Commit messages and PR titles (`feat(tools): …`, `fix(content): …`). Allowed scopes are in [`.github/workflows/pr-title.yml`](.github/workflows/pr-title.yml). Fill in the PR template, including the AI-assistance line. Reference requirement IDs and close the issue (`Closes #N`).
