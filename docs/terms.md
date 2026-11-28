# Terms of Service — MYLOVE COMPANY MCP Connector

Effective: 28 November 2026. Owner: MYLOVE COMPANY.

## The service

MYLOVE COMPANY provides a read-only MCP status service (`ping` and limited
`get_task_status`) over a public HTTPS endpoint. The service is provided
"as is", with no uptime guarantee and no service-level agreement in v1.

## Acceptable use

- Use a token issued to you by MYLOVE COMPANY. Do not share it, publish it,
  or put it in a URL.
- Use the connector only for checking service status and task status.
- Do not attempt to call `submit_task` or any other blocked tool, list tasks,
  probe for internal data, or bypass the rate limit.
- Do not use the connector to queue work, spend resources, or access any
  system other than the public endpoint.

## Limits and revocation

- 30 requests per minute per token; request body maximum 1 MB.
- MYLOVE COMPANY may revoke a token at any time, without notice, for misuse,
  abuse, or security reasons. A revoked token returns `401`.
- MYLOVE COMPANY may change the public tools, limits, or documentation at any
  time. Material changes are recorded in this repository.

## No payments

The connector does not accept payments, does not sell anything, and does not
handle checkout.

## Liability

To the maximum extent permitted by law, MYLOVE COMPANY is not liable for any
loss arising from use of this free, read-only status service.

## Contact

MYLOVE COMPANY — contact details to be added when the submission pack is final
(see `submission.md`).
