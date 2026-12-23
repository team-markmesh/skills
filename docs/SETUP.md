# Setup: connect an agent to MarkMesh

Written so an agent can follow it on the user's behalf, pausing only for what
the user must do in the browser.

## 1. Add the MCP server

One endpoint, with or without an account: `https://markmesh.com/mcp`
(streamable HTTP). Before changing a configuration file, read it and merge
the `markmesh` entry without replacing other servers.

- **Claude Code:** `claude mcp add --transport http markmesh https://markmesh.com/mcp --scope user`
- **Claude Desktop / claude.ai:** Settings → Connectors → **Add custom
  connector**, URL `https://markmesh.com/mcp`.
- **Codex:** `codex mcp add markmesh --url https://markmesh.com/mcp`
- **Cursor:** `"markmesh": { "url": "https://markmesh.com/mcp" }` under
  `mcpServers` in `~/.cursor/mcp.json`.
- **VS Code:** **MCP: Add Server** → **HTTP** → the URL, name `markmesh`.
- **A client that only speaks stdio:** `npx mcp-remote https://markmesh.com/mcp`.

## 2. Try it without an account

Every tool is listed, but only `search_trademarks` runs keyless: the top 10
matches from the MarkMesh index, no owner data, rate-limited per IP address.
Search for a mark such as `ACME` to prove the connection works.

## 3. Connect an account (OAuth)

The server is an OAuth 2.1 protected resource, so there is no key to copy.
The first tool call that needs an account answers 401 and the client starts
the sign-in:

1. Tell the user a browser window will open for MarkMesh. In Claude Code, if
   it does not, run `/mcp`, pick `markmesh` and choose **Authenticate**.
2. The user enters their email and the code MarkMesh sends. Without an
   account they get one on the way, on the Free plan (1,000 requests a
   month, no card). They choose the workspace and click **Allow**.
3. The client retries with its token. Confirm with `list_clients` or
   `get_usage`.

The user can disconnect the app at any time under
<https://markmesh.com/api/keys>.

## Alternative: an API key

For scripts and clients that cannot sign in with OAuth.

1. The user creates a key at <https://markmesh.com/api/keys> (an admin
   task in the web app): `mm_live_…` for the real portfolio, `mm_test_…`
   for the sandbox.
2. They enter it in their client's configuration themselves, so it never
   passes through the conversation. **Never ask for a key in the chat, and
   never print, log or commit one.**
3. Send it as `Authorization: Bearer <key>`, for example in Claude Code's
   `.mcp.json`, with `YOUR_API_KEY` replaced by the key:

```json
{
  "mcpServers": {
    "markmesh": {
      "type": "http",
      "url": "https://markmesh.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

A script on a machine without a browser can also use the OAuth device flow
(RFC 8628) instead of a key; see <https://markmesh.com/get-started.md>.

## If something fails

- **401 after connecting**: the key is wrong, revoked or expired (it does
  not fall back to keyless), or the header is not reaching the server.
- **A tool error saying the allowance is used up** (REST: 402): the
  workspace has used its monthly requests. `get_usage` shows the numbers;
  an admin can upgrade or turn on top-ups in the web app.
- **An error naming the Professional plan**: the call needs Professional
  (live office lookup, import from the office, refresh, watches).
- **429**: rate-limited; back off and honour `Retry-After`.
- **Empty results everywhere**: probably a `mm_test_…` key against an empty
  sandbox, or a brand-new workspace.

## Security notes

- A key or connection carries the full MCP surface for its workspace. Revoke
  a key or disconnect an app under **API → Keys**; it takes effect at once.
- Trademarks, filings and clients cannot be deleted over MCP; the only
  tools that remove anything are `delete_watch` and `delete_name_watch`. Still treat a key as a secret.
- Prefer a test key while wiring up a script; switch to live once it works.

See [`SKILL.md`](../plugin/skills/markmesh/SKILL.md) and [`reference/tools.md`](reference/tools.md)
for the tools.
