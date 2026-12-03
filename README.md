# Exhibitor Booking Automation PoC

**Status:** Synthetic booking acceptance testing has completed through a Google Forms test submission and an Apps Script webhook harness. Fourteen functional behaviors have recorded expected outcomes. Post-event clear-down has eight successful execution-history runs. Both Make scenarios remain inactive; production hardening, representative-volume testing, and measured ROI are still open.

This project is an independent proof of concept for the SOW exhibitor booking and post-event clear-down workflows described in the source brief. It uses synthetic data and is not a production deployment for Karen or her client.

## Scope

- Scenario A: process a WPForms-compatible booking payload into Capsule CRM, including the booker, organisation, role contacts, event fields, and Capsule project.
- Scenario B: manually run a report/dry-run and a guarded clear-down for eligible SOW exhibitors.
- Exercise selected reliability controls: identity resolution, event-scoped idempotency, manual review, safe replay, blank optional fields, and next-year exclusion; see the test matrix for the exact evidence and open assertions.
- Validate intake with synthetic data submitted through the Google Forms test form and Apps Script webhook harness; distinguish observed results from estimated business impact.

## Current status

| Phase | Status | Notes |
|---|---|---|
| 0 - Planning and scope lock | Complete | Requirements, architecture, risk boundaries, and the original test plan are documented. |
| 1 - Environment and integration setup | Complete | Isolated Capsule trial schema and Make OAuth connection are configured and read/write API access was verified. |
| 2 - Primary booking scenario | Synthetic end-to-end verified; production hardening open | A Google Forms test submission passed through the Apps Script adapter, Make, and Capsule. The final replay completed in 5.117 seconds across 14 operations and recorded the project as Completed. Booking history: 29 runs, 16 Make SUCCESS, 13 development ERROR, 182 operations. |
| 3 - Reliability and regression | Core behaviors exercised; additional coverage open | Fourteen functional behaviors have final expected outcomes, including idempotent replay, fingerprint mismatch, ambiguity/manual review, validation rejection, optional blank fields, and empty-contact completion. See the executed test matrix. |
| 4 - Post-event clear-down | Synthetic REPORT and controlled APPLY checks completed | Eight execution-history runs completed successfully (97 operations). The scenario remains on-demand, defaults to REPORT, and is inactive. Pagination and operator feedback still need production hardening. |
| 5 - Documentation, evidence, delivery | Updated | Case study, test matrix, execution-history statistics, evidence index, and implementation notes now reflect the 3 December verification. The estimated impact model is explicitly labeled as an estimate, not measured ROI. |
| 6 - Optional extensions | Deferred | Start only after the remaining production-readiness items and any required acceptance scope are agreed. |

The execution-history totals combine both scenarios: 37 runs, 24 Make SUCCESS, 13 Make ERROR, and 279 operations. SUCCESS/ERROR describe Make execution status; the 13 errors were development findings, not 13 failed acceptance behaviors.
## Historical structure review checkpoint — 1 December 2026

*This is a dated static-configuration snapshot. It is superseded by the 3 December live Make readback and execution evidence below.*

Both inactive scenario blueprints were read back from the project Make private space. The 111-module booking blueprint and 7-module clear-down blueprint pass Make's structural schema validation. The booking create, resume, and fingerprint-mismatch routes share gates for required event identity, booker email, and at most three additional contacts. Supported additional roles now include Finance, Marketing, Sales, and PR; first-Finance field mapping checks all three contact positions; all 111 Booking modules and 7 Clear-down modules have descriptive labels. The project title now follows `SOW 2027 exhibitor – [stand name]`. These checks confirm saved configuration only; runtime behavior and filter evaluation remain unverified. No scenario was run or activated as part of this checkpoint.

## Documents

- [Commercial case study — Markdown](docs/case-study.md)
- [Presentation-ready case study — HTML](docs/case-study.html)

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
- Do not change unrelated Make scenarios or repositories.
- This public portfolio PoC uses synthetic fixtures and contains no client production records. Do not add the source brief, Loom transcript, credentials, tokens, or private account screenshots.
- The Make blueprint exports include account-specific connection references, not credentials; remap them before importing into another Make space.
- Do not contact Karen or the end client.

## Integration claims

The current environment inspection confirmed access to Make organization `My Organization`, private space `My private space` (`Mahdi's space` in API listings), GitHub login `mahdi-eqbal`, and the user's Capsule trial account. The private Make space has a Capsule CRM OAuth connection with `read write` scope; a manual read-only API request succeeded. The standard team contains unrelated integrations and scenarios; they are outside this project's write scope. See `docs/implementation-notes.md` for details.

## Historical safety-control review — 1 December 2026

*This section records the state before the 3 December synthetic acceptance runs; use the current status above and the linked test matrix for the latest results.*

Booking's eligibility filters block incomplete event identity, missing Booker email, and more than three additional contacts from the configured write routes. They do not yet provide a distinct webhook rejection response or guaranteed visible diagnostic. Clear-down remains REPORT-default; its APPLY mode requires deliberate edits to filter modules 4, 5, and 6. Both scenarios remain inactive and runtime behavior is unverified.


## Historical continuation checkpoint — 1 December 2026

*This snapshot predates the 3 December end-to-end and clear-down tests. Its statements about outstanding runtime verification are superseded by the latest runtime verification below.*

The user has now sent the initial note to Karen and resumed the project. The GitHub repository is currently public for technical review (confirmed by GitHub repository metadata); older notes describing it as private are historical. Both project scenarios remain inactive. No new scenario execution, webhook payload, or acceptance test has been performed during this continuation.

The most recent stored booking-run record is still only a two-operation successful execution and does not establish completion. The earlier IML error involving `map()` and an invalid array remains unresolved; the stored execution-detail connector returned only top-level status/error metadata, so the specific failing module could not be confirmed from that read. Do not claim the IML issue is fixed until a later authorized verification.

- The Make booking scenario description now states that this is a synthetic SOW 2027 PoC, has no live WPForms connection, and must remain inactive until acceptance testing is completed; only scenario metadata changed.


## Latest runtime and export verification — 3 December 2026

- The real test was submitted through the synthetic Google Forms form and Apps Script webhook harness. Its captured webhook bundle was replayed after an optional-phone mapping correction; the final Make run succeeded in 5.117 seconds with 14 operations.
- Capsule readback confirmed a single synthetic SOW 2027 project with the Booker and Finance contact, Processing Status set to Completed, and Last Completed Step set to additional_contacts_completed.
- Functional checks include new booking paths, duplicate replay, same-key payload mismatch, ambiguous contact handling, missing-email and contact-limit rejection, empty-contact completion, optional blank address/phone handling, clear-down REPORT, next-year exclusion, and controlled APPLY.
- Iterative history: Booking Intake 29 runs / 16 SUCCESS / 13 ERROR / 182 operations; Post-event clear-down 8 / 8 / 0 / 97; combined 37 / 24 / 13 / 279.
- Both scenarios remain inactive. The clear-down scenario is on-demand and REPORT-default. Evidence and limitations are documented in docs/test-matrix.md, docs/evidence-index.md, and docs/case-study.md.
- Both repository Blueprint files were refreshed from the live saved Make scenarios on 3 December and pass Make structural validation. The current Booking blueprint has 112 modules; Clear-down has 8. Latest Make edits: Booking `2026-12-03T10:15:34Z`; Clear-down `2026-12-03T08:18:22Z`.
- The detailed requirement-level regression backlog still contains open and partially tested items; the 14 behavior outcomes are scoped checks, not a declaration that every acceptance criterion passed.
- Older dated checkpoints above are historical snapshots and are superseded wherever they conflict with this update.