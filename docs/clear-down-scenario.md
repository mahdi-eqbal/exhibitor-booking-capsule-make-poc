# Post-event Clear-down Scenario

## Current state — verified 3 December 2026

Make scenario `8903428` (`PoC | SOW 2027 | Post-event clear-down`) is in the private PoC space, **inactive**, and set to **on-demand**. The latest Make readback contains 8 modules and was last edited at `2026-12-03T08:18:22Z`. Execution history through 3 December records 8 successful runs, 0 errors, and 97 operations. Synthetic REPORT routing, the next-year exclusion, and a controlled APPLY were exercised. The scenario was returned to REPORT-default and left inactive.

This is synthetic PoC verification, not production acceptance. REPORT routes read eligible/excluded people but do not generate a consolidated field-by-field proposed-delta report. The controlled APPLY does not replace the still-open complete protected-field before/after regression.

The current saved Make blueprint snapshot is [`exports/post-event-clear-down.blueprint.json`](../exports/post-event-clear-down.blueprint.json). It was refreshed from the live scenario on 3 December and structurally validated. It contains account-specific Make connection references, not credentials; remap them before importing into another Make space.

## Flow

1. Search Capsule people with the SOW exhibitor DataTag (`5930992`), requesting their event fields and tags. The request is configured for page `1` with `perPage=100`.
2. Iterate over the returned people.
3. Module M008 checks the next-year tag (`5930997`) for the exact person ID; the router then evaluates the selected mode:
   - **REPORT, eligible:** read the person when the next-year tag is absent.
   - **REPORT, excluded:** read the person when the next-year tag is present.
   - **APPLY, eligible:** send the clear-field update only when the next-year tag is absent.
4. In APPLY mode, module M007 reads the person back after the update, embedding fields and tags.

The saved filter literals select REPORT. To select APPLY, change the left-side mode literal from `REPORT` to `APPLY` in all three route filters. Keep the right-side comparison values as `REPORT`, `REPORT`, and `APPLY`, respectively. The operator must review all filters together and restore REPORT after a controlled test.

## Page-by-page operation

Capsule's filter endpoint supports 1-based `page` values and a maximum `perPage` of 100 ([official filter API documentation](https://developer.capsulecrm.com/v2/operations/Filter)). This scenario uses manual page-by-page operation: after each run, inspect `x-pagination-has-more`; if it is `true`, increment the search module's `page` value and run the next page. Stop when it is `false`. There is no automatic pagination loop.

The 3 December execution history does not establish a production-volume or multi-page acceptance. For a complete future clear-down, run and review REPORT for every page first. Only after reviewing the full report should an authorized operator select APPLY and repeat the same page sequence. Keep the page number consistent between report and apply runs.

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

## Verification completed

- Synthetic REPORT routing was exercised; the scenario defaults to REPORT.
- The SOW 2028 next-year exclusion route was exercised.
- A controlled APPLY was run against synthetic data; the scenario was restored to REPORT and remains inactive.
- The latest execution-history snapshot is 8 successful runs, 0 errors, and 97 operations.

## Remaining before production use

- Build a consolidated REPORT output showing each eligible/excluded person and exact proposed field deltas; prove REPORT performs zero writes across all pages.
- Confirm and record readback for every allowlisted field type/value and every protected field/tag after APPLY. The existing controlled APPLY is evidence for the exercised fixture only.
- Add automatic pagination or retain an explicitly managed page-by-page operator process with reconciliation controls.
- Obtain client approval for the mapping, operation owner, complete test evidence, and production activation. Keep the scenario inactive until those gates are met.

## Safe mode-change checklist

- Keep the scenario inactive for edits and tests unless an authorized synthetic execution is in progress.
- Before any future APPLY operation, complete REPORT for every page and review eligible and next-year-excluded people.
- In the saved blueprint, M004 is `REPORT - eligible exhibitor`, M005 is `REPORT - next-year exclusion`, and M006 is `APPLY only - exclude next-year exhibitors`. Change only the left-side mode literal in all three filters from `REPORT` to `APPLY`; keep their right-side comparison values unchanged.
- Re-read all three filters and confirm the two REPORT routes no longer match while the APPLY route still excludes tag `5930997`.
- After an authorized controlled operation, restore all three left-side literals to `REPORT` and leave the scenario inactive.

These instructions are operational controls. The successful synthetic checks listed above do not authorize a live customer clear-down.
