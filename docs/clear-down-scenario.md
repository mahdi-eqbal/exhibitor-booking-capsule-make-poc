# Post-event Clear-down Scenario

## Current state

Make scenario `8903428` (`PoC | SOW 2027 | Post-event clear-down`) exists in the private PoC space. It is **inactive** and set to **on-demand**. Its blueprint was structurally validated; it has not been run, and no Capsule records have been changed by this scenario.

This document describes the configured structure and the remaining safety work. It does not claim that report or apply behavior has been verified.

The saved Make blueprint snapshot is available at [`exports/post-event-clear-down.blueprint.json`](../exports/post-event-clear-down.blueprint.json) in the public repository for technical review. It contains account-specific Make connection references, not credentials; remap them before importing into another Make space.

## Flow

1. Search Capsule people with the SOW exhibitor DataTag (`5930992`), requesting their event fields and tags. The request is configured for page `1` with `perPage=100`.
2. Iterate over the returned people.
3. Route each person by whether they have the next-year tag (`5930997`) and by the selected mode:
   - **REPORT, eligible:** read the person when they do not have the next-year tag.
   - **REPORT, excluded:** read the person when they do have the next-year tag.
   - **APPLY, eligible:** send the clear-field update only when the next-year tag is absent.
4. In APPLY mode, read the person back after the update, embedding fields and tags, so a later controlled run can compare cleared and protected values.

The default filter literals select REPORT. The APPLY route is gated: to select APPLY later, change the left-side mode literal from `REPORT` to `APPLY` in all three route filters. The target values on the right stay `REPORT`, `REPORT`, and `APPLY`, respectively. This makes the report branches stop matching when APPLY is selected. The post-update readback is configuration only; it has not been exercised.

## Page-by-page operation

Capsule's filter endpoint supports 1-based `page` values and a maximum `perPage` of 100 ([official filter API documentation](https://developer.capsulecrm.com/v2/operations/Filter)). This scenario is configured for manual page-by-page operation: after each run, inspect the response header `x-pagination-has-more`; if it is `true`, increment the search module's `page` value and run the next page. Stop when it is `false`. There is no automatic pagination loop.

For a complete clear-down, first run and review REPORT for every page. Only after the full report is reviewed should APPLY be selected, then run the same page sequence. The operator must keep the current page number consistent across report and apply runs.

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
- Follow the manual pagination procedure above for every page; the scenario does not advance pages automatically.
- Run REPORT against synthetic records and confirm it changes nothing while listing both eligible and next-year-excluded people.
- Run APPLY only against isolated synthetic records, then use the configured readback to confirm cleared and preserved fields and tags.
- Keep the scenario inactive until these checks pass.

## Acceptance evidence

No REPORT or APPLY acceptance test has been run. The APPLY route now includes a post-update readback module, but it has not been executed. The required before/after checks remain tracked in `test-matrix.md`.

## Safe mode-change checklist

The current scenario description also records this control. The mode is represented by three independent left-side literals, so do not switch only one filter.

- Keep the scenario inactive until a separate execution authorization is given.
- Before any future APPLY operation, complete REPORT for every page and review eligible and next-year-excluded people.
- In the saved blueprint, module 4 is `REPORT - eligible exhibitor`, module 5 is `REPORT - next-year exclusion`, and module 6 is `APPLY only - exclude next-year exhibitors`. Change only the left-side mode literal in all three filters from `REPORT` to `APPLY`; keep their right-side comparison values unchanged.
- Re-read the three filters and confirm the two REPORT routes no longer match while the APPLY route still excludes tag `5930997`.
- After any later authorized operation, restore all three left-side literals to `REPORT` and leave the scenario inactive.

These are configuration instructions only. No scenario run was performed to evaluate them.
