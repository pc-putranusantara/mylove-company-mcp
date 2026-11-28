# Access Requirements and Authentication

## Authentication method

**API key (Bearer token)** — this is the method declared in the Muse Connector
Platform form. There is no OAuth flow in v1.

Every `POST /mcp` request must carry:

```http
Authorization: Bearer <token>
Content-Type: application/json
Accept: application/json, text/event-stream
```

- Without a valid token: `401 {"error": "unauthorized"}`.
- The token goes in the header only. Never in the URL, never in chat, never in a repository.
- `GET /health` needs no token. It returns only `{ok, server, version}`.

## How to get a token

Tokens are issued **manually by MYLOVE COMPANY**, one per client or reviewer.
There is no self-registration page, no signup form, and no automatic issuance.

- A reviewer who needs to test the connector asks MYLOVE COMPANY for a token.
- Each token is scoped to the public profile only: `ping` and limited
  `get_task_status`. It cannot call `submit_task` — that tool is blocked on the
  public gateway for every token.
- A token can be revoked at any time by MYLOVE COMPANY. Revocation is immediate
  at the public gateway; a revoked token returns `401`.

## Access requirements

- **Account:** none. No MYLOVE COMPANY account is needed. A token is enough.
- **Plan / payment:** none. The connector is free to call within the limits below.
  It does not accept payments.
- **Region:** no regional restriction is applied by MYLOVE COMPANY.
- **Network:** the caller must be able to reach the public `https://` endpoint
  (Phase 2). `localhost` or a private-network URL will not work.
- **Client:** any MCP client that speaks Streamable HTTP and sends
  `Authorization: Bearer <token>`.

## Limits (public gateway policy, Phase 2)

These limits are enforced at the public gateway, not by the internal server:

- 30 requests per minute per token.
- Request body maximum 1 MB.
- `submit_task` is blocked for every caller.
- `get_task_status` returns only `task_id`, `status`, `updated_at`.

If a limit is hit, the gateway returns an error and the caller should retry
after a short wait. Repeated abuse can lead to the token being revoked.

## What a token cannot do

- It cannot queue work, start a render, or run any internal task.
- It cannot list tasks. Only a single task by ID can be checked.
- It cannot read task text, project names, file paths, or error details.
- It cannot read or change any other MYLOVE COMPANY system.

## For Muse reviewers

To test end to end, request one token from MYLOVE COMPANY, then run the checks
in [evals.md](evals.md). One token is enough: `ping`, `tools/list`, and a
`get_task_status` call with a task ID supplied by MYLOVE COMPANY.
