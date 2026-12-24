---
name: markmesh
description: Search trademark registers and monitor a trademark portfolio through MarkMesh's MCP server. Search the MarkMesh index and national offices by name and by sound, run conflict research on a shortlist of names, read trademarks, filings (in full, with goods and services and their history at the office), renewal dates and clients, import or refresh filings from offices, create clients, watch filings for changes and watch names for new marks like them. Every record carries provenance (source office, fetch time, citable office URL). Use when a user asks about their trademarks, filings, renewal deadlines or clients, wants to search or import a mark from an office (USPTO, EUIPO, DPMA and others), wants to check whether a proposed name overlaps existing marks, wants to monitor a filing or hear when somebody files a similar mark, asks what happened to a mark or until when it can be opposed, or asks how much of their MarkMesh allowance is left.
license: MIT
metadata:
  author: MarkMesh Ltd
  version: "3.3.0"
---

# MarkMesh: trademark data and monitoring over MCP

This skill drives the **MarkMesh MCP server** at `https://markmesh.com/mcp`.
MarkMesh is trademark data and monitoring: a normalised index of trademark
registers, plus a workspace's portfolio (trademarks, filings, renewal dates,
clients) and watches, exposed as 21 MCP tools.

If the MarkMesh tools are **not** available in this session, the server is
not configured: point the user to [SETUP](https://github.com/team-markmesh/skills/blob/main/docs/SETUP.md). Do not invent a
local fallback; there is no local data.

## Access: keyless, connected, and the plans

- **Without an account** every tool is listed, but only `search_trademarks`
  runs: up to 10 matches from the MarkMesh index, with no owner data, no
  application or registration number and no citation link. Use it right away
  with the user's words.
- **Connecting an account** uses OAuth 2.1. The first time you call a tool
  that needs an account, the server answers 401 and the MCP client signs the
  user in (or up, on the Free plan) in the browser. There is no key to copy.
  Tell the user a browser window will open. In Claude Code, if it does not
  open, run `/mcp`, pick `markmesh` and choose **Authenticate**.
- **An API key** is the alternative for scripts and clients without OAuth:
  `Authorization: Bearer mm_live_…` (live portfolio) or `mm_test_…`
  (sandbox). Never ask for a key in the chat, and never print, log or commit
  one. If a user pastes a key, tell them to revoke it at
  <https://markmesh.com/api/keys> and create a new one.
- **Free** ($0, 1,000 requests a month, no card): searches are answered from
  the MarkMesh index. Portfolio reads, index search, conflict research,
  `create_client`, and importing a filing the index holds all work.
- **Professional** ($199 a month excl. tax, 100,000 requests) adds asking
  offices **live** from `search_trademark_offices` /
  `search_trademark_conflicts`, importing a filing the index does not hold,
  `refresh_filing_from_office`, the office's full record in a filing's
  history, watches (`create_watch`, `create_name_watch`) and webhooks.
  On Free these come back with an error naming the Professional plan; say so
  plainly rather than retrying.

## Billing: what counts

- Only a **successful** tool call (or REST request) counts as one request. A
  call that fails costs nothing, so a retry after an error is not charged
  twice.
- Never counted: connecting, `tools/list`, `get_usage` and the webhooks
  MarkMesh delivers.
- With the allowance used up, a tool call comes back as a **tool error
  saying so** (REST answers 402). Do not retry it; tell the user.
- Top-ups are opt-in, with a monthly spend limit an admin sets in the web
  app. You cannot change the plan, top-ups or keys over MCP.
- **Call `get_usage` when unsure, and before a long batch** (many imports,
  a large paginated read). It is free and works even when the allowance is
  used up.

## Scope and safety

- Every tool runs as the **workspace** the connection or key belongs to. You
  only see that workspace's data (and its sub-workspaces, see
  `list_workspaces`). Never assume you can reach another firm's records.
- The sandbox (`mm_test_…`) isolates the **portfolio** (trademarks, filings,
  clients, watches), NOT office search: the search tools read the same
  public register data either way, so a sandbox search returns real marks.
- Calls are rate-limited (about 300 a minute for a live key, shared with
  the REST API). Do not poll in tight loops.
- An empty list usually means "nothing in your workspace matches", not an
  error.

## Tools

**Index search** (also without an account):

- `search_trademarks` (`input.query`): search the MarkMesh index by mark
  name, optionally in some `offices`. Up to 10 matches with mark text, status,
  register (`jurisdiction`), Nice classes and dates, plus `total` and
  `office_counts`.

Every search and conflict result says in `match` why it is there: `same`,
`sounds_alike` (spelt otherwise, sounds the same: PHOTO NIGHT for `foto nite`),
`similar_spelling`, or `null` when its owner or a number was found, not its
name. `sounds_alike: false` searches by spelling alone. Sound is modelled for
names in Latin script, not for Chinese, Japanese, Korean, Cyrillic or Greek.

**Reads** (each takes `filter`, `sort`, `limit`, `offset`, `result_type`,
so one tool covers "list everything", "get one by id" and "how many"):

- `list_trademarks`: trademarks in the workspace. Filter by `id`, `name`,
  `status`, `client_id`.
- `list_filings`: filings, one row per trademark × office, with status,
  dates and **renewal fields** (`expiry_date`, `renewal_date`,
  `renewal_status`), and `opposition_ends_on` where the office states it.
  `input.opposition_ends_before` lists the periods that end before a date.
  Filter by `id`, `status`, `application_number`,
  `registration_number`, `mark_text`, a date field and more; the office is
  in each row's `provenance`.
- `get_filing`: **one filing in full**. Everything `list_filings` returns
  plus `filing_classes` (Nice classes with the goods and services text) and
  `history`: what happened to the mark at its office since it was filed,
  newest first. `history_covers.note` says what this office reports. Filter by
  `id`.
- `list_clients`: the workspace's clients (whose trademarks it looks after).
  A trademark without a client is the workspace's own.
- `list_workspaces`: your own workspace and its sub-workspaces
  (`parent_org_id` set, your `external_ref` on each). Pass a sub-workspace's
  `id` as `organization_id` where a tool takes it (`create_client`,
  `get_usage`).
- `get_usage` (`input`, optional `organization_id`): the plan and this
  month's allowance: `included`, `used`, `remaining`, `percent_used`,
  `resets_on`, plus `auto_top_up`, `top_up_spend_limit_cents` and
  `top_up_spent_cents`. Free to call.

**Office actions:**

- `search_trademark_offices` (`input`): cross-office search. Read-only;
  results are NOT saved. `query` (required, at least 2 characters),
  `offices` (optional list of country or region codes in any case, such as
  `["EU","de","JP"]`, or office names such as `"EUIPO"`; omitted means EU, DE
  and US; an unknown value is refused), `nice_classes` (1-45), `limit`,
  `sounds_alike`, `include_international`. **The office fan-out is ONE call**,
  not one per office. Returns `results`, `served_from`, `offices`, `total` and
  `office_counts`.
- `search_trademark_conflicts` (`input`): clearance research. `names` (a
  shortlist of up to 5 in one call), optional `nice_classes`, `offices`,
  `limit`. Returns `candidates_by_name`; each candidate carries
  `match`, `text_similarity`, `shared_nice_classes` and `same_jurisdiction`
  SEPARATELY. **No verdict and no combined score. Never produce one
  yourself.**
- `import_filing_from_office` (`input`): save a filing from an office by
  `office` (name or slug as search results show it, e.g. `"DPMA"`,
  `"euipo"`) + `number`. Attach it to an existing `trademark_id`, or create a
  new trademark with `name`. When the workspace has several clients, say whose
  it is: `client_id`, `client_name`, or `without_client: true` for a mark of
  the workspace's own. A mark that is only watched so far keeps its history and
  its watch. Needs Professional when the index does not hold the
  filing.
- `refresh_filing_from_office` (flat `id`): fetch a filing's fields and its
  history from the office again (Professional). Asynchronous: read the filing again a
  moment later.

**Clients:**

- `create_client` (`input`): create a client with `name` and optional
  `type`, contact details (`contact_name`, `contact_email`, `contact_phone`)
  and address. Pass `organization_id` of a sub-workspace to create it there.

**Watches (monitoring):**

On a **filing**, to hear when its office changes it:

- `list_watches`: the workspace's watches, each with the watched filing and
  its provenance.
- `create_watch` (`input`, Professional): `filing_id` for a filing of the
  workspace, or `office` and `number` for somebody else's mark, which is then
  watched without becoming one of the workspace's trademarks. `recipient_mode`
  (`all_members` or `specific_user`) and `recipient_user_id` with
  `specific_user`. A recipient must be a member of the workspace; there is no
  way to notify an outside address.
- `update_watch_recipient` (flat `id` + `input`): change who is notified and
  the channel.
- `delete_watch` (flat `id`): **stop** a watch; no further changes are
  recorded. There is no pause.
- `watch_changes_since` (`input.since`): **poll what changed.** Returns only
  the watches whose filing recorded events after `since`, each carrying just
  those events: published, registered, renewed, abandoned, expired, a new
  owner, a renewal that is due. An opposition raises no event; it is in
  `get_filing`'s `history`. An empty result means nothing changed, NOT that the
  watch is broken.

On a **name**, to hear when somebody files a new mark like it:

- `create_name_watch` (`input`, Professional): `name`, filed or not, with
  optional `offices` and `nice_classes`. For one of the workspace's own
  trademarks pass its `trademark_id`: what you leave out is then where and for
  what it is filed. Marks filed before the watch begins are not reported.
- `list_name_watches`: each with when it last looked and `registers`: per
  office how far the data goes, and `alerts` (`on`, `behind`, `not_held`).
- `name_matches_since` (`input.since`): the new marks found, newest first, each
  with why it is like the name (`match`, `contains_name`) and a `citation`.
- `delete_name_watch` (flat `id`): stop it; the marks it found go with it.

Trademarks, filings and clients cannot be edited or deleted over MCP; that
is the REST API or the web app. `delete_watch` and `delete_name_watch` are the
only tools that remove anything.

## Reading a response (provenance)

Every record carries a `provenance` object:

- **`served_from`**: `local` means it came from the MarkMesh index;
  `external` means it was fetched from the office during this call.
- **`citation.kind`**:
  - `office_record`: a deep link to that exact record. **You may cite it.**
  - `office_portal`: the office publishes no per-record page; the link is
    just its search form. **Do not present it as the source of a specific
    mark.**
  - `unavailable`: no public URL is held.
- **`fetched_at`**: when the data was captured. Use it to say how fresh the
  answer is instead of implying it is live.
- A trademark's provenance says your workspace created it; cite its filings,
  not the trademark.

Cross-office calls also return an `offices` map: `attempted`, `succeeded`,
`failed`, `timed_out` and `not_asked_live` (offices only a live lookup could
have answered, not asked on Free). Tell the user when `not_asked_live` is
not empty: the answer for those offices is the index only.

## Common workflows

**"What's expiring soon?"** → `list_filings`, then reason over
`expiry_date` / `renewal_date` / `renewal_status`. There is no separate
deadlines tool.

**"What does filing Y cover?" / "What happened to it?"** → `get_filing`
(filter by id) for `filing_classes` and `history`. Read `history_covers.note`
before saying that something did not happen: some offices give dates only.

**"Until when can this mark be opposed?"** → `opposition_ends_on` on the
filing, or on a result fetched live. Where it is missing, the office does not
state it: say so, do not calculate it, and do not say that no period is
running. "What ends this month?" → `list_filings` with
`input.opposition_ends_before`.

**"Tell me when somebody files something like NAME"** → `create_name_watch`
(ask for classes, they keep a common name quiet), then `name_matches_since`
with the time of the last call. Read `registers` in `list_name_watches` first:
at an office where `alerts` is not `on`, no find does not mean that nothing was
filed.

**"Do we already own MARK X?"** → `list_trademarks` (filter by name) and/or
`list_filings`. For marks not in the portfolio, `search_trademarks` or
`search_trademark_offices`.

**"Add EU trademark 0181xxxxx for client Acme"** →
1. `list_clients` to resolve Acme's `id` (or `create_client` if it does not
   exist and the user agrees).
2. `import_filing_from_office` with `office: "EUIPO"`, `number`, and either
   `trademark_id` or `name` (+ `client_id`, or `without_client: true` for a mark
   of the workspace's own, when the workspace has clients).
3. Confirm the returned filing's status and dates back to the user.

**"Is NAME safe to use?"** → `search_trademark_conflicts` with `names`,
`nice_classes` (ask which classes if they have not said) and `offices`.
Present candidates grouped by name with their signals and citations, state
which offices failed, timed out or were not asked, and offer a watch on the
name. Do NOT
answer the literal question with yes or no.

**"Refresh filing Y"** → `refresh_filing_from_office` with its id, then
`get_filing` after a short pause.

**"How many requests do we have left?"** → `get_usage`.

## Conventions and guardrails

- **Confirm before writing.** `import_filing_from_office`, `create_client`,
  `create_watch`, `create_name_watch`, `delete_watch` and `delete_name_watch`
  change the workspace. Echo what you are
  about to do and get a nod first, unless the user already said "do it".
- **Search before import.** Given a fuzzy name rather than an exact number,
  `search_trademark_offices` first, show the hits, let the user pick.
- **Offices**: the search tools take country or region codes (`EU` =
  EUIPO, `DE` = DPMA, `US` = USPTO) or office names;
  `import_filing_from_office` takes the office name or slug. If unsure which
  office a number belongs to, ask.
- **Do not fabricate ids.** Resolve `trademark_id`, `client_id`,
  `filing_id`, watch ids and `organization_id` with a read tool; never guess
  a UUID.
- **Check `offices.failed`, `offices.timed_out` and `offices.not_asked_live`
  before saying anything looks clear.** An office that did not answer, or
  was not asked, is NOT an office that found nothing. Say "I couldn't reach
  the UK register" rather than "no conflicts in the UK".
- **Never give a clearance verdict.** `search_trademark_conflicts` returns no
  verdict and no combined score, and you must not synthesise one. Do not
  tell a user a name is clear, safe, available or low-risk, and do not
  invent a percentage. Show the candidates, say which signals fired, name
  what you could not check, and leave the judgement to a qualified
  professional. Clearance turns on how goods and services are worded,
  whether a mark is genuinely in use, and how a registry has treated similar
  marks, none of which this API returns.
- **`text_similarity` is blunt.** It is text distance only (Jaro), so a mark
  that sounds the same can score low: read `match` with it. Neither knows
  transliteration or the visual similarity of figurative marks. A low score
  means "not textually close", never "no conflict".
- **Cite the register, not MarkMesh.** Quote `citation.url` only when
  `citation.kind` is `office_record`. Five candidates linked to one office
  search form are not five citations.
- **Watch instead of re-running.** If a user cares about a name over time, end
  with `create_name_watch` and poll `name_matches_since`: the conflict that
  matters is often an application filed after the search. For one mark, theirs
  or somebody else's, it is `create_watch` and `watch_changes_since`.
- **Mind the allowance.** Before a long batch, `get_usage`. When a call
  says the allowance is used up, stop and tell the user; an admin can raise
  it in the web app.

See [the tool reference](https://github.com/team-markmesh/skills/blob/main/docs/reference/tools.md) for the argument reference
and [SETUP](https://github.com/team-markmesh/skills/blob/main/docs/SETUP.md) for connecting.
