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
- Four mutually exclusive end-of-booker-path calls now create the SOW 2027 Capsule project after the selected booker/organisation path completes. Each call uses the matched/created booker as the main party, the `SOW exhibitors` stage `381591`, current Capsule owner `727070`, and a deterministic name containing event, year, stand name, and entry ID. Project ledger fields set composite submission key `1000261`, processing status `1000263` to `Processing`, last step `1000264` to `project_created`, and clear last error `1000265`; fingerprint field `1000262` remains deliberately unmapped until a reproducible payload fingerprint is defined.
- The four calls are configured but have not been executed. Each valid branch has a single terminal project-create call, preserving the project-key duplicate guard at scenario entry. The project response schema exposes project ID/name for later additional-party associations. The project-create mapping is based on the official Capsule Project operation/model; required party, name, stage and owner values are present.
- Four verified Make `builtin:BasicFeeder` Iterator modules now follow the four project-create paths and map the webhook's `additional_contacts` array. Four subsequent read-only searches are guarded to process only nonblank-email contacts with exact role `Finance` or `Marketing`; each exact-email search returns up to ten person matches.
- Each role-matched additional contact follows a guarded branch: zero exact-email matches creates a person and applies SOW DataTag `5930992` plus Finance tag `5930995` or Marketing tag `5930996`; exactly one match adds those tags to the existing person. More than one exact-email result has no matching write route. The created/matched person is then linked to the project via Capsule's documented additional-party endpoint `POST /v2/kases/{projectId}/parties/{partyId}`. New people use their submitted organisation name, falling back to the booker's submitted organisation when absent.
- Additional-contact paths are configured but not executed. A project is currently marked `Processing` at creation; completion-state updates and a designed retry/resume path for failures after project creation are still outstanding. No runtime behavior has been verified, and the scenario remains inactive.
- Neither write call has been executed; this is configuration, not behavioral verification. No fixture has been sent through the scenario after the write modules were configured. The scenario remains inactive, so no automatic processing is occurring.
- Additional contacts, event fields/tags, booking project creation, project ledger writes, and failure/retry completion logic remain to be built.
- A Make blueprint structural schema check passed after the routing and module configuration. This does not validate Capsule payload behavior or Make formula execution.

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
- Make API smoke test and Phase 1 schema setup are verified. The inactive booking scenario now has preflight lookups and guarded booker create/update calls configured, but the full booking flow has not been executed and no booking records have been created.
- No live WPForms Pro ingress will be claimed; synthetic payload is the approved fallback.
- Capsule write operations created the DataTag, event tags, field definitions, board, and stage through isolated on-demand Make scenarios. Remaining booking logic and all clear-down behavior remain unimplemented.

## Decisions

1. Use the Make personal private space rather than the standard team to keep the project isolated.
2. Use exact email as the primary identity key. Capsule ID alone never authorizes a record update.
3. Store the durable event-scoped idempotency receipt on the Capsule project. The Make free-plan data-store allocation is already consumed by an unrelated team store, which remains untouched.
4. Define explicit field allowlists separately for booking and clear-down because their rules differ.
5. Do not infer undocumented Capsule endpoints or stage behavior; verify official documentation and test reads/writes first.

