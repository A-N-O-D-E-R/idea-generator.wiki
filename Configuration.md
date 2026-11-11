# Configuration

## Environment variables

| Variable | Default | |
|---|---|---|
| `IDEAGEN_AUTH` | `none` (jar), `oauth` (image) | `none`: one local user, no login, loopback only. `oauth`: GitHub/Google login, one tenant per person |
| `HOST`, `PORT` | `127.0.0.1`, `8300` | Bind address and port. `none` refuses a non-loopback `HOST` |
| `IDEAGEN_NONE_PUBLISHED_ON_LOOPBACK` | `false` | Lets `none` bind `0.0.0.0` inside a container whose port is published on 127.0.0.1 only (`docker-compose.yml`). Never map it elsewhere |
| `IDEAGEN_KEYSET_FILE` | (empty) | Tink keyset that encrypts stored API keys. Required with `oauth`; created on first start in `none` if the file is missing; empty in `none` = ephemeral keyset (keys lost on restart). Create: `--generate-keyset=<file>` |
| `IDEAGEN_DATA_DIR` | `data` | `oauth`: project folders go to `<dir>/tenants/<id>/projects` |
| `IDEAGEN_ALLOWED_LOGINS` | (empty) | `oauth`: who may sign in, as stable ids `github:<numeric id>,google:<sub>`. Empty = open sign-up (warned at startup). A refused sign-in logs its id |
| `GITHUB_CLIENT_ID` / `_SECRET` | | GitHub OAuth app; callback `<base>/login/oauth2/code/github` |
| `GOOGLE_CLIENT_ID` / `_SECRET` | | Google OAuth client; callback `<base>/login/oauth2/code/google` |
| `SPRING_DATASOURCE_URL` / `_USERNAME` / `_PASSWORD` | dev: compose | Postgres 17 (Flyway migrates on start) |
| `SERVER_FORWARD_HEADERS_STRATEGY` | | `native` behind a TLS proxy (https redirect URIs, Secure cookies) |
| `IDEAGEN_API_DOCS` | `true` | `false` turns off `/v3/api-docs` and `/swagger-ui.html` |
| `OPENROUTER_API_KEY`, `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `AZURE_OPENAI_API_KEY`, `AI_SCIENTIST_API_KEY` | | Fallback keys, **local mode only**. A shared server only uses each tenant's stored keys |
| `ANTHROPIC_BASE_URL` | | Operator override of the Anthropic endpoint |

## App settings (per user, stored on the server)

Keys (write-only), provider addresses, models per role, global USD/day, and in local mode: projects folder, Idea workspace (a folder with `INDEX.md`), code folders (one per line; their READMEs feed the duplicate check), AI Scientist address and key.

Roles: `distill` (links to seeds), `expand`, `combine`, `judge` (also duels), `summary`, `research` (papers scout), `x` (X scout, needs OpenRouter + Grok), `brief` (project brief, workspace duplicate check).

**Judge:** keep a strong hosted model. Upstream measured Sonnet as calibrated and an 8B local model as unusable for judging; local models are fine for generating.

## Board settings

Creation flow and templates, jury guidance, auto-project on gold, scouts, per-role model overrides, autopilot mode, pace (s), steps per hour, USD per day, diversity (fitness sharing). A limit of 0 USD means free models only.
