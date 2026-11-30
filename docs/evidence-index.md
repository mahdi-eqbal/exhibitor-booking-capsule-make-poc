# Evidence Index

| ID | Claim | Evidence | Status |
|---|---|---|---|
| E00 | Authoritative business requirements reviewed | PDF “Make build brief exhibitor booking automation”, 5 pages; extracted content reviewed on 2026-11-30 | VERIFIED (source review only) |
| E01 | Loom context reviewed | `KAREN.txt`, complete transcript (173 lines); reviewed on 2026-11-30 | VERIFIED (source review only) |
| E02 | Make personal private space is empty | Make environment and scenario/connection listings, 2026-11-30 | VERIFIED (read-only inspection) |
| E03 | Existing standard team scenarios are unrelated and out of scope | Make team connection/scenario listing, 2026-11-30 | VERIFIED (read-only inspection) |
| E04 | Initial Make inspection found no Capsule connection before setup | Make connection listings for both teams, 2026-11-30; a native Capsule connection was created later in the private space | VERIFIED (historical baseline) |
| E05 | GitHub user login confirmed; target repository was initially absent from the connector's accessible repositories | GitHub connector listing, 2026-11-30; repository access was later granted and verified in E17 | VERIFIED (historical baseline) |
| E06 | Local GitHub CLI token is invalid | `gh auth status`, 2026-11-30 | VERIFIED (local CLI check) |
| E07 | Capsule plugin connected to user's trial account; starter/sample dataset confirmed | Capsule `get_account`, `get_current_user`, `list_boards`, `list_custom_fields`, `list_tags`, `list_projects`, 2026-11-30; UI screenshot showed trial countdown and Remove sample data control | VERIFIED (read-only inspection) |
| E08 | Initial Capsule inspection found no SOW project configuration | One generic Projects board; Industry and Source contact fields; Customer and Sample tags; later SOW setup is recorded in E13-E16 | VERIFIED (historical baseline) |
| E09 | Capsule API supports Bearer auth, project stage assignment, tag/field definitions and project additional parties | Official Capsule API docs, linked from `docs/scope-and-architecture.md` | VERIFIED (documentation review) |
| E10 | Make private space has a Capsule CRM OAuth connection with read/write scope | Make `connections_list` and `connections_get` for connection ID `13525420`, 2026-11-30; successful API execution is recorded in E11 | VERIFIED |
| E11 | Make can execute a read-only Capsule API request through the native connection | Scenario `8896471`, manual execution `c3663a93d0d642478d985e671fe1c2de`; `GET /v2/site`; Make execution `SUCCESS`, module output HTTP `200`, 2026-11-30 | VERIFIED (smoke test) |
| E12 | Initial Capsule project schema was generic and lacked SOW-specific configuration | Capsule API: one `Projects` board, five generic stages, zero project fields, one generic `Sample` project tag; 2026-11-30; subsequent SOW schema setup is recorded in E13-E16 | VERIFIED (historical baseline) |
| E13 | Isolated Make scenario created the synthetic SOW 2027 exhibitor DataTag | Scenario `8896635`; manual execution `c087c4ccddae454c829d3dc363c4071d` succeeded; Capsule readback shows ID `5930992`, `dataTag: true`; 2026-11-30 | VERIFIED |
| E14 | Event/role tags and first booking field are created | Scenario `8896728`; manual execution `6acf8f27723a42be999015098a34a4a0` succeeded (5 operations); Capsule readback confirmed all four tags and field ID `1000237`; 2026-11-30 | VERIFIED |
| E15 | Remaining SOW field definitions and dedicated board are created | Scenario `8896776`; manual execution `0381a04922144d789fc951c53b50284b` succeeded (20 operations); Capsule readback confirmed 16 DataTag fields, four global fields and board ID `77424`; 2026-11-30 | VERIFIED |
| E16 | Required booking stage is created on the new board | Scenario `8896831`; Make manual execution returned `SUCCESS`, Capsule HTTP `201`; Capsule readback confirmed stage ID `381591`, name `Exhibitor completes booking form`, board ID `77424`; 2026-11-30 | VERIFIED |
| E17 | Private GitHub repository is created and accessible to the connected GitHub app | GitHub `get_repo` confirmed `mahdi-eqbal/exhibitor-booking-capsule-make-poc`, private visibility, and push permission after the user updated app repository access; 2026-11-30 | VERIFIED (access) |

No booking or clear-down behavior is yet claimed as implemented or verified.
