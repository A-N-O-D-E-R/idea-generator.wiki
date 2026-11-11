# API

- **Swagger UI:** `/swagger-ui.html` · **OpenAPI:** `/v3/api-docs` (off with `IDEAGEN_API_DOCS=false`)
- Errors: `{"error": "...", "code": "..."}` with an HTTP status.
- **CSRF:** every write needs the `XSRF-TOKEN` cookie sent back as the `X-XSRF-TOKEN` header (Swagger UI does it).
- **Auth:** in `oauth` mode `/api/**` needs a signed-in session (sign in at `/`), else `401 {"code":"unauthenticated","login":["github",...]}`. In `none` mode requests must name a loopback host.
- **Live events:** `GET /api/boards/{id}/events`, server-sent events (`hello`, `ideas`, `edges`, `removed`, `judging`, `board`, `leads`, `autopilot`, `project`, `spinoff`, `error`); streams end after 30 min and clients reconnect.

![Swagger UI](images/07-swagger.png)

```bash
B=http://127.0.0.1:8300
curl -s -c jar -b jar -o /dev/null $B/api/settings              # get the XSRF-TOKEN cookie
T=$(awk '/XSRF-TOKEN/ {print $7}' jar)
curl -s -c jar -b jar -H "X-XSRF-TOKEN: $T" -H 'Content-Type: application/json' \
  -X POST $B/api/boards -d '{"title":"Sound","goal":"Make public spaces more social","lang":"en"}'
curl -s -c jar -b jar -H "X-XSRF-TOKEN: $T" -H 'Content-Type: application/json' \
  -X POST $B/api/boards/1/seed -d '{"text":"Singing park bench"}'
curl -s -c jar -b jar -H "X-XSRF-TOKEN: $T" -X POST $B/api/ideas/1/judge
```

Main groups: `boards` (CRUD, seed, combine, duel, summary, positions, export.md, leads, events), `ideas` (expand, judge, medal, project, project.zip, reveal, announce, spinoff, scientist), `leads`, `templates`, `settings`, `providers` (model lists), `dashboard`, `keywords`, `report` (+ synthesis, report.md), `me`.
