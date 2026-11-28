# MCP Endpoint and Tools

## Endpoint

| Item | Value |
| --- | --- |
| Connector name | MYLOVE COMPANY |
| Server name (`serverInfo.name`) | `muse-mcp` |
| Server version | `1.0.0` |
| MCP SDK | `@modelcontextprotocol/sdk` (TypeScript) |
| Transport | Streamable HTTP |
| Public endpoint | TBD — Phase 2. The public URL will be an `https://` URL ending in `/mcp`. |
| Local endpoint | `http://127.0.0.1:18080/mcp` — local only, not the connector endpoint. |

The internal server listens on loopback only. The public endpoint (Phase 2) is a
separate HTTPS front door in front of it. The internal server itself is not changed
for publication.

## HTTP behaviour

- `GET /health` — no authentication. Returns:
  ```json
  {"ok": true, "server": "muse-mcp", "version": "1.0.0"}
  ```
- `POST /mcp` — MCP JSON-RPC over Streamable HTTP. Requires `Authorization: Bearer <token>`.
  Without a valid token: `401 {"error": "unauthorized"}`.
- `GET /mcp` — `405 {"error": "gunakan POST /mcp"}` (POST only).
- Requests are JSON-RPC 2.0. Clients send `initialize`, then `tools/list` / `tools/call`.

## Tools — public profile

The internal server defines three tools. The **public connector exposes two**,
and one of them returns a limited response. This is deliberate: the public
connector is read-only and must not leak internal job data or trigger work.

### `ping` — public

Check the server is up. No arguments.

Response (text content, JSON):

```json
{
  "ok": true,
  "server": "muse-mcp",
  "version": "1.0.0",
  "time": "2026-11-28T04:28:24.606Z",
  "uptime_seconds": 4249,
  "motion_engine": {"exists": true},
  "hermes": {"exists": true}
}
```

`motion_engine.exists` and `hermes.exists` are availability flags only.
No filesystem path is returned in the public response.

### `get_task_status` — public, limited

Check a task by its ID.

Input:

```json
{"task_id": "task-xxxx"}
```

Public response — **only these three fields**:

```json
{
  "task_id": "task-xxxx",
  "status": "completed",
  "updated_at": "2026-11-24T14:57:00.000Z"
}
```

`status` is one of: `queued`, `running`, `completed`, `failed`.

The public response deliberately **omits**: task text, hotel/project names, notes,
file paths, result file details, durations, sizes, and error messages.
If the ID is unknown, the public response is an error with no internal detail:
`task not found`.

The internal server's full job record is owner-only and is never returned
through the public endpoint.

### `submit_task` — NOT public (blocked)

`submit_task` queues work on the internal server. It is **not available** on the
public connector. A public call to it is rejected by the public gateway
(tool not available). Do not use it to test the public endpoint.

This is the boundary that keeps the public connector read-only: no caller on
the internet can queue a render or any other internal task through this connector.

## Example prompts (public tools only)

- "Is the MYLOVE COMPANY server up?"
- "Check the status of task task-xxxx."

Do **not** use prompts such as "Create a video for hotel X" against the public
connector — task creation is not a public capability.

## Errors

| Case | Result |
| --- | --- |
| No token, or wrong token, on `POST /mcp` | `401 {"error": "unauthorized"}` |
| `GET /mcp` | `405`, POST only |
| Unknown `task_id` on `get_task_status` | Tool error, `task not found`, no internal detail |
| `submit_task` on the public endpoint | Rejected by the public gateway (tool not available) |
| Body over the public limit (1 MB) | Rejected by the public gateway |

## Versioning

- `1.0.0` is the version verified locally on 28 November 2026.
- The public profile (tools above) is part of that version. If tools change,
  this document and the version change together.
