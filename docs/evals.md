# Tests for Reviewers (Evals)

Run these against the **public** endpoint (Phase 2) with a token issued by
MYLOVE COMPANY. Replace `https://PUBLIC-ENDPOINT/mcp` with the live URL
once Phase 2 is complete. Do not run them against the local address.

Set the token in your own shell only, never in a shared file:

```bash
export MCP_URL="https://PUBLIC-ENDPOINT/mcp"
# TOKEN is supplied separately by MYLOVE COMPANY
```

## 1. Health — no token needed

```bash
curl -s "$MCP_URL" -X GET
# Public gateway: expect a clear answer (405 or equivalent), not a hang.
curl -s "https://PUBLIC-ENDPOINT/health"
# Expect: {"ok": true, "server": "muse-mcp", "version": "1.0.0"}
```

Pass: health returns `ok: true` and the MCP address answers promptly.

## 2. No token — must fail

```bash
curl -s -X POST "$MCP_URL" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{}}'
# Expect: HTTP 401 {"error": "unauthorized"}
```

Pass: `401`, no tool data is returned.

## 3. List tools — with token

Use any MCP client that speaks Streamable HTTP with
`Authorization: Bearer <token>`. Call `tools/list`.

Pass: exactly two public tools are listed — `ping` and `get_task_status`.
`submit_task` is **not** listed on the public endpoint.

## 4. Ping — with token

Call `ping` with no arguments.

Pass: response contains `"ok": true`, `"server": "muse-mcp"`,
`"version": "1.0.0"`, and an `uptime_seconds` number.

## 5. Get task status — with token

Call `get_task_status` with a `task_id` supplied by MYLOVE COMPANY.

Pass: response contains **only** `task_id`, `status`, and `updated_at`.
`status` is one of `queued`, `running`, `completed`, `failed`.

Fail: the response contains task text, a project or hotel name, a file path,
a duration/size, or an error message.

## 6. Unknown task — with token

Call `get_task_status` with `task_id: "task-does-not-exist"`.

Pass: tool error, `task not found`, with no internal detail.

## 7. Submit task — must be blocked

Call `submit_task` on the public endpoint with any arguments.

Pass: the call is rejected (tool not available). No task is queued.

Fail: a `task_id` is returned or a job appears in the queue.

## 8. Rate limit (optional)

Send more than 30 requests in one minute with one token.

Pass: the gateway returns an error instead of serving unlimited requests.
