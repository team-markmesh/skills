# MarkMesh agent skills

Agent skills for [MarkMesh](https://markmesh.com): trademark data from the
world's major national and regional registers, normalised to one model,
behind one MCP server (`https://markmesh.com/mcp`) and one REST API. Every
record says which office it came from, when it was fetched, and links to that
office's own entry where the office publishes one.

The skills follow the [Agent Skills specification](https://agentskills.io/specification)
and work in any skill-aware agent (Claude Code, Codex, Cursor, Copilot and
others).

## Install

```sh
npx skills add team-markmesh/skills
```

Or just the one skill:

```sh
npx skills add team-markmesh/skills --skill markmesh
```

Then connect the MCP server: see
[`skills/markmesh/SETUP.md`](skills/markmesh/SETUP.md). With a client that
supports OAuth (Claude, Cursor, VS Code and others) there is no key to copy:
the client signs the user in, or up on the Free plan, in the browser the
first time a tool needs an account.

## Skills

| Skill | What it does |
|---|---|
| [`markmesh`](skills/markmesh/SKILL.md) | Search trademark registers, run conflict research on a shortlist of names, read a portfolio (trademarks, filings in full, deadlines, clients), import or refresh filings from offices, create clients, and watch filings for changes. |

## What the `markmesh` skill gives an agent

- **Provenance on every record.** Which register it came from, when it was
  fetched, and a link to the office's own entry where one exists. Your agent
  cites the register, not MarkMesh.
- **Monitoring, not just search.** Register a watch and poll what changed.
- **Predictable lookups.** Most registers are served from MarkMesh's own
  store; where an office is queried live, the response says so. See the
  [coverage](https://markmesh.com/coverage).
- **No verdicts.** Conflict research returns candidates with their signals
  kept separate and no risk score. Whether a mark is available to use is a
  legal judgement for a qualified professional.

| You say | It uses |
|---|---|
| "Is there a trademark called 'orbital'?" | `search_trademarks` (no account needed) |
| "Search USPTO and EUIPO for 'orbital'." | `search_trademark_offices` |
| "Does 'Kestrel' conflict with anything in class 9?" | `search_trademark_conflicts` |
| "List my trademarks for client Acme." | `list_trademarks`, `list_clients` |
| "What's expiring in the next 90 days?" | `list_filings` |
| "What goods and services does that filing cover?" | `get_filing` |
| "Import EU trademark 018xxxxxx for Acme." | `import_filing_from_office` |
| "Tell me if that filing's status changes." | `create_watch` |
| "What changed since Monday?" | `watch_changes_since` |
| "How many requests do we have left?" | `get_usage` |

## Plans

Free: $0, 1,000 requests a month, no card; searches are answered from the
MarkMesh index. Professional: $199 a month (excl. tax) for 100,000 requests,
adding live office lookups, watches, webhooks and refreshing a filing from
its office. Only successful calls count; connecting, listing tools,
`get_usage` and delivered webhooks are free. Details:
[pricing](https://markmesh.com/pricing).

## Repository layout

```
skills/
  markmesh/
    SKILL.md              the skill
    SETUP.md              connecting (OAuth, or an API key)
    reference/tools.md    every tool, its arguments and what responses guarantee
    examples/watch_bot.py a monitoring bot in one file, standard library only
```

## More

- [llms.txt](https://markmesh.com/llms.txt): a machine-readable summary of
  the whole surface.
- [get-started.md](https://markmesh.com/get-started.md): a setup playbook to
  hand an agent.
- [API docs](https://markmesh.com/api/docs): the REST API and OpenAPI spec.

## Support

A connection that will not work: *Send feedback* in the user menu of the
MarkMesh app. A bug in a skill or these docs: open an issue on this repo.

---

MIT licensed. © MarkMesh Ltd.
