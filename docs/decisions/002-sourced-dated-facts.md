# ADR-002: Every fact is sourced and dated; our own words; link out

- **Status:** Accepted
- **Date:** 2026-12-01
- **Related Issue / Requirement:** CNT-01, CNT-02, CNT-04

## Context

Students make expensive decisions (deposits of several months' rent, lease periods with no early exit) from this guide. Provider information changes every semester and is split across sites. Copying providers' text would raise copyright issues and go stale silently.

## Decision

Every fact carries `sources` (URL and title) and `verified_on`. The build fails without them; stale facts are flagged on the page and, from M2, in a weekly issue. Unknown values are `null` ("Not stated"). Content is written in our own words with a deep link to the provider; we never republish their text. Indicative figures are labelled as such and shown as ranges.

## Alternatives Considered

- **Link-only directory:** low maintenance, but no comparison, filters or calculator: the value students lack today.
- **Scrape providers on a schedule:** fresher, but brittle, unclear permission, and BDTU's pages need JavaScript.

## Consequences

We enter facts in our own words, take no photos and never bulk-copy a provider's listings (Danish catalogue protection, Copyright Act §71), and we ask BDTU to check its facts. Someone must re-check facts each semester; the freshness page and stale-facts issue make that visible and shareable with the International Office.

## Revisit Trigger

A provider offers a feed or API we may use, or stale facts exceed 20 % for a month.
