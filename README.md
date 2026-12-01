# Exhibitor Booking Automation PoC

**Status:** Phase 0 and Phase 1 are complete. Booking and clear-down scenario structures are configured in Make but remain inactive and not fully verified. Remaining implementation structure and handover materials are in progress; runtime acceptance testing is still outstanding.

This project is an independent proof of concept for the SOW exhibitor booking and post-event clear-down workflows described in the source brief. It uses synthetic data and is not a production deployment for Karen or her client.

## Scope

- Scenario A: process a WPForms-compatible booking payload into Capsule CRM, including the booker, organisation, role contacts, event fields, and Capsule project.
- Scenario B: manually run a report/dry-run and a guarded clear-down for eligible SOW exhibitors.
- Prove key reliability controls: identity safety, event-scoped idempotency, failure visibility, safe retry, protected-field preservation, and next-year exclusion.
- Document only observed results as verified. Simulated form ingress will not be described as a live WPForms Pro integration.

## Current status

| Phase | Status | Notes |
|---|---|---|
| 0 - Planning and scope lock | Complete | Requirements and test plan mapped from the PDF; Loom discrepancies recorded. Local Git baseline exists, and the GitHub repository is public for technical review. |
| 1 - Environment and integration setup | Complete | Capsule trial account is connected to the Capsule plugin. Make private space has an OAuth Capsule CRM connection with read/write scope. Synthetic SOW schema, dedicated board, and exact booking stage are present and verified. |
| 2 - Primary booking scenario | Structure configured; end-to-end incomplete | Inactive scenario `8897639` contains webhook intake, event-scoped project lookup, guarded booker/organisation paths, booking and Finance mappings, project creation, additional-contact handling, recovery, and completion branches. It also has OIA, Booked as, Capsule ID, contact-value dedupe, SHA-256 fingerprint, Finance/Marketing/Sales/PR role routing, and module labels configured; phone/address mappings are now configured but remain runtime-unverified; failure-reporting and some tag rules remain open. Synthetic execution created project `6077517`, which remains `Processing` at `project_created`; latest replay stopped after two lookup operations. End-to-end behavior remains unverified. |
| 3 - Reliability and regression | Deferred | Additional runs are paused until the agreed scenario structures and documentation are complete. Idempotency and recovery are configured but not accepted end to end. |
| 4 - Post-event clear-down | Structure configured; not tested | Inactive on-demand scenario `8903428` has eligible/excluded REPORT branches, a gated APPLY branch, an allowlisted update, a post-update Capsule readback, and a page parameter for manual batches of up to 100 people. It has not been run. Clear semantics and full page-by-page operation remain unverified. |
| 5 - Documentation, evidence, delivery | In progress | Requirements, evidence, and both saved Make blueprint snapshots are documented; setup/handover notes and final review remain. |
| 6 - Optional extensions | Deferred | Starts only after mandatory acceptance criteria. |

## Structure review checkpoint — 1 December 2026

Both inactive scenario blueprints were read back from the project Make private space. The 111-module booking blueprint and 7-module clear-down blueprint pass Make's structural schema validation. The booking create, resume, and fingerprint-mismatch routes share gates for required event identity, booker email, and at most three additional contacts. Supported additional roles now include Finance, Marketing, Sales, and PR; first-Finance field mapping checks all three contact positions; all 111 Booking modules and 7 Clear-down modules have descriptive labels. The project title now follows `SOW 2027 exhibitor – [stand name]`. These checks confirm saved configuration only; runtime behavior and filter evaluation remain unverified. No scenario was run or activated as part of this checkpoint.

## Documents

- [Scope and architecture](docs/scope-and-architecture.md)
- [Requirements matrix](docs/requirements-matrix.md)
- [Test matrix](docs/test-matrix.md)
- [Implementation notes](docs/implementation-notes.md)
- [Post-event clear-down structure](docs/clear-down-scenario.md)
- [Event reuse and clone runbook](docs/reuse-and-cloning-runbook.md)
- [Evidence index](docs/evidence-index.md)
- [Synthetic booking fixture](fixtures/booking-existing-booker.json)
- [Booking intake Make blueprint](exports/booking-intake.blueprint.json)
- [Post-event clear-down Make blueprint](exports/post-event-clear-down.blueprint.json)

## Safety boundaries

- Synthetic contacts, organisations, events, and financial values only.
- No end-client production systems, records, or screenshots.
- Do not change existing Make scenarios or unrelated repositories.
- This public portfolio PoC uses synthetic fixtures and contains no client production records. Do not add the source brief, Loom transcript, credentials, tokens, or private account screenshots.
- The Make blueprint exports include account-specific connection references, not credentials; remap them before importing into another Make space.
- Do not contact Karen or the end client.

## Integration claims

The current environment inspection confirmed access to Make organization `My Organization`, private space `My private space` (`Mahdi's space` in API listings), GitHub login `mahdi-eqbal`, and the user's Capsule trial account. The private Make space has a Capsule CRM OAuth connection with `read write` scope; a manual read-only API request succeeded. The standard team contains unrelated integrations and scenarios; they are outside this project's write scope. See `docs/implementation-notes.md` for details.

## Safety-control review — 1 December 2026

Booking's eligibility filters block incomplete event identity, missing Booker email, and more than three additional contacts from the configured write routes. They do not yet provide a distinct webhook rejection response or guaranteed visible diagnostic. Clear-down remains REPORT-default; its APPLY mode requires deliberate edits to filter modules 4, 5, and 6. Both scenarios remain inactive and runtime behavior is unverified.


## Continuation checkpoint — 1 December 2026

The user has now sent the initial note to Karen and resumed the project. The GitHub repository is currently public for technical review (confirmed by GitHub repository metadata); older notes describing it as private are historical. Both project scenarios remain inactive. No new scenario execution, webhook payload, or acceptance test has been performed during this continuation.

The most recent stored booking-run record is still only a two-operation successful execution and does not establish completion. The earlier IML error involving `map()` and an invalid array remains unresolved; the stored execution-detail connector returned only top-level status/error metadata, so the specific failing module could not be confirmed from that read. Do not claim the IML issue is fixed until a later authorized verification.

- The Make booking scenario description now states that this is a synthetic SOW 2027 PoC, has no live WPForms connection, and must remain inactive until acceptance testing is completed; only scenario metadata changed.
