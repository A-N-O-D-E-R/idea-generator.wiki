# Security

## Modes

- **`none`:** no login. The server only binds loopback (startup fails otherwise, except the explicit container opt-in) and only answers requests addressed to `localhost`/`127.0.0.1` (DNS rebinding). CSRF is on.
- **`oauth`:** GitHub/Google login, sessions in Postgres (7 days idle), CSRF, one tenant per (provider, subject). Logins are never merged by email.

## Tenants

Every query is scoped by tenant. Another tenant's board, idea, lead or template answers 404 (deletes answer `{"ok": false}`, as for a missing id). Dashboard, report, keywords, announce and spin-off only see your own boards. The autopilot and the background judge use the board owner's settings and budget.

## Keys

Stored per tenant in Postgres, encrypted with Tink AEAD (AES256-GCM, associated data `tenant:name`). Never returned (`{"stored": true}`), never in logs, events, exports or errors. Environment keys are only used in local mode. Keep the keyset file secret and backed up with the database.

## On a shared server

- User-given addresses (provider URLs, AI Scientist, links to seed from) must be public http(s): checked on every request (retries included), redirects not followed, NAT64/6to4 judged by the embedded IPv4, Teredo refused, DNS cache pinned to 30 s. **Residual risk:** use an egress firewall that drops private ranges.
- Responses from providers are capped at 4 MB.
- No user-chosen server paths: projects live in `<data-dir>/tenants/<id>/projects` and are downloaded as zip; workspace filing, repo scan and *reveal* are off; JSON carries only the folder name.
- Optional allowlist `IDEAGEN_ALLOWED_LOGINS`. No disk quotas: limit sign-ups on a public host.

Reviewed independently on 2026-11-10; findings and fixes in [docs/MULTI-USER.md](https://github.com/A-N-O-D-E-R/idea-generator/blob/master/docs/MULTI-USER.md).
