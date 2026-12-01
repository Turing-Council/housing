# Turing Housing

Where to live as a DTU international or exchange student, what it really costs, what to do when, and how not to get scammed. Run by [Turing Council](https://github.com/Turing-Council). Every fact is sourced and dated, and you can use it in the browser or from your own AI assistant over MCP.

> **Status:** M0 Foundations (Dec 2026). No application code yet. The plan, the decisions and the setup are in place so development can start. See [TODO.md](TODO.md) for the blockers that aren't code.
>
> Student-run, not an official DTU page. Rooms are allocated by the housing providers (BDTU, KKIK, PKS and others), not by us.

## What it does

1. **Start where you are.** Pick your type (exchange, full-degree MSc, PhD or guest, short stay) and your situation (admitted, have an offer, no offer, arriving soon). You get a short path with the dates that matter to you.
2. **Find and compare.** A residence finder across providers, with prices, eligibility, room types, lease lengths and commute times to Lyngby, Ballerup and Risø, and a deep link to the provider for each one.
3. **Plan.** A personal timeline with calendar export, an upfront and monthly cost calculator, and an arrival checklist in dependency order (contract → CPR → MitID → bank → health card).
4. **Stay safe.** A guide to the private market, the common scam patterns plus a red-flag checklist to go through before you pay anything, tenant rights in plain English, and a Danish→English glossary.
5. **Agent-first.** One public, read-only MCP endpoint, so a student can ask Claude or ChatGPT and get the same sourced, dated answers. No login, and no AI runs on our side.

## Stack

One [Astro](https://astro.build) app. Pages are prerendered, and one server route serves `/mcp`. Content lives in git as Markdown and YAML, checked by zod schemas. Pure logic sits in `src/lib/` and is shared by pages and MCP tools. Tailwind 4 uses the brand-kit tokens, and Pagefind provides search. There is no database and nothing about you is stored on the server. The site ships as one container on the council's Dokploy host behind Cloudflare. See the [plan](docs/plan/README.md) and the [ADRs](docs/decisions/README.md).

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md). Using a coding agent? It follows [AGENTS.md](AGENTS.md). Spotted a wrong price, date or link? Use the **Content correction** issue form, with a source. Work is tracked on the org's **Turing Housing** GitHub Project and in [milestones](https://github.com/Turing-Council/housing/milestones).

## Licence

[MIT](LICENSE) © Turing Council
