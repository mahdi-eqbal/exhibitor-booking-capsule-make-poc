# Event Reuse and Clone Runbook

This runbook describes the current SOW 2027 proof of concept and the checks required before adapting it to another exhibition or Capsule account. The Make blueprints contain event-specific numeric IDs; do not assume those IDs are portable.

## Current PoC reference values

These values identify the current isolated Capsule setup only:

- Event: `SOW`, year `2027`.
- Booker/exhibitor DataTag: `5930992` (`PoC | SOW 2027 Exhibitor`).
- Event tags: `5930994` (`SOW 2027 booked`), `5930995` (Finance), `5930996` (Marketing route used for Marketing/Sales/PR), `5930997` (`SOW 2028 booked`, exclusion tag).
- Project board: `77424` (`SOW exhibitors`); booking stage: `381591` (`Exhibitor completes booking form`).
- Booker fields: DataTag fields `1000237`–`1000252`; global fields include OIA membership `1000253`, Capsule ID `1000254`, Booked as `1000255`.
- Project ledger: Submission Key `1000261`, Payload Fingerprint `1000262`, Processing Status `1000263`, Last Completed Step `1000264`, Last Error `1000265`.

These IDs are account-specific reference values, not a portable configuration block. In a new Capsule account, resolve every field, DataTag, tag, board, and stage by name and record the new IDs before mapping the cloned scenarios.

## Clone checklist

1. Confirm whether Capsule or Transpond owns project creation and post-event clear-down. Keep only the agreed owner for each operation.
2. Create or verify the event DataTag, event and role tags, required contact fields/options, project ledger fields, project board, and initial stage in the target Capsule account.
3. Record the target account's IDs by display name. Never copy the PoC IDs above into a different Capsule account.
4. Clone the booking scenario while inactive. Rebind its Capsule connection and create a new API-key-protected webhook in the target Make team. Keep the webhook URL and API key out of GitHub and screenshots.
5. Update every event-specific value in the clone: event code/year, current and next-year tags, DataTag ID, role-tag IDs, board/stage IDs, custom-field IDs, and project-title convention. Search the whole blueprint for old IDs; updating only the obvious module is insufficient.
6. Confirm the contact and project field option strings match the target Capsule definitions. Confirm the exact-email and Capsule-ID safeguards, sequential webhook processing, idempotency key, fingerprint, retry paths, role routing, and protected-field allowlist remain intact.
7. Clone the clear-down scenario separately if needed. Keep it on-demand and REPORT-default. Update its event tag, next-year exclusion tag, field allowlist, and target Capsule connection. Review all three mode filters together before any authorized APPLY operation.
8. Run the acceptance cases in `test-matrix.md` using synthetic records in the target account. Capture before/after reads for contact fields, tags, project links, ledger state, idempotent replay, and clear-down protected fields.
9. Do not activate a production webhook or run APPLY until the client has approved the mapping, test evidence, and operation ownership. Keep all scenarios inactive after PoC checks.

## Current implementation limit

The PoC currently distributes event IDs and mapping literals across scenario modules; it does not yet provide a single editable configuration module. The checklist makes those dependencies reviewable but does not remove the need to search and update every reference when cloning. Synthetic PoC checks are recorded in the test matrix, but they do not constitute full production acceptance. The current blueprint exports were refreshed from Make on 3 December 2026; verify their date and scenario state again before any later clone. Both scenarios remain inactive.
