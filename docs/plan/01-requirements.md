# Requirements

Each requirement has an ID (cite it in PRs), a priority (`P0` = needed for launch, `P1` = right after launch, `P2` = later) and a milestone. "Must" means the milestone can't close without it.

## GUI: guide and routing

| ID | Requirement | Pri | M |
|---|---|---|---|
| GUI-01 | Site shell: header, nav, footer with "Student-run, not official DTU" notice, skip link, last-verified badge component | P0 | M0 |
| GUI-02 | Home page "Start where you are" router: student type × situation → a short path page | P0 | M1 |
| GUI-03 | One path per student type (exchange, msc, phd_guest, short_stay) with the steps and dates that apply | P0 | M1 |
| GUI-04 | "No offer yet?" fallback path: kollegium lists, private market, short-term first nights, what to tell the International Office | P0 | M1 |
| GUI-05 | Site-wide search (Pagefind), opened with "/" | P0 | M1 |
| GUI-06 | "Report a problem" on every page, prefilled with the page URL, landing on the content-correction form | P0 | M1 |
| GUI-07 | Cross-links to the council apps (Careers work rules, DTU Compass) and the council website | P1 | M2 |

## FND: residence finder and map

| ID | Requirement | Pri | M |
|---|---|---|---|
| FND-01 | Finder: filter by provider, route, eligibility (student type), room type, private kitchen/bath, price range, campus, lease length; filters live in the URL | P0 | M1 |
| FND-02 | Residence page: facts, room types with price ranges, eligibility, how to apply, the best available link to the provider, sources and `verified_on` | P0 | M1 |
| FND-03 | Commute time to Lyngby, Ballerup and Risø by bike and by public transport, as a table with a Rejseplanen link; looked up by hand, method and date recorded | P0 | M1 |
| FND-05 | Comparison page for the three routes (allocated, waiting list, private): cost, lease, furnishing, effort, risk | P0 | M1 |

## TML, CST, CHK: planning tools

| ID | Requirement | Pri | M |
|---|---|---|---|
| TML-01 | Timeline for a student type and semester: application opens, allocation, offer reply, deposit due, move-in, notice to move out; each date sourced | P0 | M1 |
| TML-02 | .ics export of the timeline (static file per student type and semester; no personal data) | P0 | M1 |
| CST-01 | Cost calculator: upfront (deposit, prepaid rent, first month, linen or furniture, contents insurance) and monthly (rent, utilities, internet, transport), from a residence or a typed rent | P0 | M1 |
| CST-02 | Housing benefit (boligstøtte) hint linking to borger.dk; we never work out eligibility or the amount | P1 | M1 |
| CHK-01 | Arrival checklist in dependency order (contract → CPR within 5 days at a registrable address → MitID → bank → health card; move-in inspection within the deadline), progress saved in localStorage, shown as "n of m done" | P0 | M1 |

## SAF: private market and safety

| ID | Requirement | Pri | M |
|---|---|---|---|
| SAF-01 | Private-market guide: where to look, sublet rules, indicative rent by area (sourced ranges, dated) | P0 | M1 |
| SAF-02 | Scam patterns table: pattern → what to do; where to report | P0 | M1 |
| SAF-03 | Static red-flag checklist to go through before paying anything; no interactive checker (a "no flags" result would read as "safe") | P0 | M1 |
| SAF-04 | Tenant rights in plain English: deposit and its return, move-in and move-out inspection, rent board (Huslejenævn), where to get help (Lejernes LO, student counsellors); human-reviewed | P0 | M1 |
| SAF-05 | Danish→English glossary of housing terms, linked from every page that uses them | P0 | M1 |
| SAF-06 | Rights, cost assumptions and scams checked by an outside expert (tenant union, DTU counselling or legal) before the public beta; otherwise marked "Not yet checked by an expert" | P0 | M1 |

## MCP: agent access

| ID | Requirement | Pri | M |
|---|---|---|---|
| MCP-01 | `/mcp` over Streamable HTTP, stateless, protocol version and SDK pinned (ADR-006 spike) | P0 | M0 |
| MCP-02 | `list_residences` and `get_residence` tools | P0 | M0 |
| MCP-03 | `search_guide` (guides, glossary, scam patterns), `get_timeline`, `estimate_costs` | P0 | M1 |
| MCP-04 | Every result carries `sources`, `verified_on`, `data_as_of`; input validated and length-capped; no URL fetching | P0 | M1 |
| MCP-05 | `plan_my_move` prompt | P1 | M1 |
| MCP-06 | "Use it from your AI assistant" guide (Claude, ChatGPT, Cursor) | P0 | M3 |

## CNT: content governance

| ID | Requirement | Pri | M |
|---|---|---|---|
| CNT-01 | Content collections with zod schemas; facts require `sources` and `verified_on` | P0 | M0 |
| CNT-02 | Build fails on schema errors, missing sources or broken internal links; warns on stale facts | P0 | M0 |
| CNT-03 | Seed data: BDTU, KKIK, PKS and at least 5 residences | P0 | M0 |
| CNT-04 | Weekly job opens or updates one issue listing stale facts; public `/freshness` page | P0 | M2 |
| CNT-05 | Edit flow non-developers can use (decided by the ADR-007 spike) | P0 | M1 |
| CNT-06 | `reviewed_by` / `reviewed_on` on pages and the "Content reviewed by …" badge | P0 | M2 |
| CNT-07 | BDTU asked to check its provider and residence facts before the public beta | P0 | M1 |

## OPS, PRV, NFR

| ID | Requirement | Pri | M |
|---|---|---|---|
| OPS-01 | Astro scaffold, strict TypeScript, Tailwind 4 with brand-kit tokens, `pnpm check` | P0 | M0 |
| OPS-02 | CI: lint, types, unit tests, content check, build; required on `main` | P0 | M0 |
| OPS-03 | `/healthz` | P0 | M0 |
| OPS-04 | Container image to GHCR; test environment deploys on every merge | P0 | M0 |
| OPS-05 | Production deploys from a release tag; one-step rollback | P0 | M1 |
| OPS-06 | Page-view counts without cookies, beacons or personal data | P1 | M2 |
| OPS-07 | Launch checklist and v1.0.0 | P0 | M3 |
| PRV-01 | Security headers and CSP; no cookies, no third-party scripts, fonts or tiles | P0 | M1 |
| PRV-02 | Privacy notice (logs and aggregate counts only) | P0 | M1 |
| NFR-01 | Playwright and axe on key routes in CI; 0 serious violations | P0 | M1 |
| NFR-02 | Accessibility audit on every key route | P0 | M3 |
| NFR-03 | Key pages work at 360 px and on a slow 4G connection (Lighthouse performance ≥ 90 on mobile) | P0 | M1 |

## OUT: outreach

| ID | Requirement | Pri | M |
|---|---|---|---|
| OUT-01 | One-page pitch for the International Office and BDTU, shown with the working beta (kept in Notion) | P0 | M1 |
| OUT-02 | Content review with the International Office and BDTU; sign-off recorded | P0 | M2 |
| OUT-03 | Usability test with 5 international students | P0 | M2 |
| OUT-04 | Feedback from spring 2027 exchange students | P1 | M2 |
| OUT-05 | DTU and BDTU asked to link the guide | P1 | M3 |

## Won't (V1)

A map, an interactive listing checker, search-term logging, accounts, student-submitted content, reviews, a sublet board, live vacancy data, any AI call on our side, a Danish UI. See the [ideas backlog](05-ideas-backlog.md).
