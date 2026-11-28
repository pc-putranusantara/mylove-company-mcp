# MYLOVE COMPANY — MCP Documentation

Public documentation for the MYLOVE COMPANY connector for the Muse Connector Platform.

> **Status, 28 November 2026 — Phase 1 PASS — LOCKED.**
> Documentation is complete and all Pages links verified (200).
> The public HTTPS endpoint is **not yet live** (Phase 2). Do not submit the Muse form yet.

## What this connector does

A small, read-only status service over MCP:

- `ping` — check whether the service is up.
- `get_task_status` — check a task by ID, limited response only.

It does **not** create videos, queue renders, or execute tasks from the public internet.
`submit_task` is internal only and blocked on the public endpoint.

## Pages

- [MCP endpoint and tools](mcp.md)
- [Access and authentication](access.md)
- [Security](security.md)
- [Tests for reviewers](evals.md)
- [Privacy policy](privacy.md)
- [Terms of service](terms.md)
- [Muse submission pack](submission.md)

## At a glance

| Item | Value |
| --- | --- |
| Connector name | MYLOVE COMPANY |
| Server name | `muse-mcp` |
| Server version | `1.0.0` |
| Transport | Remote MCP over Streamable HTTP |
| Public endpoint | TBD — Phase 2 |
| Authentication | API key, `Authorization: Bearer <token>` |
| Payments | The connector does not accept payments |
