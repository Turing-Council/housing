# Content model

All content lives in `src/content/` as YAML (structured data) or Markdown (guide pages). The schemas live in `src/content.config.ts` and are the single source of truth for pages, MCP output and the content check ([ADR-001](../decisions/001-static-astro-no-database.md), [ADR-002](../decisions/002-sourced-dated-facts.md)).

## The fact rule

Any value a student acts on is a **fact**: a price, a date, a rule, an eligibility, an address or a commute time. Every fact, or the entry that groups it, carries:

```yaml
sources:
  - url: https://bdtu.dk/for-students/exchange-students/
    title: BDTU – Exchange students
verified_on: 2026-12-01      # the day a person last checked the source
review_every_days: 120       # optional; default 120, deadlines 60
```

- Unknown → `null`, rendered as "Not stated". Never a placeholder string.
- Prices are ranges in DKK per month (`{ min, max }`), with what they include (`includes: [heating, water, internet]`).
- Our own words. Link to the provider for the full text.

## Collections

| Collection | Format | Key fields |
|---|---|---|
| `providers` | YAML | `id`, `name`, `aka[]` (to resolve inconsistent names), `kind` (foundation, kollegium office, private), `route` (allocated / waiting_list / private), `url`, `how_to_apply`, `eligibility[]` (student types), `sources`, `verified_on` |
| `residences` | YAML | `id`, `name`, `aka[]`, `provider`, `address`, `geo` (lat/lon), `campus_commute` (`{ lyngby: { bike_min, transit_min }, … }`), `room_types[]` (`kind`, `size_m2`, `private_kitchen`, `private_bath`, `furnished`, `rent: {min,max}`, `includes[]`), `lease` (`min_months`, `fixed_periods`), `eligibility[]`, `provider_url`, `sources`, `verified_on` |
| `timelines` | YAML | `student_type`, `semester` (`fall`/`spring`), `year`, `steps[]` (`id`, `label`, `date` or `relative`, `depends_on[]`, `sources`) |
| `guides` | Markdown | frontmatter: `title`, `summary`, `student_types[]`, `situations[]`, `order`, `sources`, `verified_on`, `reviewed_by?`, `reviewed_on?` |
| `glossary` | YAML | `term_da`, `term_en`, `plain_explanation`, `see_also[]`, `sources` |
| `scam_patterns` | YAML | `id`, `pattern`, `why_risky`, `what_to_do`, `checker_rule?` (the input fields and the condition), `sources` |
| `areas` | YAML | `id`, `name`, `rent_indicative` (range, room/1-bed), `commute`, `sources`, `verified_on` |

## Content check (CI)

`pnpm check:content` fails the build when:
- a schema doesn't validate;
- a fact has no `sources` or no `verified_on`;
- an internal link or a cross-reference (`provider`, `see_also`, `depends_on`) points nowhere;
- the same `name`/`aka` maps to two entries.

It **warns** (doesn't fail) when a fact is stale. From M2 a weekly workflow turns the warnings into one issue ("Stale facts – week NN") and the `/freshness` page lists everything by review date.

## Review

Pages reviewed by a provider or the International Office get `reviewed_by` (an organisation, not a person's name) and `reviewed_on`, and show a "Content reviewed by …" badge. Any later change to that page's facts clears the badge until it is reviewed again (the content check compares the page's fact hash).

## Editing without code

Content edits are PRs. Until the M2 spike picks a CMS, non-developers use GitHub's "Edit this file" button from the "Edit this page" link in the footer of every page; CI tells them what's missing.
