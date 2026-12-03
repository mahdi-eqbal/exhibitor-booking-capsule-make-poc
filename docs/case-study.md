# From Booking Intake to Controlled CRM Delivery

**A tested Make and Capsule CRM workflow for SOW 2027 exhibitor bookings, contact resolution, project-ledger traceability, and post-event field clear-down.**

**Case study � Mahdi Eqbal � 3 December 2026 � Proof of concept with synthetic data**

## Executive summary

We built two connected operational controls for an exhibitor-booking process. The intake workflow receives a booking payload, validates required information, creates or resumes the Capsule CRM project, resolves the booker and additional contacts, and records processing state on the project. A separate post-event workflow identifies eligible SOW 2027 records, reports the proposed scope, and applies only allowlisted field updates under explicit eligibility rules.

The workflow was exercised with synthetic records and a real Google Forms test submission sent through an Apps Script webhook harness. The first live test surfaced a practical data-quality edge case: an empty phone value was being sent as if it were a valid number. The mapping was changed to omit the phone field when blank. Replaying the captured form submission then completed successfully and created a traceable Capsule project with the booker and finance contact.

**Measured outcome:** The final form-submission execution completed in **5.117 seconds** using **14 Make operations**. Capsule returned HTTP 200, and the project ledger showed Completed with the final step additional_contacts_completed. These are observed test results; no production time savings or financial ROI has been measured.

## The business pains

- **Booking data is easy to mishandle.** Forms can contain missing or optional values, multiple contacts, and inconsistent organization details. Manual rekeying creates opportunities for incomplete project records and duplicate contacts.
- **Contact identity is not always obvious.** Email or name matching can return zero, one, or several possible records. Automatically choosing among multiple matches risks linking a booking to the wrong person.
- **Retries can duplicate work.** Webhook deliveries and operator retries can repeat the same submission. Without a stable key and payload comparison, a retry can create another project or overwrite changed data silently.
- **Event close-down carries data risk.** Clearing event-specific fields too broadly can remove useful data or affect next-year bookings. Operators need an inspectable report and narrow apply rules.

## What we built

| Control | Implementation | Operational value |
|---|---|---|
| Intake validation | Make custom webhook with required-field, event, contact-count, and payload checks | Invalid or unsupported submissions stop before normal CRM processing |
| Idempotency and resume | Submission key plus payload fingerprint stored in the Capsule project ledger; processing status and last completed step support traceability | Same-key/same-payload retries do not create duplicate projects; changed payloads are routed for review |
| Contact and organization resolution | Exact Capsule ID/email paths, existing contact reuse, organization association, and explicit ambiguity handling | Known identities are reused; uncertain matches are not guessed |
| Additional-contact processing | Iterated contact handling with role/tag logic, including Finance contacts; completion is written even when the optional contact list is empty | Contact outcomes remain auditable and the project can reach a completed state |
| Post-event clear-down | On-demand scenario defaults to REPORT; APPLY is restricted to allowlisted SOW 2027 fields and eligibility checks, including exclusion of SOW 2028-booked people | Operators can inspect scope before a controlled update; no broad deletion is part of this workflow |

**Stack:** Make, Capsule CRM API, Google Forms test form, Google Apps Script webhook adapter. Test data was synthetic and used dedicated test records.

## Testing approach and complete execution statistics

Testing combined positive-path, negative-path, identity-resolution, retry/idempotency, state-resume, and post-event safety checks. The following matrix separates final expected behavior from earlier implementation errors.

| # | Scenario | Test type | Observed result | Final status |
|---:|---|---|---|---|
| 1 | New booking, no additional contacts | Positive path / lifecycle | Project creation and completion state verified; empty contact list does not leave the project incomplete | **PASS** |
| 2 | Booking with Finance contact from Google Forms | End-to-end integration | Test form response reached Make and Capsule; project, booker, and Finance contact were processed; final ledger state was Completed | **PASS** |
| 3 | Existing Finance contact match | Identity resolution | Exact email match path reused the existing contact | **PASS** |
| 4 | Duplicate submission, same key and payload | Idempotency / replay | Replay was accepted without creating a second project | **PASS** |
| 5 | Same key, changed payload | Integrity / conflict handling | Fingerprint mismatch was recorded and routed to manual review | **PASS** |
| 6 | Ambiguous exact-email result | Identity exception | Multiple matches did not trigger an arbitrary contact link; the project was marked for review | **PASS** |
| 7 | Missing required Booker email | Negative validation | Submission stopped before project creation | **EXPECTED REJECTION** |
| 8 | More than three additional contacts | Boundary validation | Submission stopped before project creation | **EXPECTED REJECTION** |
| 9 | Empty optional invoice address | Optional-field robustness | Initial Capsule 422 exposed an invalid empty-address write; mapping was changed to omit the empty address and the successful booking path was retested | **PASS AFTER FIX** |
| 10 | Empty optional phone | Optional-field robustness / live form | Initial Capsule 422 exposed an empty phone being sent as a number; mapping now omits blank phone values. The captured Google Forms submission replay then completed | **PASS AFTER FIX** |
| 11 | Completion when additional-contact iterator has no items | State / resume regression | Completion status and final step are written despite an empty iterator output | **PASS** |
| 12 | REPORT mode on eligible SOW 2027 people | Read-only safety | Eligibility reporting executed successfully; current scenario defaults to REPORT | **PASS** |
| 13 | Exclude SOW 2028-booked person | Cross-event guard | Next-year booking exclusion was validated in the clear-down routing | **PASS** |
| 14 | Controlled APPLY on allowlisted event fields | Controlled write / synthetic fixture | Apply behavior was tested against synthetic data; the scenario was restored to REPORT mode and left inactive | **PASS** |

### Execution-history totals (through 3 December 2026)

| Scenario | Runs | Make SUCCESS | Make ERROR | Operations |
|---|---:|---:|---:|---:|
| Booking Intake | 29 | 16 | 13 | 182 |
| Post-event clear-down | 8 | 8 | 0 | 97 |
| **Total history reviewed** | **37** | **24** | **13** | **279** |

A Make SUCCESS means a scenario run completed technically. Some successful runs intentionally tested rejection or manual-review routes. A Make ERROR means a development execution stopped on a technical/API issue; it does not mean the corresponding acceptance behavior failed after correction.

### Development issues found and corrected

| Finding in execution history | Count | Resolution / evidence |
|---|---:|---|
| Capsule HTTP 400 payload/body errors | 6 | Request-body and field-mapping/resume-update issues were corrected; later runs completed successfully |
| Make mapping errors: object/empty value treated as array/key | 5 | Array and empty-value handling was corrected; subsequent branches completed |
| Capsule HTTP 422 for blank address/phone values | 2 | Optional blank values are omitted rather than sent as invalid API objects or numbers; the final 14-operation booking replay succeeded |
| **Total technical errors during iteration** | **13** | All remain included in the historical execution count |

## Evidence and outcome

- A Google Forms test response was submitted using synthetic SOW 2027 booking data and delivered to the Make webhook.
- After correcting optional-phone mapping, the captured submission completed in **5.117 seconds across 14 operations**.
- Capsule created a single traceable project and associated the primary booker and Finance contact.
- The project ledger recorded the submission key, Completed processing status, and additional_contacts_completed as the final completed step.
- Negative and ambiguous cases followed controlled rejection or manual-review behavior rather than proceeding with guessed data.
- The clear-down workflow completed 8 successful executions; its current mode is REPORT, it is on-demand, and it remains inactive.

**What the evidence proves:** the tested payload contract, Make logic, Capsule API writes, retry controls, exception paths, and scoped clear-down behavior worked on synthetic test data. It does not establish production traffic capacity, measured labor savings, or a customer deployment.

## Estimated business impact (scenario model, not measured results)

To quantify potential value without presenting it as an achieved result, we model the manual work this workflow replaces. These time ranges are task-based assumptions for this booking flow, not published industry averages or a measured customer baseline.

| Manual task per booking | Estimated active time |
|---|---:|
| Review submission and check required fields | 2-3 min |
| Find or create Capsule project; enter core event fields | 2-4 min |
| Find or create/reuse Booker and organization records | 3-5 min |
| Process additional contacts, roles, and tags | 3-5 min |
| Quality check and update project ledger/status | 2-3 min |
| **Estimated manual baseline** | **12-20 min** |

We assume the automated path still needs an average of **2-5 minutes of human oversight per booking**, allocating time for routine checks and exception review. The model therefore estimates **7-18 minutes of net active labor avoided per booking** (about **58%-90%** of the assumed manual handling time). The observed 5.117-second Make execution is technical runtime; it is not a human-time study.

### Illustrative annual value at different booking volumes

| Bookings per year | Estimated hours returned | Direct-wage equivalent per year |
|---:|---:|---:|
| 100 | 11.7-30.0 hours | $271-$697 |
| 500 | 58.3-150.0 hours | $1,355-$3,485 |
| 1,200 | 140-360 hours | $3,252-$8,363 |

**Wage proxy:** The U.S. Bureau of Labor Statistics reports a May 2025 median wage of **$23.23/hour** for secretaries and administrative assistants, whose duties include routine clerical work and maintaining databases and filing systems. This is a U.S. wage reference, not the actual buyer's labor cost. [BLS source](https://www.bls.gov/ooh/office-and-administrative-support/secretaries-and-administrative-assistants.htm).

**Break-even interpretation:** At 500 bookings/year, the estimated annual direct-wage value is **$1,355-$3,485**. For a first-year labor-only payback, implementation, software, and support costs together would need to fit below the value actually realized. At 1,200 bookings/year, that threshold is **$3,252-$8,363**. These are scenario thresholds, not an ROI claim or project quote.

### Other value and evidence limits

- **Data quality:** no credible defect-reduction percentage can be calculated because there is no production baseline or post-launch sample. Evidence is control coverage: 14 functional behaviors tested, including duplicate replay, payload mismatch, ambiguity, required-field rejection, blank optional values, and next-year exclusion.
- **Risk control:** the clear-down process was tested in REPORT and controlled APPLY modes against synthetic data. The current scenario defaults to REPORT and is inactive.
- **Capacity:** the 5.1-second result is one synthetic execution, not a load test. No safe throughput or volume ceiling has been established.
- **Net benefit:** estimates exclude implementation, Make/Capsule subscriptions, maintenance, employer payroll burden, and downstream correction cost. Actual handling time, exception share, local labor rates, and annual booking volume should be measured in a pilot.
## Commercial impact

The workflow addresses the operational risks that make event booking administration expensive to scale: repeated CRM entry, uncertain identity matching, duplicate retries, incomplete project state, and risky event rollover cleanup. It creates an auditable record of what was processed and what requires a human decision.

For an event operator, the practical value is a consistent booking-to-project handoff, clearer ownership of exceptions, and a safer way to retire event-specific CRM fields. The implementation is ready for a controlled pilot after production hardening and connection to the chosen live form source.

**ROI was not quantified.** No customer baseline, production booking volume, manual handling-time study, or cost data was available, so this case study reports observed system behavior rather than inventing savings.

## Production-readiness items

- Add pagination or an explicit overflow guard to Capsule lookups that currently read only a bounded page (booking-key lookup: 10; clear-down candidate search: 100).
- Return clearer intake acknowledgments or alerts for validation rejection and manual-review outcomes so submitters/operators can see what happened.
- Run a controlled pilot with representative records, agreed retention rules, monitoring, and a rollback plan before activating either scenario.
- Measure baseline and post-pilot handling time, duplicate rate, exception rate, and correction effort before making an ROI claim.

**Current deployment state:** both Make scenarios are inactive. The intake scenario uses an immediate webhook trigger; the clear-down scenario is on-demand and defaults to REPORT. Credentials, webhook URL, API key, and real contact details are intentionally excluded.

*Mahdi Eqbal � Revenue Systems / GTM Automation � Evidence-based proof of concept � Synthetic test data only*


