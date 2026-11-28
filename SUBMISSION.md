# Muse Connector Platform — Submission Pack (MYLOVE COMPANY)

> **Do not submit yet.** Status 28 November 2026: Phase 1 (documentation)
> is in progress. The public endpoint (Phase 2) is not live, and the fields
> marked TBD below are not yet decided. Submission needs a person with a work
> email — an AI agent cannot submit the form.

Source: the form at `muse.ai/platform` — Step 1 Overview, Step 2 Technical
specs, Step 3 Review. Meta reviews functional, security, and legal
requirements with end-to-end testing.

## Step 1 — Overview

| Field | Value |
| --- | --- |
| Connector name | MYLOVE COMPANY |
| Company / developer | MYLOVE COMPANY |
| Product website | TBD — no product website yet; needs owner decision |
| Example prompts | "Is the MYLOVE COMPANY server up?" / "Check the status of task task-xxxx." |
| Icon | TBD — needs a 512x512 PNG or SVG |
| Payments | Does not accept payments |
| Your name | TBD — person submitting |
| Work email | TBD — a work email is required to sign in to the form |
| Support email or URL | TBD |
| Privacy policy URL | TBD — will be the GitHub Pages URL for `PRIVACY.md` after Pages is active |
| Terms of service URL | TBD — will be the GitHub Pages URL for `TERMS.md` after Pages is active |

## Step 2 — Technical specs

| Field | Value |
| --- | --- |
| Connection type | Existing MCP |
| Hosted MCP endpoint | TBD — Phase 2 (public `https://.../mcp`) |
| Documentation | `https://pc-putranusantara.github.io/mylove-company-mcp/` (after GitHub Pages is active; repository: `https://github.com/pc-putranusantara/mylove-company-mcp`) |
| Access requirements | Token issued manually by MYLOVE COMPANY; no account, no self-registration, no regional limit; 30 req/min per token; public tools are read-only (`ping` + limited `get_task_status`); task creation is blocked publicly. |
| Authentication | API keys — `Authorization: Bearer <token>`. No OAuth in v1. |

## Step 3 — Review

Confirmations required by the form: authorised to submit the connector and
its brand assets; submission does not guarantee approval; agreement to the
Muse Connector Terms.

## Checklist before submission (all must be PASS)

- [ ] Public HTTPS endpoint live and reachable from outside the VM
- [ ] `tools/list` on the public endpoint shows only `ping` and `get_task_status`
- [ ] `ping` works with a reviewer token; without a token returns `401`
- [ ] `submit_task` is blocked on the public endpoint (evals §7)
- [ ] `get_task_status` returns only `task_id`, `status`, `updated_at` (evals §5)
- [ ] GitHub Pages live at the documentation URL above
- [ ] Privacy and terms URLs resolve
- [ ] Icon 512x512 ready
- [ ] Work email, support contact, and product website decided
- [ ] One reviewer token prepared (issued manually, revocable)
