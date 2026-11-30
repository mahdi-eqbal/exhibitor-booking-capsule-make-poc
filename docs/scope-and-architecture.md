# Scope and Architecture

## Business objective

Demonstrate a credible, isolated implementation of two workflows for one event (SOW): (A) accept exhibitor bookings and set up Capsule records and a project; (B) safely clear approved event-specific fields after the show while preserving rebooking and identity data. OTS/OIA cloning is an optional extension only after mandatory acceptance criteria.

## Source hierarchy and recorded discrepancy

The 5-page PDF dated 10 November 2026 is authoritative. `KAREN.txt` is the Loom transcript and is contextual only. The PDF explicitly says the booking scenario must never touch `Stand details all correct – ready to invoice`, while the clear-down scenario must clear that field. Loom's summary says to keep stand name and number and add a tag for exhibiting in 2027; the PDF instead requires keeping `Confirmed stand number`, clearing `Booked stand number`, and skipping anyone already tagged for the next year's event. Implement the PDF rules per scenario and retain this discrepancy in the handover.

## In-scope requirements

### Scenario A — Exhibition Booking Automation

Receive a synthetic WPForms-compatible webhook payload. Match the booker by exact email; treat `cid` only as a cross-check/selector and reject mismatches or ambiguous identities. Update/create the person and organisation according to the brief. Apply exact event tags and the SOW exhibitor DataTag before writing dependent fields. Populate booking and finance fields with the brief's overwrite rules. Resolve up to three additional role contacts by exact email, tag them, write Capsule IDs, and associate them to the Capsule project. Create the project on the specified board/stage. Prevent duplicate projects and repeated tag-triggered side effects with a durable event-scoped submission ledger.

### Scenario B — Post-Event Clear-Down

Manually initiated. REPORT mode identifies each eligible SOW exhibitor and the exact fields to clear, with no writes. APPLY mode clears only the PDF-approved fields; preserves `Confirmed stand number`, core identity, unrelated tags, other event data; and skips contacts already tagged for next year's event. Read records back and compare before/after state.

### Mandatory phases and acceptance gates

| Phase | Deliverable | Acceptance gate |
|---|---|---|
| 0 — Planning and scope lock | Requirements, architecture, API dependencies, data model, test plan, uncertainties, estimates, risks, local Git baseline | Scope and six mandatory phases documented; traceability established; blockers visible |
| 1 — Environment and integration | Isolated Make + Capsule setup, auth/permissions, fields/board/stage references, synthetic records | Read/write API calls verified against isolated Capsule; Make-to-Capsule path demonstrated |
| 2 — Booking scenario | Working Make scenario and verified booking records/project | Existing and new booker paths; fields, contacts, organisation, project board/stage verified |
| 3 — Reliability/regression | Durable idempotency, error/recovery behavior, ten regression cases | Repeat does not create another project; safe failure/recovery and protected data verified |
| 4 — Clear-down | Separate manual Make scenario with REPORT and APPLY modes | Dry run writes nothing; cleanup verified; protected fields and next-year exclusions verified |
| 5 — Delivery | Exports, test/evidence package, setup/handover docs, client-facing technical summary draft | Claims trace to evidence; both scenarios and limitations reviewable |

Phase 6 optional extensions: broaden contact edge cases, advanced recovery, second-event clone, multi-event isolation, real WPForms Pro test if legitimate access exists, and demo polish. No future conference/membership workflow or Transpond rebuild.

## Proposed architecture

1. **Ingress:** Make custom webhook receives a synthetic payload matching WPForms named keys. Live WPForms Pro ingress remains unverified unless authorized test access is supplied.
2. **Validation and normalization:** validate required fields, normalize exact email only for safe equality, validate role and single-select option values, and derive an event-scoped submission key. Reject missing/invalid identifiers before CRM writes.
3. **Idempotency gate:** Use the Capsule booking project itself as the durable event ledger. Store a composite event/year/submission key, payload fingerprint, processing status, last completed step, and safe error text in project custom fields. Before creating a project, query Capsule's structured project filter on the unique submission key. Configure the webhook scenario to process requests in order so two copies of the same submission cannot race. If project creation returns an ambiguous result, retry by looking up the key before creating anything. This avoids a second Make Data Store: the Free organization has only 1 MB for data stores, already allocated to a different team's existing store, which is outside this project's scope to change.
4. **Capsule party operations:** use supported Make modules where adequate; use documented Capsule API calls where built-in modules cannot link organisations by name or set project stage. Search/read before writes. Never use a guessed endpoint.
5. **Project:** create event-specific project with booker as main contact; set board and stage using verified API operation; associate eligible additional parties; read back.
6. **Failure path:** record failed payload key, step, safe diagnostic, and entity IDs in a retry ledger. Alert only to a controlled test recipient if mail is available; no external recipient messages.
7. **Clear-down:** manual trigger plus explicit REPORT/APPLY mode. Search by event tag, apply next-year exclusion, build a complete field delta; REPORT returns the delta only. APPLY writes approved empty values and reads back all target/protected fields.

## Data model

- Event configuration: event code/year; current and next-year tags; project title prefix; board/stage IDs; event DataTag; event field reference map; idempotency namespace.
- Submission ledger (stored on the Capsule project): event-scoped submission key, payload fingerprint, received timestamp, processing status, last completed step, safe error, party/project IDs.
- Booker: existing Capsule party ID if safely matched; exact email; organisation link; event-specific booking data; finance fallback details; `Booked as` where existing organisation is retained.
- Additional contact: role, exact email, existing/new party ID, company resolution, event role tag, project association.
- Clear-down snapshot: party ID, matching event tag, next-year exclusion, pre-state, proposed cleared fields, mode, execution status, post-state.

## Field and identity rules

- Exact email search is the primary identity match. `cid` is not authorization; mismatch blocks updates. Multiple matches require safe disambiguation or manual review.
- Existing organisation link is preserved; store submitted company in `Booked as`. Existing party without organisation links to the booked company. New party links to a same-name organisation, creating it if absent.
- Nonblank contact details may update, except email never changes. Blank values never erase existing data. Phone/address list values are added only if absent.
- Booking and finance values overwrite as specified. SOW DataTag is applied before dependent fields. Single-select labels must match exact source option strings.
- Extra-contact email equal to booker results in role tag on booker; otherwise match/create person, apply role tag, write Capsule ID, associate to project. First finance contact supplies booker finance fields; all finance contacts receive role tag.
- Booking must never touch: `Confirmed stand number`, `Stand details all correct – ready to invoice`, `Exhibiting?`, `New exhibitors`, and three preferred stand number fields.
- Clear-down clears the listed booking/finance/billing fields, including `Stand details all correct – ready to invoice`; preserves `Confirmed stand number`, identity, unrelated tags, and other-event data.

## API and access dependencies

- Make private space access (available; native Capsule CRM connection configured and verified).
- Capsule trial account with API authorization and a safe isolated dataset (connected; synthetic SOW schema, board, and stage configured).
- Capsule API documentation for party, organisation, tag/DataTag, custom field, project, board/stage, and additional-party operations.
- Exact Capsule field option strings and stage/board IDs, verified by API reads.
- GitHub private repository and push authorization (created and verified; local `gh` auth is invalid, so authorized GitHub connector API is used for remote updates).
- No real WPForms Pro access required; synthetic payloads will be used.
- Current API behavior references are tracked in [API notes](api-notes.md).

## Initial effort estimate

Initial target: 8–12 active engineering hours, contingent on Capsule access and API behavior. Planning/setup 1–1.5h; booking core 3–4h; reliability/regression 1.5–2h; clear-down 1.5–2h; evidence/handover 1–1.5h. This is a planning estimate only. API and authorization blockers may change it; no completion claim follows from the estimate.

## Risk register

| Risk | Impact | Mitigation / gate |
|---|---|---|
| No isolated Capsule account/token | Cannot verify actual CRM writes or satisfy core acceptance | Stop live CRM writes until user connects an authorized isolated account; do not use client production |
| Capsule project stage API behavior uncertain | Booking project may not appear on target board/stage | Inspect official docs and prove read/write in sandbox before scenario acceptance |
| Entry ID unavailable from WPForms Make add-on | Duplicate handling ambiguous | Test only if authorized WPForms access; synthetic fixture carries explicit ID; document production alternative |
| Partial API failure after project creation | Retry could create duplicate project or retrigger Transpond | Capsule project stores the unique submission key and step state; filter lookup before create; process webhook data in order; reconcile/read-before-create |
| Capsule phone/address list semantics | Duplicate personal data | Read existing values; append only genuinely new values |
| Wrong `cid` / duplicate email | Unsafe contact update | Block mismatch/ambiguous match; require explicit resolution |
| Live tag-triggered Transpond automation | Unintended client-side effects | Isolated Capsule account and test-prefixed tags only |
| Clear-down field map or year tag wrong | Irreversible loss of event data | REPORT first, explicit APPLY, before/after readback, synthetic-only dataset |
| Repository creation unavailable in connector | No private remote checkpoint | Keep local Git baseline; create remote only through authorized GitHub UI/API after auth is usable |

## Known uncertainties

- Whether a real WPForms entry ID is available in the Make add-on payload.
- Supported Capsule API endpoint and payload for assigning project board/stage and additional parties.
- Exact field identifiers and type semantics in the isolated Capsule account.
- Whether a suitable free/trial Capsule environment can be authorized without billing.
- Capsule project-field filter lookup and sequential webhook setting must be verified in the built scenario before claiming duplicate-race protection.
