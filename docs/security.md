# Security — Public Profile

## Trust boundary

The public connector is a **read-only front door**. Behind it sits the internal
MCP server, the render worker, Motion Engine, and Hermes. The public internet
never talks to those systems directly — it talks to a public gateway (Phase 2),
which forwards only allowed calls to the internal server on loopback.

```
Internet --HTTPS--> public gateway --loopback--> internal MCP server (127.0.0.1:18080)
```

The internal server and worker are unchanged for publication.
No inbound port is opened on the internal server.

## What is exposed, and what is not

| Item | Public |
| --- | --- |
| `ping` | Yes |
| `get_task_status` (limited: `task_id`, `status`, `updated_at` only) | Yes |
| `submit_task` | **No — blocked at the gateway for every token** |
| Listing tasks | No — only one task by ID |
| Task text, project/hotel names, notes | No |
| File paths, result file details, error messages | No |
| Tokens, API keys, internal addresses | No — never in this repository, never in docs, never in logs |

## Token handling

- Tokens are Bearer API keys, issued manually, one per client/reviewer.
- A token is stored by the caller in their own secure credential store.
  MYLOVE COMPANY never asks for a token in chat.
- The gateway checks the token before any MCP message is read.
- Tokens are not logged. Logs record the time, the tool name, and the
  `task_id` supplied — never a token value.
- A compromised or misused token is revoked; revocation is immediate.

## Rate limiting and abuse

- 30 requests per minute per token, 1 MB body maximum (public gateway policy).
- `submit_task` is blocked, so a public caller cannot consume render capacity
  or fill disk by queueing jobs.
- No payment, purchase, or checkout happens through this connector.

## Data received and stored

- `ping`: no data is sent by the caller.
- `get_task_status`: the caller sends one `task_id`. That ID is used only to
  look up the status and is recorded in the gateway log with the result status.
- No name, email, file, photo, payment detail, or location is sent to or
  stored by the public connector.
- See [Privacy policy](privacy.md).

## What this connector never does

- Never runs a render, never writes a file, never changes internal state.
- Never passes a caller's token to any upstream system.
- Never returns an internal filesystem path or an internal error message.
