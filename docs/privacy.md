# Privacy Policy — MYLOVE COMPANY MCP Connector

Effective: 28 November 2026. Owner: MYLOVE COMPANY.

## What this connector collects

- `ping`: nothing is sent by the caller.
- `get_task_status`: the caller sends one task ID (`task_id`). It is used only
  to look up that task's status.
- `GET /health`: nothing is sent by the caller.

No name, email address, photo, file, location, payment detail, or account
credential is collected by the public connector.

## What is stored

- Gateway logs record the time, the tool name, the `task_id` supplied, and the
  result status. Tokens are never logged.
- Task statuses are stored on the internal server only as part of its own
  job queue. The public connector returns only `task_id`, `status`, and
  `updated_at` — no task text, project name, file path, or error detail.

## What is shared

- Nothing is sold or shared with third parties.
- A caller's Bearer token is never passed to any upstream system and never
  written into a log, a repository, or documentation.

## Retention and deletion

- Gateway logs are kept for operational troubleshooting only and are not used
  to identify a caller.
- A revoked token stops working immediately. Ask MYLOVE COMPANY to revoke a
  token at any time.

## Contact

MYLOVE COMPANY — contact details to be added when the submission pack is final
(see `submission.md`). The public endpoint and the support contact are published
only after Phase 2 is complete.
