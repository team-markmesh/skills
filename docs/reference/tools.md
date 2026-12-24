# Tool reference

The MCP server at `https://markmesh.com/mcp` lists 21 tools. Every tool but
`search_trademarks` needs an account (an OAuth connection or an API key) and
runs as that workspace, under the same permissions and rate limits as the
MarkMesh REST API.

## Which tools, on which plan

| Tool | Without an account | Free | Professional |
|---|---|---|---|
| `search_trademarks` | yes | yes | yes |
| `list_trademarks`, `list_filings`, `get_filing`, `list_clients`, `list_workspaces` | no | yes | yes |
| `get_usage` | no | yes (never counted) | yes (never counted) |
| `create_client` | no | yes | yes |
| `search_trademark_offices`, `search_trademark_conflicts` | no | index only | index + offices asked live |
| `import_filing_from_office` | no | when the index holds the filing | also from the office |
| `refresh_filing_from_office` | no | no | yes |
| `list_watches`, `update_watch_recipient`, `delete_watch`, `watch_changes_since` | no | yes | yes |
| `list_name_watches`, `delete_name_watch`, `name_matches_since` | no | yes | yes |
| `create_watch`, `create_name_watch` | no | no | yes |
| the office's full record in `get_filing`'s `history` | no | the dates MarkMesh holds | yes |

Free is $0 for 1,000 requests a month, no card. Professional is $199 a month
(excl. tax) for 100,000 requests. A call that needs Professional returns an
error naming the plan.

The former names `search_office` and `search_conflicts` are still accepted
in `tools/call` but are not listed; use the names above.

## Allowance and billing

- Each **successful** tool call counts as one request. A failed call costs
  nothing.
- Connecting, `tools/list`, `get_usage` and delivered webhooks are never
  counted.
- With the allowance used up, a tool call returns a **tool error** saying so
  (the REST API answers 402). Top-ups are opt-in, with a monthly spend
  limit, both set by an admin in the web app.
- Call `get_usage` when unsure and before long batches.

## Argument shape: flat or wrapped in `input`

Some tools take their arguments **flat**; others need them under an `input`
object. Getting it wrong returns `"<field>: is required"`, which looks as if
you left the field out rather than put it in the wrong place. MCP clients
read the schema and build the call themselves; this table is for
hand-written requests and for debugging.

| Tool | Shape |
|---|---|
| `list_trademarks`, `list_clients`, `list_workspaces`, `list_watches`, `list_name_watches` | **flat**: `filter`, `sort`, `limit`, `offset`, `result_type` |
| `list_filings`, `get_filing`, `watch_changes_since`, `name_matches_since` | the same **flat**, and their own arguments in **`input`** (required; send `{}` when you have none) |
| `refresh_filing_from_office`, `delete_watch`, `delete_name_watch` | **flat**: `id` |
| `update_watch_recipient` | `id` **flat**, the fields to change in **`input`** (`input` is required) |
| `search_trademarks`, `search_trademark_offices`, `search_trademark_conflicts`, `import_filing_from_office`, `create_client`, `create_watch`, `create_name_watch`, `get_usage` | **`input`** (`get_usage` takes `{"input": {}}` for your own workspace) |

```json
{"name": "get_filing", "arguments": {"filter": {"field": "id", "operator": "eq", "value": "<uuid>"}, "input": {}}}
{"name": "watch_changes_since", "arguments": {"input": {"since": "2026-12-01T00:00:00Z"}}}
{"name": "update_watch_recipient", "arguments": {"id": "<uuid>", "input": {"notification_channel": "email"}}}
{"name": "get_usage", "arguments": {"input": {}}}
```

## Read parameters

`list_trademarks`, `list_filings`, `get_filing`, `list_clients`,
`list_workspaces`, `list_watches`, `list_name_watches` (and the flat part of
`watch_changes_since` and `name_matches_since`). All optional.

| Param | Type | Notes |
|---|---|---|
| `filter` | object | A condition `{"field": …, "operator": …, "value": …}` or a nestable `{"and": […]}` / `{"or": […]}` group. Operators include `eq`, `not_eq`, `in`, `ilike`, `contains`, `is_nil`, `greater_than`, `less_than` (and the `_or_equal` forms). For `in` the value is an array; for `is_nil`, `true` or `false`. |
| `sort` | array | `[{"field": "expiry_date", "direction": "asc"}]` |
| `limit` | integer | Default 25. |
| `offset` | integer | Default 0. |
| `result_type` | string or object | `run_query` (default), `count`, `exists`, or `{"aggregate": "max", "field": "expiry_date"}`. |

Notable fields:

- **`list_trademarks`**: `id`, `name`, `status`, `closed_reason`,
  `client_id` (`null` for a mark of the workspace's own),
  `trademark_group_id`, `provenance` (says the workspace created the record;
  cite its filings instead).
- **`list_filings`**: `id`, `status`, `official_status`, `mark_text`,
  `mark_type`, `application_number`, `registration_number`,
  `publication_number`, `filing_date`, `publication_date`,
  `registration_date`, **`expiry_date`**, **`renewal_date`**,
  **`renewal_status`**, `owner_name(s)`, `representative_name(s)`,
  `vienna_classes`, `madrid_designations`, `opposition_ends_on` (the last day
  on which somebody can oppose the mark, **only where its office states it**;
  MarkMesh never calculates one, and without it a period may still be
  running), `provenance`. Renewal dates live here; there is no separate
  deadlines tool. In `input`: `opposition_ends_before` (a date: what ends
  before it and is not over).
- **`get_filing`**: one filing in full. Everything `list_filings` returns,
  plus `filing_classes` (Nice classes with the goods and services text) and
  `history` (what happened to the mark at its office since it was filed).
  Filter by `id` (from `list_filings`, `list_trademarks`, or `list_watches`
  for a mark that is only watched). See **A filing's history** below.
- **`list_clients`**: `id`, `name`, `type`, `status`, contact and address
  fields, `external_id`.
- **`list_workspaces`**: your workspace and its sub-workspaces: `id`,
  `name`, `is_sandbox`, `parent_org_id` (set on a sub-workspace),
  `external_ref` (your own reference), billing fields. Pass a
  sub-workspace's `id` as `organization_id` to `create_client` or
  `get_usage`.
- **`list_watches`**: `id`, `filing_id`, `recipient_mode`,
  `notification_channel`, and the watched `filing` with its `provenance`.
- **`list_name_watches`**: `id`, `name`, `offices`, `nice_classes`,
  `sounds_alike`, `trademark_id`, when it last looked, and `registers`: for
  each office how far the data goes (`data_as_of`) and `alerts`: `on`,
  `behind` (no alert until the data is current) or `not_held`.

## What every record carries

| Field | Meaning |
|---|---|
| `office` / `jurisdiction` | Which register the record came from. |
| `served_from` | `local` = from the MarkMesh index. `external` = fetched from the office during this call. |
| `fetched_at` | When that data was captured. Use it to say how fresh an answer is. |
| `citation.kind` | `office_record` → deep link to THIS record, safe to cite. `office_portal` → the office publishes no per-record page; the link is only its search form, **do not cite it as a specific mark**. `unavailable` → no public URL held. |
| `citation.url` | The URL, or `null`. |

Keyless `search_trademarks` results carry the office, `served_from` and
`fetched_at`, without a citation.

Cross-office calls also return an `offices` map with `attempted`,
`succeeded`, `failed`, `timed_out` and `not_asked_live`. **An office that did
not answer, or was not asked, is not an office that found nothing.**
`not_asked_live` lists offices only a live lookup could have answered; on
Free they are named there instead of being asked, so the answer for them is
index-only.

## `search_trademarks`

The one tool that runs without an account. Up to 10 matches from the
MarkMesh index: mark text, status, register (`jurisdiction`), Nice classes
and dates, plus `total` and `office_counts`. Without an account: no owner
data, no application or registration number, no citation link, and calls
are limited per IP address (about 10 a minute, 100 a day).

| Param | Type | Required | Notes |
|---|---|---|---|
| `query` | string | yes | The mark, as text (e.g. `aurora`). |
| `offices` | array of string | no | Registers to search, as country or region codes or office names. Omitted: every register the index holds. |
| `sounds_alike` | boolean | no | Also find marks that sound like the query. Default `true`. |

## Why a result is there

Every search and conflict result says so in `match`:

| `match` | Meaning |
|---|---|
| `same` | The same name. |
| `sounds_alike` | Spelt otherwise, sounds the same: PHOTO NIGHT for `foto nite`. |
| `similar_spelling` | Spelt almost the same, or the name is part of it. |
| `null` | Its owner, a number or another text was found, not its name. |

Sound is modelled for names in Latin script (English, German, French,
Spanish, Italian), not yet for Chinese, Japanese, Korean, Cyrillic or Greek.
`sounds_alike: false` searches by spelling alone.

## `get_usage`

The plan and this month's allowance. Free to call, and works when the
allowance is used up.

| Param | Type | Required | Notes |
|---|---|---|---|
| `organization_id` | uuid | no | A sub-workspace to ask about. Leave out for your own. |

Returns `included`, `used`, `remaining`, `percent_used`, `resets_on`,
`auto_top_up`, `top_up_spend_limit_cents`, `top_up_spent_cents` and the
plan.

## `search_trademark_offices`

Cross-office search. **Read-only**: nothing is saved (use
`import_filing_from_office`). The office fan-out is one call.

| Param | Type | Required | Notes |
|---|---|---|---|
| `query` | string | yes | The mark text, at least 2 characters. |
| `offices` | array of string | no | Country or region codes in any case (`["EU","de","JP"]`) or office names (`"EUIPO"`). Omitted → EU, DE and US. An unknown value is refused. |
| `nice_classes` | array of integer | no | Nice classes 1-45. |
| `limit` | integer | no | Per office: default 25, at most 100. |
| `sounds_alike` | boolean | no | Also find marks that sound like the query. Default `true`. |
| `include_international` | boolean | no | International (WIPO) registrations that designate a searched territory. Default `true`. |

`offices: ["all"]` covers every register the index holds, from the index
alone.

Returns `results` (each with `match` and `provenance`), `served_from`,
`offices`, `total` (every match, not only those returned) and `office_counts`
(that total by register). A result fetched live carries `opposition_ends_on`
where its office states it.

**On `nice_classes`:** it scopes the MarkMesh index. Marks whose classes
MarkMesh does not hold are still returned rather than silently dropped, and
offices queried live may return other classes. Read `nice_classes` on each
result.

## `search_trademark_conflicts`

Conflict research for clearance. **Returns no verdict and no combined
score.**

| Param | Type | Required | Notes |
|---|---|---|---|
| `names` | array of string | yes | Shortlist of candidate names, **at most 5 per call**. |
| `nice_classes` | array of integer | no | The classes the user intends to trade in. |
| `offices` | array of string | no | As for `search_trademark_offices`; omitted → EU, DE and US. |
| `limit` | integer | no | Per name and office: default 25, at most 100. |
| `sounds_alike` | boolean | no | Also find marks that sound like a name. Default `true`. |

Returns `candidates_by_name` (keyed by each name) and the `offices` health
map. Each candidate carries the signals **separately**:

| Field | Meaning |
|---|---|
| `match` | Why it is there: `same`, `sounds_alike`, `similar_spelling` or `null` (see above). |
| `text_similarity` | 0.0-1.0, Jaro on mark text. It compares spelling alone, so a mark that sounds the same can score low: read `match` with it. No transliteration, no figurative similarity. A low score means "not textually close", not "no conflict". |
| `shared_nice_classes` | The classes that actually intersect (a list, not a count). |
| `same_jurisdiction` | Whether it sits in a territory you asked about. |
| `provenance` | As above. |

There is deliberately no conflict score, no risk and no clear/available
field, and you should not compute one. Whether a mark is available to use
depends on how goods and services are worded, whether marks are genuinely in
use, and how a registry has treated similar marks. That is a legal judgement
for a qualified professional.

## `import_filing_from_office`

Save a filing from an office into the workspace. Returns the imported
filing.

| Param | Type | Required | Notes |
|---|---|---|---|
| `office` | string | yes | Office name or slug as search results show it (`"DPMA"`, `"euipo"`). |
| `number` | string | yes | Application or registration number at that office. |
| `trademark_id` | uuid | no | Attach to this existing trademark. Leave out to create a new one with `name`. |
| `name` | string | no | Name of a new trademark for this filing. |
| `client_id` | uuid | no | The new trademark's client. When the workspace has several clients, say whose it is: `client_id`, `client_name` or `without_client`. With none, the trademark is the workspace's own. |
| `client_name` | string | no | Instead of `client_id`: the workspace's client of that name, or a new client created with it. |
| `without_client` | boolean | no | `true`: the trademark is the workspace's own and gets no client. |
| `organization_id` | uuid | no | A sub-workspace (from `list_workspaces`) to create the trademark in. |

A mark that is only watched so far becomes one of your filings and keeps its
history and its watch. A filing the MarkMesh index holds imports on any plan; one it does not hold
is looked up at the office live, which needs Professional.

## `refresh_filing_from_office`

Fetch a filing's fields and its history from the office again (Professional).

| Param | Type | Required | Notes |
|---|---|---|---|
| `id` | uuid | yes | The filing (from `list_filings`). |

**Asynchronous**: read the filing again (`get_filing`) shortly after to see
the update.

## A filing's history

`get_filing` returns `history`: what happened to the mark at its office since
it was filed, newest first by the office's date.

| Field | Meaning |
|---|---|
| `history.total`, `history.entries` | How many entries there are, and the newest 50 of them. In `input`, `history_limit` asks for more, `history_kinds` for some kinds only (for example `["renewed", "owner_changed", "opposition_filed"]`). |
| `kind` | What it was, where MarkMesh knows the act: `filed`, `published`, `registered`, `renewed`, `owner_changed`, `opposition_filed` and others. |
| `text`, `code` | The office's own words and code. |
| `by` | `office` (the office's record), `dates` (a date the office gives for the filing) or `markmesh` (a change seen since the import, with `from` and `to`). |
| `history_covers.note` | What this office reports. **Read it before you say that something did not happen**: some offices give dates only, and oppositions or changes of owner are not in their data. |
| `history_covers.record` | `needs_plan` on Free: the history then holds the dates MarkMesh has; the office's full record needs Professional. |

## `create_client`

Create a client: somebody whose trademarks the workspace looks after. The
workspace's own marks need no client.

| Param | Type | Required | Notes |
|---|---|---|---|
| `name` | string | yes | Full legal or business name. |
| `type` | string | no | `company` (default), `individual`, `government`, `nonprofit`, `other`. |
| `contact_name`, `contact_email`, `contact_phone` | string | no | Phone stored in E.164; a number without a country code takes the client's country. |
| `address_1`, `address_2`, `city`, `state`, `postal_code`, `country` | string | no | `country` is ISO 3166-1 alpha-2. |
| `external_id` | string | no | Your billing or CRM reference. |
| `notes` | string | no | Internal notes; treated as sensitive. |
| `status` | string | no | `active` (default), `inactive`, `closed`. |
| `organization_id` | uuid | no | A sub-workspace (from `list_workspaces`) to create the client in. |

## Watch tools

Two kinds. A watch on a **filing** tells you when its office changes it. A
watch on a **name** tells you when somebody files a new mark like it.

### `create_watch`

Follow one filing. Needs Professional. Either a filing of the workspace by
`filing_id`, or somebody else's mark by `office` and `number`: that one is
watched without becoming one of the workspace's trademarks.

| Param | Type | Required | Notes |
|---|---|---|---|
| `filing_id` | uuid | one way | A filing of the workspace. You cannot watch a `filing_id` outside it. |
| `office`, `number` | string | the other | Office code or name, and the application or registration number there. |
| `organization_id` | uuid | no | With `office` and `number`: a sub-workspace to watch in. |
| `recipient_mode` | string | yes | `all_members` or `specific_user`. |
| `recipient_user_id` | uuid | with `specific_user` | Must be a member of the workspace. |

There is no way to notify an address the workspace does not own.

A watch reports: published, registered, renewed, abandoned, expired, a new
owner, and a renewal that is due. **An opposition raises no event**; it is in
the filing's history.

### `update_watch_recipient`

`id` flat; in `input` any of `recipient_mode`, `recipient_user_id` and
`notification_channel` (`email`, `in_app`, `both`). Same recipient rules as
`create_watch`.

### `delete_watch`

Stop a watch: the filing is no longer followed and no further changes are
recorded. `id` (from `list_watches`), flat. A mark that was only watched goes
with its watch, its recorded history too. There is no pause.

### `watch_changes_since`

The polling primitive. An agent polls; it does not own an inbox.

| Param | Type | Required | Notes |
|---|---|---|---|
| `since` | timestamp | yes | In `input`. The time of your last poll. |

Returns only the watches whose filing recorded events **after** `since`, each
with just those new events. An empty result means nothing changed, **not**
that the watch is broken. Stamp your next `since` *before* issuing the call,
or events recorded while the request is in flight are skipped.

### `create_name_watch`

Watch a name, filed or not, and hear when somebody files a new mark like it:
the same name, one that contains it, one that sounds alike or is spelt almost
the same. Needs Professional. MarkMesh looks every day.

| Param | Type | Required | Notes |
|---|---|---|---|
| `name` | string | yes | The name to watch. |
| `trademark_id` | uuid | no | One of the workspace's own trademarks (from `list_trademarks`). Offices and classes you leave out are then those it is filed at and in. |
| `offices` | array of string | no | Codes such as `EU`, `DE`, `GB`, or office names. Omitted without a trademark: every register MarkMesh holds. |
| `nice_classes` | array of integer | no | 1-45; omitted without a trademark: all. Naming classes keeps a common word quiet. Marks whose classes MarkMesh does not hold count too. |
| `sounds_alike` | boolean | no | Whether marks that only sound alike count. |
| `recipient_mode`, `recipient_user_id`, `notification_channel` | | no | As for a filing watch; default is the whole workspace. |
| `organization_id` | uuid | no | A sub-workspace the watch belongs to. |

Marks filed before the watch begins are not reported. It is information about
new filings, not a clearance opinion and not a deadline system.

### `name_matches_since`

The new marks the name watches found, newest first.

| Param | Type | Required | Notes |
|---|---|---|---|
| `since` | timestamp | no | In `input`. The time of your last call. Without it: all that are not marked as not relevant. |
| `include_dismissed` | boolean | no | In `input`. Also those marked as not relevant. |

Each carries the mark, why it is like the name (`match`, `contains_name`), its
office, numbers, status, Nice classes and owner, a `citation`, and
`opposition_ends_on` where the office states it. **An empty result means
nothing new was found.** Read `registers` in `list_name_watches` before you
say that nothing was filed: at an office where `alerts` is not `on`, MarkMesh
cannot see new marks yet.

### `delete_name_watch`

Stop watching a name. `id` (from `list_name_watches`), flat. The marks it found
are deleted with it.

## What is not over MCP

Editing or deleting trademarks, filings and clients, sub-workspace
administration and webhooks are the REST API
(<https://markmesh.com/api/docs>) with the same token or key. The team, plan,
billing, top-ups and API keys are run by an admin in the web app; a key or a
connected app is refused there.

## Errors you may see

| Symptom | Meaning |
|---|---|
| 401 with no account | The tool needs an account; an OAuth client starts the sign-in. |
| 401 with a key | The key is invalid, expired or revoked (it never falls back to keyless). |
| Tool error: allowance used up | The monthly requests are used and no top-up could be bought. Check `get_usage`; an admin can upgrade or enable top-ups. (REST: 402.) |
| Error naming the Professional plan | The call needs Professional (live office lookup, import from the office, refresh, starting a watch). |
| 403 | Authenticated but not allowed this action. |
| 429 | Rate-limited; back off and honour `Retry-After`. |
| Empty list | Nothing in your workspace matches (not an error). |
| `<field>: is required` for a field you passed | Wrong argument shape; see the table above. |
