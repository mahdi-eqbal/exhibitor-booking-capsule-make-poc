# Requirements Matrix

`Source` references the PDF specification unless marked Loom. `CONFIGURED` means a corresponding structure exists in the inactive Make scenario; it does not mean the behavior passed a runtime test. `PARTIAL` means only the explicitly described portion has execution evidence.

| ID | Requirement | Planned implementation | Verification | Status |
|---|---|---|---|---|
| R01 | Receive named WPForms-compatible fields | Make custom webhook; synthetic payload fixture | Synthetic fixture accepted and fields learned; live WPForms ingress not verified | PARTIAL |
| R02 | Match booker by exact email; use cid safely | Exact email search; cid cross-check; mismatch/ambiguity stop | Scenario configured; match/no-match/duplicate/cid cases not accepted | CONFIGURED |
| R03 | Create/update booker and preserve contact data rules | Branch on match; nonblank updates; email immutable; dedupe phone/address | Name and email paths configured; phoneNumbers and Billing-address append mappings are configured for new and matched Bookers; exact-match dedupe and before/after assertions remain unverified | PARTIAL |
| R04 | Apply organisation rules | Preserve existing org and set Booked as; otherwise find/create org and link | Scenario configured; relationship behavior not runtime-verified | CONFIGURED |
| R05 | Apply exact SOW tags/DataTag and booking fields | Config block; add DataTag first; map exact single-select values | Schema exists; booking-path writes and mapped field values not fully verified | CONFIGURED |
| R06 | Populate finance person and billing address | First Finance contact, otherwise booker; invoice address or booker's address fallback | First Finance mapping now checks all three contact positions; invoice address maps to the SOW field and a Capsule Billing address; if the submission address is blank, fallback to the Booker's existing Capsule address is still not configured; behavior remains unverified | PARTIAL |
| R07 | Create project with correct title, booker, board/stage | Supported Capsule project API/module after docs verification | One synthetic project read back with expected board/stage and booker; completion not reached | PARTIAL |
| R08 | Handle up to three additional role contacts | Finance; Marketing/Sales/PR; match/create; same-as-booker branch; tag, Capsule ID, associate | Finance, Marketing, Sales, and PR routes are configured; Sales/PR map to Marketing tag; role-contact creation and association remain unaccepted | CONFIGURED |
| R09 | Event-scoped idempotency | Capsule project fields store event + submission key and payload fingerprint; structured filter lookup before create; webhook processes data in order | Lookup and guards configured; duplicate/replay behavior not accepted | CONFIGURED |
| R10 | Errors are recoverable and diagnosable | Project fields store processing status, last completed step, and safe error; Make execution history supplies run diagnostics; email alert on failure | Ledger/resume structures exist, but invalid-input routes may stop without visible diagnostic and no failure email alert is configured; controlled failure/recovery pending | PARTIAL |
| R11 | Booking protects forbidden fields | Explicit allowlist of write fields; do not map forbidden fields | Payload mapping reviewed; record snapshot comparison pending | CONFIGURED |
| R12 | Clear-down REPORT mode | Manual trigger, report-only listing of people and proposed field changes | Inactive on-demand read-only branches are configured; no tailored field-delta report is built and dry-run not executed | PARTIAL |
| R13 | Clear-down APPLY mode | Clear allowlisted event fields only; next-year tag filter | Gated update route configured; field-clear behavior and apply test pending | CONFIGURED |
| R14 | Clear-down preserves protected data | Keep Confirmed stand number, identity, unrelated tags, other-event data | Update allowlist omits protected fields; before/after comparison pending | CONFIGURED |
| R15 | Keep next-year bookings out of clear-down | Exclude next-year event tag before APPLY | Branch filter configured; eligible/excluded outputs not tested | CONFIGURED |
| R16 | Reusable configuration | Event/year/tags/project identifiers/field map in one setup area | Event-specific IDs are still distributed across modules; a clone checklist now lists the values and search/rebinding checks, but a single setup area is not implemented | PARTIAL |
| R17 | Evidence and handover | Scenario exports, tests, evidence index, setup/limitations, demo script | Evidence index updated; sanitized exports, acceptance evidence, and handover pending | PARTIAL |

See [Event Reuse and Clone Runbook](reuse-and-cloning-runbook.md) for current account-specific reference IDs and clone/rebinding steps.

## Source-derived clear-down field allowlist

Clear: Booking form completed, Date booking form completed, Stand details all correct - ready to invoice, Booked stand number, stand width, stand length, sqm, type of stand, space sub cost, shell sub cost, amount to invoice, SOW finance person first name, last name and email, SOW billing address.

Preserve: Confirmed stand number, core contact identity/details, all unrelated tags, other-event data, and any record tagged for the next year's event.
