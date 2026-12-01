# Test Matrix

All tests use synthetic records in an isolated Capsule environment. `Expected` is derived from the PDF. No row is verified until there is a Make execution plus Capsule readback evidence.

| ID | Case | Expected result | Evidence to capture | Status |
|---|---|---|---|---|
| T01 | Existing Booker, exact email, valid cid | Correct existing person updated; no duplicate person | Make bundle; Capsule before/after | PLANNED |
| T02 | New Booker, no exact match | Person created and linked to correct organization; organization reused or created by name | API response and readback | PLANNED |
| T03 | Separate Finance contact | First Finance person supplies booker finance fields; Finance tag and project association applied | Party fields/tags/project links | PLANNED |
| T04 | Separate Marketing/PR contact | Marketing tag, Capsule ID, project association applied | Party and project readback | PLANNED |
| T05 | Additional contact email equals booker | Role tag applied to booker; no duplicate contact | Party count/tags | PLANNED |
| T06 | Repeat same submission ID | No second project; no repeated side effect | Two executions; project count; Capsule project submission key/status fields | PLANNED |
| T07 | Mismatched Capsule ID | Stop before writes and report safe error | Execution route and unchanged record snapshot | PLANNED |
| T08 | Blank contact fields | Existing values retained; no blank list item causing API error | Before/after readback | PLANNED |
| T09 | Booker already linked to organization | Existing link preserved; submitted company written to Booked as | Org ID and field readback | PLANNED |
| T10 | Controlled API failure/recovery | Failure recorded; retry reconciles by Capsule project key without duplicate project | Project status/last-step/error fields; retry; project count | PLANNED |
| T11 | Existing person with no organization | Linked to booked company | Organization ID readback | PLANNED |
| T12 | Booker has another event | Other-event fields/tags remain unchanged | Before/after event field snapshot | PLANNED |
| T13 | Clear-down REPORT | Target/exclusion list and proposed field deltas shown; zero CRM changes | Run output and before/after snapshot | PLANNED |
| T14 | Clear-down APPLY, eligible record | Approved event fields cleared; protected fields retained | Before/after readback | PLANNED |
| T15 | Clear-down record has next-year tag | Excluded and unchanged | Report output and before/after snapshot | PLANNED |
| T16 | Clear-down unrelated tags and other-event data | Preserved | Before/after readback | PLANNED |
| T17 | Two Finance contacts | First supplies finance field values; both receive Finance tag | Both party records and booker finance fields | PLANNED |

| T18 | New Booker with phone and invoice address | Create exactly one Work phone and one Billing address, with the complete submitted address preserved in the street field | Party create response and Capsule readback | PLANNED |
| T19 | Matched Booker with an exact existing phone/address | Do not add duplicate phone or address; preserve unrelated existing phone/address entries | Before/after arrays and Capsule readback | PLANNED |
| T20 | Matched Booker with blank phone/address inputs | Do not delete or replace existing phone/address entries | Before/after arrays and Capsule readback | PLANNED |

## Controlled failure design

Use a synthetic record and deliberately invalid non-secret test input (for example, a missing required field rejected during validation) to exercise safe failure capture. If testing a downstream partial failure, trigger only in isolated Capsule and inspect the project submission key/status fields plus Make execution history before retry. Do not induce failure in a live client integration.

| T18 | New Booker with phone and invoice address | Create exactly one Work phone and one Billing address, with the complete submitted address preserved in the street field | Party create response and Capsule readback | PLANNED |
| T19 | Matched Booker with an exact existing phone/address | Do not add duplicate phone or address; preserve unrelated existing phone/address entries | Before/after arrays and Capsule readback | PLANNED |
| T20 | Matched Booker with blank phone/address inputs | Do not delete or replace existing phone/address entries | Before/after arrays and Capsule readback | PLANNED |
