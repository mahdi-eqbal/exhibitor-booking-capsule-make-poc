# API Notes

Reviewed against the official Capsule API v2 documentation and Make HTTP app documentation on 30 November 2026.

## Capsule

- [Authentication](https://developer.capsulecrm.com/v2/overview/authentication): API v2 calls use a Bearer token in the `Authorization` header. Capsule documents personal tokens for one-off/internal use in **My Preferences  API Authentication Tokens**; OAuth is its preferred approach for apps distributed to users.
- [Party operations](https://developer.capsulecrm.com/v2/operations/Party): parties can be searched/listed and read with fields/tags embedded. Party custom fields require definition IDs; values can be updated with `PUT`. Phone/address list entries can be removed using the documented field-instance deletion semantics, so duplicate prevention must still be handled deliberately.
- Party create accepts an `organisation` reference by ID or name; Capsule documents that a same-name existing organisation is linked, and an absent name is created with the person. Party updates preserve fields omitted from the request. The booking scenario's exact-name lookup and person/org calls are configured around these semantics, but no runtime write has been verified yet.
- [Field value model](https://developer.capsulecrm.com/v2/models/field_value): text/list/date/number/boolean custom fields have distinct JSON value types; dates use `YYYY-MM-DD`, numbers may be strings or numbers, and booleans are JSON booleans. The booking-field mapper follows those types, but remains unexecuted.
- [Make array functions](https://help.make.com/array-functions): `map` can filter a complex array by a property and allowed values; `first` returns the first item. Finance-field expressions select the first contact whose role is `Finance`, falling back to the booker when there is no such contact. This expression has not been runtime-tested.
- [Tag operations](https://developer.capsulecrm.com/v2/operations/Tag): create event tags and DataTags via the tag-definition API. A DataTag is created with `dataTag: true`; field definitions are then created separately.
- [Custom field operations](https://developer.capsulecrm.com/v2/operations/Custom_Field): create field definitions on parties, opportunities, or projects; attach party fields to a DataTag by referencing its tag ID/name.
- [Project operations](https://developer.capsulecrm.com/v2/operations/Project): project creation accepts a `stage` reference; additional project parties have dedicated list/add/remove endpoints. The documentation uses legacy `/kases` paths for Projects.
- The official additional-party operation is `POST /v2/kases/{projectId}/parties/{partyId}` and returns `204`. The inactive booking scenario uses this endpoint after reading the project's existing party list, with a filter to avoid adding an already-linked person. This is configured but not runtime-tested.
- [Project model](https://developer.capsulecrm.com/v2/models/project): project records require a main party and name, with an owner and/or team, and support a stage reference. The inactive booking scenario supplies the booker, configured SOW stage, current Capsule owner, and event-scoped ledger fields. The call is configured but unexecuted.
- The project ledger uses custom fields for the event-scoped submission key, processing status, last completed step, and last error. The inactive Make scenario initializes status to `Completed` when there are no additional contacts and `Processing` otherwise; its final-bundle paths set `Completed` only after checking that the review/error field is blank. Multiple exact person matches leave a review error and prevent completion. These safeguards are configured but have not been runtime-tested.
- [Board operations](https://developer.capsulecrm.com/v2/operations/Board): boards can be listed and created. Board creation/update requires administrator role.
- [Stage operations](https://developer.capsulecrm.com/v2/operations/Stage): stages can be listed/created; stage creation requires administrator role.

## Make

- [HTTP app docs](https://apps.make.com/http): the current HTTP app supports API key credentials stored in the Credentials field/keychain and an HTTP request module with JSON bodies and parsing. For Capsule, configure the API key auth as an Authorization header whose value is `Bearer <token>`; do not hard-code the token into module headers, request bodies, fixtures, or Git.
- Make's help page confirms HTTP is the fallback when a service-specific integration is unavailable: [Connect an application](https://help.make.com/connect-an-application).

## Consequences for this PoC

The connected Capsule plugin is useful for account inspection and selected record operations, but its current toolset does not cover all setup/update/delete operations needed for the exact booking and clear-down rules. The Make HTTP v4 connection should be used for the verified API calls. The user must establish the dedicated Capsule token in Make's credential store; the token must not be transmitted through ChatGPT or committed to this repository.

