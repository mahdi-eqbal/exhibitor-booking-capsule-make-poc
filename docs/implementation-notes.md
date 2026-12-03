# Implementation Notes

## Environment inspection - 30 November 2026

### Make

- Zone: `eu1.make.com`.
- Organization: `My Organization` (`8946179`).
- Personal private space: `My private space` / `Mahdi's space` (`2738748`). It has no scenarios and now contains Make's default AI Provider plus the new Capsule CRM connection.
- Standard team: `My Team` (`2738747`), contains unrelated Airtable, Google, and Zoho connections and existing scenarios. No Capsule connection is present there. Existing scenarios are out of scope and will not be edited.
- On 2026-11-30, the user created a native Make Capsule CRM connection in the private space. Make connection ID `13525420`, account label `Capsule CRM`, username `m.mahdi.eqbal`, authentication type OAuth, granted scope `read write`. No credential value is stored in this repository.
- A smoke-test scenario (`8896471`, currently named `New scenario`) called Capsule's `/v2/site` endpoint through the native Capsule module. Make returned HTTP `200`; the execution record is `SUCCESS` (`c3663a93d0d642478d985e671fe1c2de`). The scenario remains inactive; its 15-minute interval is not running.
- The on-demand, inactive DataTag setup scenario (`8896635`, `PoC | SOW 2027 | Create Exhibitor DataTag`) was run manually. Make succeeded; Capsule returned HTTP `201`; readback confirmed DataTag ID `5930992`, name `PoC | SOW 2027 Exhibitor`, `dataTag: true`.
- The DataTag scenario executed manually with Make status `SUCCESS`; Capsule returned HTTP `201`. A direct Capsule API read confirmed tag ID `5930992`, name `PoC | SOW 2027 Exhibitor`, `dataTag: true`.
- The on-demand, inactive setup scenario (`8896728`, `PoC | SOW 2027 | Create event tags + booking field`) was run manually with four event/role tags and the `Booked stand number` field attached to DataTag `5930992`. Capsule readback confirmed all tags and the field. The Make app-module validation endpoint is unavailable in this connection (`apps:read` scope missing), so module metadata was copied from the successful smoke-test scenario and the overall blueprint was schema-validated.
- Scenario `8896728` executed with five successful operations. Capsule readback confirmed tags `SOW 2027 booked` (5930994), `SOW 2027 Finance contact` (5930995), `SOW 2027 Marketing contact` (5930996), and `SOW 2028 booked` (5930997), plus `Booked stand number` field ID `1000237` on DataTag `5930992`.
- Scenario `8896776` executed with 20 successful operations. Capsule readback confirmed 16 fields under DataTag `5930992`, including `Stand details all correct - ready to invoice`, and four global fields (`OIA membership`, `Capsule ID`, `Booked as`, `Confirmed stand number`). `type of stand` has the current fixture option `Shell scheme`; `OIA membership` has the current fixture option `Non-member`. The dedicated board `SOW exhibitors` was created with ID `77424`. Expand list options when the full form choices are available.
- Scenario `8896831` (`PoC | SOW 2027 | Create booking stage`) was run manually while on-demand/inactive. Make returned `SUCCESS` and Capsule returned HTTP `201`. Capsule readback confirmed stage ID `381591`, name `Exhibitor completes booking form`, on board `SOW exhibitors` (`77424`).
- Scenario `8897296` (`PoC | SOW 2027 | Create booking ledger fields`) ran manually while on-demand/inactive. Execution `77a24cc7b6d64bf48d16db2ab92a2d3f` completed `SUCCESS` with five operations. Capsule readback confirmed five project fields: Submission Key (`1000261`), Payload Fingerprint (`1000262`), Processing Status (`1000263`), Last Completed Step (`1000264`), and Last Error (`1000265`). The scenario remains inactive.
- Created the custom webhook resource `PoC | SOW 2027 Booking Intake` (hook ID `4208251`) in the private space. Its API-key authentication is enabled with one keychain; request headers and HTTP method capture are enabled; JSON pass-through is off. Do not commit or expose its URL or key.
- Created scenario `8897639` (`PoC | SOW 2027 | Booking intake`) with `gateway:CustomWebHook` referencing hook `4208251`. Readback confirmed immediate webhook scheduling, sequential processing enabled, and scenario inactive. The hook reports `attached: false` while the scenario is inactive. A request using the repository's synthetic fixture received HTTP `200`; hook learning completed and recorded the top-level booking structure. The scenario module interface was refreshed to expose those fields for subsequent mapping. The inactive blueprint now has two read-only Capsule API calls: a project-filter lookup by the event-scoped submission key, followed by a person-filter lookup by exact email. These calls are configured but not executed. No CRM records were written by this configuration change. This does not verify live WPForms ingress.
- Do not enter an API token into Client ID or Client Secret fields. The native connection was created using default settings.

### Booking intake routing checkpoint - 30 November 2026

- Scenario `8897639` remains inactive. Its existing event-scoped project lookup runs first in the blueprint; a saved filter allows the exact-email person lookup only when no project matches the composite `event_code:event_year:entry_id` submission key.
- A saved Router has two branches. The create branch requires zero exact-email person results and an empty incoming Capsule ID. The existing-person branch requires exactly one exact-email result and either an empty incoming Capsule ID or equality between the incoming ID and the single Capsule person ID. Duplicate email matches and ID mismatches stop before either write call.
- The create branch is configured to POST a person with first name, last name, and work email. The update branch is configured to PUT first and last name to the uniquely matched person. Neither write call has been executed; this is configuration, not behavioral verification.
- A read-only exact-name organisation lookup runs before the Router. It searches the submitted organisation name, using a sentinel for a missing name. The new-person route allows only zero or one exact organisation result; more than one match stops before the create call. Capsule's documented create-person operation accepts an organisation name, links an existing same-name organisation, or creates that organisation when absent. The new-person POST uses that behavior. The route requires a nonblank organisation.
- The existing-person PUT keeps Capsule's organisation relationship out of the contact-update payload so the current relationship remains untouched. It preserves existing first/last names when the submitted values are blank and records the submitted company in global contact field `Booked as` (`1000255`). Organisation linking for unlinked existing people is handled in a following nested Router.
- A nested Router now handles the existing-person organisation case after the contact update: preserve an existing organisation link; if no link exists, attach a unique exact-name match; if no exact match exists, create the organisation and then attach it. More than one exact organisation result matches no route and therefore halts that path. These Capsule API calls are configured but have not been executed; especially the update relationship payload still needs runtime confirmation.
- Both person paths now apply DataTag `5930992` and `SOW 2027 booked` tag `5930994` before the event-field update. The new-person POST applies the tags during creation; the existing-person path uses a tag-only PUT before its field PUT. The field update maps definitions `1000237`-`1000245` (stand number/name/dimensions/type/costs), marks `Booking form completed` (`1000246`) true, and sets `Date booking form completed` (`1000247`) from Make's current date. The existing-person update also maps `Booked as` (`1000255`). It intentionally does not map protected `Stand details all correct - ready to invoice` (`1000252`) or `Confirmed stand number` (`1000256`).
- Finance contact fields (`1000248`-`1000250`) now use the first `Finance` role in `additional_contacts`, with the booker name/email as fallback when no Finance contact is present; billing address (`1000251`) maps from `booker.invoice_address`. This uses Make's documented `map` filtering and `first` array functions. The scenario now carries this mapping on both create and existing-person update paths. Formula behavior is configured but not runtime-tested.
- None of the person, organisation, tag, booking-field, or Finance-field write calls have been executed.
- Four mutually exclusive end-of-booker-path calls now create the SOW 2027 Capsule project after the selected booker/organisation path completes. Each call uses the matched/created booker as the main party, the `SOW exhibitors` stage `381591`, current Capsule owner `727070`, and a deterministic name containing event, year, stand name, and entry ID. Project ledger fields set composite submission key `1000261`, set processing status `1000263` to `Completed` when the submitted additional-contact array is empty and otherwise `Processing`, set last step `1000264` to `project_created`, and clear last error `1000265`; fingerprint field `1000262` remains deliberately unmapped until a reproducible payload fingerprint is defined.
- The four calls are configured but have not been executed. Each valid branch has a single terminal project-create call, preserving the project-key duplicate guard at scenario entry. The project response schema exposes project ID/name for later additional-party associations. The project-create mapping is based on the official Capsule Project operation/model; required party, name, stage and owner values are present.
- Four verified Make `builtin:BasicFeeder` Iterator modules now follow the four project-create paths and map the webhook's `additional_contacts` array. Four subsequent read-only searches are guarded to process only nonblank-email contacts with exact role `Finance` or `Marketing`; each exact-email search returns up to ten person matches.
- Each role-matched additional contact follows a guarded branch: zero exact-email matches creates a person and applies SOW DataTag `5930992` plus Finance tag `5930995` or Marketing tag `5930996`; exactly one match adds those tags to the existing person. More than one exact-email result has no matching write route. The created/matched person is then linked to the project via Capsule's documented additional-party endpoint `POST /v2/kases/{projectId}/parties/{partyId}`. New people use their submitted organisation name, falling back to the booker's submitted organisation when absent.
- A root Router now separates new submissions from resumptions. The create route runs only when the event-scoped project lookup returns zero results. The resume route runs only when it returns exactly one project whose processing field (`1000263`) is `Processing`; ambiguous duplicates and other statuses do not enter either write path.
- The resume path replays the incoming additional-contact array, exact-email matches each valid Finance/Marketing contact, applies the relevant tags, and reads the project's party list before adding a contact. Its add-party call is filtered to run only when that person is not already linked. This makes reprocessing after a partial failure safe against duplicate project creation and duplicate party association, while repeated tag-only updates are idempotent. A re-submitted original payload is required; the scenario does not persist the full contact array on the project.
- Finalization is now configured on the last Iterator bundle for each create and resume path. After successful create/link or exact-one-match processing, and after a final skipped contact that has no email or is outside Finance/Marketing, the route reads the project and sets status `1000263` to `Completed` only when Last Error `1000265` is blank. More than one exact email match sets `ambiguous_additional_contact_match` and `contact_match_requires_review`; that project stays `Processing` for manual review. A retry of a still-Processing project clears the prior error, replays the submitted array, and re-records ambiguity if it remains. A resubmitted original payload is still required.
- This completion logic is configured but not runtime-tested. No booking flow has been executed and no booking records have been written; the scenario remains inactive.
- The final blueprint contains 105 uniquely identified modules (about 190 KB serialized) and passes Make's structural blueprint validation. Make's public help documents a 2 MB scenario-size limit; no public module-count maximum was found. Structural validation does not verify Capsule payload semantics or Make formula execution.

### GitHub

- Authenticated GitHub app login: `mahdi-eqbal`.
- User created private repository `mahdi-eqbal/exhibitor-booking-capsule-make-poc` on 2026-11-30. The browser showed the empty repository page and its HTTPS clone URL.
- The connected GitHub integration initially could not see the new repository (`get_repo` returned 404); after the user updated its repository access, `get_repo` confirmed the private repo and admin/push permissions. The repository was empty at first sync.
- Local GitHub CLI authentication is invalid. The project has a clean local `main` branch with the implementation and documentation commits; current files were synchronized and read back through the authorized GitHub connector. Do not use or alter an existing repository as a substitute.

### Make data-store quota

- The free Make organization allows one 1 MB data store. The only existing store (`crm_quality_a11_events`, in the unrelated standard team) already allocates the full 1 MB. It contains 8 records and uses 2,496 bytes, but its allocation remains 1 MB. Do not alter or reuse this store because it belongs to a different project.
- Creating another 1 MB store in the private space failed with `Not enough space in storage`. No new data store was created. A temporary, unused data structure created while preparing the ledger was deleted.
- To retain durable event-scoped idempotency without changing unrelated resources or incurring charges, the booking's Capsule project will hold the composite submission key, payload fingerprint, processing status, last completed step, and safe error. The workflow will look up this key before project creation. Sequential processing is configured on the intake scenario; the complete duplicate and retry behavior still needs verification in the built scenario.
- Although the user authorized deletion of the other team's Data Store if required, the Capsule project ledger avoids that destructive change. The existing store and its dependent scenario remain untouched.

### Capsule

- The Capsule CRM plugin is connected to account `Eqbal` (`eqbal.capsulecrm.com`); the visible account UI showed a 14-day trial and the standard welcome/sample-data state.
- Initial read-only discovery found only Capsule's generic sample configuration. The PoC has since created and verified the synthetic SOW exhibitor DataTag, event tags and fields, dedicated board, and booking stage. The generic sample records remain untouched.
- Existing sample data was inspected but not changed. All created PoC schema objects use the separate synthetic `PoC | SOW 2027 Exhibitor` DataTag and dedicated `SOW exhibitors` board.
- The Capsule plugin and Make are separate connections. Capsule read access is available through the Capsule plugin; the Make Capsule connection is now present in the private Make space.
- Official Capsule API docs confirm that projects can be created with a stage reference; additional project parties have dedicated endpoints; tags and custom fields/DataTags have definition endpoints. Make's Capsule app also includes a custom API call module for unsupported operations.
- Phase 1 has Capsule read access, successful Make-to-Capsule API execution, the synthetic SOW exhibitor DataTag, four event/role tags, 16 DataTag fields, four global fields, the SOW exhibitors board, and the exact booking stage verified. Do not use Karen's or her client's live Capsule environment.

## Current implementation state

- Source PDF (5 pages, 377 extracted lines) and Loom transcript (173 lines) read completely.
- Source hierarchy and discrepancy documented in `scope-and-architecture.md`.
- Make API smoke test and Phase 1 schema setup are verified. The inactive booking scenario has guarded booker, project, Finance, additional-contact, recovery, and completion-state structures configured. Partial synthetic execution created Capsule project `6077517`; its ledger remains `Processing` / `project_created`, so the full booking flow has not completed.
- No live WPForms Pro ingress will be claimed; synthetic payload is the approved fallback.
- Capsule write operations created the DataTag, event tags, field definitions, board, and stage through isolated on-demand Make scenarios. Final ledger completion, runtime verification, reliability/regression work, and all clear-down behavior remain outstanding.

### Execution and clear-down checkpoint - 1 December 2026

- A synthetic webhook payload was received and learned. Capsule search operations returned HTTP 200. A synthetic SOW project (6077517) was created with the expected board/stage and booker; its ledger records Processing and project_created. This is partial evidence only.
- The latest booking replay completed only the first two lookup operations. A previous run stopped with an IML error: '{object}' is not a valid array. Static blueprint review identifies the existing-booker update's map-based fallbacks over module 3's fields array (Booked as, billing address, and OIA membership) as the leading location to repair; the runtime shape that triggered the error is not confirmed. No further test runs are being made while the user prioritizes completing the structures.
- Earlier synthetic retries created duplicate Alex Morgan contact records. They remain in the isolated PoC account and have not been deleted.
- Clear-down scenario 8903428 (PoC | SOW 2027 | Post-event clear-down) is configured in the private space, on-demand and inactive. It searches SOW exhibitor-tagged people, iterates the results, provides read-only REPORT routes for eligible and next-year-excluded records, and has a separate gated APPLY route.
- The clear-down update uses an explicit allowlist and omits Confirmed stand number, Capsule ID, Booked as, OIA membership, core contact details, tags, and unrelated event fields. The configured blank and false values are not yet proven to clear Capsule fields correctly. Search is configured for `page=1` and `perPage=100`; the operator must advance pages manually using `x-pagination-has-more`. There is no automatic pagination loop.
- Both scenario blueprints pass Make's structural schema check. This does not validate IML formulas, Capsule request semantics, route behavior, or record outcomes. Both scenarios remain inactive.
- Remaining before the implementation is ready for controlled acceptance testing: resolve the booking mapping/route blockers, make the clear-down report/apply mode straightforward, and finish setup/handover notes. Runtime tests remain deferred.


## Decisions

1. Use the Make personal private space rather than the standard team to keep the project isolated.
2. Use exact email as the primary identity key. Capsule ID alone never authorizes a record update.
3. Store the durable event-scoped idempotency receipt on the Capsule project. The Make free-plan data-store allocation is already consumed by an unrelated team store, which remains untouched.
4. Define explicit field allowlists separately for booking and clear-down because their rules differ.
5. Do not infer undocumented Capsule endpoints or stage behavior; verify official documentation and test reads/writes first.



### Booking intake mapping checkpoint - 1 December 2026

- Scenario `8897639` was updated through Make's scenario API. Readback confirms it remains inactive and valid. The blueprint now contains 110 uniquely identified modules and passes structural schema validation; no scenario execution was performed.
- Booker updates now map `Booked as` (`1000255`) from the dedicated payload field and preserve the existing Capsule value when the incoming value is blank. The OIA membership field (`1000253`) is mapped on create/update, preserving an existing value when the new payload omits it.
- The global `Capsule ID` field (`1000254`) is now set from Capsule's returned/matched party ID for the booker and for matched or newly created additional contacts. Five new post-create updates were added for additional contacts.
- Additional-contact project association is filtered out when that contact email matches the booker's email, while the role tag and Capsule ID update still apply to the same person.
- Each new-project path now records a SHA-256 fingerprint derived from the submitted event, booker, booking, and up to three additional-contact values in project field `1000262`. This is a recorded fingerprint only: comparison/enforcement for changed payloads on replay remains outstanding.
- Remaining booking-path work includes adding phone and billing address only when nonblank, deduplicating against a matched person's existing phone/address entities, and validating the actual Capsule payload behavior in an isolated controlled run. No booking records have been written by this scenario; GitHub status remains unverified until runtime evidence exists.


### Booking intake contact and replay safeguards - 1 December 2026

- Scenario `8897639` now conditionally adds the booker's nonblank phone number and billing address on create. On a matched booker, the search response exposes Capsule phone/address arrays; an exact number or street match sends the existing entity ID, and a missing value sends a new entity without an ID. Blank incoming values omit those entity properties. The booking-address custom field preserves its existing value when the payload is blank.
- The retry route now requires the incoming SHA-256 fingerprint to match the single `Processing` project's stored `1000262` value. A changed payload on that still-Processing project takes a separate route that records `payload_fingerprint_mismatch` and `manual_review_required` in the project ledger instead of replaying writes.
- Readback on 2026-12-01 confirms scenario `8897639` is inactive and valid, has 111 unique module IDs, and passes Make's structural blueprint schema validation. This is configuration validation only. No run was triggered, so phone/address semantics, fingerprint formulas, filters, and all Capsule writes remain unverified at runtime.
- Next boundary: inspect the saved scenario config and perform a controlled isolated test plan only after explicit run authorization; keep status fields as PLANNED until execution evidence is captured.



### Clear-down structural update - 1 December 2026

- Scenario `8903428` was updated while remaining inactive and on-demand. Its APPLY branch now performs the allowlisted PUT and then reads the person back with `fields,tags` embedded. This adds a configured point for checking cleared values and protected data in a later controlled run.
- Static schema validation succeeded on the saved scenario blueprint after excluding scenario-level scheduling/interface properties from the validator input. This confirms only structural conformance; no scenario run or Capsule write was triggered by this update, and field-clearing behavior remains unverified.
- The report/apply mode is still selected by the documented literals in three router filters; REPORT remains the default.


### Scenario export checkpoint - 1 December 2026

- Saved the current inactive Make blueprints to the private GitHub repository: `exports/booking-intake.blueprint.json` (scenario `8897639`, 111 modules) and `exports/post-event-clear-down.blueprint.json` (scenario `8903428`, 7 modules).
- A static scan found no webhook URL, API key, bearer token, or OAuth secret in either export. They retain Make connection/resource references, so keep them private and remap those references before importing elsewhere or publishing.
- These files capture configuration, not verified behavior. Both scenarios remain inactive; acceptance runs are still deferred.

### Structure continuation checkpoint - 1 December 2026

- Re-read the project README, scope and architecture, requirements matrix, test matrix, implementation notes, clear-down runbook, evidence index, and synthetic booking fixture before continuing.
- Read back Make organization `8946179`, private space `2738748`, booking scenario `8897639`, and clear-down scenario `8903428`. Both project scenarios remain inactive. Booking retains immediate webhook scheduling with sequential processing; clear-down remains on-demand.
- The current booking blueprint contains 111 uniquely identified modules. Static review confirms the existing-booker module 6 guards its three field lookups with an empty-array fallback before `map()`. The original `{object} is not a valid array` runtime error remains unresolved: no static evidence proves this guard fixes its runtime cause, so it remains a later acceptance item.
- Static review of the booking routes confirms the saved event-key lookup, exact-email and Capsule-ID gates, new-booker and existing-booker paths, organisation routing, guarded project creation/resume, payload-fingerprint mismatch handling, additional-contact processing, and project completion/error ledger paths. These are configured structures only; route/formula/API behavior is not accepted.
- Clear-down remains a seven-module structure with REPORT as the default, next-year exclusion, the allowlisted APPLY update, and a post-update person readback. Mode selection still requires changing the documented literal in all three router filters; page handling remains manual at up to 100 records. No safer change was made without verified module configuration and without changing the established mode contract.
- Both saved GitHub exports exactly match the current Make blueprint `flow` and `metadata`. Both current blueprints pass Make's structural schema validator. This is a schema check only; it does not exercise formulas, API calls, routes, or Capsule writes.
- During this continuation, no scenario was run or activated, no payload or test was sent, and no Capsule record was changed. Runtime acceptance remains deferred. No message to Karen was drafted or sent.

### Pre-write route guards - 1 December 2026

- Scenario `8897639` now applies the same pre-write eligibility conditions to the new-booking path, matching-Processing resume path, and fingerprint-mismatch ledger path: nonblank event code, positive event year, nonblank entry ID, nonblank booker email, and no more than three additional-contact items. This matches the event-scoped ledger inputs and the three-contact fingerprint mapping.
- Make readback confirms the conditions are saved in modules 3, 92, and 114; the scenario remains inactive in private space `2738748`. The overall blueprint passed the structural schema validator after this change.
- This is configuration evidence only. The conditions have not been evaluated against runtime bundles. Invalid payloads that fail a route filter may stop without a surfaced error; that behavior and the filter expressions remain for later authorized acceptance work.

- After adding the eligibility guards, the private export `exports/booking-intake.blueprint.json` was refreshed from Make scenario `8897639`. Readback confirms the export's `flow` and `metadata` exactly match the current Make blueprint. The scenario remains inactive. This does not evaluate the guards or prove runtime behavior.

### Safety-control review - 1 December 2026

- Booking's route filters block writes for missing event code, non-positive/missing year, missing entry ID, missing Booker email, or more than three additional-contact items. The current blueprint has no dedicated invalid-input response/diagnostic route; a rejected payload may simply stop at a filter. Adding a response/error module requires a verified Make module schema, which is not exposed in this connection; no module identifier was guessed.
- Clear-down remains REPORT-default. Scenario description now names filter modules 4, 5, and 6 as the three left-side mode literals that must all be changed to APPLY. The runbook records a deliberate page-by-page REPORT review before APPLY and restoration to REPORT after any future authorized operation.
- No mode selector or error-response module was added because the available Make module catalog/schema is unavailable. No scenario was activated or run, no payload was sent, and no Capsule record was changed.

### Karen requirements reconciliation - 1 December 2026

- Updated the booking scenario to accept Finance, Marketing, Sales, and PR in all five new/resume contact-search gates; Sales and PR use the existing non-Finance route and therefore receive the Marketing tag. The final-skipped-contact completion gates now recognize all four roles.
- Extended the Booker Finance-field formulas in modules 6 and 16 to inspect all three additional-contact positions and select the first Finance entry.
- Added descriptive `metadata.designer.name` labels to all 111 Booking modules and all 7 Clear-down modules. Updated all four project-create title mappings to `[event code] [year] exhibitor – [stand name]`, matching the SOW naming requirement while keeping the submission key in the project ledger.
- Both current scenario blueprints pass structural schema validation and were read back inactive. The private exports have been refreshed to match.
- Reconciliation against the saved booking blueprint found that phone numbers and addresses are still not written: `booker.phone` appears in the fingerprint mapping, but no `phoneNumbers`/ `addresses` party update/create mapping exists. This corrects earlier notes that implied these writes had been added.
- Remaining business gaps include: Finance tag on the Booker when there is no Finance contact; invoice-address fallback to the Booker’s actual Capsule address; an explicit visible rejection/diagnostic for invalid inputs; email failure alerts; and a tailored Clear-down report showing the exact proposed field deltas. These remain unconfigured; no tests or executions were performed.


### Post-email continuation — 1 December 2026

- The user has sent the initial email and LinkedIn note to Karen and has asked to resume project completion.
- GitHub repository visibility has changed since the earlier setup notes: current GitHub metadata reports `visibility: public`. The user intentionally made the repository publicly readable for Karen. Earlier references to a private repository are historical and should not be used to describe current access.
- Read-only Make inspection confirms booking scenario `8897639` is inactive and clear-down scenario `8903428` is inactive and on-demand. The private project space remains `2738748`; no unrelated team scenarios were changed.
- Read-only Capsule inspection of the existing synthetic project `6077517` still shows Processing / `project_created`. The linked synthetic Booker has SOW fields but no phone number; this confirms that phone mapping remains a structural gap. No record was changed by this inspection.
- The latest stored booking execution has two operations and SUCCESS status but does not demonstrate end-to-end completion. The previous IML failure remains unresolved. The execution-detail read returned only top-level status/error information, so do not guess which filter or module caused it.
- No scenario was run or activated, no payload was sent, and no acceptance test was performed during this continuation. Structural changes and documentation may proceed; runtime verification remains outstanding.


### Booking scenario description checkpoint — 1 December 2026

- Updated only the description metadata on Make scenario `8897639` to state its synthetic PoC scope, absence of a live WPForms integration, and inactive-until-acceptance-testing guard. The scenario readback confirms it remains inactive. No blueprint module or scheduling behavior changed.


### Booking map-expression correction — 1 December 2026

- Replaced the prior empty-array fallback expression in module 6's three existing-Booker field lookups (Booked as, SOW billing address, and OIA membership) with direct `map()` calls against the Capsule `fields[]` array. This removes the fallback expression previously suspected of returning an object where Make expected an array; it does not prove that it caused the historical IML error.
- Read back scenario `8897639` after the change; it remains inactive. The current booking export in `exports/booking-intake.blueprint.json` was generated from the Make blueprint's `flow` and `metadata` in the preceding step.
- Make structural schema validation passed for both project blueprints using their `flow` and `metadata`. No runtime formula evaluation, scenario execution, payload, or Capsule write was performed. The historical error's exact failing module remains unconfirmed until a UI-run acceptance check.


### Booker phone and billing-address mappings — 1 December 2026

- Added optional Capsule `phoneNumbers` and `addresses` writes to the new-Booker creation module and matched-Booker update module. New contacts receive a Work phone and Billing address only when the corresponding input is nonblank. The existing-person path checks for an exact matching phone number/street value before adding an id-less entity; Capsule's Party API documents id-less entities as additions and requires an explicit ID plus `_delete: true` to delete an existing entity.
- The existing-booker path still leaves the `phoneNumbers` and `addresses` collections untouched when input is blank or an exact duplicate is found by sending empty change arrays. This is consistent with the API's entity-operation model but must be verified in the connected Capsule account before relying on it.
- The address input remains one unstructured string and is stored as the Capsule Billing address's `street` value; parsing city/country/postcode is not inferred. If no invoice address is submitted, the new Capsule address write is skipped; using a pre-existing Capsule address as a fallback remains open.
- The Make blueprint remains inactive. Structural schema validation passes, but formula evaluation, API response behavior, duplicate handling, and before/after Capsule readback are pending a UI-run synthetic acceptance check.


### Event reuse and clone handover — 1 December 2026

- Added `docs/reuse-and-cloning-runbook.md` with the current PoC reference IDs, the account-specific/nonportable-ID warning, Make connection and webhook rebinding steps, event/year/tag/field/stage checklist, and the gated acceptance path.
- This closes the written clone-checklist gap only. Event values are still distributed across modules rather than held in one shared configuration area, so requirement R16 remains PARTIAL.


### Nested contact-array mapping syntax review — 1 December 2026

- A second static inspection found a missing closing parenthesis in the nested conditional expressions for matched-Booker phone and Billing-address writes. Added the missing delimiters to both formulas and re-read the saved blueprint. Make's structural schema validator passes; this does not evaluate the IML formulas. Keep the runtime acceptance gate in place.


### Runtime test and evidence update — 3 December 2026

This update supersedes earlier 1 December notes that described runtime acceptance as outstanding. Those dated entries remain as historical checkpoints.

- **Google Forms end-to-end:** a synthetic test response was submitted through the Google Forms form and Apps Script webhook harness. The first Make run, fd07d357653c499eb1912d094070004d, returned Capsule HTTP 422 because an empty phone value was sent as a number. The mapping was changed to omit blank phone values. Replaying the captured webhook bundle completed as f7efaba1c6224b0d991562faca360284: SUCCESS, 14 operations, 5.117 seconds. Capsule readback confirmed a single project with Booker and Finance contact, status Completed, and final step additional_contacts_completed.
- **Booking execution history:** 29 runs, 16 SUCCESS, 13 ERROR, 182 operations through 3 December. The 13 errors break down as six Capsule HTTP 400 request/body errors, five Make mapping-shape errors involving object/empty values, and two Capsule HTTP 422 blank optional address/phone errors. The mappings/request bodies were corrected and the final captured submission replay succeeded. These are development iterations, not 13 failed test requirements.
- **Behavioral checks:** 14 functional behaviors now have final expected outcomes in docs/test-matrix.md. These include new-booking paths, existing Finance exact-email resolution, duplicate replay, changed-fingerprint manual review, ambiguous-match manual review, missing-email and over-limit expected rejections, optional blank address/phone omission, empty-contact completion, REPORT, next-year exclusion, and controlled APPLY.
- **Post-event clear-down:** eight execution-history runs succeeded, consuming 97 operations. Synthetic REPORT and controlled APPLY behavior were exercised. The current scenario is on-demand, REPORT-default, and inactive.
- **Combined history:** 37 execution entries, 24 SUCCESS, 13 ERROR, and 279 operations across both scenarios.

#### Remaining production-readiness work

- Booking submission-key lookup currently reads at most 10 records; add pagination or an explicit overflow guard before higher-volume use.
- Clear-down search currently reads page 1 at perPage 100; the operator runbook calls for manual page increments, but no automatic pagination loop is implemented.
- Invalid-input and manual-review paths need clearer submitter/operator acknowledgment or alerting.
- No load/throughput test, customer baseline, before/after labor-time study, cost data, or realized ROI has been measured. The case study contains a task-based scenario estimate and labels it as estimated.
- Both scenarios remain inactive; do not describe this PoC as a production deployment.

### Live blueprint export synchronization — 3 December 2026

- Retrieved the current saved blueprints for Make scenarios `8897639` (Booking Intake) and `8903428` (Post-event clear-down) using the Make scenario readback. Both scenarios are inactive and report `isinvalid: false`.
- Replaced the repository snapshots with the current saved blueprint objects, including their flow, metadata, scheduling, and interface. Booking was last edited at `2026-12-03T10:15:34Z` and has 112 modules; Clear-down was last edited at `2026-12-03T08:18:22Z` and has 8 modules.
- Make structural validation passed for each snapshot's `flow` and `metadata`. This is schema validation only; it does not replace runtime acceptance, which is documented in the test matrix.
- The exported snapshots contain synthetic samples and account-specific connection references. A scan found no bearer token, API key, access token, client secret, password, or Make hook URL. Continue to keep webhook URLs/keys and real customer data out of the public repository.
