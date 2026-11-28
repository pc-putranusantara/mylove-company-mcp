# MYLOVE COMPANY — MCP Connector

Public documentation for the MYLOVE COMPANY connector for the Muse Connector Platform.

> **Status, 28 November 2026 — Phase 1 PASS — LOCKED.**
> Documentation is complete and all Pages links verified (200).
> The public HTTPS endpoint is **not yet live** (Phase 2). Do not submit the Muse form yet.
> See [SUBMISSION.md](SUBMISSION.md) for the current checklist.

## What this connector does

MYLOVE COMPANY exposes a small, read-only status service over the Model Context Protocol (MCP):

- Check whether the service is up (`ping`).
- Check the status of a task by its ID (`get_task_status`, limited response).

It does **not** create videos, queue renders, or execute tasks from the public internet.
Task creation (`submit_task`) exists only on the internal server and is **blocked on the public endpoint**.

## Links

- MCP documentation: [docs/mcp.md](docs/mcp.md)
- Access and authentication: [docs/access.md](docs/access.md)
- Security (public profile): [docs/security.md](docs/security.md)
- Tests for reviewers: [docs/evals.md](docs/evals.md)
- Privacy policy: [PRIVACY.md](PRIVACY.md)
- Terms of service: [TERMS.md](TERMS.md)
- Muse submission pack: [SUBMISSION.md](SUBMISSION.md)

Documentation site (GitHub Pages, live):

`https://pc-putranusantara.github.io/mylove-company-mcp/`

## Endpoint

| Item | Value |
| --- | --- |
| Connector name | MYLOVE COMPANY |
| Server name (`serverInfo.name`) | `muse-mcp` |
| Server version | `1.0.0` |
| Transport | Remote MCP over Streamable HTTP |
| Public endpoint | TBD — Phase 2 (see below) |
| Local endpoint (not public) | `http://127.0.0.1:18080/mcp` — local only, never published as the connector endpoint |

## Tools (public profile)

| Tool | Public | Description |
| --- | --- | --- |
| `ping` | Yes | Check the server is up. No arguments. |
| `get_task_status` | Yes, limited | Returns only `task_id`, `status`, `updated_at`. No task text, no project name, no file path, no error details. |
| `submit_task` | **No — blocked** | Internal only. The public gateway rejects it. |

See [docs/mcp.md](docs/mcp.md) for the exact request, response, and error shapes.

## Authentication

API key (Bearer token). Every `POST /mcp` request must carry:

```http
Authorization: Bearer <token>
```

Tokens are issued manually by MYLOVE COMPANY, one per client/reviewer, and are revocable.
There is no self-registration and no OAuth flow in v1.
Never put a token in a URL, in chat, or in this repository.

See [docs/access.md](docs/access.md).

## No secrets in this repository

This repository contains documentation only. It contains no Bearer token, API key,
password, private key, or internal address. If you find one, treat it as a mistake
and report it to MYLOVE COMPANY — do not use it.
