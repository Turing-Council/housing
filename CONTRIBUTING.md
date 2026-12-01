# Contributing to Turing Housing

Thanks for helping. This is a student project run by Turing Council, so the process is deliberately light: a few rules, enforced by GitHub where possible.

## Before you start

- **The plan is in [`docs/plan/`](docs/plan/README.md)**, and decisions are in [`docs/decisions/`](docs/decisions/README.md).
- **Pick work** from the **Turing Housing** project board, the [milestones](https://github.com/Turing-Council/housing/milestones) or issues labelled `good first issue`. Assign yourself so nobody else picks it up. Max 2–3 open PRs per person.
- Using an AI coding agent? It must follow [`AGENTS.md`](AGENTS.md), and you are responsible for what it produces.

## Two kinds of contribution

- **Content** (facts, guides, glossary): edit the Markdown or YAML under `src/content/`. Every fact needs a source link and a `verified_on` date, written in your own words. You don't need to run anything locally; CI checks the schema. Non-developers can use GitHub's "Edit this file" button.
- **Code** (pages, tools, MCP): the usual branch → PR flow below.

## Workflow

1. **Open an issue first** for anything non-trivial (Feature, Bug, Content correction or Spike form). Typos and small content fixes can go straight to a PR.
2. **Branch** from `main` as `type/short-slug`, e.g. `feat/cost-calculator`, `fix/bdtu-deadline`.
3. **Open a PR** early (a draft is fine) and fill in the template. One issue = one small PR.
4. **Squash merge.** The PR title becomes the commit on `main`, so it must follow [Conventional Commits](https://www.conventionalcommits.org/): `type(scope): summary`. CI checks it.
5. **Review.** Every PR is reviewed by someone other than its author (a human, or a second agent for routine changes). Tenant-rights content, the red-flag rules, workflows and infra always need a human review.

## Definition of done

- Lint, type checks, tests and the content check pass locally and in CI.
- Requirement IDs are referenced in the PR.
- New or changed facts are sourced and dated.
- 0 serious axe violations on touched routes; the page works at 360 px; empty and error states are designed.
- Under ~400 changed lines (excluding content data).

## When to write an ADR

Copy [`docs/decisions/000-template.md`](docs/decisions/000-template.md) when a choice is costly to reverse, adds a dependency or external service, or departs from the plan. Reserve the number when the spike issue opens.

## Local setup

The code scaffold doesn't exist yet (M0). Once it lands: `pnpm install`, then `pnpm dev`, then `pnpm check`.

## Security and privacy

Don't open a public issue. See [`SECURITY.md`](SECURITY.md).

## Conduct

Be decent. See [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md).
