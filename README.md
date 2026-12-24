<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/markmesh-dark.svg">
  <img src="assets/markmesh.svg" alt="MarkMesh" width="72" height="72">
</picture>

# MarkMesh agent skills

Agent skills that give any skill-aware agent trademark search, conflict research, portfolio data and monitoring from [MarkMesh](https://markmesh.com).

[![License: MIT](https://img.shields.io/github/license/team-markmesh/skills)](LICENSE)
[![Latest release](https://img.shields.io/github/v/release/team-markmesh/skills)](https://github.com/team-markmesh/skills/releases/latest)

</div>

## Install

In Claude Code, install the plugin. It brings the skill and the MCP server
in one step:

```sh
/plugin install markmesh --marketplace team-markmesh/skills
```

For any other agent that reads Agent Skills:

```sh
npx skills add team-markmesh/skills
```

To install only the one skill, add `--skill markmesh`. Then connect the MCP server (`https://markmesh.com/mcp`) as described in
[`docs/SETUP.md`](docs/SETUP.md). With a client that
supports OAuth (Claude, Cursor, VS Code and others) there's no key to copy:
the first time a tool needs an account, the client signs the user in, or up
on the Free plan, in the browser.

The skills follow the [Agent Skills specification](https://agentskills.io/specification)
and work in any skill-aware agent (Claude Code, Codex, Cursor, Copilot and
others).

## What it does

MarkMesh holds trademark data from the world's major national and regional
registers, normalised to one model, behind one MCP server and one REST API.
The `markmesh` skill teaches an agent to use it well.

- **Provenance on every record.** Which register it came from, when it was
  fetched, and a link to the office's own entry where the office publishes
  one. Your agent cites the register, not MarkMesh.
- **Finds what sounds alike.** Every match says why it's there: the same name,
  one that sounds like it, or a similar spelling.
- **Monitoring, not just search.** Watch a filing and poll what changed, or
  watch a name and hear when somebody files a mark like it.
- **The history of a mark.** What its office has recorded since it was filed,
  and until when it can be opposed, where the office says so.
- **Predictable lookups.** Most registers are answered from MarkMesh's own
  index. Where an office is queried live, the response says so (see the
  [coverage](https://markmesh.com/coverage)).
- **No verdicts.** Conflict research returns candidates with their signals
  kept separate and no risk score. Whether a mark is available to use is a
  legal judgement for a qualified professional.

| Skill | What it covers |
|---|---|
| [`markmesh`](plugin/skills/markmesh/SKILL.md) | Search trademark registers, run conflict research on a shortlist of names, read a portfolio (trademarks, filings in full with their history, renewal dates, clients), import or refresh filings from offices, create clients, watch filings for changes and names for new marks like them. |

## Example

| You say | It uses |
|---|---|
| "Is there a trademark called 'orbital'?" | `search_trademarks` (no account needed) |
| "Search USPTO and EUIPO for 'orbital'." | `search_trademark_offices` |
| "Does 'Kestrel' conflict with anything in class 9?" | `search_trademark_conflicts` |
| "List my trademarks for client Acme." | `list_trademarks`, `list_clients` |
| "What's expiring in the next 90 days?" | `list_filings` |
| "What goods and services does that filing cover?" | `get_filing` |
| "What happened to that mark since it was filed?" | `get_filing` |
| "Which opposition periods end this month?" | `list_filings` |
| "Import EU trademark 018xxxxxx for Acme." | `import_filing_from_office` |
| "Tell me if that filing's status changes." | `create_watch` |
| "What changed since Monday?" | `watch_changes_since` |
| "Tell me when somebody files something like NORDLICHT in class 30." | `create_name_watch` |
| "Anything new?" | `name_matches_since` |
| "How many requests do we have left?" | `get_usage` |

For a monitoring bot in one file (standard library only), see
[`docs/examples/watch_bot.md`](docs/examples/watch_bot.md).

## Details

### Plans

| Plan | Price | Requests | What's included |
|---|---|---|---|
| Free | $0, no card | 1,000 a month | Searches and conflict checks answered from the MarkMesh index, your portfolio, and imports of filings the index holds |
| Professional | $199 a month (excl. tax) | 100,000 a month | Adds live office lookups, imports from the office, the office's full record in a filing's history, watches on filings and names, webhooks and refreshing a filing from its office |

Only successful calls count. Connecting, listing tools, `get_usage` and
delivered webhooks are free. Details: [pricing](https://markmesh.com/pricing).

### Access

| Route | For | How |
|---|---|---|
| No account | Trying it out | Only `search_trademarks` runs keyless |
| OAuth | Clients that support it (Claude, Cursor, VS Code and others) | The client opens a browser sign-in the first time a tool needs an account |
| API key | Scripts and clients that can't sign in with OAuth | Sent as `Authorization: Bearer <key>` |

[`SETUP.md`](docs/SETUP.md) has the steps for each client.

### Repository layout

```
.claude-plugin/
  marketplace.json        lets /plugin install find the plugin in this repo
plugin/                   the Claude plugin, exactly as the directory installs it
  .claude-plugin/
    plugin.json           name, listing links, icon
  .mcp.json               the MCP server it connects (https://markmesh.com/mcp)
  skills/markmesh/
    SKILL.md              the skill (npx skills add finds it here too)
docs/
  SETUP.md                connecting (OAuth, or an API key)
  reference/tools.md      every tool, its arguments and what responses guarantee
  examples/watch_bot.md   a monitoring bot in one file, standard library only
```

## Links

- [markmesh.com](https://markmesh.com)
- [get-started.md](https://markmesh.com/get-started.md): a setup playbook to
  hand an agent
- [API docs](https://markmesh.com/api/docs): the REST API and OpenAPI spec
- [MarkMesh for n8n](https://github.com/team-markmesh/n8n-nodes-markmesh): the
  same data in n8n workflows
- [Coverage](https://markmesh.com/coverage): what MarkMesh holds, per register
- [llms.txt](https://markmesh.com/llms.txt): a machine-readable summary of
  the whole surface

## Support and security

- **A bug in a skill or these docs:** open an
  [issue](https://github.com/team-markmesh/skills/issues) on this repo.
- **A connection that won't work:** *Send feedback* in the user menu of the
  MarkMesh app.
- **A security issue:** email [security@markmesh.com](mailto:security@markmesh.com)
  (see [markmesh.com/security](https://markmesh.com/security)). Please never
  report one in a public issue.

## License

[MIT](LICENSE). © MarkMesh Ltd.
