# Implementation Notes

## Environment inspection - 30 November 2026

### Make

- Zone: `eu1.make.com`.
- Organization: `My Organization` (`8946179`).
- Personal private space: `My private space` / `Mahdi's space` (`2738748`). It has no scenarios and now contains Make's default AI Provider plus the new Capsule CRM connection.
- Standard team: `My Team` (`2738747`), contains unrelated Airtable, Google, and Zoho connections and existing scenarios. No Capsule connection is present there. Existing scenarios are out of scope and will not be edited.
- On 2026-11-30, the user created a native Make Capsule CRM connection in the private space. Make connection ID `13525420`, account label `Capsule CRM`, username `m.mahdi.eqbal`, authentication type OAuth, granted scope `read write`. No credential value is stored in this repository.
- A smoke-test scenario (`8896471`, currently named `New scenario`) called Capsule's `/v2/site` endpoint through the native Capsule module. Make returned HTTP `200`; the execution record is `SUCCESS` (`c3663a93d0d642478d985e671fe1c2de`). The scenario remains inactive; its 15-minute interval is not running.
- Created a separate on-demand, inactive setup scenario (`8896635`, `PoC | SOW 2027 | Create Exhibitor DataTag`) using the verified Capsule `makeApiCall` module and the existing connection. It is configured to create the party DataTag `PoC | SOW 2027 Exhibitor`. Blueprint and schedule were read back through Make API and confirmed. It has not been run; no new Capsule schema has been created yet. The user must manually select **Run once** in the browser to execute this POST. Do not retry if the first run's outcome is unclear; inspect Make execution history and Capsule tag definitions first.
- The DataTag scenario executed manually with Make status `SUCCESS`; Capsule returned HTTP `201`. A direct Capsule API read confirmed tag ID `5930992`, name `PoC | SOW 2027 Exhibitor`, `dataTag: true`.
- Created a second on-demand, inactive setup scenario (`8896728`, `PoC | SOW 2027 | Create event tags + booking field`) with four event/role tags and the `Booked stand number` field attached to DataTag ID `5930992`. Its blueprint was validated and read back; it has not been run. The Make app-module validation endpoint is unavailable in this connection (`apps:read` scope missing), so module metadata was copied from the successful, existing smoke-test scenario and the overall blueprint was schema-validated.
- Scenario `8896728` executed with five successful operations. Capsule readback confirmed tags `SOW 2027 booked` (5930994), `SOW 2027 Finance contact` (5930995), `SOW 2027 Marketing contact` (5930996), and `SOW 2028 booked` (5930997), plus `Booked stand number` field ID `1000237` on DataTag `5930992`.
- Scenario `8896776` executed with 20 successful operations. Capsule readback confirmed 16 fields under DataTag `5930992`, including `Stand details all correct – ready to invoice`, and four global fields (`OIA membership`, `Capsule ID`, `Booked as`, `Confirmed stand number`). `type of stand` has the current fixture option `Shell scheme`; `OIA membership` has the current fixture option `Non-member`. The dedicated board `SOW exhibitors` was created with ID `77424`. Expand list options when the full form choices are available.
- Scenario `8896831` (`PoC | SOW 2027 | Create booking stage`) was run manually while on-demand/inactive. Make returned `SUCCESS` and Capsule returned HTTP `201`. Capsule readback confirmed stage ID `381591`, name `Exhibitor completes booking form`, on board `SOW exhibitors` (`77424`).
- Do not enter an API token into Client ID or Client Secret fields. The native connection was created using default settings.

### GitHub

- Authenticated GitHub app login: `mahdi-eqbal`.
- User created private repository `mahdi-eqbal/exhibitor-booking-capsule-make-poc` on 2026-11-30. The browser showed the empty repository page and its HTTPS clone URL.
- The connected GitHub integration initially could not see the new repository (`get_repo` returned 404); after the user updated its repository access, `get_repo` confirmed the private repo and admin/push permissions. The repository was empty at first sync.
- Local GitHub CLI authentication is invalid. The project has a clean local `main` branch with the implementation and documentation commits, and the remote contents are being synchronized through the authorized GitHub connector. Do not use or alter an existing repository as a substitute.

### Capsule

- The Capsule CRM plugin is connected to account `Eqbal` (`eqbal.capsulecrm.com`); the visible account UI showed a 14-day trial and the standard welcome/sample-data state.
- Read-only Capsule calls succeeded for account, current user, contact fields/tags, boards, stages, and projects. The only project board is the generic `Projects` board with five generic stages (`Project Brief`, `Planning`, `Delivery`, `Monitor`, `Review`). Project custom fields: none. Project tags: `Sample` only. Contact fields are `Industry` and `Source`; tags are `Customer` and `Sample`, neither a DataTag. The listed projects are Capsule's `[Sample]` records. No SOW-specific board, stage, DataTag, or event fields exist yet.
- Existing sample data was inspected but not changed. No CRM record, tag, board, or field has been created or modified for this PoC yet.
- The Capsule plugin and Make are separate connections. Capsule read access is available through the Capsule plugin; the Make Capsule connection is now present in the private Make space.
- Official Capsule API docs confirm that projects can be created with a stage reference; additional project parties have dedicated endpoints; tags and custom fields/DataTags have definition endpoints. Make's Capsule app also includes a custom API call module for unsupported operations.
- Phase 1 has Capsule read access, successful Make-to-Capsule API execution, the synthetic SOW exhibitor DataTag, four event/role tags, 16 DataTag fields, four global fields, the SOW exhibitors board, and the exact booking stage verified. Do not use Karen's or her client's live Capsule environment.

## Current implementation state

- Source PDF (5 pages, 377 extracted lines) and Loom transcript (173 lines) read completely.
- Source hierarchy and discrepancy documented in `scope-and-architecture.md`.
- A read-only Make API smoke-test scenario exists in the private space; no booking behavior or Capsule test record has been created yet.
- No live WPForms Pro ingress will be claimed; synthetic payload is the approved fallback.
- No Capsule write operation has yet been attempted; account structure discovery is recorded in `docs/evidence-index.md`.
- The Make-to-Capsule native OAuth connection reports read/write scope and has successfully executed a read-only API request. Booking/clear-down behavior remains unimplemented.

## Decisions

1. Use the Make personal private space rather than the standard team to keep the project isolated.
2. Use exact email as the primary identity key. Capsule ID alone never authorizes a record update.
3. Use a durable event-scoped ledger rather than a single last-entry field.
4. Define explicit field allowlists separately for booking and clear-down because their rules differ.
5. Do not infer undocumented Capsule endpoints or stage behavior; verify official documentation and test reads/writes first.
