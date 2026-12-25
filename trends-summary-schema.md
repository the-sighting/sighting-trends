# Trends summary file — JSON schema (DRAFT, Dec 4, 2026)

**Status: RULED Dec 5, 2026 (Sonny) — all 9 open points ruled; point 10 ruled Dec 6, 2026 (Sonny).** This document defines the one summary file the Sighting app
reads for "Follow the Trends". Nothing in this schema is implemented yet; no
code reads or writes this file. The trends repo now exists
(`github.com/the-sighting/sighting-trends`, created Dec 4, 2026, public). The summary file was first published there Dec 4, 2026 in Markdown; the JSON file and this schema doc are placed at the next publish (see §5 point 8).

## 0. What this schema is for — and the F-A6 resolution

Finding F-A6 (full-project review, Dec 4, 2026) found that brainstorm §8
Stage 4 and discoverability §2 describe different files: Stage 4 regenerates
"counts, top reasons, headline deals" only, while discoverability §2 requires
the summary file to also carry version + date, the latest events, a hook line,
per-vendor counts, and a thesis — and there was no JSON schema anywhere.

**Resolution, stated explicitly: there is one file, one shape. The Stage 4
output IS this file.** Stage 4 regenerates exactly the schema below, and
nothing else. The discoverability §2 field list is the schema's field list.
Stage 4's old output description ("counts, top reasons, headline deals") is
superseded by this document: "top reasons" is not a separate field — the
pattern the evidence supports is carried by `thesis` (§1.7), and the reasons
behind it are the counts, the events, and the deals themselves. If a future
Stage 4 change needs a new field, the schema changes first, here, and the
pipeline follows — the schema is the contract, the pipeline is the producer,
the app is the consumer.

Related rulings this schema encodes:

- **Q6 (Dec 4 ~03:37): latest events = FIVE, newest-first** — not the ten the
  discoverability doc originally proposed.
- **D7 (Dec 4 ~04:49 / ~04:55), SUPERSEDED Dec 5, 2026 (Sonny): publisher cadence = scheduled watches Mondays and Fridays**, plus event-driven publish within that watch. Latest events stay FIVE (Q6). (Brainstorm §8 Stage 1 and discoverability §6 updated to match.)
- **D18 (Dec 4 ~05:06): the publisher dial is a config file in the trends
  repo, versioned** — not an app setting and not part of this file. The dial
  lives beside this file in the same repo; it does not appear in the schema.
- **D10 (Dec 4 ~05:10): the thesis line ends "It's a trap!"** — the sole
  carve-out from the no-exclamation-mark rule.
- **D5/D6:** contribution preview and undo window are app-side; not in this file.
- **Host:** GitHub raw from the separate clean public trends repo
  (`the-sighting/sighting-trends`), never the app repo. The app fetches on mobile data or Wi-Fi (auto-check) or on manual "check for updates"; offline it shows the bundled copy
  with its date. The app does a full-file replacement, never a merge or diff.

## 1. Field table

Every field the app UI requires is in this table. "App use" states exactly
which screen element reads the field (discoverability §2). A field marked
required must be present in every published version; an optional field may be
absent (null or omitted) and the app must render without it.

### 1.1 Envelope — identity and freshness

| # | Field | Type | Req. | Format / constraints | App use |
|---|---|---|---|---|---|
| 1.1.1 | `schema_version` | integer | Required | `3` for this schema (v3, Dec 7, 2026 — adoptions broadened to any brand: `counts.flock_cities_adopted` renamed to `counts.cities_adopted` §1.2.5, `latest_adoptions[].incoming_vendor` now any vendor §1.4A.8). Bump only when the shape changes (a field added, removed, renamed, or retyped). The app rejects a file whose `schema_version` is higher than the version it understands, and falls back to its bundled copy. | Compatibility gate. Never displayed. |
| 1.1.2 | `version` | string | Required | Date-based, `YYYY-MM-DD.N` where `N` is the publish sequence for that day starting at 1, e.g. `2026-12-04.1`. Monotonically increasing; the app compares versions lexicographically to decide whether a fetched file is newer. See §3. | Never displayed directly; drives the update check. |
| 1.1.3 | `generated_at` | string | Required | ISO 8601 UTC timestamp, `YYYY-MM-DDTHH:MM:SSZ`, e.g. `2026-12-04T14:30:00Z`. The moment Stage 4 regenerated the file. | Never displayed directly; audit trail. |
| 1.1.4 | `as_of_date` | string | Required | Date, `YYYY-MM-DD`. The date the trends are current as of — normally the date of the newest event in the log, or the publish date if no new event since the last version. This is the date the UI shows. (RULED Dec 5, 2026 — §5 point 2.) | Header on "Follow the Trends" and on vendor detail links: "trends as of Dec 4". Also the offline note: "No connection — showing trends as of [date]." |
| 1.1.6 | `published_date` | string | Optional | Date, `YYYY-MM-DD`. The date this version was published (added Dec 25, 2026 — Sonny ruled the Trends header shows BOTH dates: publish date and newest-event `as_of_date`). Additive optional field; `schema_version` stays `3` so older app versions still parse the file and simply don't show it. | Header on "Follow the Trends": "published [date] · latest event [as_of_date]". Absent in versions before 2026-12-25.2; the app falls back to the as-of-only header. |
| 1.1.5 | `full_log_url` | string | Required | HTTPS URL of the full churn log (browser page), e.g. the trends repo's rendered log. Must be a stable public URL. | "Read the full churn log" link at the bottom of Trends; opens in the browser. The full log never ships in the app. |

### 1.2 The five counts

| # | Field | Type | Req. | Format / constraints | App use |
|---|---|---|---|---|---|
| 1.2.1 | `counts.flock_cities_dropped` | integer | Required | ≥ 0. Count of cities that have dropped Flock (verified entries in the churn log). Current value: **101**. | Counts row, first number: "cities dropped Flock (101)". Detail-page vendor link for Flock: "101 cities have dropped Flock". |
| 1.2.2 | `counts.axon_wins` | integer | Required | ≥ 0. Confirmed Axon wins (a council record or local-news corroboration; a vendor press release alone is never a win). Current value: **8**. | Counts row, second number: "Axon wins (8)". |
| 1.2.3 | `counts.ij_cancellations` | integer | Required | ≥ 0. Institute for Justice database cancellation count. Current value: **314**. Month-precision source; the file carries the count only, not per-entry dates. | Counts row, third number: "IJ cancellations (314)". |
| 1.2.4 | `counts.eff_sls_cancelled` | string | Required | A count with a `+` suffix, e.g. `"450+"`. A string, not an integer, because the source (SLS prose page, "450+ Flock customers cancelled") is a claim with a floor, not an exact dataset count. Pattern: `^[0-9]+\+$`. | Counts row, fourth number: "EFF/SLS (450+)". |
| 1.2.5 | `counts.cities_adopted` | integer | Required | ≥ 0. Count of cities/communities that adopted ALPR for the first time — any brand, verified the same way as the drops (a council record or local-news corroboration; a vendor press release alone is never an adoption). Counted from the verified rows in the pipeline's adoptions log, never from the churn log. A renewal or extension of an existing system is never an adoption, and a vendor switch is never an adoption. Current value: **0** (no verified adoptions recorded yet). | Counts row, fifth number: "cities adopted ALPR (0)". |

The five counts move only when the data moves. They are recomputed from the
full log at every regeneration; the publisher never hand-edits them.

### 1.3 Hook line

| # | Field | Type | Req. | Format / constraints | App use |
|---|---|---|---|---|---|
| 1.3.1 | `hook_line` | string | Required | One sentence, plain language, no hype, no exclamation mark. It is the newest event, stated in one line — not the most dramatic event. It must name the place, the event type in taxonomy words (see §1.4.4), and, where the event supports it, the running count it advances. Max 200 characters. Example: "Providence voted down Flock cameras, 9–3 — the 101st city to drop Flock." (Note: the discoverability doc's example used "banned" — that is not a taxonomy value; the corrected example above uses "voted down".) | The hook, shown in two places: the one-line trends strip at the top of the log screen, and the top of "Follow the Trends" as "What's trending: [hook_line]". 16sp — the largest text on the Trends screen. |

The hook line is generated from the newest event at regeneration time; it is stored as a field (not computed by the app) so the publisher controls the wording and the app never has to compose a sentence from event fields. (RULED Dec 5, 2026 — §5 point 3: derived mechanically from the newest event with a fixed template; the publisher may hand-edit before publish.) For a switched newest event the template is "{city} switched from Flock to {incoming vendor} — the {ordinal} switch from Flock." (Dec 8, 2026 — Sonny: switches, not Axon. The vendor comes from the event's `incoming_vendor` field, never hardcoded — the old template printed "to Axon" for a switch to any vendor — and the tail counts switches from Flock, not Axon wins.)

### 1.4 Latest events — five, newest-first

| # | Field | Type | Req. | Format / constraints | App use |
|---|---|---|---|---|---|
| 1.4.1 | `latest_events` | array of event objects | Required | Exactly 5 objects in v1 (Q6 ruling), sorted newest-first by `date` (ties broken by `id`). If the log holds fewer than 5 verified events, the array holds what exists; the app renders however many are present. Never more than 5 — the full list lives in the churn log, not here. | "Latest events" list on the Trends screen. |
| 1.4.2 | `latest_events[].id` | string | Required | Stable dedup key, derived from the pipeline dedup rule (brainstorm §8 Stage 3): normalized city + state + event type + date, slugified, e.g. `providence-ri-voted-down-2026-11-18`. Stable across regenerations: the same event keeps the same `id` forever, so the app can compare versions. Must be unique within the file. (RULED Dec 5, 2026 — §5 point 6.) | Identity only; never displayed. Used by the app to compute "NEW" (event `id` not seen in the previously stored file, or event `date` after the stored last-viewed date). |
| 1.4.3 | `latest_events[].city` | string | Required | Place name as written in the log, e.g. `"Providence"`. No "City of" prefix (normalized before matching). | Event row: place. |
| 1.4.4 | `latest_events[].state` | string | Required | US state abbreviation, two uppercase letters, e.g. `"RI"`. | Event row: place ("Providence, RI"). Also the state filter: the state picker filters this list by this field. |
| 1.4.5 | `latest_events[].date` | string | Required | Date of the decision, `YYYY-MM-DD`. This is the event date, not the publish date. | Event row: date. Also feeds the "NEW" dot (event date vs the locally stored last-viewed date) and the "No new events since [date]" state. |
| 1.4.6 | `latest_events[].event_type` | string (enum) | Required | Exactly one of: `"cancelled"`, `"switched"`, `"paused"`, `"voted-down"`, `"proposed"`, `"deactivated"`. These six are the taxonomy; no other value is valid. Normalisation note: brainstorm §8.3 Tier A writes "paused-suspended" and "voted down" — both map to `"paused"` and `"voted-down"` here. (RULED Dec 5, 2026 — §5 point 7; brainstorm §8.3 carries the matching edit.) "Proposed" and "Passed" are different tags; a proposed item is never shown as if it happened (Cleveland rule). | Event row: the event-type tag, shown as a word ("Cancelled", "Switched", "Voted down", "Proposed", "Paused", "Deactivated") — never colour alone. Also the event-type filter chips (the six taxonomy values). |
| 1.4.7 | `latest_events[].outgoing_vendor` | string or null | Required (nullable) | Vendor being dropped, e.g. `"Flock Safety"`. `null` only when the event has no outgoing vendor (e.g. a proposal to adopt a first system, or a deactivation with no named vendor). | Event detail (tap an event): outgoing vendor. |
| 1.4.8 | `latest_events[].incoming_vendor` | string or null | Required (nullable) | Replacement vendor, e.g. `"Axon"`. `null` when there is none — including the important case of a genuine removal with no replacement (San Diego). `null` must be rendered as "no replacement", never as a blank. | Event detail: incoming vendor (or none). |
| 1.4.9 | `latest_events[].summary` | string | Required | One line describing the event, plain language, ≤ 160 characters, e.g. `"City council voted 9–3 to end the Flock contract."` | Event row: the one-line description. |
| 1.4.10 | `latest_events[].contract_value` | string or null | Optional | Contract value where known, as written, e.g. `"$21.8M"`, `"$5.49M"`. `null` when unknown. Kept as a string because values arrive in mixed units ($M, $K, per-year vs total). | Event detail: contract value + term where known. |
| 1.4.11 | `latest_events[].contract_term` | string or null | Optional | Contract term where known, e.g. `"8yr"`, `"5 years"`. `null` when unknown. | Event detail, with contract value. |
| 1.4.12 | `latest_events[].source_url` | string | Required | HTTPS URL of the primary source for the event (council record, local news article, or tracker row). Must be a real, fetchable link — never a Google News redirect and never an AI summary. | Event detail: the source link, opened in the browser. Every event has one; the Library never strands the user without a source. |

Event-detail fields the UI shows but the summary does not need to repeat:
the detail view is place + date + event type + outgoing/incoming vendor +
contract value + term + source link — all covered by 1.4.3–1.4.12. No
additional detail field is required.

### 1.4A Latest adoptions — five, newest-first (v3, Dec 7, 2026)

Adoptions are tracked alongside drops (ruled Dec 6, 2026, Sonny;
broadened to any brand Dec 7, 2026, Sonny): a headline adoption count
(§1.2.5) plus the adoption events listed. An adoption is the first time
the tech is brought into a city/community/town — any brand. A renewal or
extension of an existing system is never an adoption, and a vendor switch
is never an adoption. "Adopted" is not a churn taxonomy value (§1.4.6):
adoption rows live in the pipeline's adoptions log, never in the churn
log, and never count as churn.

| # | Field | Type | Req. | Format / constraints | App use |
|---|---|---|---|---|---|
| 1.4A.1 | `latest_adoptions` | array of event objects | Required (may be empty) | 0–5 objects, sorted newest-first by `date` (ties broken by `id`). Same event-object shape as §1.4 (fields 1.4.2–1.4.12 below, with the adoption values stated). If no adoption is verified, the array is empty — the app renders "None verified yet." Never more than 5 — the full list lives in the adoptions log, not here. | "Latest adoptions" list on the Trends screen. |
| 1.4A.2 | `latest_adoptions[].id` | string | Required | As §1.4.2 (normalized city + state + event type + date, slugified), e.g. `springfield-il-adopted-2026-12-01`. Stable across regenerations. Must be unique within the file. | Identity only; never displayed. |
| 1.4A.3 | `latest_adoptions[].city` | string | Required | As §1.4.3. | Event row: place. |
| 1.4A.4 | `latest_adoptions[].state` | string | Required | As §1.4.4. | Event row: place. |
| 1.4A.5 | `latest_adoptions[].date` | string | Required | As §1.4.5 — date of the decision, `YYYY-MM-DD`. | Event row: date. |
| 1.4A.6 | `latest_adoptions[].event_type` | string (enum) | Required | Always `"adopted"`. The only value valid in this array. | Event row: the event-type tag, shown as the word "Adopted". |
| 1.4A.7 | `latest_adoptions[].outgoing_vendor` | string or null | Required (nullable) | Always `null` — an adoption drops no vendor. | Event detail: outgoing vendor (none). |
| 1.4A.8 | `latest_adoptions[].incoming_vendor` | string or null | Required (nullable) | The vendor being adopted — any brand (Flock Safety, Axon, Vigilant, Genetec, etc.), or null if the log row does not name one. | Event detail: incoming vendor. |
| 1.4A.9 | `latest_adoptions[].summary` | string | Required | As §1.4.9, ≤ 160 characters, e.g. `"City council approved a first Flock contract, 6–1."` | Event row: the one-line description. |
| 1.4A.10 | `latest_adoptions[].contract_value` | string or null | Optional | As §1.4.10. | Event detail: contract value + term where known. |
| 1.4A.11 | `latest_adoptions[].contract_term` | string or null | Optional | As §1.4.11. | Event detail, with contract value. |
| 1.4A.12 | `latest_adoptions[].source_url` | string | Required | As §1.4.12 — primary source, HTTPS. Must be a real, fetchable link — a council record or local-news article, never a vendor press release alone. | Event detail: the source link, opened in the browser. |

### 1.5 Headline deals

| # | Field | Type | Req. | Format / constraints | App use |
|---|---|---|---|---|---|
| 1.5.1 | `headline_deals` | array of deal objects | Required | 1–5 objects, ordered by significance as judged at regeneration (not by date). These are the deals that explain the pattern. If a deal stops being a headline deal it is dropped from this array — it stays in the full log. | "Headline deals" section on the Trends screen. |
| 1.5.2 | `headline_deals[].id` | string | Required | Stable slug, e.g. `reno-nv-axon-2026`. Unique within the file. | Identity only; never displayed. |
| 1.5.3 | `headline_deals[].city` | string | Required | As 1.4.3. | Deal row: place. |
| 1.5.4 | `headline_deals[].state` | string | Required | As 1.4.4. | Deal row: place. |
| 1.5.5 | `headline_deals[].title` | string | Required | Short label, ≤ 80 characters, e.g. `"Reno signs $21.8M / 8yr Axon deal"`. | Deal row: headline. |
| 1.5.6 | `headline_deals[].value` | string or null | Optional | As 1.4.10. | Deal row/detail. |
| 1.5.7 | `headline_deals[].term` | string or null | Optional | As 1.4.11. | Deal row/detail. |
| 1.5.8 | `headline_deals[].note` | string | Required | One or two sentences explaining why this deal matters, e.g. `"500 cameras actually deactivated, no replacement — the largest real exit, and rare."` | Deal row/detail: the explanation that makes the counts mean something. |
| 1.5.9 | `headline_deals[].source_url` | string | Required | As 1.4.12 — primary source, HTTPS. | Deal source link, opened in the browser. |

Current headline deals (from the churn log, to be carried in v1):

- **Reno** — $21.8M / 8yr (Axon).
- **Norwalk** — $5.49M.
- **San Diego** — 500 cameras actually deactivated, no replacement — the
  largest real exit, and rare.

### 1.6 Per-vendor counts

| # | Field | Type | Req. | Format / constraints | App use |
|---|---|---|---|---|---|
| 1.6.1 | `per_vendor_counts` | object (map) | Required | Keys are vendor display names, e.g. `"Flock Safety"`, `"Axon"`. Values are objects (see 1.6.2–1.6.3). At minimum Flock and Axon must be present in every version. New vendors are added as keys when the log first records them; a vendor with zero events is omitted, not listed as zero. (RULED Dec 5, 2026 — §5 point 4: dropped = cities that dropped the vendor, wins = contracts gained as the incoming vendor.) | Detail-page vendor trends links. |
| 1.6.2 | `per_vendor_counts[<vendor>].dropped` | integer | Required | ≥ 0. Number of cities/jurisdictions that dropped this vendor (verified entries). Flock: **101**. Axon: 0 (Axon is the incoming vendor in the current data; its `dropped` is 0 and must still be present so the field is never missing). | Detail-page vendor link: "Follow the Trends: Flock — 101 cities have dropped Flock". |
| 1.6.3 | `per_vendor_counts[<vendor>].wins` | integer | Required | ≥ 0. Number of confirmed wins (contracts gained as the incoming vendor). Axon: **8**. Flock: 0. | Detail-page vendor link for a vendor that is gaining contracts. |

### 1.7 Thesis

| # | Field | Type | Req. | Format / constraints | App use |
|---|---|---|---|---|---|
| 1.7.1 | `thesis` | string | Required | The pattern the evidence supports, in plain language, two sentences. Ruled wording (discoverability Q7, option C, Dec 4 ~03:44): "Flock is losing contracts, not the surveillance state. Cities switch vendors and the cameras stay — but 'Flock' became the word for all ALPR. It's a trap!" Unchanging until the evidence changes it. The trailing "It's a trap!" is the ruled D10 carve-out from the no-exclamation-mark rule — it is the only exclamation mark allowed in this file. | Shown under the counts row on the Trends screen. The app renders it verbatim; it never composes or paraphrases it. |

### 1.8 Corrections and addenda

| # | Field | Type | Req. | Format / constraints | App use |
|---|---|---|---|---|---|
| 1.8.1 | `corrections` | array of correction objects | Required (may be empty) | Corrections are addenda, never silent edits (brainstorm §8 Stages 3–4, §8.5). The original log row stands; the correction is appended here and the summary is regenerated from the corrected log. The array holds the corrections that affect the current summary (i.e. corrections to events, counts, or deals that appear in this file). Older corrections that no longer affect any field in this file are dropped from this array — the full history lives in the churn log, not here. | The app does not display corrections as a list. Their effect is what the app shows: corrected counts, corrected events, corrected deals. This field exists so a reader of the file can see that a value was corrected and why, without opening the log. |
| 1.8.2 | `corrections[].corrects_event_id` | string or null | Required (nullable) | The `id` of the event or deal this correction applies to (1.4.2 / 1.5.2). `null` when the correction is to a count rather than a single event/deal. | Audit only. |
| 1.8.3 | `corrections[].date` | string | Required | `YYYY-MM-DD` — the date the correction was published. | Audit only. |
| 1.8.4 | `corrections[].note` | string | Required | One or two sentences stating what was wrong and what it now is, e.g. `"Cleveland: contract was reported as lapsed; later record shows it was extended. Status corrected from deactivated to paused."` | Audit only. |

Status changes (proposed → cancelled / approved / rejected) are not
corrections: they are recorded in the log as status-change records and the
summary uses the latest status, with the event keeping its original `id`.

### 1.9 Stats block — numbers at a glance (added Dec 8, 2026)

The home "Follow the Trends" card shows the numbers at a glance. The
`stats` block carries the analysis the card renders; it is additive and
optional — a file without it still parses, and the app shows the five
counts alone. It does not bump `schema_version` (§1.1.1): no field was
renamed or retyped, and the app renders without `stats` when absent.

| # | Field | Type | Req. | Format / constraints | App use |
|---|---|---|---|---|---|
| 1.9.1 | `stats` | object | Optional | Added Dec 8, 2026. Carries the outcome breakdown and the pace, computed from the churn log at regeneration. | Home trends card stats block. Absent → counts alone. |
| 1.9.2 | `stats.by_outcome` | object (map) | Required within `stats` | Keys are the six taxonomy values (§1.4.6): `"cancelled"`, `"switched"`, `"voted-down"`, `"paused"`, `"deactivated"`, `"proposed"`. Values are integers ≥ 0. The six values sum to `counts.flock_cities_dropped` — the breakdown of all dropped cities, after applied status changes (a row's effective status, not its original text). The app shows only outcomes above zero, one per line under "Of the N drops:" (plain list, Dec 8, 2026). | Home trends card: "Of the 104 drops:" then one line per outcome — "Cancelled 82", "Switched 5", "Voted down 7", "Paused 7", "Deactivated 2", "Proposed 1". |
| 1.9.3 | `stats.events_last_30_days` | integer | Required within `stats` | ≥ 0. Count of log events dated within 30 days back from `as_of_date` (the newest event), not from today — the data is event-dated. | Home trends card: "19 events in the last 30 days". |

## 2. Complete example document

Realistic values from the churn log as of Dec 4, 2026. Event dates, vote
tallies, and contract details below are illustrative of the shape — the
publisher fills them from verified log entries at regeneration time; only the
four counts (101 / 8 / 314 / 450+) plus the adoption count (0), the three headline deals, the thesis, and
the taxonomy are asserted as current fact in this draft.

```json
{
  "schema_version": 1,
  "version": "2026-12-04.1",
  "generated_at": "2026-12-04T14:30:00Z",
  "as_of_date": "2026-12-04",
  "full_log_url": "https://github.com/the-sighting/sighting-trends/blob/main/churn-log.md",
  "counts": {
    "flock_cities_dropped": 101,
    "axon_wins": 8,
    "cities_adopted": 0,
    "ij_cancellations": 314,
    "eff_sls_cancelled": "450+"
  },
  "hook_line": "Providence voted down Flock cameras, 9–3 — the 101st city to drop Flock.",
  "latest_events": [
    {
      "id": "providence-ri-voted-down-2026-11-18",
      "city": "Providence",
      "state": "RI",
      "date": "2026-11-18",
      "event_type": "voted-down",
      "outgoing_vendor": "Flock Safety",
      "incoming_vendor": null,
      "summary": "City council voted 9–3 to end the Flock contract.",
      "contract_value": null,
      "contract_term": null,
      "source_url": "https://example.org/providence-council-2026-11-18"
    },
    {
      "id": "san-diego-ca-deactivated-2026-10-02",
      "city": "San Diego",
      "state": "CA",
      "date": "2026-10-02",
      "event_type": "deactivated",
      "outgoing_vendor": "Flock Safety",
      "incoming_vendor": null,
      "summary": "500 cameras actually deactivated, no replacement — the largest real exit.",
      "contract_value": null,
      "contract_term": null,
      "source_url": "https://example.org/san-diego-deactivation-2026-10-02"
    },
    {
      "id": "reno-nv-switched-2026-09-14",
      "city": "Reno",
      "state": "NV",
      "date": "2026-09-14",
      "event_type": "switched",
      "outgoing_vendor": "Flock Safety",
      "incoming_vendor": "Axon",
      "summary": "Reno dropped Flock and signed Axon, $21.8M over 8 years.",
      "contract_value": "$21.8M",
      "contract_term": "8yr",
      "source_url": "https://example.org/reno-axon-2026-09-14"
    },
    {
      "id": "norwalk-ct-switched-2026-08-21",
      "city": "Norwalk",
      "state": "CT",
      "date": "2026-08-21",
      "event_type": "switched",
      "outgoing_vendor": "Flock Safety",
      "incoming_vendor": "Axon",
      "summary": "Norwalk switched to Axon in a $5.49M deal.",
      "contract_value": "$5.49M",
      "contract_term": null,
      "source_url": "https://example.org/norwalk-axon-2026-08-21"
    },
    {
      "id": "everett-wa-cancelled-2026-07-30",
      "city": "Everett",
      "state": "WA",
      "date": "2026-07-30",
      "event_type": "cancelled",
      "outgoing_vendor": "Flock Safety",
      "incoming_vendor": null,
      "summary": "Council cancelled the Flock contract; cameras later turned back on (see corrections).",
      "contract_value": null,
      "contract_term": null,
      "source_url": "https://example.org/everett-council-2026-07-30"
    }
  ],
  "latest_adoptions": [],
  "headline_deals": [
    {
      "id": "reno-nv-axon-2026",
      "city": "Reno",
      "state": "NV",
      "title": "Reno signs $21.8M / 8yr Axon deal",
      "value": "$21.8M",
      "term": "8yr",
      "note": "The switch that shows the pattern: Flock loses the contract, Axon gains it, the cameras stay.",
      "source_url": "https://example.org/reno-axon-2026-09-14"
    },
    {
      "id": "norwalk-ct-axon-2026",
      "city": "Norwalk",
      "state": "CT",
      "title": "Norwalk switches to Axon, $5.49M",
      "value": "$5.49M",
      "term": null,
      "note": "A mid-size switch — the pattern repeating at city scale, not just in big metros.",
      "source_url": "https://example.org/norwalk-axon-2026-08-21"
    },
    {
      "id": "san-diego-ca-deactivation-2026",
      "city": "San Diego",
      "state": "CA",
      "title": "San Diego deactivates 500 cameras, no replacement",
      "value": null,
      "term": null,
      "note": "500 cameras actually deactivated, no replacement — the largest real exit, and rare.",
      "source_url": "https://example.org/san-diego-deactivation-2026-10-02"
    }
  ],
  "per_vendor_counts": {
    "Flock Safety": {
      "dropped": 101,
      "wins": 0
    },
    "Axon": {
      "dropped": 0,
      "wins": 8
    }
  },
  "thesis": "Flock is losing contracts, not the surveillance state. Cities switch vendors and the cameras stay — but 'Flock' became the word for all ALPR. It's a trap!",
  "corrections": [
    {
      "corrects_event_id": "everett-wa-cancelled-2026-07-30",
      "date": "2026-11-05",
      "note": "Everett turned the cameras back on after the cancellation; status corrected — the cancellation stands as an event, the cameras are no longer off."
    }
  ]
}
```

Notes on the example: the `source_url` values use `example.org` placeholders
because this draft was written from the design docs, not from the churn log
itself — the publisher replaces them with the real primary-source URLs at
first regeneration. The Providence event is the discoverability doc's hook
example (corrected to the taxonomy word "voted down"); Everett is the
brainstorm §8.4 retraction example. Reno, Norwalk, and San Diego are the
ruled headline deals with their log values.

## 3. Versioning, checksum, and publication

- **Version (`version` field):** date-based, `YYYY-MM-DD.N`, `N` starting at
  1 each day (brainstorm §8 Stage 5, e.g. `2026-12-04.1`). A new publish —
  new events, a correction, or a thesis change — bumps the version. A
  regeneration with no change to any field produces no new version and no
  publish. The app compares `version` to the version it holds; equal means
  up to date, greater means download.
- **SHA-256 checksum:** Stage 5 computes the SHA-256 of the published file
  and publishes the checksum alongside it (sidecar `trends-summary.json.sha256` in the same repo — RULED Dec 5, 2026, §5 point 1).
  The app verifies the checksum before applying a downloaded file; a mismatch
  means the download is discarded and the bundled/last-good copy stays in
  place. A checksum failure is never rendered to the user as "no trends" —
  the app keeps showing the old file with its old date.
- **Publish step (Stage 5):** bump version, compute checksum, commit + push
  to the trends repo, write a run log (what ran, what was found, what was
  queued, what failed). The app picks the file up on its next check (auto-check on any network, or manual "check for updates").
- **Regeneration (Stage 4):** deterministic from the full log — same log,
  same output, every time. Counts recomputed, latest five re-selected,
  hook line re-derived from the newest event, headline deals refreshed,
  per-vendor counts recomputed. The app never merges or diffs: full-file
  replacement only.
- **Cadence:** scheduled watches, Mondays and Fridays (D7 as superseded Dec 5, 2026), plus event-driven
  publish within that watch. A batch of verified events makes a new version;
  there is no publish on a schedule with nothing new to publish.
- **File size:** summary only, well under 100 KB. The full churn log is never
  in this file.

## 4. What the app does with this file (consumer contract)

- Fetches on auto-check (any network — mobile data or Wi-Fi) or manual "check for updates"; offline, the
  check action is present but greyed with "No connection — showing trends as
  of [date]." (Wi-Fi-only wording superseded Dec 5, 2026 by the any-network ruling.)
- Verifies SHA-256, then full-file replacement. On any failure (fetch,
  checksum, parse, unknown `schema_version`) it keeps the current file and
  shows its date honestly.
- Renders: header "trends as of [as_of_date]"; hook line; five counts;
  thesis; five latest events newest-first with word tags and locally computed
  NEW dots (event date vs stored last-viewed date — no file field needed);
  event-type and state filters over `latest_events`; headline deals; vendor
  links from `per_vendor_counts`; full-log link from `full_log_url`.
- Library default tab: Trends if any event is newer than the user's last
  visit, otherwise the last tab visited — computed locally from event dates.
- "No new events since [date]" when nothing is new — the app never reshuffles
  old events to look fresh.
- The file is the same for every user: no location-based trends, no
  personalisation, newest-first always.

## 5. Open points — RULED Dec 5, 2026 (Sonny)

These were genuine gaps in the source documents. All ten are now RULED; the rulings below are the schema's contract:

1. **File name and path in the trends repo — RULED Dec 5, 2026.** `trends-summary.json` at the repo root; checksum sidecar `trends-summary.json.sha256` at the root; full log `churn-log.md` at the root. The §2 example's paths are now the ruling, not placeholders.
2. **`as_of_date` semantics — RULED Dec 5, 2026.** The newest event's date, or the publish date when no event is newer (§1.1.4). The date tells the user how fresh the *news* is; the publish date already lives in `version` and `generated_at`.
3. **Hook-line authorship — RULED Dec 5, 2026.** The pipeline derives it mechanically from the newest event with a fixed template (§1.3.1); the publisher may hand-edit it before publish. Hand-editing is the safety valve, not the default.
4. **Per-vendor counts beyond Flock and Axon — RULED Dec 5, 2026.** A vendor entry is added when the log first records a verified event for it (§1.6.1). `dropped` = cities that dropped the vendor; `wins` = contracts gained as the incoming vendor. A vendor with zero events is omitted, not listed as zero.
5. **The IJ and EFF/SLS counts' update rule — RULED Dec 5, 2026.** Re-check both at every watch (Monday and Friday); a change is worth a new version only if the displayed number changes. A re-check that finds no change produces no version.
6. **Event `id` format — RULED Dec 5, 2026.** The §1.4.2 slug: normalized city + state + event type + date, slugified, e.g. `providence-ri-voted-down-2026-11-18`. Stable forever. The ±30-day dedup window stays a pipeline matter, not part of the `id`.
7. **Taxonomy spelling — RULED Dec 5, 2026.** The file normalises to `"paused"` / `"voted-down"` (§1.4.6); the app displays them as words ("Paused", "Voted down"), never the raw slug. Brainstorm §8.3 carries the matching edit (applied Dec 5, 2026).
8. **Placement — RULED Dec 5, 2026.** `trends-summary.json` + `trends-summary.json.sha256` at the repo root, published at the next publish (next watch — Monday Dec 7, 2026 — or next verified event). This schema doc is placed in the repo too, as `trends-summary-schema.md`, so the contract sits beside the file it describes. The goal-files copy stays as the working copy.
9. **Schema evolution — RULED Dec 5, 2026.** §1.1.1 stands: the app rejects a higher `schema_version` and falls back to its bundled copy. A v2 ships only with the app update that understands it. The repo root always holds the latest version only; older versions live in git history.
10. **ALPR adoptions tracked, any brand — RULED Dec 6, 2026 (Sonny); broadened Dec 7, 2026 (Sonny).** Adoptions are tracked alongside drops: a headline adoption count (`counts.cities_adopted`, §1.2.5) plus the adoption events listed (`latest_adoptions`, §1.4A, newest-first, max 5). An adoption is the first time the tech is brought into a city/community/town — any brand; a renewal or extension is never an adoption, and a vendor switch is never an adoption, and "adopted" is not a churn taxonomy value — adoption rows live in the pipeline's adoptions log, never in the churn log. This is schema v3 (§1.1.1). The 0.5.0 app understands v1 and rejects a higher version, falling back to its bundled copy — that fallback is by design, not a bug; the app shows the v3 adoptions only after an app build that understands v3.
## Sources

- Discoverability doc, `goals/database-and-trends-discoverability/files/database-trends-discoverability-20261204.md` §2 (UI requirements), §5–§6.
- Brainstorm doc, `goals/alpr-app-optimization-and-sharing-brainstorm/files/app-optimization-brainstorm-20261204.md` §5 (update path), §8 Stages 3–5 (dedup, regenerate, publish), §8.3 (Tier A/B, Cleveland rule, dial), §8.4 (retraction/addendum).
- Full-project review, `goals/alpr-camera-identification-tool/files/full-project-review-20261204.md` — F-A6 (the conflict this schema resolves), F-A7 (weekly cadence), F-U4 (thesis carve-out), F-U7 (hook "banned" note).
- Rulings: Q6 (five latest events), D7 (weekly watch, Thursdays — superseded Dec 5, 2026: Monday + Friday watches), D10 (thesis exclamation carve-out), D18 (publisher dial = versioned config file in the trends repo). Dec 5, 2026 (Sonny): §5 points 1–9 ruled; Wi-Fi-only fetch wording superseded by the any-network ruling.
