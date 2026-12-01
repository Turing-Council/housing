# Ideas backlog

Ideas beyond V1, and why each one waits. Nothing here is scheduled. An idea moves into scope through a Feature issue, a Tech & Product decision, a spike if needed and an ADR if it crosses an existing one; then it gets requirement IDs in [01](01-requirements.md).

| Idea | Value | Why not V1 | Prerequisite |
|---|---|---|---|
| **Sublet / room-swap board** between outgoing and incoming DTU students | Directly matches supply and demand each semester | Needs DTU sign-in, moderation, scam handling and terms ([ADR-003](../decisions/003-no-accounts-no-server-personal-data.md)) | Council Keycloak (from Turing Study), a moderation owner, a DPIA, an ADR |
| **Anonymous dorm reviews and deposit-refund reports** | Facts nobody else publishes | Moderation; small groups identify people | Accounts, a minimum group size, moderation |
| **Resident photo/video walk-throughs** | Students see the room before signing | Consent and image rights | A consent form and a council owner |
| **Live vacancy / waiting-time data** | The question every student asks | BDTU says it can't expose it | A data agreement with a provider |
| **Turing Arrive**: full arrival guide (residence permit, SIRI, CPR details, phone, transport, yellow card) | Housing is step one of arrival | Scope; needs the International Office as co-owner | M2 partnership working |
| **Map with commute bands** | Students see where Lundtofte is | Third-party tiles break the no-tracking promise; OSM tile policy | Self-hosted vector tiles or a static SVG; an ADR |
| **Interactive listing checker** | Faster than reading the checklist | "No flags" reads as "safe": liability | Expert-reviewed rules; wording tested with students; a council decision |
| **Zero-result search insight** for the International Office | Shows the questions no page answers | Search runs in the browser; queries can hold names or addresses | A beacon with term normalisation and no IPs; DPIA-lite; an ADR |
| **Danish UI / other languages** | Reach beyond English | English serves every international student | An i18n library (reason in PR), reviewed translations |
| **PWA with offline checklist** | Works in the first days without a Danish SIM | Service-worker complexity | Stable routes |
| **Deadline reminders by email or push** | Fewer missed deadlines | Needs contact details (personal data) | .ics already covers it; accounts |
| **Link from DTU Compass**: "your courses are in Ballerup → live here" | Joins study and housing decisions | Needs a stable Compass API or MCP | Compass public MCP is live; agree the contract |
| **Careers integration**: "can a student job cover this rent?" using Careers' work-rules data | Real budget planning | Careers M1 first | Careers `/work-rules` data as a shared file or MCP |
