# Test Matrix

All tests use synthetic records in an isolated Capsule environment. The first table is the detailed requirement-level regression backlog: a behavior-level PASS below does not automatically close a broader test that requires additional before/after assertions or variants. `PASS (scoped)` means only the stated route/fixture was exercised. `PLANNED` means no matching execution and readback evidence is recorded.

| ID | Case | Expected result | Evidence to capture | Status |
|---|---|---|---|---|
| T01 | Existing Booker, exact email, valid cid | Correct existing person updated; no duplicate person | Make bundle; Capsule before/after | PLANNED |
| T02 | New Booker, no exact match | Person created and linked to the correct organization; organization reused or created by name | Synthetic booking execution and Capsule readback | PASS (synthetic no-extra-contact path) |
| T03 | Separate Finance contact | First Finance person supplies booker finance fields; Finance tag and project association applied | Successful synthetic booking with Finance contact; Capsule readback | PASS (Finance path verified) |
| T04 | Separate Marketing/PR contact | Marketing tag, Capsule ID, project association applied | Party and project readback | PLANNED |
| T05 | Additional contact email equals booker | Role tag applied to booker; no duplicate contact | Party count/tags | PLANNED |
| T06 | Repeat same submission ID | No second project; no repeated side effect | Same-key/same-payload replay plus Capsule project count and ledger | PASS (idempotency replay) |
| T07 | Mismatched Capsule ID | Stop before writes and report safe error | Execution route and unchanged record snapshot | PLANNED |
| T08 | Blank contact fields | Existing values retained; no blank list item causing API error | Blank phone/address routes and successful replay; full matched-person before/after preservation remains open | PARTIAL (blank optional writes corrected; preservation readback not complete) |
| T09 | Booker already linked to organization | Existing link preserved; submitted company written to Booked as | Org ID and field readback | PLANNED |
| T10 | Controlled API failure/recovery | Failure recorded; retry reconciles by Capsule project key without duplicate project | Initial API/mapping errors and replayed captured submission; broad downstream recovery remains to be tested | PARTIAL |
| T11 | Existing person with no organization | Linked to booked company | Organization ID readback | PLANNED |
| T12 | Booker has another event | Other-event fields/tags remain unchanged | Before/after event field snapshot | PLANNED |
| T13 | Clear-down REPORT | Eligible/excluded candidates and proposed field deltas shown; zero CRM changes | REPORT route executions are recorded, but a consolidated field-delta report and complete zero-write before/after proof remain open | PARTIAL (REPORT routing exercised) |
| T14 | Clear-down APPLY, eligible record | Approved event fields cleared; protected fields retained | Controlled synthetic APPLY execution completed; complete per-field clear and protected-field readback remains open | PARTIAL (controlled APPLY executed) |
| T15 | Clear-down record has next-year tag | Excluded and unchanged | Synthetic SOW 2028 exclusion route was exercised; exhaustive unchanged-field assertions remain open | PASS (scoped route check) |
| T16 | Clear-down unrelated tags and other-event data | Preserved | Allowlisted field update and routing controls; complete unrelated-field before/after snapshot remains open | PARTIAL |
| T17 | Two Finance contacts | First supplies finance field values; both receive Finance tag | Both party records and booker finance fields | PLANNED |


| T18 | New Booker with phone and invoice address | Create exactly one Work phone and one Billing address, with the complete submitted address preserved in the street field | Blank-value validation found API 422s; conditional omission was added; nonblank phone/address create path still needs explicit readback | PARTIAL (blank-value handling tested) |
| T19 | Matched Booker with an exact existing phone/address | Do not add duplicate phone or address; preserve unrelated existing phone/address entries | Before/after arrays and Capsule readback | PLANNED |
| T20 | Matched Booker with blank phone/address inputs | Do not delete or replace existing phone/address entries | Blank-value omission logic plus successful booking replay; existing matched-person arrays still need before/after verification | PARTIAL |

## Controlled failure design

Use a synthetic record and deliberately invalid non-secret test input (for example, a missing required field rejected during validation) to exercise safe failure capture. If testing a downstream partial failure, trigger only in isolated Capsule and inspect the project submission key/status fields plus Make execution history before retry. Do not induce failure in a live client integration.



## Executed functional behavior matrix — 3 December 2026

All cases use synthetic data. A PASS can mean that the designed outcome was a controlled rejection or manual-review route, rather than a successful CRM write.

| Case | Test type | Observed outcome | Status |
|---|---|---|---|
| TC01 New booking without additional contacts | Positive path / lifecycle | One project was created and the completion ledger advanced despite an empty additional-contact iterator. | PASS |
| TC02 Google Forms booking with Finance contact | End-to-end integration | A submitted test-form response reached Capsule through Apps Script and Make; the final replay completed in 14 operations and 5.117 seconds. | PASS |
| TC03 Existing Finance contact exact-email match | Identity resolution | The matching Finance contact was reused; no arbitrary selection was made. | PASS |
| TC04 Duplicate submission with same key and payload | Idempotency / replay | Replay did not create a second project. | PASS |
| TC05 Same submission key with changed payload | Integrity / conflict handling | Payload fingerprint mismatch was recorded and routed to manual review. | PASS |
| TC06 Ambiguous exact-email result | Identity exception | Multiple matches were routed for review; no arbitrary contact link was made. | PASS |
| TC07 Missing required Booker email | Negative validation | Submission stopped before project creation. | EXPECTED REJECTION |
| TC08 More than three additional contacts | Boundary validation | Submission stopped before project creation. | EXPECTED REJECTION |
| TC09 Empty optional invoice address | Optional-field robustness | Initial Capsule 422 was corrected by omitting the blank address; later booking execution completed. | PASS AFTER FIX |
| TC10 Empty optional phone | Optional-field robustness / test form | Initial Capsule 422 was corrected by omitting a blank phone number; replay of the captured test submission completed. | PASS AFTER FIX |
| TC11 Empty additional-contact iterator | State / resume regression | Project completion status and final completed step were written with no iterator bundles. | PASS |
| TC12 REPORT mode on eligible SOW 2027 records | Read-only safety | REPORT executions completed; current scenario defaults to REPORT. | PASS |
| TC13 Exclude a SOW 2028-booked person | Cross-event guard | Next-year exclusion was exercised in the clear-down routing. | PASS |
| TC14 Controlled APPLY of allowlisted event fields | Controlled write / synthetic fixture | APPLY was tested against synthetic data; scenario was restored to REPORT and left inactive. | PASS |

## Execution-history totals through 3 December 2026

| Scenario | Runs | Make SUCCESS | Make ERROR | Operations |
|---|---:|---:|---:|---:|
| Booking Intake | 29 | 16 | 13 | 182 |
| Post-event clear-down | 8 | 8 | 0 | 97 |
| **Combined** | **37** | **24** | **13** | **279** |

The 13 Booking Intake errors were development-time technical findings, not failed acceptance behaviors: 6 Capsule HTTP 400 request/body errors, 5 Make mapping-shape errors involving object/empty values, and 2 Capsule HTTP 422 errors caused by blank optional address/phone values. The later mappings were corrected and the final replay succeeded.