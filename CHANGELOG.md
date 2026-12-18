# Changelog

## 2.34.7 — 2026-12-18

Text only: no tool added, removed or changed in shape.

The descriptions of `airport_lookup` and `nearest_airport`, and the README's tool table, now say 86,414 airports. That is
the number of airports in OurAirports' airport file of 5 December 2026, which the API answers from. 2.34.6 said 86,281,
the figure from the 6 November refresh.

The package's description on npm and in the MCP Registry now names its customs duty, tariff and ICS2 tools, which the
package already had. To fit the registries' length limits, other words in both descriptions were shortened.

No input, output or behaviour change. Still 28 tools.

## 2.34.6 — 2026-11-23

Three tools added, one removed from the list: a patch number, but not a text-only release. The package now lists 28
tools.

`eu_tariff_lookup`, `eu_duty_calculator` and `code_list_lookup` join the package. The hosted server has served them since
21 and 23 November 2026, and their names, titles, annotations, descriptions and input schemas here are the hosted
definitions, unchanged. Each answer is the REST API's own (`GET /api/eu-tariff`, `POST /api/eu-duty`,
`GET /api/codes/<list>`), passed through as the hosted tools pass it.

- `eu_tariff_lookup` looks up an EU tariff code: give a CN (8-digit) or TARIC (10-digit) code and `as_of`. It returns
  whether the code exists and is declarable on that date, and every measure that applies by TARIC's cascade from its
  parent lines. Codes, measures and rates only: no goods description is served, and every answer links the Commission's
  TARIC consultation for the code's wording. Answers come from one monthly TARIC extraction, and `as_of` must be its
  reference date.
- `eu_duty_calculator` computes EU import duty from TARIC for a declarable 10-digit code, `as_of`, `origin` and
  `customs_value` in EUR. Every measure on the code for that origin gets a state: `computed`, `insufficient_data` or
  `not_applicable`. Third-country duty comes first; each other rate is its own line saying what it requires; there is no
  total. No VAT, excise or currency conversion.
- `code_list_lookup` looks up a code in a published code list: HMRC CDS requested and previous procedure codes (DE 1/10)
  and additional procedure codes (DE 1/11), for imports and exports. With `code` it returns the code's name as
  published, its heading, its status and the list's edition; with `q` it searches one list; with neither, it returns the
  list itself, paged. Called without `list`, the package reads the API's index of the lists.

`get_subscribe_link` is no longer listed, as on the hosted server; a call to it is now an unknown tool. The pricing link
still travels in every rate-limit answer (`upgrade_url`). No other tool's definition, input or answer changed.

## 2.34.5 — 2026-11-21

The `ics2_check` description now says that the European Commission's whitelist of accepted goods descriptions (ICS2
Common Repository, from 17 November 2026) is applied first: a whole description that is a whitelist entry is not flagged,
even when it contains a stop-word, and the answer carries `whitelist_match` naming the entry and the stop words it
contains. The hosted answer has done so since 20 November 2026; this package passes that answer through, so only the
description was behind.

No input, output or behaviour change. Still 26 tools.

## 2.34.4 — 2026-11-14

Some facts that 2.34.3 moved out of the tool definitions are back in them, in their 2.34.2 words. An agent needs to read
each one before it calls the tool, and the hosted server's `tools/list` is checked for each one. `adr_lookup` opens with its
2.34.2 first sentence again (all 20 Table A columns, tank codes, carriage provisions, resolved_codes) and carries the
editions paragraph again (edition and as_of, and adr_edition on the answer). `adr_exemption_calculator` says again that an
ID-prefixed line without the ICAO limited-quantity statement is BLOCKED (items[].entry_required true), and what basis_until
is. `hs_code_lookup` names again the HS 2022 descriptions it searches (UN Comtrade H6) and HMRC's everyday-goods fallback
("laptop" finds 847130). `validate` names again the shared AWB prefix example (020: Lufthansa and Lufthansa Cargo). In
`nearest_airport`, the scheduled-service default reads "are ranked — never a heliport or a closed field" again. The
unknown-field sentence is back on `adr_exemption_calculator`, `adr_lq_eq_check` and `shipment_summary`, and the rate-limit
sentence (reset_at) is back on the 25 tools that carried it. The server's `instructions` still state both sentences once.

The airports count is back in `nearest_airport` and `airport_lookup`, and in the README's tool table, as 86,281. That is the
number of airports in the OurAirports refresh of 6 November 2026. 2.34.2 said 86,248, the figure from the 30 October
refresh.

The list is now 58,408 tokens (cl100k), up from 57,444 in 2.34.3. The part an agent reads to choose and call a tool is
15,710 tokens, up from 14,746. The output schemas are unchanged at 42,438. The 2.34.3 entry gave `adr_consignment_check`
as 10,675 tokens, which is 10 tokens low: the released 2.34.3 measures 10,685 (2.34.4: 10,703).

No input, output or behaviour change. Still 26 tools.

## 2.34.3 — 2026-11-14

The tool definitions are lighter. Measured over stdio with the cl100k tokenizer, the whole `tools/list` (26 tools: names,
titles, annotations, descriptions, input and output schemas) is down from 79,445 to 57,444 tokens, and the part an agent
reads to choose and call a tool (names, titles, descriptions, input schemas, annotations) from 31,636 to 14,746. The
heaviest tool, `adr_consignment_check`, is down from 14,451 to 10,675; `adr_exemption_calculator` from 6,745 to 3,563.

Each description now says what the tool is for, when to use it and which sibling to use instead, the behaviour that
changes a call, and its limitation sentence; lists of returned fields left the descriptions, because the typed output
schema already states them. Input field texts are one line each. The output schemas keep every type and lose their
per-field prose.

The rules every tool shared are now said once, in the server's `instructions` (sent on `initialize`, 398 tokens), and in
the README's "Rules every tool shares": the response envelope, the field casing of the hosted endpoint, the rate-limit
sentence, the unknown-field refusal, the ADR edition rule, the `fu_id` identifiers, list paging, batch arguments and the
consignment object. Each ADR-reading tool keeps one sentence on the edition default.

No input, output or behaviour change: every input key, type, enum, default, bound and required-ness is identical (the
input schemas are byte-identical once their descriptions are removed), every answer is the same, and the names, titles
and annotations are unchanged. Still 26 tools.

## 2.34.2 — 2026-11-13

A description-and-README patch. `hs_code_lookup` said it searched 6,940 HS 2022 codes; the dataset behind it
(freightutils.com `lib/data/hs-codes.json`, unchanged since 24 July 2026) holds 6,937 rows, one of which is `TOTAL`
("Total of all HS2022 commodities"), an aggregate row and not a code. Counted from the data: 96 chapters, 1,228
headings and 5,612 subheadings, 6,936 codes. The description and the README's tool table now say 6,936 with that
breakdown; the old figure matched neither the rows nor the codes. The WCO's own pages
(wcoomd.org "What is the Harmonized System" and "HS Nomenclature 2022 edition") were read and give no
chapter / heading / subheading count for HS 2022 — only "more than 5,000 commodity groups; each identified by a six
digit code" — so the figure rests on the dataset's own count. The README's consignment-check summary no longer says
plates and placards, vehicle equipment, driver training and packaging codes are not checked: it now says what the
2.31.0 and 2.32.0 notes say — the vehicle side (5.3, 8.1, 8.2) from 2.31.0, the UN packaging mark (6.1.3.1) from
2.32.0, and that the packaging kind against the packing instruction is not checked. The npm package description was
299 characters and the registry cut it at 255 mid-word; it is now 247 characters, whole sentences, the same claims.
No schema, input or output change. Still 26 tools.

## 2.34.1 — 2026-11-06

A description patch: `hs_code_lookup` now says how the API's free-text search answers since freightutils.com run C1.
The search matches whole words only (a word inside a longer word, such as "charger" in "dischargers", never matches);
when the HS text holds the word only weakly, the UK Trade Tariff search references are asked as well and their answer is
served ("charger" → heading 8504, "trainers" → chapter 64); when neither has a confident match the answer is count 0 with
an empty `results[]`, the NO_MATCH warning naming any weak candidates. No schema, input or output change: the
calculators' new `_meta.upstream` (run C1) is the optional, open object 2.34.0 already types on every tool's envelope.
Still 26 tools.

## 2.34.0 — 2026-11-06

Types the upstream state the API has put on every answer drawn from a served dataset since 6 Nov 2026 (freightutils.com
run 0.2b). 2.33.0 already passed it through untyped under `_meta` — nothing was refused — but its schema did not show it.
A minor: one optional field is added to the envelope's `_meta`; nothing is removed and nothing a 2.33.0 caller sends or
receives is refused.

### Added

- `_meta.upstream { state, stale, state_read_at, datasets: { <dataset id>: { state, kind, last_success, window_days, stale,
  reason? } } }` on the envelope, optional, every object passthrough. `state` is one of `in_step`, `changed_upstream`,
  `schema_drift`, `unreachable`, `window_missed`, `unknown` (the state could not be read — never in step); `stale` is
  true only when a dataset missed its upstream check window, and the answer is still the last verified edition held. It
  says whether the upstream was checked inside its window, not that an answer is right.
- `test-fixtures/recorded-2.34.0.json`: answers recorded on production (keyed, envelope 1.2), one per watched dataset
  family, each driven through the real server and the validating client; a synthetic `window_missed` and `unknown` answer
  validate; the 2.33.0 recordings (before the state existed) still validate.

The package never sends `?if_stale=refuse`, so it never receives the API's opt-in HTTP 424. Still 26 tools.

## 2.33.0 — 2026-11-06

Types the stable identifiers the API has put on every record since 6 Nov 2026 (freightutils.com run 0.1b): each record
of the fifteen record tools carries `fu_id`, and `fu_version_id` where the dataset has editions; an answer whose records
carry them has `_meta.ids`. 2.32.0 already passed all three through untyped — nothing was refused — but its schemas did
not show them, so an agent reading `tools/list` could not learn that a record has a join key. A minor: fields are added
to the output schemas and `resolve_reference` accepts longer input; nothing is removed and nothing a 2.32.0 caller sends
or receives is refused.

### Added

- `fu_id` (`fu:<namespace>:<key>`, the same across editions) and `fu_version_id` (`fu_id@<edition>`) declared as
  optional strings on every record: `adr_lookup` results[] and resolved_codes[]; `adr_lq_eq_check` items[] (and their
  equivalent_variants[]) and candidates[]; `adr_consignment_check` exemption_1_1_3_6.engine.items[] and
  transport_document.lines[].candidates[] (and their equivalent_variants[]); `hs_code_lookup` (the code answer, its
  ancestors[] / children[], search results[]); `unlocode_lookup`, `incoterms_lookup` and `container_lookup` (the record
  answer, and list results[]); `airport_lookup` / `nearest_airport` results[]; `airline_lookup` results[];
  `uld_lookup` / `vehicle_lookup` result and results[]; `resolve_reference` candidates[].record (and its variants[]);
  `ics2_check` flagged[]; `emissions_calculator` factor. Airlines, ULDs, containers and vehicles have no editions, so
  their records carry `fu_id` only. Every record schema stays passthrough and both fields are optional, so a record
  without them (an answer from an older deploy) still validates.
- `_meta.ids { scheme, pattern }` on the envelope: scheme 1, pattern `fu:<namespace>:<segment>[:<segment>…][@<edition>]`.
- One clause at the end of the fifteen record tools' descriptions, the same words on each: "Each record carries fu_id, a
  stable FreightUtils identifier (and fu_version_id where the dataset has editions); resolve_reference resolves one to
  exactly its record."
- `test-fixtures/recorded-2.33.0.json`: seventeen answers recorded on production through this package's server, one per
  namespace (ADR rows, ADR codes, LQ items, a consignment check's engine items, HS, UN/LOCODE, airports, airlines, ULD,
  containers, vehicles, Incoterms, three resolve candidates, ICS2, an emission factor); each parsed on the typed branch,
  and again with the identifiers removed. The 2.25.0, 2.27.0 and 2.30.0 recordings (before the identifiers) still parse
  typed.

### Changed

- `resolve_reference` `q`: an fu: identifier (the `fu_id` or `fu_version_id` of any record) may be up to 200 characters
  and resolves to exactly its one record or to none, as the hosted tool already does; every other identifier keeps the
  32-character limit. The description says so.

## 2.32.0 — 2026-11-05

Mirrors build 2d of the website's POST /api/adr/consignment-check: `adr_consignment_check` now reads the UN packaging
mark of each line (ADR 6.1.3.1) and leaves a limited / excepted quantity line whose stated regime is met out of the
1.1.3.6 total (ADR 1.1.3.6.5). Nothing removed, no default changed — every 2.31.0 argument and answer field still
validates. A minor: one optional input and one typed result block are added, and the server's answers moved in four
places stated below; nothing a 2.31.0 caller sends is refused.

### Added

- Input `lines[].packages.un_mark` (string, 1–80 characters, strict like every other key): the UN packaging mark as
  printed, e.g. `UN 4G/Y145/S/02/NL/VL823`, described in the order of 6.1.3.1 (a) to (g).
- Typed result block `packaging_code_validity {verdict, basis, lines[] {line_index, un_number, verdict, mark, field,
  parsed, reason, notes}, notes}`: the mark read field by field ((a) symbol, (b) the 6.1.2.7 code, (c) the X / Y / Z
  letter and the density or gross mass, (d) S or the test pressure, (e) year, (f) State, (g) maker) and its letter held
  against the line's packing group. Malformed, or a letter that does not cover the packing group → fail with the field
  named; no mark → conditional; a line within its stated LQ / EQ regime without a mark → not_applicable; a Class 7
  package or a Class 2 gas in P200 / P203 receptacles → not_applicable (marked under 6.4 / 6.2), other Class 2 →
  not_assessed; an ID line → insufficient_data; a row without a packing group, or an IBC / large-packaging mark →
  conditional (not read).
- `exemption_1_1_3_6.engine.excluded_lines` named in the description ({line_index, un_number, regime, reason}; the
  engine block stays an open record). `transport_document.lines[].entry` (null where no entry is written) typed.
- `test-fixtures/recorded-2.32.0.json`: eight build 2d answers recorded on production plus the six 2.31.0 vehicle-side
  requests re-sent (every one moved: the packaging check now answers).

### Changed (the server's answer, mirrored here)

- `packaging_code_validity` is a real check: it no longer answers `not_in_this_version`. A load that passed with every
  vehicle-side input now reads `conditional` until its packages' marks are sent.
- 1.1.3.6.5: a line that states `inner_packaging.regime` and meets it is not counted in the 1.1.3.6 total; a line that
  states no regime is still counted; a load whose every line is so excluded is exempt on 0 points.
- The transport document: a generic or N.O.S. entry assigned SP 274 or 318 is `conditional` until its technical name is
  added (3.1.2.8.1); a CARRIAGE PROHIBITED line gets no entry (it wrote one before); an ID line without the ICAO
  limited-quantity statement leaves the document `insufficient_data` (no Table A row).
- The description's Limitations no longer say packaging codes are not checked; they say what the mark check does not do
  (the packaging kind against the packing instruction, IBC / large-packaging marks, a row without a packing group).

## 2.31.0 — 2026-11-05

Mirrors build 2c and run 2x of the website's POST /api/adr/consignment-check: `adr_consignment_check` now answers the
vehicle side — orange-coloured plates and placards (ADR 5.3), the documents, fire extinguishers and equipment of 8.1, and
driver training (8.2) — and says which rules it answered under (`result.regime`). Nothing removed, no default changed —
every 2.30.0 argument and answer field still validates.

Why a minor release: new optional input fields (and a new optional `crew` object), three new typed answer blocks and a
new typed `regime` field. One answer reading changed (below, under Changed) — the server's, mirrored here, not a schema
break: every value it now returns was already a declared verdict.

### Added

- `adr_consignment_check` inputs (all optional, strict): `vehicle.fire_extinguishers_kg` (number[]), `vehicle.orange_plates_displayed`,
  `vehicle.placards_displayed`, `vehicle.instructions_in_writing` (booleans), `vehicle.equipment_8_1_5` (the 8.1.5 items by name),
  and a top-level `crew { adr_training_certificate, specialisations (class_1 | class_7 | tanks), photo_identification, awareness_training_1_3 }`.
- Typed result blocks `placards_and_plates_5_3`, `equipment_8_1`, `driver_training_8_2`: each lists `requirements[]`
  (`applies` true | false | "under_relief_only" | "conditional", the rule quoted, `source_ref`) and the outcome of each
  against its input (pass | fail | conditional | unanswered | not_required).
- Typed: `result.regime` ("1.1.3.6" | "full_adr" | "undetermined"; null without dangerous goods) and the per-line
  `verdict` of `limited_quantities` / `excepted_quantities` (tolerant, like every result field).

### Changed

- **The verdict for a relief that does not apply is `not_applicable`, not `fail`** (website run 2x). A load outside
  1.1.3.6 answers `exemption_1_1_3_6: not_applicable` — the full requirements apply and the other checks answer for a
  fully regulated load — where it answered `fail`; a line with no stated `inner_packaging.regime` that fits neither LQ
  nor EQ is `not_applicable` on both quantity checks. `not_applicable` does not change the status, so such a load now
  reads `pass` / `conditional` with `regime: "full_adr"` where it read `fail`. A stated regime that is missed, and a
  CARRIAGE PROHIBITED entry, still fail.
- The description: Returns names the three blocks and `regime`; Behavior describes the requirement-list reading, the
  1.1.3.6.2 answers and what `fail` / `not_applicable` / `regime` mean; Limitations: packaging codes (build 2d) remain,
  without the vehicle-side inputs a dangerous-goods load is conditional, and the vehicle side does not assess the Part 9
  vehicle approval, the 5.3.3 elevated temperature mark or handling and stowage (7.5.7). The `inner_packaging.regime`
  input text says the new reading.
- `vehicle.max_mass_t` is described as the transport unit's maximum permissible mass (the 8.1.4.1 band, 3.4.13).

## 2.30.0 — 2026-11-05

Mirrors build 2b of the website's POST /api/adr/consignment-check: `adr_consignment_check` now checks mixed loading.
Additive: nothing removed, no default changed — every 2.29.0 argument and answer field still validates.

Why a minor release: a new optional input field and a new typed answer block.

### Added

- `adr_consignment_check` input: `vehicle.foodstuffs_carried` (boolean, optional) — foodstuffs, other articles of
  consumption or animal feeds carried in the same vehicle or container (ADR 7.5.4, read for goods with CV28).
- `adr_consignment_check` result: the typed `mixed_loading_7_5_2` block — `verdict`, `basis`, `lines[]` (labels,
  classification code, compatibility group), `pairs[]` and `class_1.pairs[]` (`permitted` true | false | "conditional",
  the deciding `cell`, the quoted `note`, `source_ref`), `foodstuffs` (`engaged`, `lines[]`, `input`, `verdict`),
  `conditions[]`, `needs_info[]`, `notes[]`. Proved by `test-fixtures/recorded-2.30.0.json` (six answers recorded on the
  website's build-2b preview, keyed, synthetic check_ids) through the typed branch.

### Changed

- The description says mixed loading is checked; its Limitations name what is left (5.3, 8.1, 8.2.1 in build 2c;
  packaging codes in build 2d) and the foodstuffs input. The `vehicle` argument's description says only
  `foodstuffs_carried` is read.
- Nothing removed, no default changed: every 2.29.0 argument and answer field still validates.

## 2.29.0 — 2026-11-05

Mirrors the website's new check, POST /api/adr/consignment-check (freightutils.com build 2a), and types two
calculator fields the API has served since 4 November (T2b-3). Additive: one new tool, nothing removed, no default
changed — every 2.28.0 argument and answer field still validates. The hosted endpoint gains the tool with the
website's pin of this release.

Why a minor release: a new tool.

### Added

- **`adr_consignment_check`** — one call on the consignment object (`lines[]`, `journey`, `vehicle`, `options`,
  with `edition` / `as_of` beside it; `journey.date` is the default `as_of`): the 1.1.3.6 verdict (the
  `adr_exemption_calculator` answer, whole), the limited / excepted quantity check of each line with
  `inner_packaging` (the `adr_lq_eq_check` answer), the whole-load tunnel code against `journey.tunnels_on_route`
  with and without the 1.1.3.6 relief (ADR 8.6.3 / 8.6.4), and the 5.4.1.1.1 transport-document entries. Answers
  `status` (`pass` | `fail` | `conditional` | `insufficient_data`), `missing_inputs[]` ({ name, check, what })
  and `checks_performed[]` (verdict, edition, as_of, basis, citations with the ADR section and PDF page). Strict
  input (an unknown key is a tool error naming it); every answer field typed, loose where the website's shape may grow.
  A keyed call carries `_meta.check_id`; without a key, `_meta.receipt` (the hash, nothing stored).
- Scope `dg` (`--scope dg` / `FREIGHTUTILS_SCOPE=dg`) and the default list include it.
- **`adr_exemption_calculator`** types `strict_adr_2027.entry_deleted` (boolean), `deleted_un_numbers` and `message`,
  and `items[].edition_basis` (`"2025"` | `"2027"`). An ADR 2027 call for a line whose entry is deleted in ADR 2027
  (e.g. UN 2941) on a stated `as_of` from 2027-01-01 to 2027-06-30 is answered on ADR 2025 under 1.6.1.1, every line
  `edition_basis: "2025"`, the strict block's four figures null; outside that window the call is refused as before.
  The description's ADR 2027 paragraph and Returns line name them. Proved by a recorded production answer (cc-032:
  UN 2941, 100 L, exempt 300 on 1.6.1.1) parsed through the typed result branch.

### Changed

- Nothing removed, no default changed.

## 2.28.0 — 2026-11-04

Mirrors the website's 4 Nov calculator changes (freightutils.com #328) and its ADR code registry statuses
(#329), in lock-step with the hosted endpoint, and types the receipt reason the website's free-key receipt
allowance will send. Additive: new optional arguments and typed answer fields, nothing removed — every 2.27.0
argument and answer field still validates.

Why a minor release: new documented arguments and answer fields. The engine changes are on the API already, so the
package's answers had followed; until this release a nil line's `EXCLUDED_NIL` state and the new fields were
untyped, an item quantity of 0 and `icao_limited_quantity` were refused by the client before they reached the API.

### Added

- **`adr_exemption_calculator`** — `icao_limited_quantity` (boolean, optional, top level for one substance or on
  each item): on an ID-prefixed line it states that the packages are limited quantities to the ICAO Technical
  Instructions, and only then is the line counted out of 1.1.3.6 (`AIR_ONLY_ID`); without it the ID line is
  `BLOCKED` (`items[].entry_required`). On a UN-numbered line the API answers 400. GET cannot carry it, so a
  single-substance call that sends it goes as a one-item POST.
- **`adr_exemption_calculator`** — an item quantity of 0 (the goods are not carried): state `EXCLUDED_NIL`,
  `items[].nil_quantity`, the line named in a warning; a load of nothing but zeros is refused.
- **`adr_exemption_calculator`** — answer fields typed: `items[].state` gains `EXCLUDED_NIL`;
  `items[].entry_required`, `items[].icao_limited_quantity`, `items[].nil_quantity`, `items[].upper_bound_gross`;
  `figure_basis` (`upper_bound_gross` — a gross mass on an entry counted by mass, an upper bound of the net mass,
  used only when the load clears on it); on ADR 2027 answers `basis` (`adr_2027` / `1.6.1.61` / `1.6.1.1`),
  `basis_until`, `strict_adr_2027`, `transitional_1_6_1_1`, and `transitional_1_6_1_61` (previously passthrough).
  ADR 2027 applies from 1 January 2027; a transitional basis is headlined only on a stated `as_of` from that date.
- **`adr_lookup`** — `verification_status` on `resolved_codes[]` and `statements[]` typed as the registry serves
  it: `paraphrase_unreviewed`, `machine_reviewed`, `contested`, `owner_reviewed`, `dg_reviewed`, `needs_fix`,
  `verified`; the description names each.
- **Envelope** — `_meta.receipt.reason` may be `"quota"` beside `"key_required"`: the key's daily stored-receipt
  allowance for the day is used up; the answer is unchanged and nothing is stored (#34).
- Tests: production answers recorded on 2026-11-04 (`test-fixtures/recorded-2.28.0.json`) driven through the
  validating SDK client and parsed through the typed result schema.

### Changed

- The `adr_exemption_calculator` description's Routing, gross-figure and ADR 2027 paragraphs say what the API now
  answers; the `basis` argument's description names the gross upper bound.

## 2.27.0 — 2026-10-31

The npm mirror of freightutils.com Run A2 (airline record v2, the OurAirports refresh, structured failure
reasons), in lock-step with the hosted endpoint. Additive: one new optional argument, new typed answer fields,
nothing removed or loosened — every 2.26.0 argument and answer field still validates.

Why a minor release: new documented arguments and answer fields, nothing removed. The one default that changed —
`nearest_airport`'s filter — changed on the hosted server and the REST API with freightutils.com #320 on
30 October 2026; the package forwards to that API, so its answers had already followed. This release makes the
package say so, send `include_all`, and type the answer.

### Added

- **`airline_lookup`** — the record v2 fields typed: `prefix_shared` and `prefix_holders` on every record with an
  AWB prefix; on cargo records `operational_status` (`active` / `ceased` / `unknown`) with
  `operational_status_basis` (`carrier_published`, `faa_designator_current`, `domain_fetch_check`,
  `wikidata_dissolved`), `restrictions[]` (EU Air Safety List / UK Air Safety List entries: list, annex, scope,
  regulation and date, source, sha256, match basis), carrier-published `cargo_website`,
  `tracking_url_template`, `dg_acceptance_url`, `code_history[]` and `chargeable_weight_ref`.
- **`nearest_airport`** — `include_all` (boolean, optional, forwarded only when true). The API now ranks, by
  default, airports with scheduled airline service and an IATA code (no heliports); `include_all: true`
  restores every type except closed fields. `distance_basis` (`great_circle`), `filter` and
  `filter_description` typed on the answer.
- **Airport records** (`airport_lookup`, `nearest_airport`) — `icao_code`, `scheduled_service`, `iso_region`,
  `gps_code`, `keywords` typed (the OurAirports refresh of 2026-10-30).
- **`validate`** — `failure { reason, message, expected_format, example }` on a hit with `valid: false`
  (`INVALID_CHECK_DIGIT`, `WRONG_LENGTH`, `BAD_CHARSET`; `UNSUPPORTED_TYPE` on the REST refusal); an AWB's
  `details.airline_failure` (`UNKNOWN_PREFIX` / `AMBIGUOUS`) rides in `details`, already open.
- **`resolve_reference`** — `validation { type, valid, failure? }` when the query is an AWB, container or IMO
  number (the API now resolves 11-digit AWB numbers and IMO numbers), and `failure` (`NO_MATCH` / `AMBIGUOUS`,
  `candidate_types`).
- Tests: production answers recorded on 2026-10-31 (`test-fixtures/recorded-2.27.0.json`) driven through the
  validating SDK client.

### Changed

- **`nearest_airport`** answers airports with scheduled airline service and an IATA code by default (no
  heliports, no closed fields); `include_all: true` restores every type, and a `type` filter keeps the earlier
  behaviour. The hosted server and the REST API changed the same way on 30 October 2026 (freightutils.com #320).
- Descriptions: `airport_lookup` and `nearest_airport` count 86,248 airports; `nearest_airport` names the
  default filter and `include_all`; `airline_lookup` names the record v2 fields. The hosted server takes its
  descriptions from the installed package, so they reach the hosted endpoint when this version is pinned there.
- README: the airline record's operational status, shared prefixes and air-safety-list flags (a flag with its
  source, not a legal determination); the `nearest_airport` default, `include_all` and `distance_basis`; failure
  reasons on `validate` and `resolve_reference`; 86,248 airports.

## 2.26.0 — 2026-10-30

The npm mirror of freightutils.com Build 1 (ADR editions) and Run R7 (check receipts need an API key), in
lock-step with the hosted endpoint. A minor release: new documented arguments and answer fields, nothing
removed, no default changed — every 2.25.0 argument and answer field still validates. ADR 2027 is accepted and
applies from 1 January 2027.

### Added

- **`edition` and `as_of` on the five tools that read ADR data** — `adr_lookup`, `adr_exemption_calculator`,
  `adr_lq_eq_check`, `consignment_calculator`, `shipment_summary`. `edition` is `"2025"` or `"2027"` and wins;
  otherwise `as_of` (YYYY-MM-DD, default today, UTC) picks the edition by the legal timeline: ADR 2025 before
  2027-01-01; ADR 2027 from then, with an `EDITION_TRANSITIONAL` notice while ADR 2025 may still be applied
  (until 2027-06-30, 1.6.1.1); ADR 2027 only from 2027-07-01 (`edition: "2025"` → `EDITION_UNSUPPORTED`). An
  ADR 2027 answer for a date before 2027-01-01 says it is not yet applicable (`EDITION_NOT_YET_APPLICABLE`).
  Both are forwarded to the API unchanged; nothing sent, nothing forwarded.
- **The ADR 2027 answer fields validate through the outputSchema:** `adr_edition` (the edition, the date, what
  chose it), `transitional_1_6_1_61` on the 1.1.3.6 answer and on the shipment summary's `adrFlags` (the ADR 2025
  note-a basis for UN 0081, 0082, 0084, 0241, 0331, 0332, 0482, 1005, 1017, beside the ADR 2027 verdict, until
  2030-12-31), `transitional_notes[]` on an ADR 2027 lookup of UN 2372 (1.6.3.64 / 1.6.4.70), and
  `amended_in_2027` on the code meanings ADR 2027 amends.
- **The three edition codes** — `EDITION_NOT_YET_APPLICABLE`, `EDITION_TRANSITIONAL` (warnings) and
  `EDITION_UNSUPPORTED` (a blocking error, status `unsupported`) — on the envelope's `warnings` /
  `blocking_errors`.
- **`_meta.receipt`** typed in the envelope outputSchema: a check called without an API key answers with
  `stored: false`, `reason: "key_required"`, `schema_version`, `receipt_hash`, `created_at`, `tool`, `inputs`,
  `dataset_version`, `engine_version` and `result` — the hashed fields the answer does not otherwise carry, so
  the hash recomputes from the answer alone. `_meta` stays passthrough; nothing loosened.
- Tests: production answers recorded on 2026-10-30 (`edition: "2027"` adr_lookup UN 2956, the keyed 2027
  exemption check of UN 1005 25 kg with `transitional_1_6_1_61`, an `as_of` answer with `EDITION_TRANSITIONAL`)
  beside the recorded anonymous R7 answer.

### Changed

- The five descriptions name `edition` and `as_of`. The hosted server takes its descriptions from the installed
  package, so they reach the hosted endpoint when this version is pinned there.
- **Check receipts are stored for keyed calls only** (freightutils.com Run R7, 2026-10-30): a receipt is stored
  only for a call made with an API key — a free key is enough. Without one, the answer carries `_meta.receipt`
  and no `check_id`; nothing is stored. Verifying a receipt by id needs no plan and no payment.
- README: the ADR editions, the receipts rule, "What's new in 2.26.0".

## 2.25.0 — 2026-10-29

The npm mirror of freightutils.com builds 0B, G1 and R6, in lock-step with the hosted endpoint. A minor release:
new documented fields and arguments, nothing removed — every 2.24.0 call answers as before.

### Added

- **Scoped manifests.** `--scope dg | customs | ops` (or `FREIGHTUTILS_SCOPE`) serves only that scope's tools
  (5 / 5 / 17), as the hosted `/api/mcp/<scope>`; the default `all` (25 tools) is unchanged. An unknown scope
  stops the server with an error.
- **resolve_reference decodes ADR Table A codes** — fourteen grammars: `TU9` → its record, meaning, section and
  review status; a well-formed code no Table A row carries (`P999`) is `pattern_only`; `336` is both a special
  provision and a hazard identification number, and both candidates come back.
- **Every executed check names its edition.** The six checks answer `edition` + `as_of` for the dataset they read
  (ADR 2025 with its dates, the UK Trade Tariff live, the ICS2 stop-word list version), or `edition: null` with
  `_meta.edition_basis` "no regulatory dataset read" (typed; 2.24.0's passthrough `_meta` already accepted it).
- **The consignment object.** `consignment_calculator`, `shipment_summary` and `adr_exemption_calculator` take a
  `consignment` argument (https://www.freightutils.com/schema/consignment-object.v1.json) instead of their own
  inputs; the API maps it onto the tool's request and answers as that request would. `validate` takes
  `type: "consignment"`.
- **Check receipts.** The six check tools' answers carry `_meta.check_id` and `_meta.receipt_url` (typed in the
  envelope schema; 2.24.0's passthrough `_meta` already accepted them). The receipt is at
  `GET /api/receipts/{check_id}` for 90 days.
- **The exemption verdict basis.** `adr_exemption_calculator` results carry `resolved_subtotal_points`,
  `threshold_exceeded_by_resolved_items`, `verdict_basis` and `unresolved_item_indexes`.
- **Batch inputs.** `adr_lookup` `un_numbers[]`, `unlocode_lookup` / `airport_lookup` / `airline_lookup` /
  `hs_code_lookup` `codes[]` (≤ 50) and `uk_duty_calculator` `lines[]` (≤ 10): `results[]` in input order, each
  with its own status. One call against the daily limit, N against the Pro monthly allowance.
- **Scopes.** `--scope dg | customs | ops` (or `FREIGHTUTILS_SCOPE`) serves only that scope's tools, as the hosted
  `/api/mcp/<scope>`; the default `all` is unchanged.
- **What each ADR code means** (mirrors freightutils.com G1, the ADR code registry). `adr_lookup` takes
  `include_codes` (`none` | `compact` | `full`) and its outputSchema types `resolved_codes[]` — one entry per code in
  Table A columns (5)–(20) with its summary, section, `verification_status` and url. The API answers it by default
  (compact) for a UN number; this package passes `include_codes` only when given. The meanings are FreightUtils'
  paraphrases of ADR 2025, not yet reviewed, and say so.
- **Plain-word statements.** `adr_lookup` `include_statements: true` adds `statements[]` to every row (tunnel,
  transport category, labels, packing, tanks, carriage), each with basis, codes and `verification_status`.

### Changed

- `adr_lookup` description: the lead sentence names all 20 Table A columns and `resolved_codes`.
- `resolve_reference` description: names the ADR Table A code families and the `TU9` example.
- `adr_lookup` `resolved_codes` (freightutils.com R6): served once per answer, beside `results[]` — one entry per
  distinct code with `columns` and `rows` (the `results[]` indexes that carry it); compact leaves out `url` (the
  page is https://www.freightutils.com/adr/codes/{family}/{code}), `full` keeps it. The outputSchema and the
  description follow; rows keep the Table A code strings.
- README: receipts, batch inputs, `resolved_codes` / `include_codes` and the scoped tool lists.

## 2.24.0 — 2026-10-29

### Added

- **Every tool answers with response envelope 1.2.** The package requests `?envelope=1.2` (was 1.1), so
  `structuredContent` carries four more fields beside `ok`: `status` (`ok`, `partial`, `not_found`, `ambiguous`,
  `unsupported`), `missing_inputs`, `edition` (`{name, applies_from, may_apply_until}`, or null for a computed or
  live answer) and `as_of`. An anonymous answer also carries `_meta.identify`, exactly as the API serves it. The
  fields are additive and the output schema still accepts envelope 1 and 1.1 answers. The hosted endpoint
  (freightutils.com/api/mcp) serves the same fields from the same release.
- **A refusal carries its envelope on `structuredContent`.** When the API refuses a call with an envelope (a
  MISSING_INPUT answer is HTTP 400 with `status: "partial"` and `missing_inputs`), the tool error now includes that
  envelope as `structuredContent`, as the hosted endpoint's refusals do, but only when it passes the tool's output
  schema. The error text is unchanged.

### Fixed

- **`unlocode_lookup` says 116,086 UN/LOCODE codes** (one record per code), not 116,232 rows.

Why a minor: new documented result fields.

## 2.23.0 — 2026-10-28

### Added

- **`adr_lookup` returns all 20 Table A columns (packing, tank, vehicle and carriage provisions).** The API has
  served the 12 further columns since the website's 28 October rebuild from the UNECE ADR 2025 Table A workbook:
  `packing_instructions` (8), `special_packing_provisions` (9a), `mixed_packing_provisions` (9b),
  `portable_tank_instructions` (10), `portable_tank_special_provisions` (11), `tank_code` (12),
  `tank_special_provisions` (13), `vehicle_for_tank_carriage` (14), `carriage_packages` (16), `carriage_bulk` (17),
  `carriage_loading_unloading_handling` (18) and `carriage_operation` (19). The description's Returns clause and
  the result schema now name them; an empty column is null. On the 28 scope-flagged rows `tank_code` carries the
  row remark ("NOT SUBJECT TO ADR", "CARRIAGE PROHIBITED") as Table A prints it across columns (12)–(19).

### Changed

- **zod 4.6.x** (was 3.25.x), clearing GHSA-mrhx-c7xc-m3w5. The JSON Schemas in `tools/list` serialise in zod 4's
  form, the same form the hosted endpoint uses: records gain `propertyNames: {"type": "string"}`, passthrough
  objects say `additionalProperties: {}` for `true`, integers carry the safe-integer `maximum`. Same schemas.
  Argument-validation messages that come from zod itself take zod 4's wording (e.g. `Unrecognized key: "foo"` for
  `Unrecognized key(s) in object: 'foo'`); the ADR tools' own unknown-field refusal text is unchanged.
- **`consignment_calculator` refuses an unknown key inside `lines[]`, `dims`, `weight`, `items[]` and `options`**,
  as the hosted endpoint does, instead of dropping it. Those objects were always advertised with
  `additionalProperties: false`; under zod 4 the advertisement needs the objects to be strict, so the behaviour now
  matches it.
- Transitive dependency updates (body-parser, qs, fast-uri, ip-address; `@modelcontextprotocol/sdk` 1.32.2 in the
  lockfile): `npm audit --omit=dev` reports 0.

Why a minor: new documented result fields.

## 2.22.5 — 2026-10-14

### Fixed

- **`airline_lookup` states 6,356 airlines, not 6,357.** Georgian Airways was in the airline dataset twice (two
  records, both A9 / TGZ). The duplicate was merged into the verified record, so the dataset holds 6,356 airlines. The
  description and the README now say so.

Why a patch: description and README text only. No schema, argument or result changes.

## 2.22.4 — 2026-10-14

### Fixed

- **`hs_code_lookup` names the descriptions it searches as they are.** The description said search "runs first
  against the official WCO HS descriptions"; the 6-digit texts are UN Comtrade's H6 wording (UN Statistics
  Division), not the WCO's legal text. It now says "the HS 2022 descriptions (UN Comtrade H6)", the same words
  the hosted endpoint uses. The WCO still maintains the Harmonized System.
- **`emissions_calculator` calls its factors "published", not "open".** ADEME's own terms for Base Carbone
  (Base Empreinte FAQ) are not an open licence: the data may be used in a tool for third parties, but not sold,
  licensed or transferred. DEFRA (OGL v3.0) and EPA (public domain) are unchanged.
- **README "Data Sources" says what is true.** HS: UN Comtrade H6 descriptions, no named open licence (the
  "Public Domain Dedication and Licence" label belonged to a third-party repackaging). Airlines: compiled by
  FreightUtils from public sources, not published or endorsed by IATA or ICAO. UN/LOCODE: © UNECE, CC BY 4.0,
  as UNECE states for UN/CEFACT standards.

Why a patch: description and README text only. No schema, argument or result changes.

## 2.22.3 — 2026-10-14

### Fixed

- **`shipment_summary`: `freight_cost`, `insurance_cost` and each item's `customs_value` are 0 or more.** The
  API and the hosted endpoint refuse a negative cost since 12 Oct 2026; this package's schema took any
  number, so -1 crossed the network to be refused there. It is now refused before the call, with the hosted
  endpoint's own words ("freight_cost must be 0 or more (GBP), or omitted for 0"; customs_value "… (GBP per
  item), or omitted"), and `tools/list` advertises `minimum: 0` on all three. 0 and omitted still answer.
- **`validate` and `airline_lookup` describe a shared AWB prefix as the API answers it.** When several records
  hold a prefix (020: Lufthansa and Lufthansa Cargo), `validate` returns `airline: null` with
  `airline_candidates[]` and `airline_note` instead of naming one carrier; the descriptions said it named
  "the operating airline". The answers were already right; only the text changes.

Why a patch: nothing the API answers is refused here, and no result shape changes. Every refusal added is
one the API and the hosted endpoint already make.

## 2.22.2 — 2026-10-08

### Fixed

- **Every tool refuses an argument it does not read.** Each tool declared a strict schema, but all except
  `adr_exemption_calculator`, `adr_lq_eq_check` and `shipment_summary` were registered in a way that stripped
  unknown keys before the handler ran, so `ldm_calculator { pallet: "euro", qty: 10 }` answered for one pallet.
  An unknown argument is now refused with a tool error naming it, and `tools/list` publishes
  `additionalProperties: false` on every tool. The hosted endpoint refuses alike.

## 2.22.1 — 2026-10-08

### Fixed

- **Descriptions match what the tools now do.** `ldm_calculator`: `fits` is true only when the load fits the
  vehicle's length, its pallet floor positions and, when `weight_kg` is given, its payload; a vehicle's stored
  pallet count is used as floor space only when its record says it is a floor count (the 7.5t rigid's 8 is a
  payload figure; its deck holds 15), and the result says where its figure came from (`floor_positions_basis`,
  `record_count`, `payload_checked`). `shipment_summary`: the suggested vehicle holds the load by length,
  payload and floor positions worked the same way. `hs_code_lookup`: a word the WCO text does not contain is
  looked up in HMRC's everyday goods names ("laptop" → 847130, "computers" → 8471), at medium confidence; the
  description no longer says those words find nothing.
- **`uk_duty_calculator` takes a commodity code written with spaces** ("8471 30 00 00"), as the API and the
  hosted tool already do.

## 2.22.0 — 2026-10-08

### Added

- **Lists come back as pages an agent can read.** `vehicle_lookup`, `uld_lookup`, `container_lookup` and
  `incoterms_lookup` with no single record asked for, and `airline_lookup` by query or country, return
  summary rows (a subset of each record's own fields) with `total`, `truncated`, `next_offset` and a
  `detail_hint`; new `full`, `offset` and `limit` parameters page the full records. The vehicle and
  ULD lists were 461,558 and 607,111 characters, more than MCP clients will read. A single-record call
  still returns the full record with its provenance.
- **`adr_lookup` `offset` and `limit`** for a name search or class filter, which now report their total
  instead of stopping silently.

### Fixed

- **Written forms are accepted:** `"UN 1203"` on `adr_lq_eq_check` and `adr_exemption_calculator`,
  `"8471.30"` on `hs_code_lookup`, `"GB LHR"` on `unlocode_lookup`. Each was refused by this package's
  schema while the API answered it.
- **`unit_converter` refuses a negative value**; `container_lookup`'s `item_weight_kg` accepts 0.
- **Descriptions match what the API now does:** totals are computed from unrounded figures;
  `chargeable_weight_calculator`'s gross weight is the total for all pieces; `shipment_summary`'s
  `adr_quantity` is the total for the line and `customs_value` is per item; `ldm_calculator` is not
  "fits" when the vehicle has too few pallet floor positions; `pallet_fitting_calculator` reports
  footprint and volume utilisation separately; `uk_duty_calculator` refuses a 6- or 8-digit code and
  lists the declarable codes beneath it, never padding it; descriptions say where the hosted endpoint
  uses camelCase field names.

Found by the 8 Oct 2026 independent probe and all-tools sweep. Name and class searches in
`adr_lookup` and ICAO lookups in `airport_lookup` failed output validation on 2.21.2; both were fixed on
the API the same day and need no package update.

## 2.21.2 — 2026-10-07

### Fixed

- **A count above 9,007,199,254,740,991 is refused before the call.** A count reaches the API as
  `String(n)`, and `String(1e21)` is `"1e+21"`, which the API read as 1: `cbm_calculator`,
  `chargeable_weight_calculator`, `ldm_calculator` and `container_lookup` answered for one piece,
  pallet or item, and a volumetric divisor of 1e21 became 1 (120 × 80 × 100 cm read as 960,000 kg).
  `pieces`, `factor`, `quantity`, `item_quantity` and `inner_packaging_qty` now stop at 2^53 − 1,
  the largest whole number JSON reads exactly (RFC 8259 §6) — as the hosted endpoint already did.
  The API refuses such a value too since the same day, so earlier versions of this package get a
  refusal, not a wrong answer.
- **`uk_duty_calculator`: `freight_cost` and `insurance_cost` are 0 or more.** -1000 freight took
  1,000 off the dutiable value (CIF 4,000 instead of 5,000) here, on the API and on the hosted
  endpoint alike; all three refuse it now.
- **`adr_lookup` takes "UN 1203"**, the form a transport document prints and the one this tool's
  description already called equivalent to "1203"; the pattern refused the space while the API
  answered it.
- **`adr_lookup`'s `hazard_class` examples all answer.** "1.4" was offered as an explosives division
  and answered not found: Table A gives every explosive the class "1", and the division and
  compatibility group are its classification code (e.g. "1.4S").

Found reproducing the 7 Oct REST inventory on production through the API, the hosted endpoint and
2.21.1 over stdio. The same day's API changes need nothing from this package: a custom vehicle on
`ldm_calculator` is measured against its own length, and `adr_lq_eq_check`'s `inner_packaging_qty`,
`unlocode_lookup`'s `limit` and `uk_duty_calculator`'s values are checked as this package's schemas
already checked them.

## 2.21.1 — 2026-10-07

### Security

- **`@modelcontextprotocol/sdk` ^1.32.1 (was ^1.26.0, locked 1.29.0).** The MCP Marketplace scan of
  2.21.0 flagged GHSA-6qxp-vccf-f47h (CVE-2026-104850, high): the SDK's OAuth *client* could send
  stored credentials to an authorization server the MCP server chose — affected 1.12.0 to 1.30.1,
  fixed in 1.31.0. This package is a stdio *server* and never runs that client code (the advisory
  itself says "Not affected: MCP servers built with the SDK; stdio clients"), and a fresh install
  of 2.21.0 already resolved SDK 1.32.1 with `npm audit` clean. But the declared floor allowed a
  vulnerable SDK and the repository's lockfile pinned one, together with high advisories in
  fast-uri, hono, ip-address and a critical one in proxy-addr deeper in the SDK's tree. The floor
  is now ^1.32.1 and the lockfile is clean: `npm audit --omit=dev` and osv-scanner both report 0.
- `zod` ^3.25.76 (was ^3.24.4) — the SDK requires ^3.25, and a lower floor allowed two zod copies.
- CI on every push and pull request (and weekly): build, tests on Node 22 and 24, and a gate that
  fails on any high or critical advisory in production dependencies. Dependabot security updates
  are on, with a weekly grouped update for the SDK and zod. Code scanning (CodeQL) is on.
- `SECURITY.md`: supported versions, private reporting (GitHub's private vulnerability reporting,
  now enabled, or contact@freightutils.com), and what to expect by when.
- The release workflow can publish to npm **with provenance** through npm trusted publishing (no
  stored token); it takes effect once the trusted publisher is configured on npmjs.com.

### Changed

- **Errors keep their class and HTTP status end to end.** A failed call is one of
  `FreightUtilsNetworkError` (with the system code, e.g. ECONNREFUSED), `FreightUtilsTimeoutError`,
  `FreightUtilsHttpError` (4xx — the API's own refusal, its text byte-identical to earlier
  releases), `FreightUtilsRateLimitError` (429, with `resetAt` from the body's `reset_at` and
  `retryAfterSeconds`), `FreightUtilsServerError` (5xx) or `FreightUtilsBadResponseError` (a 2xx
  that is not JSON). A 5xx page — which can carry request ids and internal host names — is kept on
  the error but no longer shown; no message carries a stack trace, a header or the API key.
- **Calls time out after 30 s** (`FREIGHTUTILS_TIMEOUT_MS` to change it); a stalled connection used
  to hang a tool call for ever. A transient failure is still retried once — and if the retry fails,
  its error is the one reported, not dropped in favour of the first.
- **Schemas carry the API's own limits**, and only those — each is a value the API already refuses
  with a 400, so nothing it accepts is refused here: ADR quantities at most 1,000,000,000
  (`adr_exemption_calculator`, `adr_lq_eq_check`, `shipment_summary.adr_quantity`); at least one
  item on `adr_exemption_calculator`; 1–50 items, weight ≥ 0 and quantity ≤ 1,000,000 on
  `shipment_summary`; on `consignment_calculator` lines, description ≤ 200 characters, quantity ≤
  100,000, `hs_code` 6–10 digits, `un_number` 4 digits (optionally "UN"), and in options the air
  divisor ≤ 10,000 and container / AWB numbers ≤ 20 characters; `variant_index` a safe integer;
  no blank `ics2_check` description, `resolve_reference` q or `airline_lookup` query. An
  out-of-range value is now refused before it crosses the network, with the limit named, and
  `tools/list` shows each bound.
- **The anonymous tier is said once, at start-up, on stderr** when `FREIGHTUTILS_API_KEY` is unset:
  "calls use the anonymous tier — 25 requests per day per IP address". Never on stdout, which
  carries only the protocol. `--help` lists the key and the timeout.
- README: a **Security and data** section (read-only, no file system or shell, one destination, the
  key from the environment, stdout for the protocol only, the two validation layers), the
  start-up notice, and how multi-variant UN numbers are handled, linked to the method.

### Fixed

- `uld_lookup` returned an error on every call: the website's `/api/uld` refused the
  `legacy_source` parameter this package sends with every envelope request (since 2026-08-03). The
  fix is on the website, shipped in the same release cycle (2026-10-07); nothing changes here, and
  every installed version of this package recovers when it deploys.

## 2.21.0 — 2026-10-06

### Fixed

- **`adr_exemption_calculator`, `adr_lq_eq_check` and `shipment_summary` refuse a field they do not
  read, instead of dropping it.** Every tool declared `.strict()`, but the server registered
  `schema.shape`, so the MCP SDK rebuilt each schema as a plain object that **strips** unknown keys
  before the tool runs — and `tools/list` advertised `additionalProperties: false` all the while.
  A declaration sent under any other name vanished, the API's own response names included.
  Reproduced on production with 2.20.1:
  - an item `{ un_number: "1203", quantity: 300, quantity_basis: "gross" }` read **exempt at
    900 points**, where `basis: "gross"` withholds (ADR 1.1.3.6.3 counts the goods, never the
    packaging) — `quantity_basis` is the name the API's answer uses for the same declaration;
  - `un: "1051", qty: 1` (or `UN_NUMBER` / `QUANTITY`) beside `items[]` vanished, so a transport
    category 0 substance left the load reading exempt;
  - an EQ check of 0.03 L of UN 1203 with `inner_packagings: 20` checked one inner packaging per
    outer and read **qualifies** — 20 × 30 ml = 600 ml is over E2's 500 ml (ADR 3.5.1.2);
  - a `shipment_summary` line with `un: "1051"` was not a dangerous-goods line at all.

  These three tools now register their schemas as they are: an unknown field — on the call, on an
  item, or in `origin` / `destination` — is a tool error that names it, suggests the accepted name it
  most likely meant ("Did you mean \"basis\"?") and lists the accepted fields, and the call never
  reaches the API. Each description says so. Documented fields are unchanged.
- The other tools keep their current behaviour (unknown keys stripped) — a separate change.

## 2.20.1 — 2026-10-05

### Changed

- **Tool descriptions state facts, never instructions to call another tool or offers.** The hosted
  endpoint at `https://www.freightutils.com/api/mcp` serves these same descriptions and is the
  FreightUtils connector in Anthropic's directory, whose pre-submission checklist rejects a
  description that tells Claude to call a tool the user did not ask for or that promotes a product.
  Every REST-backed tool ended with "back off and retry, or call get_subscribe_link for higher
  limits"; the shared sentence is now *"Rate-limited: a limit error carries reset_at, the UTC time the
  allowance resets."* — `reset_at` is on every limit error a tool call returns, the REST 429 body this
  package surfaces and the hosted endpoint's JSON-RPC error data alike.
- **`get_subscribe_link` is a neutral pricing lookup.** It no longer tells Claude to call it "after
  any other tool errors with a 429" or to "subscribe … for higher API limits": it returns the pricing
  page URL with the Pro plan's limit and price when the user asks about plans, pricing or API limits.
  Title: "FreightUtils Plans & Pricing". Its output is unchanged.
- **`resolve_reference`** says what each candidate carries (its entity type, `api_url` and
  `canonical_url`) instead of "call this FIRST and follow the candidate's api_url"; **`ics2_check`**
  drops its audience line.
- No tool, name, input schema, output schema or result changed. A new test
  (`src/directory.test.ts`) pins every tool's title, `readOnlyHint: true`, `destructiveHint: false`,
  names of 64 characters or fewer, no description outside its own naming `get_subscribe_link`, and
  no upsell or call-first wording.

## 2.20.0 — 2026-10-03

### Fixed

- **`adr_exemption_calculator` no longer drops a field sent beside `items[]`.** `un_number`, `quantity`,
  `packing_group`, `variant_index`, `unit` and `basis` belong to the single-substance form at the top
  level; sent beside `items[]` this package forwarded only `{ items }`, so the field reached no line.
  Reproduced on production with 2.19.0: `items: [UN 1263, 100]` + `packing_group: "III"` came back with
  all six UN 1263 rows as candidates — the packing group I row (transport category 1, ×50) among them —
  and `items: [UN 1203, 300]` + `unit: "kg"` read **exempt at 900 points**, a figure in kilograms counted
  as litres. A whole substance went the same way: `un_number` + `quantity` beside `items[]` were dropped
  under the documented "items takes precedence", so a transport category 0 substance sent that way
  vanished and the load read exempt. The handler now forwards every one of them and the API refuses
  them by name (HTTP 400) — never dropped, never applied to a line by guess. The calculator's own
  packing-group filter was right throughout.
- **The description no longer states the bare 1,000-point rule.** "A load totalling 1,000 points or
  less qualifies" is not ADR 1.1.3.6.2: for dangerous goods carried in packages, goods of ONE transport
  category qualify when their TOTAL stays within the 1.1.3.6.3 column (3) maximum (category 2: 333 —
  200 L + 133.2 L of category-2 liquids is 999.6 points and NOT exempt); goods of different categories
  qualify when the 1.1.3.6.4 sum does not exceed 1,000. The description now says exactly that, from the
  ADR 2025 text, that the calculator also holds every line and substance to its category maximum
  (stricter than 1.1.3.6.4 on a mixed load), and under Limitations that 1.1.3.6 relieves goods in
  packages only — not in bulk or in tanks.
- **`blocking_errors[AMBIGUOUS_UN_VARIANT]` reaches the text content.** For a call whose every line is
  ambiguous, the code was in `structuredContent` only; the text channel — the API's plain body, which
  this package reads for that response — carried the candidates without it. Fixed in the API
  (2026-10-03), so already-installed versions get it too; the description now says so.

### Added

- **Every returned line carries `state`** — `COUNTED`, `AIR_ONLY_ID`, `NOT_SUBJECT_TO_ADR` or
  `BLOCKED`, the words the FreightUtils document check uses — documented in the description and the
  result schema.
- **`un_number` takes an ID-prefixed air-only number** ("ID8000", "ID 8000", "ID-8000"). ADR Table A has no such
  entry, so the API routes the line `AIR_ONLY_ID`: no transport category, nothing counted, and a warning
  on every such line stating the condition the 0 rests on — the ADR answer when the packages are limited
  quantities to the ICAO Technical Instructions (3.4.9 and 3.4.10 deem them to meet 3.4.1–3.4.4; goods
  exempted under 1.1.3.4.2 are not taken into account by 1.1.3.6.5); goods not in such packages must be entered
  under their own UN numbers. Only the ID prefix makes a line air-only; an all-air-only load is never
  answered "1.1.3.6 exemption applies". The UN form of the input pattern is unchanged.
- `src/adr-exemption.test.ts` pins the description, the input pattern and the forwarding; each
  assertion was negative-tested.

### Changed

- **README provenance corrected to the free authority, and its inline changelog removed.**
  Docs only — no tool, schema or wire change, and nothing here alters a response.
  - **ADR 2025 is no longer cited as "UNECE (licensed from Labeline.com)".** The wording is
    now copied from the FreightUtils provenance doc: UNECE, ECE/TRANS/352, applicable
    1 Jan 2025, given legal effect by EU Directive 2008/68/EC (consolidated); a factual
    compilation, best-effort, not legal advice and not a regulatory authority. That
    re-attribution was made on 2026-06-22 — Labeline is a commercial reseller of the
    official UN text and is retained only as an internal QA baseline — but it had never
    reached this README, which is the copy Glama and Smithery render.
  - **The retired airline wording went with it.** "public IATA/ICAO data, cross-referenced"
    is replaced by the IATA / ICAO registries as the authority, with no licence or
    open-data claim, because that dataset carries no per-record provenance. The provenance
    doc records this wording as already removed from every public surface including the
    README; it was still here.
  - **The emissions sources are stated at last**, since `emissions_calculator` was listed
    without them: open DEFRA / EPA / ADEME factors (DEFRA 2026 + EPA 2025 + ADEME Base
    Carbone v23.11) by the ISO 14083 / GLEC distance-based method, estimates rather than
    audited reports. UN/LOCODE now names its 2025-1 edition.
  - **The README's own copy of the changelog is gone**, replaced by one line pointing at
    this file and GitHub Releases. Its newest entry was 2.4.0 while the package was on
    2.19.0 — fifteen releases stale, and the reason three directories showed 2.4.0 as the
    latest release for three months.
  - **Counts are sourced or removed.** REST endpoints 23 → 24, from the FreightUtils
    registry's own figure. "Tools (25)" stays because a new test asserts it against the
    registered tool list.
  - **Pinned:** `src/readme.test.ts` fails if the README names Labeline, restates the
    retired airline wording, drops an ADR qualifier, grows a `### <semver>` heading, claims
    a tool count that differs from `ALL_TOOLS`, leaves a registered tool undocumented, or
    if `server.json` / `package.json` grow a tool count to drift. Each assertion was
    negative-tested. The test script also had to change from naming one file to a glob —
    it was running `api.test.js` only, so a new test file would have been silently
    ignored.

## 2.19.0 — 2026-09-08

### Changed

- **`adr_exemption_calculator` and `adr_lq_eq_check` answer a packing group whose rows agree.**
  A UN number can carry several ADR Table A rows in ONE packing group that differ only by
  concentration band or shipping name (UN 1790 PG I: more than 85 % HF, and more than 60 %
  but not more than 85 % HF). Both tools used to treat that as unresolvable — they returned
  `AMBIGUOUS_UN_VARIANT` with every row of the UN as a candidate, PG II included, and asked
  for a `variant_index` that could not have changed the answer. When the rows a supplied
  `packing_group` leaves agree on every field the verdict is computed from (class, column
  (7a), column (7b) and scope for the LQ/EQ check; class, transport category, scope and the
  1.1.3.6.3 counted dimension for the exemption), the verdict is now returned, with
  `items[].equivalent_variants` listing the rows it holds for and a `variant_note` saying
  which row's fields are displayed. Rows that DISAGREE (UN 2215 PG III: MOLTEN is category
  0, the solid is category 3) still withhold, and `candidates[]` now lists only that packing
  group's rows. A bare UN number (no packing group) is unchanged: still withheld.
- **One ambiguous line no longer blanks the whole batch.** A call mixing a single-row UN with
  an unpinned multi-row UN (UN 1203 + bare UN 1789) used to return the no-items
  `human_review_required` + `candidates[]` shape, so the petrol line got no answer at all.
  Now the resolvable lines are answered and only the ambiguous line is withheld:
  `adr_lq_eq_check` returns it as `status: 'withheld'` with null row fields, `summary.withheld`
  counts it, and `overall_status` can never read `qualifies` while a line is withheld;
  `adr_exemption_calculator` returns it with `withheld: true` and null points while every other
  line keeps its points, and `total_points` / `exempt` stay null because 1.1.3.6.4 sums every
  line and one term is unknown (a warning states the partial sum from the resolved lines, and
  says so when it is already over the threshold). Where the resolved lines alone already
  disqualify the load — a CARRIAGE PROHIBITED entry, a transport category 0 entry, a
  per-substance maximum exceeded, or a partial sum already over 1,000 — `exempt` is `false`
  with the usual message (and `carriage_prohibited: true` where that is the reason), because
  no packing group can undo those; the total stays null. Exemption `candidates[]` now carry
  `expected_unit`, the 1.1.3.6.3 counted dimension, so a collision on state alone (UN 3375
  PG II: liquid in litres, solid in kilograms) shows what differs. Both tools carry
  `human_review_required` + `candidates[]` tagged by `item_index`, and the envelope carries one
  `AMBIGUOUS_UN_VARIANT` warning per withheld line (not `blocking_errors` — `ok` stays true, a
  verdict exists for the rest). A batch in which EVERY line is ambiguous keeps the blocking shape
  exactly as before.
  This is a JSON-contract change on the server (additive fields, one new item status); the
  package passes the response through unchanged, and the descriptions here now say so.

## 2.18.0 — 2026-09-04

### Added

- **`adr_exemption_calculator` accepts `unit` and `basis`.** ADR 1.1.3.6.3 counts a specific
  quantity per transport category — litres for liquids and for compressed or adsorbed gases,
  kilograms for solids, liquefied/refrigerated/dissolved gases and articles — and the tool
  previously took a bare number and multiplied it whatever it was. Declaring the unit now gets
  it CHECKED against the dimension that Table A row is counted in; declaring `basis: 'gross'`
  is refused in any unit, because 1.1.3.6.3 counts the goods and not their packaging. A
  mismatch returns `total_points: null`, `exempt: null` and `items[].basis_mismatch: true`
  rather than a total computed from the wrong quantity. **Declaring nothing is unchanged**, so
  every existing caller keeps its behaviour exactly.
- **`shipment_summary` accepts `adr_quantity` + `adr_quantity_unit` per item.** Separate from
  `weight`, which is gross package mass and is not a 1.1.3.6.3 quantity for any row. Supply
  both on every dangerous-goods line and `adrFlags.totalPoints` is calculated; omit either and
  it stays null, as it has since 2026-09-04. The declared unit is validated on the same rule as
  the exemption tool.

### Changed

- **`adr_lq_eq_check` can now answer `inconclusive`.** Column (7a) states the limited-quantity
  limit in one dimension, and ADR supplies no density, so a mass quantity against a volume limit
  (or the reverse) cannot be compared. Those items previously came back as a hard pass or fail
  from a bare numeric comparison — UN 1340 (limit `500 g`) returned `within_limit` for `2 L`
  and `exceeds_limit` for the identical `2000 ml`. The server now withholds the verdict and
  names the dimension; `overall_status` gains `inconclusive`, and a batch holding any
  inconclusive item never reads `qualifies`. Descriptions updated to match.
- **Tool descriptions state the nullable verdict fields** on `adr_exemption_calculator`
  (`total_points` and `exempt` are null when no verdict was reached — never `false` as a
  stand-in for "not computed").
- **The README diagnostic example no longer freezes a version or a tool count.** It printed
  `mcp_version=2.10.0 tools_registered=24` as literal output, which was wrong the moment either
  moved (live: 2.17.2 and 25). The example now shows placeholders; the command itself reports
  the current figures.

### Fixed

- **Two new inputs were accepted by the schema and then dropped on the wire.** The
  `adr_exemption_calculator` single-substance path forwarded a fixed field list, so a declared
  `unit` never reached the API (UN 1203 at 300 with `unit: 'kg'` still returned 900 points and
  `exempt: true` against a litres row); the `shipment_summary` item mapper likewise omitted the
  ADR quantity. Caught by running the built package against production before publishing rather
  than trusting the schema — a declarable-but-inert parameter is worse than an absent one.


## 2.17.2 — 2026-08-19

### Fixed

- **`adr_exemption_calculator` description now states the ADR 1.1.3.6.3 note-a branch.**
  Nine category-1 entries — UN 0081, 0082, 0084, 0241, 0331, 0332, 0482, 1005 (anhydrous
  ammonia) and 1017 (chlorine) — score x20 per 1.1.3.6.4 with a 50 kg per-transport-unit
  cap per note a, not the generic category-1 x50 / 20 kg the description implied. The
  server-side computation was corrected on freightutils.com the same day (found by the
  new practitioner-scenarios suite deriving expected answers from the purchased ADR 2025
  text); this release aligns the tool description that agents read for intent-matching.

## 2.17.1 — 2026-08-19

### Fixed

- **`resolve_reference` now emits its citation line on the stdio text channel.** 2.17.0
  registered the tool with the pre-2.11 `richText` layout, whose citation slot expects a
  tool-local citation function this tool deliberately does not have (per-candidate dataset
  citations live inside the result) — so stdio callers got the flat JSON with no citation
  line while the hosted `/api/mcp` surface appended one. Caught by the release's
  adversarial review. The tool now uses the standard layout: flat result JSON +
  the envelope's citation line, byte-matching hosted.

## 2.17.0 — 2026-08-19

### Added

- **`resolve_reference` — the 25th tool, and the agent front door.** One opaque freight
  identifier in ("176", "UN1845", "NLRTM", "FOB", "22G1", "MSKU1100810", "D/E"), typed and
  cited candidates out — so an agent no longer needs to know which of the lookup tools fits
  a string before calling. Thirteen grammars all run on every query (UN numbers, AWB
  prefixes, airline IATA/ICAO, airport IATA/ICAO, UN/LOCODE, ISO 6346 container numbers
  with the check digit computed, HS codes, Incoterms, ADR tunnel codes, ULD serials, ISO
  container size/type codes); collisions return multiple ranked candidates rather than a
  silent guess, every candidate carries `rank_basis`, `verification_status` +
  `verification_basis`, `canonical_url`, `api_url` and its own dataset citation, a failed
  container check digit is returned with `valid: false` rather than dropped, and zero
  candidates is a valid `count: 0` result, never an error. Backed by the new
  `GET /api/resolve` REST endpoint (envelope v1.1 native). v1 is single-token resolution
  by design — free-text extraction is a later revision.

## 2.16.0 — 2026-08-19

### Changed

- **ADR scope verdicts — dry ice no longer gets a 1.1.3.6 answer.** 28 ADR 2025 Table A rows
  carry a scope remark instead of a packing group, and the API now models them as flags the
  three ADR tools pass through. `adr_lookup` returns `packing_group: null` plus
  `not_subject_to_adr` (with `conditions_ref`, e.g. `"5.5.3"` for UN 1845 dry ice) or
  `carriage_prohibited`, with the verbatim cell preserved in `table_a_remark`.
  `adr_exemption_calculator` short-circuits those rows out of the points math: an
  all-not-subject load returns a dedicated verdict — "Not subject to ADR (road).
  Section 5.5.3 applies: …" — with `conditions[]` quoting the ADR 2025 section 5.5.3
  requirements verbatim (ventilation, package marking, warning mark, documentation,
  training), and a load containing a CARRIAGE PROHIBITED entry returns `exempt: false`
  with `carriage_prohibited: true` (previously both came back "1.1.3.6 exemption applies"
  via the null-transport-category fall-through). `adr_lq_eq_check` gains item status
  `not_subject` and overall status `not_applicable` for out-of-scope rows instead of
  framing them "not permitted". Tool descriptions and declared output schemas document
  all of it; every new field is additive and optional, so existing integrations keep
  working unchanged.

## 2.15.0 — 2026-08-11

### Added

- **Envelope v1.1 — the freshness revision (additive, minor bump: a contract addition, not a
  patch).** On editioned reference datasets, `structuredContent._source` now carries three new
  optional fields: `dataset_edition` (the edition this response is served from, e.g.
  "UN/LOCODE 2025-1"), `authority_current_edition` (the authority's current in-force edition
  at last check), and `checked_at` (when served-vs-authority was last compared). A new
  advisory warning code, `EDITION_LAG`, fires whenever the served edition trails the
  authority's — advisory, never blocking. Continuous datasets (live UK duty, airport
  snapshots) legitimately omit the three fields: absence means "no edition concept", not
  staleness. The package now requests `?envelope=1.1` from the REST API and its declared
  output schema accepts envelope_version "1" or "1.1". Every v1 field is unchanged and the
  flat legacy text channel is untouched — nothing existing breaks; agents that read
  `_source` simply see more truth. Hosted schema: freightutils.com/schemas/response-envelope.v1.1.json.

## 2.14.3 — 2026-08-10

### Changed

- **`unlocode_lookup` now states UN/LOCODE edition 2025-1 and its real count.** The backing
  dataset moved from edition 2024-2 (116,129 entries) to UNECE's current 2025-1 release
  (116,232 entries), ingested from the authority's official release artifact with every
  coordinate passed through a strict range validator: 279 records where the authority
  publishes an impossible value or an explicit placeholder now return a
  `coordinatesBasis` explaining the withheld coordinate instead of a wrong number —
  274 of those were previously served as confident values parsed from strings with
  out-of-range minutes. The tool's description and qualifier name the new edition; no
  schema, field or transport changes.

## 2.14.2 — 2026-08-10

### Changed

- **README claims-language honesty pass (docs only — no code, tool, schema, description or
  response changes).** The README called the data "authoritative" and told agents they could
  "trust it as ground truth"; the site-wide honesty pass retires both phrases everywhere they
  describe FreightUtils itself. The data is now described as **source-backed** — the authority
  claim sits on the named primary sources, and the citation envelope is the proof, not the
  adjective. The freshness sentence now promises what every response actually delivers:
  authority, edition, licence where held, and a verification status an agent can read (not a
  "last-verified date" that pending-verification datasets do not yet carry). Mirrors the same
  wording shipped on freightutils.com, llms.txt, and the site's structured data in the same
  release cycle.

## 2.14.1 — 2026-08-08

### Added

- **Every REST call this server proxies now sends `User-Agent: freightutils-mcp/<version>`.**
  Until now the outbound calls carried no distinguishing User-Agent, so FreightUtils' own server
  metrics could not tell them apart from any other Node HTTP client. The only usage signal was the
  npm download count — and downloads measure INSTALLS, not calls, which are very different numbers
  when a package is bundled into someone's Docker image.
  The version is read from `package.json` at module load, never typed into the source, so it moves
  with the release. It is set in `buildHeaders()`, which `apiGet` and `apiPost` both route through
  — the same centralisation that closed the stdio key-passthrough bug — so there is no per-tool
  wiring to forget.
  **This is a distinct surface from the hosted `/api/mcp` endpoint**, which the server already
  counts separately as agent traffic. Attributing them together would double-count the hosted
  transport and leave this one invisible, which is the situation this release ends.
  No tool, schema, description or response changes; nothing to re-import anywhere. The server
  records a label and a date against this and nothing else — no IP, no key, no account identifier.

## 2.14.0 — 2026-08-06

### Deprecated

- **`ldm_calculator` vehicle `rigid10` is retired, and still answers.** It is deprecated on all six published enum surfaces (this package, the MCP route, `openapi.json`, the Postman collection, `/api-docs` and the website preset table) and **scheduled for removal in 3.0.0**. Nothing is removed here and **no figure changes** — a client pinned to this id keeps getting exactly what it got yesterday, which is the whole point of a window. What changes is that every `ldm_calculator` response naming it now carries `warnings[0]` with `type: "info"` and a message beginning `DEPRECATED: vehicle="rigid10"`, and the parameter description says so.
  **Why it is going.** The preset asserts a 10 m load length with a 12,000 kg payload. The payload is real — Enterprise Flex-E-Rent publishes "Est Payload +/- 5%: 12000kg" on a 26 t DAF box, verbatim. The length is not, and it is above every manufacturer's own published ceiling: MAN's bodybuilder data gives a maximum recommended body length of 9,360 mm for the 26 t TGM, Volvo's equivalent works out to 8,760 mm, and real published bodies run 8.26–9.36 m. The two figures never appear together on one page for one vehicle. Going up a weight class does not help, because C&U 1986 reg. 7 caps a wheeled motor vehicle at 12 m overall regardless. The 10 m traces to a trade-classifieds page describing a 26 t curtainsider body as "around the 30ft (10m) mark" — 30 ft is 9.14 m.
  **Migrating.** Use `vehicle: "custom"` with `vehicle_length_m`, or `vehicle: "artic"` if `rigid10` was standing in for "something big". No replacement preset is offered on purpose: the canonical 9.1 m rigid records are readable through `vehicle_lookup`, but their envelope is itself still unsourced, and promoting an unsourced envelope to replace a preset being retired for being unsourced would repeat the fault rather than fix it.

- **`rigid75` is NOT being renamed, and that is now a decision rather than a pending item.** Its id numeral (75) elides the decimal point of 7.5 tonnes. It was a rename candidate only because it shared the `rigid<n>` prefix with `rigid10`, which encoded METRES — one prefix, two units. Retiring `rigid10` dissolves that, leaving an id that drops a decimal point: no served number is wrong, no two tools disagree, and a 75-tonne rigid is not a vehicle, so there is no competing reading. A rename would cost a second deprecation window for pinned clients to buy a cosmetic gain. Recorded as permanent.

## 2.13.0 — 2026-08-05

### Added

- **`ldm_calculator` accepts `us53` and `us48`.** Both values have been published by `openapi.json`, the Postman collection, `/api-docs` and the website preset table for some time; this package advertised five values while every other surface advertised seven, so a stdio customer asking for a 53ft US trailer got a schema rejection for a vehicle the REST API has always accepted. Purely additive — no value renamed, none removed.

### Changed

- **`shipment_summary`'s description said it chained engines it did not call.** It claimed to "chain the same deterministic engines as the single-purpose tools" and listed `ldm_calculator` among "the engines this chains", while importing only the ADR and duty modules and carrying a private copy of the LDM formula with its own hardcoded divisor. The website now genuinely calls the `ldm_calculator` engine, and the description says which engines are actually called and which are inline arithmetic — the two claims are separated instead of averaged.
- **`shipment_summary` and `ldm_calculator` disagreed about silence, and now do not.** An item with no `stackable` flag was treated as DOUBLE-STACKED by `shipment_summary` and as not stacked by `ldm_calculator`, so the same load returned two different loading-metre figures depending on which tool you asked. They now share `ldm_calculator`'s documented default. **This changes served values:** an unflagged item's LDM doubles, which is the conservative direction — assuming a load stacks when nobody said so under-quotes the space it needs.
- **`shipment_summary.modeSpecific.palletSpaces` was a row count under a spaces name.** It reported `ceil(quantity / (stackFactor x palletsAbreast))`, so 16 non-stackable Euro pallets came back as 6 while `ldm_calculator` reported 16 for the identical load. `palletSpaces` now holds pallet floor positions — the figure the name promises and the one `ldm_calculator` returns — and the row count moved to a new `palletRows` field rather than being dropped.
- **Road `dataVersion` is no longer structurally empty.** Only `adr`, `hs` and `duty` were declarable, so a road-mode response attributed nothing at all while the envelope claimed high confidence and a deterministic method. It now carries `vehicle` and `ldm`.
- **`ldm_calculator`'s vehicle descriptions state which divisor each preset uses.** EU presets divide by the 2.40 m loading-metre convention; US trailers divide by their own 2.591 m internal width, because loading metres are not the North American pricing unit. The 2.40 m figure is a trade convention, not a measurement of any trailer — a standard curtainsider is 2.48 m inside.

Schema change (two enum values added), so this is a minor bump rather than a patch. Still 24 tools. FAULT-13 distribution sync: the hosted `/api/mcp` renders descriptions from the **installed, published** package, so this text reaches no surface until the website re-pins to this version.

## 2.12.4 — 2026-08-04

### Changed

- **`uld_lookup` said second-agent coverage was partial. It is now complete — and that changed what the honest warning is.** 2.12.3 shipped "108 of 148 citations have been read and verdicted by a second agent, 40 still carry first-agent verdicts only". Every cited record-URL pairing has now been opened and verdicted, and 145 of 148 citations carry a timestamped read; the three without one were never opened and say so. The description no longer promises a pass that is still to come, because there isn't one.
- **The line now leads with the distinction that actually matters to a caller: coverage is not agreement.** Provenance is still `pending` on all 16 records. Reading every page is what made the disagreements *visible*, not what resolved them — so an agent reading "fully second-agent read" must not infer "verified". The description says this in as many words and still tells the caller to read the envelope's `provenance_status` rather than trust the sentence.
- **New, and the most useful thing in this release: corroboration is now counted by PUBLISHER, not by URL.** The 148 citations resolve to **125 distinct sources**. Several records cite one publisher at several of its own addresses — one carrier's pallet table appears in three of its own documents, and three separate records cite all three — and several freight forwarders republish a single upstream template between them. Two citations of the same source cannot corroborate each other, so a record with eleven citations is not necessarily better corroborated than one with seven. An agent weighing this data could not previously tell those apart from the source list alone; now the description warns it.
- **`tare_weight` caution updated from 11 of 16 records to 13 of 16.** This got *worse* on purpose. Reading the remaining pages withdrew two records' tare confirmations — the pages turned out to publish a different figure, a build-variant band, or nothing at all for the code. Two of the tare figures found are bands rather than point values (one carrier publishes 185–380 kg; one manufacturer publishes three figures by sheet gauge), which no amount of further reading will collapse into agreement.

Docs-only patch — no tool, schema or behaviour change in this package; still 24 tools. FAULT-13 distribution sync: the hosted `/api/mcp` renders tool descriptions from the **installed, published** package, so this text does not reach any surface until the website re-pins to this version.

## 2.12.3 — 2026-08-03

### Changed

- **`uld_lookup`'s limitations line went stale in the OTHER direction — it now says what is actually missing.** 2.12.2 told agents that "as of 2026-07-26 no source carries a timestamped content read and none has been second-agent verified". Both clauses stopped being true on 2026-08-03, when the second agent in the documented two-agent model finally ran against the ULD dataset: all **77** record-source pairings were read and verdicted (26 CONFIRMED, 30 MISMATCH, 19 NOT-ON-PAGE, 2 lost to context compaction), 26 confirmed reads now carry a stamped `accessed_at`, and 14 of the 16 records carry a `chrome_verified_at`. The **status is unchanged and still correct** — provenance is `pending` — but the reason the description gave for it understated the work done while overstating the gap. A hardcoded "nothing has been checked" on a dataset that has now been checked is the same defect class as the over-claim 2.12.2 was written to retract; it simply fails safe instead of unsafe.
- **The line now names the real blocker: corroboration, not absence of reads.** Provenance stays pending because no record yet has a confirmed primary source **plus** a second independent non-tertiary source agreeing with it — on each record that second source either contradicted the stored value or did not list the code at all. This is not a quibble about Wikipedia: promoting the ULD reseller sites out of the tertiary tier changes the outcome for exactly one record out of sixteen.
- **New explicit warning on `tare_weight`.** No non-tertiary source confirms tare on **any** of the 16 records, so any payload an agent derives from `max_gross_weight − tare_weight` currently rests on a figure nothing independent corroborates. `internal_dimensions` is confirmed on exactly one record. That distinction cannot be expressed by the record-level `provenance_status` alone, so the description states it directly.

Docs-only patch — no tool, schema or behaviour change in this package; still 24 tools.

**Why this needed a republish rather than a website fix.** The hosted `/api/mcp` renders tool descriptions from `lib/generated/mcp-tool-descriptions.ts`, which the website generates from `node_modules/freightutils-mcp/dist/tools.js` — the **installed, published** package, not a local clone. The familiar "npm inherits it through the REST proxy, no republish needed" pattern holds for data and `_source`, which the proxy passes through live; it does **not** hold for description text, which is baked into the tarball. Until this version is published and the website re-pins to it, every surface keeps serving the stale sentence. FAULT-13 distribution sync.

## 2.12.2 — 2026-08-03

### Changed

- **`uld_lookup` no longer claims the ULD data is provenance-verified — it is not, and 2.12.1's description said it was.** 2.12.1 changed the "Limitations" line to read "provenance-verified against ≥4 independent sources per record (the envelope's provenance_status says so)". The envelope stopped saying so: the website audit found all 16 records shipped `verified` while `chrome_verified_at` was null on every one of them and `sources` was an array of bare URL strings with no `accessed_at` slot at all — the dataset could not record the proof of the claim it was making. All 16 are now `pending`, so the hosted `/api/mcp` envelope returns `provenance_status: pending-verification` with medium confidence and a `PROVENANCE_PENDING` advisory. This package's description now matches: it states the provenance is PENDING, tells the caller to read `provenance_status` rather than trust the sentence, and says why — no source carries a timestamped content read and none has been second-agent verified. The count claim also changes from "≥4 independent sources" to "≥4 cited sources", because citing four URLs and independently verifying four sources are not the same statement and only the first one was ever true.
- **`uld_lookup` description now warns that pallets have no internal dimensions.** The six pallet records (PMC, PAG, PGA, PLA, PAJ, PMCQ7) previously stored `internalDimensions` byte-identical to `externalDimensions`; a pallet has no walls or roof, so an agent multiplying them got a volume for a cavity that does not exist — 12.65 m³ for PMC against its own published 11.5. Those fields are now `null` upstream, and the description directs callers to `max_build_up_height_cm` for the aircraft contour ceiling instead of multiplying dimensions.

Docs-only patch — no tool, schema or behaviour change in this package. Keeps the hosted `/api/mcp` tool descriptions (generated from this package) in sync with the website envelope — FAULT-13 distribution sync.

## 2.12.1 — 2026-07-23

### Changed

- **`uld_lookup` description now states provenance is verified, not pending.** The ULD dataset's provenance was reconciled to `verified` after all 16 records were cross-checked against ≥4 independent authoritative sources each (AKE at 6/6), so the tool's "Limitations" line no longer says "provenance pending independent verification" — it now reads that the specs are compiled from manufacturer and carrier-published sources and provenance-verified against ≥4 independent sources per record, while noting airline-specific ULD variants still differ (confirm operationally critical dimensions with the carrier). The response envelope's `_source.provenance_status` for `uld_lookup` returns `verified` accordingly. Docs-only patch — no tool, schema, or behaviour change; `airline_lookup`, `container_lookup` and `vehicle_lookup` keep their pending-verification limitation lines. Keeps the hosted `/api/mcp` description (generated from this package) in sync with the website envelope — FAULT-13 distribution sync.

## 2.12.0 — 2026-07-23

### Added

- **`adr_lq_eq_check` and `adr_exemption_calculator` now accept `packing_group` (I|II|III) and `variant_index`** to disambiguate a UN number that has more than one ADR Table A row. Many UN numbers carry several rows that differ by packing group and/or concentration — e.g. UN 1789 (PG II: LQ 1 L / E2 / TC 2 vs PG III: LQ 5 L / E1 / TC 3) or UN 1790 (three hydrogen-fluoride concentration bands with different transport categories). `packing_group` is an optional item field on both tools (plus a top-level field on `adr_exemption_calculator`'s single-substance form); `variant_index` matches the index `adr_lookup` already returns.

### Fixed

- **Multi-variant UNs no longer get a silent, wrong verdict.** Both tools previously resolved a UN to a single row by taking the first variant, then emitted a confident deterministic verdict against a possibly-wrong packing group. Now a UN that resolves to more than one row **without** a `packing_group` / `variant_index` returns `ok: false` with `blocking_errors: [{ code: "AMBIGUOUS_UN_VARIANT" }]`, `human_review_required: true`, and `candidates[]` (each candidate's `variant_index`, `packing_group`, `proper_shipping_name` and the tool-specific decision fields) under `result` — and **no** verdict. Supply a disambiguator to get a verdict. Single-row UNs are completely unchanged (backward compatible).
- The ambiguous response is HTTP 200 with `ok: false`, so the structured `candidates[]` flow through the stdio proxy intact (a non-2xx would surface only an error string).

## 2.11.2 — 2026-07-12

### Changed

- **Envelope-first: successful calls cost ONE API request again** (supersedes the 2.11.0/2.11.1 double-request caveat). Each `tools/call` now fetches the envelope with the API's `legacy_source` bridge (`?envelope=1&legacy_source=1`) and reconstructs the flat legacy text channel from `result` + the bridge's verbatim `_source` block (insert at `legacy_source_pos` when present, else append) — `content[0].text` stays **byte-identical** to 2.10.x/2.11.x for every tool, and `structuredContent` is the clean public v1 envelope with the bridge stripped (byte-equal to the default `?envelope=1` response). Error paths fall back to the flat call so error text keeps its exact legacy bytes (2 requests — the rare path). Anonymous and Pro rate-limit budgets are hit **once per successful call** again; transient network failures on the envelope leg get one retry.
- Requires freightutils.com API with the `legacy_source` bridge (live since 2026-07-12). Local tools (`get_subscribe_link`) are unaffected.

## 2.11.1 — 2026-07-11

### Fixed

- **`uld_lookup` description count corrected 15 → 16.** The 2.11.0 definitions rewrite carried the stale "15 types" figure from the previous description; the ULD dataset has held **16 types** since the HMA/AMJ additions, and a no-`type` listing returns 16 records. Caught by the pre-merge adversarial review of the website's hosted-description port (which generates the hosted `/api/mcp` text from this package, so both surfaces pick up the fix together). Docs-only patch — no tool, schema, or behaviour change.

## 2.11.0 — 2026-07-10

### Added

- **Typed output schemas + structured results on all 24 tools.** Every tool now declares an `outputSchema` (the FreightUtils v1 response envelope with a tool-specific `result` shape) and `tools/call` returns `structuredContent`: the envelope carries the answer under `result`, plus `confidence` (level + basis, match-quality score where applicable), `normalized_input` (interpreted inputs and defaults applied), `warnings` (e.g. `FUZZY_BEST_MATCH`, `PROVENANCE_PENDING`), `_source` (authority, checked date, provenance status) and a ready-to-use `citation`. Envelopes are built by the FreightUtils API itself (`?envelope=1`) — the same contract as the hosted `/api/mcp` surface and the REST opt-in, verified field-for-field.
- **Compatibility:** the flat JSON on the text channel (`content[0].text`) is **byte-identical** to 2.10.x for every tool, including error behaviour, so text-parsing consumers are unaffected. Non-error calls now also append the envelope's one-line citation as an additional text item. The five tools that already shipped `structuredContent` (`emissions_calculator`, `validate`, `ics2_check`, `airport_lookup`, `nearest_airport`) keep their text layout byte-identical, but their `structuredContent` is now the envelope (previously the flat body) — structured consumers of those five should read the payload under `result`.
- Note: each `tools/call` now makes two API requests (flat + envelope), which counts double against rate limits (anonymous: 25 requests/day per IP; error paths still cost one).

### Changed

- **All 24 tool definitions rewritten for agent intent-matching**: per-tool behaviour prose (limits, rounding, no-match and rate-limit signaling incl. `retry_after_seconds`), parameter descriptions with accepted formats, defaults and inline examples, an explicit "Returns:" line backed by the new output schema, proactive limitations ("structural check, not a registry lookup"; "reference data, not legal or compliance advice"), and cross-references between related tools (adr_lookup ↔ adr_lq_eq_check ↔ adr_exemption_calculator; cbm ↔ chargeable_weight ↔ consignment ↔ shipment_summary; airport_lookup ↔ nearest_airport; hs_code_lookup ↔ uk_duty_calculator; validate ↔ the lookups it defers to).
- Package description now leads with the typed, source-cited envelope alongside the neutral-reference positioning.

## 2.10.2 — 2026-07-08

### Changed

- **Docs/metadata refresh (no tool, schema, or behaviour change).** Corrected the `airline_lookup` dataset size in the README from **6,352 → 6,357** to match the live airline dataset (the count had held at 6,357 since its last additions; several surfaces still showed the stale figure). Cross-checked every other embedded dataset count against the live data — ADR 2,939, HS 6,940, UN/LOCODE 116,129, airports 85,555 all confirmed current. Tool count remains **24 MCP tools** (23 REST-backed + `get_subscribe_link`). Patch bump so the corrected metadata propagates to npm, the MCP Registry, Smithery, and Glama on their next scrape.

## 2.10.0 — 2026-06-24

### Added

- **New tool: `airport_lookup`** — look up an airport by IATA code (3 letters, e.g. `LHR`), ICAO code (4 chars, e.g. `EGLL`), or name/city search. Returns the full record (both codes, name, type, municipality, region, country, latitude/longitude, elevation), with ranked candidates for ambiguous names and an optional `type` filter. Proxies `GET /api/airports`.
- **New tool: `nearest_airport`** — find the airports nearest to a caller-provided `latitude`/`longitude`, sorted by great-circle (haversine) distance with `distance_km` on each result. Optional `radius_km`, `max_results` (1–50, default 10) and `type` filter. Coordinates are **input only — never stored or logged**. Proxies `GET /api/nearest-airport`.
- Both tools are backed by the public-domain **OurAirports** dataset (85,555 airports), cross-checked against OpenFlights + Wikidata, and registered via `server.registerTool()` with full output schemas + `structuredContent` and a `_source` citing OurAirports.
- **Tool count: 22 → 24** (REST surface: 21 → 23 endpoints).

## 2.6.0 — 2026-06-22

### Changed

- **Repositioned as the neutral freight reference layer for AI agents** (metadata/copy only — no tool, schema, or behaviour change). The `package.json` description, README lead, and `server.json`/registry description now lead with the neutral-layer voice: authoritative dangerous-goods, customs, location and freight-calculation data an agent can call and cite, from primary sources (ADR 2025 / UNECE, HS 2022 / WCO, IATA-regulated airline prefixes) — neutral by design, no freight to sell and no carrier to push. Mirrors the same repositioning applied across the website, OpenAPI spec, llms.txt and GitHub About so every source agents and directories read is consistent. Removed "basic usage" framing from the install copy. Still 19 tools, same names and schemas; minor bump so the corrected metadata propagates to npm, the MCP Registry, Smithery, and Glama on re-scan.

### Security

- Verified `@modelcontextprotocol/sdk` is on **1.29.0** (installed), at or above **1.26.0** which patches CVE-2026-25536 — no change required.

## 2.5.0 — 2026-06-19

### Changed

- **Loose-schema tightening across the tool inputs — garbage is now rejected at the schema layer while every legitimate input form still validates.** Several tools advertised a bare `z.string()` where the description promised a specific format, so malformed values passed validation and only failed (or silently returned nothing) downstream. Each is now constrained to exactly the forms its underlying data/logic accepts, with a clear error message, without narrowing any feature:
  - **`unit_converter`** — `from` is now an enum of the 17 supported unit codes (weight / volume / length); `to` is those plus the freight targets `chargeable_kg` and `freight_tonnes`. Unknown units are rejected with the valid set surfaced in `tools/list`.
  - **`hs_code_lookup`** — `code` must be 2–6 digits, `section` a Roman numeral (I–XXI), `query` ≥ 2 chars.
  - **`incoterms_lookup`** — `code` must be a 3-letter Incoterm code (any case).
  - **`uk_duty_calculator`** — `incoterm` is now the 11-value Incoterms enum (commodity_code `^\d{6,10}$` and origin_country `^[A-Za-z]{2}$` were already tight; regex form aligned with the website surface).
  - **`airline_lookup`** — `iata` `^[A-Za-z0-9]{2}$`, `icao` `^[A-Za-z]{3}$` (upgraded from length checks); the 2-char IATA / 3-char ICAO / 3-digit AWB-prefix / free-form country+query union is fully preserved.
  - **`unlocode_lookup`** — the function filter is now **`function_type`** (an enum of `port | airport | rail | road | icd | border`), renamed from the previous bare-string `function` to match the website MCP surface and validated as an enum; `code` / `country` regexes aligned to the website (`^[A-Za-z0-9]{5}$` / `^[A-Za-z]{2}$`). **Note:** callers that passed `function` must switch to `function_type`.
  - **`container_lookup` / `uld_lookup` / `vehicle_lookup`** — the slug/code selector now requires ≥ 2 chars; these accept a code **or** slug from a fixed reference set, so they stay permissive (the handler returns a clear "not found" for unknown values) rather than being narrowed to a brittle enum.

### Notes

- **No tool-count or tool-list change — still 19 tools, same names.** This is a FAULT 13 fix-once-mirror-everywhere release: the website `/api/mcp` surface ([`app/api/mcp/[transport]/route.ts`](https://github.com/SoapyRED/freighttools)) was tightened to the identical schemas in the same change, so `tools/list` and input validation match across both surfaces. `serverInfo.version` reads dynamically from `package.json`, now `2.5.0`. Minor bump because the advertised input schemas changed (stricter validation + the `unlocode_lookup` `function` → `function_type` rename).

## 2.4.1 — 2026-06-17

### Fixed

- **Keyless introspection: `resources/list` and `prompts/list` now succeed.** The server declared neither the `prompts` nor the `resources` capability, so a keyless `resources/list` / `prompts/list` returned JSON-RPC `-32601` "Method not found". Sandbox builders that compile from source and probe `initialize + tools/list + resources/list + prompts/list` with **no credentials** (e.g. Glama) failed on the last two calls — which froze our Glama listing on an old build. The server now declares `capabilities: { prompts, resources }` and answers both list methods (plus `resources/templates/list`) with an empty-but-valid result. `initialize`, `tools/list` (19 tools), `resources/list`, and `prompts/list` all succeed with no env key. The API key stays optional and call-time-only — startup and all four list methods never require it.

### Added

- **Explicit multi-stage `Dockerfile` + `.dockerignore`** so sandbox builders no longer infer the build. The builder stage runs `npm ci` + `npm run build`; the runtime stage installs prod-only dependencies and runs the stdio entry `dist/bin/cli.js` with no required environment. The Node base image, the build output dir (`dist`) and the entry are derived from `package.json` (`engines` / `bin`) and `tsconfig.json` (`outDir`), not hardcoded.

### Notes

- No tool-count or schema change — still 19 tools, same names and enriched schemas. `serverInfo.version` reads dynamically from `package.json`, now `2.4.1`. The behaviour change is purely additive (keyless list methods now respond), so this is a patch release. Mirrors the keyless-introspection contract the Glama/Smithery sandboxes require.

## 2.4.0 — 2026-06-16

### Changed

- **`consignment_calculator` upgraded to the canonical consignment v1 contract.** The tool now exposes a transport `mode` (sea | air | road) and a canonical `lines[]` shape — each line with `quantity`, `dims { l, w, h, unit }` (mm/cm/m/in) and `weight { value, unit }` (kg/g/t/lb), plus optional `description` / `hs_code` / `un_number` / `stackable` — alongside an `options` object (`air_volumetric_divisor` default 6000, `container_number`, `awb_number`). The legacy flat `items[]` array (cm/kg) is still accepted unchanged for backward compatibility. Output now includes per-line and grand totals (CBM, loading metres, volumetric and mode-specific chargeable weight), a `schema_version`, and objective advisory-only flags — implausible density, mode/option mismatch, dangerous-goods presence by UN number against the ADR 2025 reference (presence only, never a compliance verdict), and ISO 6346 container / IATA AWB check-digit validity — plus a best-effort disclaimer. The package proxies to the website `/api/consignment`, which is the single authoritative compute pipeline; the previous snake_case→camelCase item remap is removed (the endpoint now accepts both shapes). Canonical JSON Schema: <https://www.freightutils.com/schema/consignment.v1.json>.

### Notes

- No tool-count change — still 19 tools, same names. `serverInfo.version` reads dynamically from `package.json`, now `2.4.0`. Mirrors the website MCP + REST surface (FAULT 13 fix-once-mirror-everywhere).

## 2.3.0 — 2026-05-31

### Added

- **`FREIGHTUTILS_API_KEY` env var support.** [`apiGet`](src/api.ts) / [`apiPost`](src/api.ts) now build an `Authorization: Bearer` header from the env var on every outbound call when set. Backwards compatible — unset env var preserves the existing anonymous behaviour, so users running freely continue to work without code changes.

### Fixed

- **Stdio key passthrough.** Pro customers using the stdio transport were silently being rate-limited at the anonymous 25/day cap because the package was not forwarding the API key from the environment to the underlying `/api/*` HTTP calls. v2.3.0 closes this end-to-end — the same key honored by the remote `/api/mcp` transport now flows through the stdio path too.

### Updated

- **`npx freightutils-mcp ping` diagnostic** now reports observed tier. With `FREIGHTUTILS_API_KEY` set, the header now reads `auth: ✓ Authenticated as Pro` (or `Free`) after a successful `/api/auth/whoami` call; with the env var unset it reads `auth: ⚠ Anonymous (25/day cap)`. Adds a fourth informational line at the diagnostic header without changing the existing 3-check exit semantics.
- **README** — removed the "Known limitation: this npm package does not yet pass the API key through" wording from the Troubleshooting table; replaced with `FREIGHTUTILS_API_KEY` setup instructions. Added an "Authenticating with a Pro key" section under Installation with a stdio config example that wires `FREIGHTUTILS_API_KEY` into the `env` block of an MCP server entry.

## 2.2.0 — 2026-05-28

### Added

- **`npx freightutils-mcp ping` install diagnostic.** Single command that tells the user whether their install is working, in plain English. Three checks: (1) `GET /api/mcp/health` against the backend (proves the website is up; reports `mcp_version` and `tools_registered`); (2) in-process MCP handshake (`Client` ↔ `Server` via the SDK's `InMemoryTransport.createLinkedPair()` — proves the package loads and registers all `ALL_TOOLS.length` tools); (3) end-to-end `cbm_calculator` call with `l=120 w=80 h=100` and golden-value assert (`total_cbm/totalCbm ≈ 0.96 m³` — proves the network proxy works through to the website API). Exit code 0 on all-pass, 1 on any failure. Each ✗ prints a specific remediation message (network errors → check status page / `HTTPS_PROXY`; tools-count mismatch → reinstall; 429 → API key signup + note that the npm package does not yet pass keys through; `isError` → tool error body + issue link). `--help` and `--version` subcommands added alongside `ping`. ANSI colour disabled when stdout is not a TTY or `NO_COLOR=1` is set. The diagnostic is dynamic-imported in [`src/bin/cli.ts`](src/bin/cli.ts) so the cold-start cost of the diagnostic only hits the diagnostic path — the default stdio-server boot for MCP clients pays no extra import.

### Improved

- **README "Verify your setup" + "Troubleshooting" sections.** Two new top-level sections in [README.md](README.md): an install-verification block with the `ping` invocation and an example all-pass output, and a 6-row troubleshooting table mirroring the website's [/api-docs#mcp-setup](https://www.freightutils.com/api-docs#mcp-setup). The troubleshooting table documents the known anonymous-cap limitation (this package does not yet pass an API key through to proxied calls) so users hitting 429 see the workaround inline.

### Notes

- No tool surface changes — still 19 tools, same names, same behaviour. `serverInfo.version` continues to read dynamically from `package.json` via the `createRequire` pattern introduced in 2.1.1; verified intact post-bump.

## 2.1.1 — 2026-05-09

### Fixed

- **`serverInfo.version` was stuck at `1.0.8`** in `src/server.ts` even after 1.1.0 / 2.0.0 / 2.1.0 published. Smithery's admin probe reads `result.serverInfo.version` from the `initialize` response; the wire-level identity has been silently lying about the package version since the 1.0.7 fix. Replaced the hard-coded literal with a runtime `createRequire('../package.json')` read so the wire version always matches the npm-published release. Now reports `2.1.1`.
- **`server.json` description undercounted tools** (`"18 freight tools …"`). Updated to `"19 freight tools …, get_subscribe_link"` to match the 19-tool surface shipped in 2.1.0.

### Improved

- **Tighter Zod input constraints** for better agent-side errors:
  - `airline_lookup`: `iata.length(2)`, `icao.length(3)`, `prefix.regex(/^\d{3}$/)`, `query`/`country` min 2 chars.
  - `adr_lookup`, `adr_exemption_calculator`, `adr_lq_eq_check`: `un_number.regex(/^(UN)?\d{4}$/i)` (top-level and inside `items[]`).
  - `unlocode_lookup`: `code.length(5).regex(/^[A-Z0-9]{5}$/i)`, `country.length(2).regex(/^[A-Z]{2}$/i)`, `limit.min(1).max(100)`.
  - `uk_duty_calculator`: `commodity_code.regex(/^\d{6,10}$/)`, `origin_country.length(2).regex(/^[A-Z]{2}$/i)`.
- **`.strict()` declared on every top-level tool schema** — applied across all 19 tools at the source level. NOTE: this is a no-op at the wire today because the deprecated `server.tool()` overload passes only `schema.shape` to the SDK, which rebuilds the object in default `strip` mode (verified in `@modelcontextprotocol/sdk@1.26` `mcp.js#getZodSchemaObject → objectFromShape`). `.strict()` will become wire-effective once the planned migration to `server.registerTool()` ships (audit finding #4, slated for 2.2.0). Field-level constraints above (regex/length/min/max) DO take effect at the wire — verified by smoke test.

### Notes

No tool-call wire breakage. All previously-valid inputs remain valid; the new field-level constraints only reject inputs that were already malformed (e.g., a 4-letter IATA code, a country name in an ISO-2 slot). Tool surface, names, descriptions, and annotations are unchanged.

## 2.1.0 — 2026-05-01

### Added

- New tool: `get_subscribe_link`. Returns the FreightUtils `/pricing`
  URL plus tier / monthly limit / monthly price metadata. Use it when
  the user asks how to upgrade, hits a rate limit, or asks about
  pricing. Static response — no upstream API call. Tool description
  explicitly tells agents NOT to attempt checkout themselves; they
  should hand the URL to the user.

Tool count: **18 → 19**.

### Notes

Pairs with the website-side fix that wires `/api/mcp/*` through the
existing API rate-limit middleware so Pro keys get attributed against
the 50,000/month bucket on MCP traffic (previously: zero rate limiting
on the MCP surface, regardless of key). With v2.1.0 + the website fix,
agents using the npm-shipped MCP server with a Pro `Authorization:
Bearer fu_live_*` header will see `X-RateLimit-Limit: 50000` on
upstream API responses.

## 2.0.0 — 2026-04-25 (later — input-side casing)

### BREAKING

Tool input schemas migrated from `camelCase` to `snake_case` to match the response convention shipped in v1.1.0. AI agents that called these tools with the prior camelCase keys will now get a Zod validation error instead of a 200 response. **Re-prompt or update tool-call code.**

| Tool | Old key | New key |
|------|---------|---------|
| `uk_duty_calculator` | `commodityCode` | `commodity_code` |
| `uk_duty_calculator` | `originCountry` | `origin_country` |
| `uk_duty_calculator` | `customsValue` | `customs_value` |
| `uk_duty_calculator` | `freightCost` | `freight_cost` |
| `uk_duty_calculator` | `insuranceCost` | `insurance_cost` |
| `consignment_calculator` | `items[].grossWeight` | `items[].gross_weight` |
| `consignment_calculator` | `items[].palletType` | `items[].pallet_type` |
| `shipment_summary` | `freightCost` | `freight_cost` |
| `shipment_summary` | `insuranceCost` | `insurance_cost` |
| `shipment_summary` | `items[].palletType` | `items[].pallet_type` |
| `shipment_summary` | `items[].hsCode` | `items[].hs_code` |
| `shipment_summary` | `items[].unNumber` | `items[].un_number` |
| `shipment_summary` | `items[].customsValue` | `items[].customs_value` |

13 input keys renamed across 3 tools. Other tools (`cbm_calculator`, `chargeable_weight_calculator`, `ldm_calculator`, `pallet_fitting_calculator`, `unit_converter`, `adr_lookup`, `adr_exemption_calculator`, `airline_lookup`, `container_lookup`, `hs_code_lookup`, `incoterms_lookup`, `unlocode_lookup`, `uld_lookup`, `vehicle_lookup`) already used `snake_case` (or single-word) input keys in v1.x and are unchanged.

### Migration

```diff
- mcpClient.callTool('uk_duty_calculator', { commodityCode: '847989', originCountry: 'CN', customsValue: 1000 });
+ mcpClient.callTool('uk_duty_calculator', { commodity_code: '847989', origin_country: 'CN', customs_value: 1000 });
```

For `consignment_calculator` / `shipment_summary` items: rename inside each item object.

### Wire compatibility

The `/api/duty` endpoint accepts both casings on the request body (verified in the website's input parser); the v2.0.0 `uk_duty_calculator` handler sends snake_case directly to the API. The `/api/consignment` and `/api/shipment/summary` endpoints' input parsers only recognise camelCase aliases on item-level fields, so the v2.0.0 `consignment_calculator` and `shipment_summary` handlers map snake_case (caller-facing) → camelCase (wire) before calling the API. This is invisible to MCP callers but documented inline in `src/tools.ts` for future maintainers — the workaround can come out once the website's input parsers add snake_case aliases.

### Verified

`uk_duty_calculator` with snake_case inputs `{commodity_code, origin_country, customs_value}` returns 200 with response keys `commodity_code, commodity_description, origin_country, origin_country_name, cif_value, duty_rate, …` (zero camelCase keys). End-to-end confirmation that input + output now both follow the canonical convention.

## 1.1.0 — 2026-04-25

### Underlying API change (passes through to MCP responses)

The FreightUtils REST API now returns `snake_case` response fields site-wide. Six endpoints were migrated from `camelCase`: `/api/unlocode`, `/api/uld`, `/api/containers`, `/api/vehicles`, `/api/consignment`, `/api/duty`. All MCP tools in this package are passthrough — they forward the API response verbatim, so AI agents using these tools now see snake_case keys (e.g. `commodity_code`, `location_code`, `internal_length_cm`) instead of the prior camelCase forms.

**This is a breaking change for agents that pattern-matched on the old camelCase keys.** Re-prompt or update parsing logic to use the new snake_case forms. The website CHANGELOG entry on 2026-04-25 has the complete per-endpoint old → new field rename table.

### MCP-side work

- No code changes to tool implementations — every tool was already a passthrough wrapper around `apiGet` / `apiPost` (verified by static audit of `src/tools.ts`).
- Tool input schemas unchanged. The `uk_duty_calculator` tool continues to declare `commodityCode`/`originCountry`/`customsValue` etc. on input; the FreightUtils API still accepts both the camelCase and snake_case forms on POST `/api/duty`, so existing agent prompts continue to work. A future v2.0.0 may align the input schemas to snake_case as a deliberate breaking change.

### Docs

- README badges: added monthly + total npm downloads alongside the existing version + license + Glama score badges.

## 1.0.8 — 2026-04-21

Maintenance release synced with website MCP v1.0.8 (serverInfo + mirror — matches hotfix npm release).

## 1.0.7 — earlier

Smithery score fixes + root smithery.yaml.

## 1.0.6 — earlier

CVE-2026-25536 — sync to patched MCP SDK 1.26.0.
