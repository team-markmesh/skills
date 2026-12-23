# Example: a watch bot in one file

A monitoring bot in Python, standard library only. It polls the marks a
workspace watches and reports what changed, and the new marks its watched names
found, with a link to each office's own record. Run it on a cron and it becomes
a monitoring service.

Save the code below as `watch_bot.py`. It reads the key from the environment
variable `MARKMESH_API_KEY`, which the user sets themselves (an `mm_test_…` or
`mm_live_…` key from <https://markmesh.com/api/keys>, or an OAuth access token
from the device flow in [SETUP.md](../SETUP.md)). Never paste a key into a
chat or commit one.

```python
#!/usr/bin/env python3
"""
A MarkMesh watch bot in one file. Standard library only.

Polls the marks you're watching and reports what actually changed, then the
new marks somebody filed that are like a name you watch, each with a link to
its office's own record. Run it on a cron and it becomes a monitoring service.

    export MARKMESH_API_KEY=mm_test_...
    python3 watch_bot.py --list                  # what am I watching?
    python3 watch_bot.py --watch <filing_id>     # start watching one
    python3 watch_bot.py --watch-name KESTREL --classes 9,42 --offices EU,US
                                                 # hear of new marks like it
    python3 watch_bot.py --unwatch <watch_id>    # stop watching one
    python3 watch_bot.py --usage                 # requests left this month
    python3 watch_bot.py                         # report what changed

MARKMESH_API_KEY takes an API key (mm_live_... or mm_test_..., created by
the user at https://markmesh.com/api/keys) or an OAuth access token from the
device flow (see SETUP.md). Both are sent as a Bearer token. Put it in the
environment yourself; never paste it into a chat or commit it.

Each successful call counts against the workspace's monthly allowance; a
failed call and --usage (get_usage) do not. Watches need the Professional
plan.

Why a watch bot and not a search bot: search is the one thing every
trademark wrapper already does. Monitoring needs a corpus to diff against,
which is the part that's hard to build and the reason this is the example
worth forking.

The bot is deliberately dumb about judgement. It reports changes and cites
sources. It never decides whether a change matters to you, and it never
says a name is clear.
"""

import argparse
import json
import os
import sys
import urllib.error
import urllib.request
from datetime import datetime, timedelta, timezone
from pathlib import Path

BASE_URL = os.environ.get("MARKMESH_BASE_URL", "https://markmesh.com")
MCP_URL = f"{BASE_URL}/mcp"

# Where the last-seen timestamp lives. Passing this back as `since` is the
# whole protocol: the server returns only what changed after it, so the bot
# stays cheap no matter how long it's been running.
STATE_FILE = Path(os.environ.get("MARKMESH_STATE", "~/.markmesh_watch_state.json")).expanduser()


class MarkMeshError(RuntimeError):
    pass


def call_tool(name, arguments, api_key):
    """One JSON-RPC call to the MCP endpoint."""
    payload = {
        "jsonrpc": "2.0",
        "id": 1,
        "method": "tools/call",
        "params": {"name": name, "arguments": arguments},
    }
    request = urllib.request.Request(
        MCP_URL,
        data=json.dumps(payload).encode(),
        headers={
            "Content-Type": "application/json",
            "Accept": "application/json",
            "Authorization": f"Bearer {api_key}",
        },
    )

    try:
        with urllib.request.urlopen(request, timeout=60) as response:
            body = json.loads(response.read())
    except urllib.error.HTTPError as exc:
        if exc.code == 401:
            raise MarkMeshError(
                "401: MARKMESH_API_KEY is missing, wrong, revoked or expired"
            ) from exc
        if exc.code == 429:
            raise MarkMeshError("429: rate limited, back off and retry") from exc
        raise MarkMeshError(f"HTTP {exc.code}: {exc.read()[:300]!r}") from exc

    if "error" in body:
        raise MarkMeshError(f"{name} failed: {body['error']}")

    result = body.get("result", {})
    if result.get("isError"):
        # A tool error, not a transport error: a wrong argument, a call that
        # needs the Professional plan, or the monthly allowance used up. A
        # failed call is not counted, but retrying it will not help either.
        raise MarkMeshError(f"{name}: {unwrap(result)}")

    return unwrap(result)


def unwrap(result):
    """MCP returns tool output as content blocks; pull the JSON back out."""
    for block in result.get("content", []):
        if block.get("type") == "text":
            try:
                return json.loads(block["text"])
            except json.JSONDecodeError:
                return block["text"]
    return result


def rows(result):
    return result if isinstance(result, list) else result.get("results", result)


def load_since():
    if STATE_FILE.exists():
        try:
            return json.loads(STATE_FILE.read_text())["since"]
        except (json.JSONDecodeError, KeyError):
            pass
    # First run: look back a week rather than reporting the entire history.
    return (datetime.now(timezone.utc) - timedelta(days=7)).isoformat()


def save_since(timestamp):
    STATE_FILE.write_text(json.dumps({"since": timestamp}, indent=2))


def citation_line(provenance):
    """
    Print a link ONLY when it points at this specific record.

    `office_portal` means that office publishes no per-record page, so the
    URL is just its search form. Printing it next to a mark would look like
    a citation and cite nothing.
    """
    citation = (provenance or {}).get("citation") or {}
    kind = citation.get("kind")

    if kind == "office_record":
        return f"    {citation['url']}"
    if kind == "office_portal":
        return "    (this office publishes no per-record page; look it up in its search)"
    return "    (no public office URL held for this register)"


def cmd_list(api_key):
    result = call_tool("list_watches", {}, api_key)
    watches = rows(result)

    if not watches:
        print("No watches on filings. Start one with --watch <filing_id>.")

    print(f"{len(watches)} watch(es) on filings:\n")
    for watch in watches:
        filing = watch.get("filing") or {}
        provenance = filing.get("provenance") or {}
        print(f"  {filing.get('mark_text') or '(untitled)'}  [{provenance.get('office', '?')}]")
        print(f"    watch id: {watch.get('id')}  filing_id: {watch.get('filing_id')}")
        print(citation_line(provenance))
        print()

    for watch in rows(call_tool("list_name_watches", {}, api_key)):
        print(f"  name: {watch.get('name')}  (watch id: {watch.get('id')})")
        # Where a watch cannot see new marks yet, silence says nothing.
        blind = [r["code"] for r in watch.get("registers") or [] if r.get("alerts") != "on"]
        if blind:
            print(f"    no alerts yet from: {', '.join(blind)}")


def cmd_watch(filing_id, api_key):
    call_tool(
        "create_watch",
        {"input": {"filing_id": filing_id, "recipient_mode": "all_members"}},
        api_key,
    )
    print(f"Watching {filing_id}. Run without arguments to poll for changes.")


def cmd_watch_name(name, classes, offices, api_key):
    wanted = {"name": name}
    if classes:
        wanted["nice_classes"] = [int(c) for c in classes.split(",")]
    if offices:
        wanted["offices"] = offices.split(",")
    call_tool("create_name_watch", {"input": wanted}, api_key)
    print(f"Watching the name {name}. Marks filed before today are not reported.")


def cmd_unwatch(watch_id, api_key):
    # `id` is flat, not inside `input`. This stops the watch for good: there
    # is no pause. For a name, the tool is delete_name_watch.
    call_tool("delete_watch", {"id": watch_id}, api_key)
    print(f"Stopped watch {watch_id}.")


def cmd_usage(api_key):
    # Free to call, and it still answers when the allowance is used up.
    usage = call_tool("get_usage", {"input": {}}, api_key)
    if not isinstance(usage, dict):
        print(usage)
        return
    print(
        f"{usage.get('used')} of {usage.get('included')} requests used "
        f"({usage.get('percent_used')}%), {usage.get('remaining')} left, "
        f"resets on {usage.get('resets_on')}."
    )


def cmd_poll(api_key):
    since = load_since()
    # Stamp BEFORE the call: anything recorded while the request is in
    # flight belongs to the next window, not this one. Stamping after would
    # silently skip it.
    next_since = datetime.now(timezone.utc).isoformat()

    print(f"Changes since {since}\n")
    # `since` is an ACTION ARGUMENT, so it goes inside `input`; passing it
    # flat returns "since: is required", which reads as though you omitted
    # it. See the argument-shape table in reference/tools.md.
    result = call_tool("watch_changes_since", {"input": {"since": since}}, api_key)
    watches = rows(result)

    if not watches:
        # An empty result means nothing changed. It does not mean the watch
        # is broken, and the bot should not imply that it might be.
        print("Nothing changed at the offices.\n")

    for watch in watches:
        filing = watch.get("filing") or {}
        provenance = filing.get("provenance") or {}
        events = filing.get("events") or []

        print(f"{filing.get('mark_text') or '(untitled)'}  [{provenance.get('office', '?')}]")
        for event in events:
            occurred = (event.get("occurred_at") or "")[:10]
            print(f"    {occurred}  {event.get('event_type')}  {event.get('description') or ''}".rstrip())
        print(citation_line(provenance))

        fetched = provenance.get("fetched_at")
        if fetched:
            served = provenance.get("served_from", "?")
            print(f"    (served_from: {served}, fetched {fetched[:10]})")
        print()

    report_new_marks(since, api_key)
    save_since(next_since)


def report_new_marks(since, api_key):
    """New marks like a watched name. It reports them; it does not judge them."""
    finds = rows(call_tool("name_matches_since", {"input": {"since": since}}, api_key))
    if not finds:
        print("No new marks like the names you watch.")
        return

    for find in finds:
        why = "contains it" if find.get("contains_name") else (find.get("match") or "").replace("_", " ")
        print(f"{find.get('mark_text')}  [{find.get('office')}]  like {find.get('watched_name')}: {why}")
        print(f"    {find.get('application_number') or ''}  classes {find.get('nice_classes') or 'not known'}")
        print(citation_line({"citation": find.get("citation")}))
        print()


def main():
    parser = argparse.ArgumentParser(description="MarkMesh watch bot")
    parser.add_argument("--list", action="store_true", help="list active watches")
    parser.add_argument("--watch", metavar="FILING_ID", help="start watching a filing")
    parser.add_argument("--watch-name", metavar="NAME", help="hear of new marks like a name")
    parser.add_argument("--classes", metavar="9,42", help="with --watch-name: Nice classes")
    parser.add_argument("--offices", metavar="EU,US", help="with --watch-name: where to look")
    parser.add_argument("--unwatch", metavar="WATCH_ID", help="stop a watch")
    parser.add_argument("--usage", action="store_true", help="show this month's allowance")
    args = parser.parse_args()

    api_key = os.environ.get("MARKMESH_API_KEY")
    if not api_key:
        sys.exit("Set MARKMESH_API_KEY (an mm_test_... or mm_live_... key, or an OAuth access token)")

    try:
        if args.list:
            cmd_list(api_key)
        elif args.watch:
            cmd_watch(args.watch, api_key)
        elif args.watch_name:
            cmd_watch_name(args.watch_name, args.classes, args.offices, api_key)
        elif args.unwatch:
            cmd_unwatch(args.unwatch, api_key)
        elif args.usage:
            cmd_usage(api_key)
        else:
            cmd_poll(api_key)
    except MarkMeshError as exc:
        sys.exit(f"error: {exc}")


if __name__ == "__main__":
    main()
```
