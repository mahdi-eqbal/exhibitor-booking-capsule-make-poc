# Requirements Matrix

`Source` references the PDF specification unless marked Loom. Status begins as `PLANNED`; it becomes VERIFIED only after observed execution evidence exists.

| ID | Requirement | Planned implementation | Verification | Status |
|---|---|---|---|---|
| R01 | Receive named WPForms-compatible fields | Make custom webhook; synthetic payload fixture | Capture and inspect actual webhook bundle | PLANNED |
| R02 | Match booker by exact email; use cid safely | Exact email search; cid cross-check; mismatch/ambiguity stop | Existing match, no match, duplicate match, matching/mismatching cid | PLANNED |
| R03 | Create/update booker and preserve contact data rules | Branch on match; nonblank updates; email immutable; dedupe phone/address | Compare before/after person fields | PLANNED |
| R04 | Apply organisation rules | Preserve existing org and set Booked as; otherwise find/create org and link | Verify org ID and Booked as | PLANNED |
| R05 | Apply exact SOW tags/DataTag and booking fields | Config block; add DataTag first; map exact single-select values | Read back tags and all mapped fields | PLANNED |
| R06 | Populate finance person and billing address | First Finance contact, otherwise booker; invoice address fallback | Separate-finance and fallback cases | PLANNED |
| R07 | Create project with correct title, booker, board/stage | Supported Capsule project API/module after docs verification | Read back title, main party, board/stage | PLANNED |
| R08 | Handle up to three additional role contacts | Match/create; same-as-booker branch; tag, Capsule ID, associate | Verify each party and project link | PLANNED |
| R09 | Event-scoped idempotency | Capsule project fields store event + submission key and payload fingerprint; structured filter lookup before create; webhook processes data in order | Repeat same ID creates no second project; correction/new event behavior | PLANNED |
| R10 | Errors are recoverable and diagnosable | Project fields store processing status, last completed step, and safe error; Make execution history supplies run diagnostics | Controlled failure then resume without duplicate side effect | PLANNED |
| R11 | Booking protects forbidden fields | Explicit allowlist of write fields; do not map forbidden fields | Snapshot comparison before/after booking | PLANNED |
| R12 | Clear-down REPORT mode | Manual trigger, report only; no CRM write modules on report route | Run and compare record snapshots | PLANNED |
| R13 | Clear-down APPLY mode | Clear allowlisted event fields only; next-year tag filter | Verify cleared values and retained values | PLANNED |
| R14 | Clear-down preserves protected data | Keep Confirmed stand number, identity, unrelated tags, other-event data | Before/after comparisons | PLANNED |
| R15 | Keep next-year bookings out of clear-down | Exclude next-year event tag before APPLY | Included/excluded fixture results | PLANNED |
| R16 | Reusable configuration | Event/year/tags/project identifiers/field map in one setup area | Inspect scenario variables and clone checklist | PLANNED |
| R17 | Evidence and handover | Scenario exports, tests, evidence index, setup/limitations, demo script | Reviewer can trace claim to evidence | PLANNED |

## Source-derived clear-down field allowlist

Clear: Booking form completed, Date booking form completed, Stand details all correct – ready to invoice, Booked stand number, stand width, stand length, sqm, type of stand, space sub cost, shell sub cost, amount to invoice, SOW finance person first name, last name and email, SOW billing address.

Preserve: Confirmed stand number, core contact identity/details, all unrelated tags, other-event data, and any record tagged for the next year's event.
