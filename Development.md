# Development

Needs Java 25, Node 20.19+ with pnpm 10, Docker (Postgres for dev and tests).

```bash
pnpm backend     # mvn spring-boot:run: starts backend/compose.yaml Postgres, API on 127.0.0.1:8300
pnpm frontend    # Vite on :5173, proxies /api, /oauth2, /login to the backend
pnpm test        # backend JUnit (Testcontainers) + frontend lint
pnpm build       # frontend dist + backend jar (the jar serves ../frontend/dist)
```

Vite is pinned to 7: Vite 8's native bundler needs AVX2.

## Layout

- `backend/src/main/java/bio/anode/ideagenerator/`: one flat package. `Api` (routes), `Engine` (operations, judge queue, event bus), `Autopilot`, `Evolution` + `Score` (pure), `Elo`, `Llm` (prompts), `Providers` (`provider:model` routing over `java.net.http`), `Repo` (JdbcClient, Postgres), `Settings` + `Secrets` (per tenant, Tink), `Security`, `Workspace`, `Project`, `Leads`, `Extract`, `Scientist`, `ApiDocs`, `CalibrateJudge`.
- `backend/src/main/resources/db/migration/`: Flyway.
- `frontend/src/`: `store.ts` (state, actions, SSE), `api.ts`, `i18n.ts` (sv/en), `lib/{graph,score,evolve}.ts`, `components/*` (shadcn in `components/ui`).

## Judge calibration

Re-run whenever the judge prompt, schema or model changes (costs a few cents): see `backend/README.md` (`CalibrateJudge`).
