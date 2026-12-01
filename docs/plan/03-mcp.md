# MCP: agent access

One public, read-only MCP endpoint (M0 ships `list_residences` and `get_residence`; the rest come in M1): `https://housing.turingcouncil.com/mcp` (test: `housing-test.`). Streamable HTTP, stateless, no auth, served by the same Astro app ([ADR-004](../decisions/004-one-public-read-only-mcp.md)). The SDK version and supported protocol versions are pinned in the ADR-006 spike (M0).

## Tools

All tools are annotated `readOnlyHint: true`, `openWorldHint: false`. Every result includes `sources[]`, `verified_on` (per fact), `data_as_of` (build date) and a `url` to the matching page.

| Tool | Input | Output |
|---|---|---|
| `search_guide` | `q` (≤ 200 chars), `limit` ≤ 10 | Guide sections, glossary terms and scam patterns: title, summary, url (plain text match in `src/lib`) |
| `list_residences` | `student_type?`, `campus?`, `max_rent?`, `private_kitchen?`, `private_bath?`, `furnished?`, `route?`, `limit` ≤ 25 | Residence cards |
| `get_residence` | `id` | Full residence facts |
| `get_timeline` | `student_type`, `semester`, `year?` | Dated steps + `.ics` URL |
| `estimate_costs` | `monthly_rent` or `residence_id` + `room_type`, `months?` | Upfront and monthly breakdown, assumptions listed |

## Prompt

`plan_my_move(student_type, semester, campus?, budget?)` tells the student's assistant to call the tools above and build a plan with sources, and to say clearly that rooms are allocated by providers, not by Turing Housing.

## Safety

- Input is untrusted: zod-validated, length-capped, never used to fetch anything.
- No tool judges a listing. Scam patterns come back as information; nothing says "safe".
- Tool descriptions are written for an AI caller: what the tool returns, that data is dated, and that it is a student-run guide.
- No personal data in, no personal data out. Logs keep the tool name, status and duration only.
- Rate limit per client IP range at Cloudflare (the endpoint is cheap and static-backed; abuse is the only concern).
