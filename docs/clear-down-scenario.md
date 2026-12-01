# Post-event Clear-down Scenario

## Current state

Make scenario `8903428` (`PoC | SOW 2027 | Post-event clear-down`) exists in the private PoC space. It is **inactive** and set to **on-demand**. Its blueprint was structurally validated; it has not been run, and no Capsule records have been changed by this scenario.

This document describes the configured structure and the remaining safety work. It does not claim that report or apply behavior has been verified.

## Flow

1. Search Capsule people with the SOW exhibitor DataTag (`5930992`), requesting their event fields and tags. The current request asks for up to 100 records.
2. Iterate over the returned people.
3. Route each person by whether they have the next-year tag (`5930997`) and by the selected mode:
   - **REPORT, eligible:** read the person when they do not have the next-year tag.
   - **REPORT, excluded:** read the person when they do have the next-year tag.
   - **APPLY, eligible:** send the clear-field update only when the next-year tag is absent.

The default filter literals select REPORT. The APPLY route is gated: to select APPLY later, change the left-side mode literal from `REPORT` to `APPLY` in all three route filters. The target values on the right stay `REPORT`, `REPORT`, and `APPLY`, respectively. This makes the report branches stop matching when APPLY is selected.

## Apply allowlist

The configured update touches only the event fields named in the PDF:

| Capsule field ID | Field | Configured clear value |
|---:|---|---|
| 1000237 | Booked stand number | Empty |
| 1000238 | Stand name | Empty |
| 1000239 | Stand width | Empty |
| 1000240 | Stand length | Empty |
| 1000241 | Square metres | Empty |
| 1000242 | Type of stand | Empty |
| 1000243 | Space sub cost | Empty |
| 1000244 | Shell sub cost | Empty |
| 1000245 | Amount to invoice | Empty |
| 1000246 | Booking form completed | `false` |
| 1000247 | Date booking form completed | Empty |
| 1000248 | SOW finance person first name | Empty |
| 1000249 | SOW finance person last name | Empty |
| 1000250 | SOW finance person email | Empty |
| 1000251 | SOW billing address | Empty |
| 1000252 | Stand details all correct - ready to invoice | `false` |

The update deliberately omits `Confirmed stand number` (`1000256`), Capsule ID, Booked as, OIA membership, core contact details, tags, and other event data.

## Remaining before APPLY can be used

- Confirm the exact way Capsule clears text, number, date, and boolean custom fields. The current empty-string and `false` values are configuration choices, not verified behavior.
- Add pagination beyond the current 100-result request before using this with a larger audience.
- Run REPORT against synthetic records and confirm it changes nothing while listing both eligible and next-year-excluded people.
- Run APPLY only against isolated synthetic records, then read them back and confirm all preserved fields and tags.
- Keep the scenario inactive until these checks pass.

## Acceptance evidence

No REPORT or APPLY acceptance test has been run. The required before/after checks remain tracked in `test-matrix.md`.

