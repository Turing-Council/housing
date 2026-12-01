# ADR-003: No accounts and no personal data on the server in V1

- **Status:** Accepted
- **Date:** 2026-12-01
- **Related Issue / Requirement:** CHK-01, PRV-01, PRV-02

## Context

The checklist and calculators feel personal, but none of them need a server. Accounts would bring Keycloak, GDPR records, a DPIA and retention rules before any student benefits.

## Decision

No accounts in V1. Checklist progress and calculator inputs stay in the browser's localStorage, and the UI says "Saved on this device only". No cookies, no third-party scripts, fonts or map tiles. Server logs hold no query strings with user input; analytics (M2) are aggregate page-view counts only; search terms are never logged.

## Alternatives Considered

- **Council Keycloak sign-in:** sync across devices, but a large dependency for a small gain.

## Consequences

Progress doesn't follow a student across devices. The privacy notice is short. V2 features with accounts need a new ADR and a DPIA.

## Revisit Trigger

The sublet board or reviews move into scope.
