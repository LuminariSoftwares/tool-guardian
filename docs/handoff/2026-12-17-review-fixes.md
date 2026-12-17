# Handoff: four fixes from the 2026-12-17 review

Spec only. No code in this branch. Each fix gets its own commit, its own test that fails on
`501acf2` and passes after, and a Windows py3.11 run of the full suite.

Line numbers are at `501acf2` (`tool_guardian.py`) and will drift.

## Ground rule for every fix: the 2024-11-05 floor

`tests/test_p110_a3b.py::test_a_2024_11_05_client_sees_the_router_byte_for_byte_as_before`
replays a recorded 2024-11-05 session and requires every line to match. Any change to a
successful result's shape breaks it. Add fields only where they are new information (an error),
or only for modern clients.

## Fix 1: keep the error flag on failed and refused calls

**Problem.** `serve()` (~2341) builds the `tools/call` result as
`{"content": [{"type": "text", "text": text}]}` and sets `isError` only when `router.handle`
raises. So these reach the client as successes:

- a backend tool result with `isError: true` (the text survives, the flag does not);
- `call_tool` / `describe_tool` with an unknown server or tool (~1766, ~1770, ~1794);
- an unknown router tool (~1966, ~2004);
- unavailable groups or archive, a missing spill, a bad or unreadable skill;
- a ceiling refusal.

**Change.**

1. In `Router`, add a small helper that records `self._last_meta = {"is_error": True, "rule": <name>}`
   and returns the text, and send each error return above through it. `Router.handle` (~1696)
   already resets `_last_meta`, and `modules/tg_bridge.py` `op_call` already reads `is_error`
   from it, so the DSH path needs no change.
2. Make sure a backend result with `isError: true` sets the same mark where `call_tool`
   forwards it.
3. In `serve()`, after `text = router.handle(...)`, add `"isError": True` to the result **only
   when** `_last_meta["is_error"]` is set. Do not write `"isError": false` on success: absent
   means false in MCP, and writing it breaks the floor test above (tried: 1 failed of 430).

**Test** (new file, subprocess like `tests/test_review_1021.py::_speak`, stub backend with a
`boom` tool returning `isError: true` and a `hello` tool that succeeds):

- `call_tool` to `boom` → `result.isError is True`, text kept;
- `call_tool` with an unknown server, and `describe_tool` with an unknown tool → `isError is True`;
- `call_tool` to `hello` and `list_capabilities` → no truthy `isError`.

On `501acf2` the first two fail (`KeyError: 'isError'`).

## Fix 2: read every page of a backend's tool list

**Problem.** Both backend starts send one `tools/list` and ignore `nextCursor`: the HTTP path
(~976) and the stdio `Backend.start()` (~1052). A backend that pages its tools shows only page
one; calling a page-two tool gives `has no tool`.

**Change.** In both places, loop: send `tools/list` with `params: {"cursor": c}` while the result
has a non-empty `nextCursor`, appending `tools`. Stop after about 50 pages or on a cursor seen
before, and log that it stopped. Keep the existing startup deadline across all pages.

**Test.** Stub backend whose first `tools/list` returns one tool and `nextCursor: "page-2"`, and
whose call with that cursor returns a second tool. Assert `list_capabilities` or `describe_tool`
sees the page-two tool and `call_tool` to it succeeds. Add a stub that returns the same cursor
forever and assert startup finishes. Repeat for the HTTP path with `tests/http_stub_server.py`
if it can serve pages.

## Fix 3: answer `server/discover` (MCP 2026-07-28) — needs a decision first

**Conflict to settle before coding.** Plan P110 decision 6 and the contract at the top of
`tests/test_p110_a3b.py` pin `server/discover` to `-32601` so a dual-era client falls back to
`initialize`, and `tests/test_review_1021.py::test_an_unknown_method_is_method_not_found` asserts
it. The 2026-07-28 spec says servers MUST implement `server/discover`. Changing this reverses a
recorded decision, so it needs the owner's yes. If yes:

**Change** in `serve()`:

- `server/discover` →
  `{"resultType": "complete", "supportedVersions": ["2026-07-28"], "capabilities": {"tools": {}},
  "_meta": {"io.modelcontextprotocol/serverInfo": {"name": "tool-guardian", "version": __version__}},
  "instructions": <one short line>, "ttlMs": <e.g. 3600000>, "cacheScope": "private"}`.
  `private` because the router's tool descriptions name the user's own servers.
- A request whose `_meta` `io.modelcontextprotocol/protocolVersion` is present but not
  `MODERN` → error `-32022`, message `Unsupported protocol version`,
  `data: {"supported": ["2026-07-28"], "requested": <value>}`.
- A modern `tools/list` (request `_meta` carries the modern version) adds `resultType`,
  `ttlMs` and `cacheScope`. A legacy `tools/list` stays as it is.
- `initialize` and every legacy reply stay byte-for-byte the same.

**Test.** Replace the `server/discover` probe in `test_an_unknown_method_is_method_not_found`
with another unknown method (it must still be `-32601`). New tests: discover returns the shape
above; a wrong modern version gets `-32022` with `data`; a modern `tools/list` has the three
fields and a legacy one does not; the floor test still matches.

## Fix 4: one error shape for an unknown router tool

**Problem.** An unknown router tool name returns a text result (~1966, ~2004). The 2025-11-25
spec makes an unknown tool a protocol error (`-32602`); context-guardian already does this.

**Change** in `serve()` only: if the name is not one of `list_capabilities`,
`search_capabilities`, `describe_tool`, `call_tool`, `list_groups_with_costs`, `retrieve_spill`,
`list_skills`, `read_skill`, answer `-32602` `Unknown tool: <name>`. Leave `Router._handle`,
`modules/tg_bridge.py` and `tg_prove.py` as they are. An unknown backend server or tool inside
`call_tool` stays an `isError` result (fix 1).

**Test.** `tools/call` with name `nope` → `error.code == -32602`. `call_tool` with an unknown
server → result with `isError: true`, not a JSON-RPC error.

## What to check on Windows

- Full `python -m pytest -q` on py3.11, plus `node tests/dsh_smoke.mjs` and
  `python modules/tg_bridge.py --selftest` (the bridge reads the same `is_error` mark).
- The floor test after each commit.
- Fix 2: a real paging backend if one is configured, and startup time with many pages.
- Fix 3: a client that probes `server/discover` first still connects, and a legacy client still
  gets `initialize`.
- `## Unreleased` in `CHANGELOG.md` per fix.
