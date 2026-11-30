# Exhibitor Booking Automation PoC

**Status:** Phase 0 complete; Phase 1 setup is complete. Make successfully created and verified the synthetic exhibitor DataTag, event/role tags, custom fields, dedicated `SOW exhibitors` board, and the required booking stage. The project repository is private and uses synthetic data.

This project is an independent proof of concept for the SOW exhibitor booking and post-event clear-down workflows described in the source brief. It uses synthetic data and is not a production deployment for Karen or her client.

## Scope

- Scenario A: process a WPForms-compatible booking payload into Capsule CRM, including the booker, organisation, role contacts, event fields, and Capsule project.
- Scenario B: manually run a report/dry-run and a guarded clear-down for eligible SOW exhibitors.
- Prove key reliability controls: identity safety, event-scoped idempotency, failure visibility, safe retry, protected-field preservation, and next-year exclusion.
- Document only observed results as verified. Simulated form ingress will not be described as a live WPForms Pro integration.

## Current status

| Phase | Status | Notes |
|---|---|---|
| 0 - Planning and scope lock | Complete | Requirements and test plan mapped from the PDF; Loom discrepancies recorded. Local Git baseline exists, and the private GitHub repository is created. |
| 1 - Environment and integration setup | Complete | Capsule trial account is connected to the Capsule plugin. Make private space has an OAuth Capsule CRM connection with read/write scope. Synthetic SOW schema, dedicated board, and exact booking stage are present and verified. |
| 2 - Primary booking scenario | Guarded booker, organisation, tag, booking, Finance, and project-ledger setup configured; not executed | The inactive scenario has a secured webhook, sequential processing, event-scoped duplicate lookup, exact-email person lookup, exact-name organisation lookup, and guarded create/update calls. It applies the SOW DataTag and booked tag before mapping confirmed booking fields, Finance role details with booker fallback, and billing address, while preserving protected clear-down fields. A SOW 2027 project create call with the composite submission key and initial processing ledger is configured on each valid booker path. Additional contacts, project-party association, final ledger completion, and behavioral verification remain. No booking flow has been executed. |
| 3 - Reliability and regression | Not started | Depends on executable booking scenario. |
| 4 - Post-event clear-down | Not started | Mandatory; requires isolated CRM test records and verified field references. |
| 5 - Documentation, evidence, delivery | Not started | Will distinguish verified, partial, blocked, and deferred outcomes. |
| 6 - Optional extensions | Deferred | Starts only after mandatory acceptance criteria. |

## Documents

- [Scope and architecture](docs/scope-and-architecture.md)
- [Requirements matrix](docs/requirements-matrix.md)
- [Test matrix](docs/test-matrix.md)
- [Implementation notes](docs/implementation-notes.md)
- [Evidence index](docs/evidence-index.md)
- [Synthetic booking fixture](fixtures/booking-existing-booker.json)

## Safety boundaries

- Synthetic contacts, organisations, events, and financial values only.
- No end-client production systems, records, or screenshots.
- Do not change existing Make scenarios or unrelated repositories.
- Keep the repository private during implementation; do not commit source brief files, transcripts, credentials, tokens, or private account screenshots. Review and sanitize it before making it public for portfolio use.
- Do not contact Karen or the end client.

## Integration claims

The current environment inspection confirmed access to Make organization `My Organization`, private space `My private space` (`Mahdi's space` in API listings), GitHub login `mahdi-eqbal`, and the user's Capsule trial account. The private Make space has a Capsule CRM OAuth connection with `read write` scope; a manual read-only API request succeeded. The standard team contains unrelated integrations and scenarios; they are outside this project's write scope. See `docs/implementation-notes.md` for details.

