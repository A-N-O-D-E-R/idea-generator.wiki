# Deployment

## Local, with Docker

```bash
git clone https://github.com/A-N-O-D-E-R/idea-generator && cd idea-generator
docker compose up -d        # pulls ghcr.io/a-n-o-d-e-r/idea-generator:latest (or builds it) + Postgres 17
open http://127.0.0.1:8300
```

Local mode, published on 127.0.0.1 only. The keyset is created in the `app-data` volume on first start: keep it with `db-data`, stored keys need it. To file gold ideas into an Idea workspace, uncomment the `~/Documents/Code/Idea:/workspace` volume and set *Idea workspace* to `/workspace`.

## The image

`ghcr.io/a-n-o-d-e-r/idea-generator`, built by GitHub Actions:

| Push | Tags |
|---|---|
| `master` | `latest`, `sha-<short commit>` |
| tag `v1.2.3` | `1.2.3`, `1.2` |

Non-root (uid 10001), JRE 25, serves the built frontend, defaults to `IDEAGEN_AUTH=oauth`, `IDEAGEN_DATA_DIR=/data`, port 8300.

## A shared server (`oauth`)

1. OAuth apps: GitHub (*Settings › Developer settings › OAuth Apps*, callback `https://<host>/login/oauth2/code/github`) and/or Google (OAuth client, redirect `https://<host>/login/oauth2/code/google`).
2. A keyset, once, kept secret and backed up:
   ```bash
   docker run --rm -v ideagen-data:/data ghcr.io/a-n-o-d-e-r/idea-generator --generate-keyset=/data/keyset.json
   ```
3. Run behind a TLS proxy:
   ```bash
   docker run -d --name ideagen -p 127.0.0.1:8300:8300 -v ideagen-data:/data \
     -e IDEAGEN_KEYSET_FILE=/data/keyset.json \
     -e IDEAGEN_ALLOWED_LOGINS=github:<your numeric id> \
     -e GITHUB_CLIENT_ID=... -e GITHUB_CLIENT_SECRET=... \
     -e SPRING_DATASOURCE_URL=jdbc:postgresql://<db>:5432/ideagen -e SPRING_DATASOURCE_USERNAME=... -e SPRING_DATASOURCE_PASSWORD=... \
     -e SERVER_FORWARD_HEADERS_STRATEGY=native \
     ghcr.io/a-n-o-d-e-r/idea-generator:latest
   ```
4. Sign in once; if you are not in the allowlist yet, the log line `Sign-in refused for github:<id>` gives the id to add.
5. **Put an egress firewall in front** that drops private ranges (169.254.0.0/16, 10/8, 172.16/12, 192.168/16, 127/8, fc00::/7): users choose the provider URLs the server calls. See [[Security]].

Single instance only: the autopilot runs in-process.

## CI

`.github/workflows/ci.yml`: backend tests (JUnit + Testcontainers Postgres), frontend lint and build, then the image (buildx, GHA cache) on pushes to `master` and `v*` tags. The workflow only uses `GITHUB_TOKEN` (`packages: write`).
