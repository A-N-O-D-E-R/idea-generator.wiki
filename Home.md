# Idea Generator

An idea board where language models **branch**, **cross** and **judge** ideas, and an **evolution autopilot** breeds the best ones.
Java 25 / Spring Boot 4.1 backend, React + shadcn frontend. A port of [fltman/idea-generator-2](https://github.com/fltman/idea-generator-2) (MIT) with additions.

![Board](images/01-board.png)

## What it does

- **Boards with a goal.** Seed with a thought or a link; branch an idea into three, drag one idea onto another to cross them.
- **Calibrated jury.** Originality, feasibility, impact (1–5 each) with a reason and keywords. Medal computed in code: bronze ≥ 9, silver ≥ 11, gold ≥ 13.
- **Elo duels** rank the top ideas head to head, twice with the order swapped.
- **Evolution autopilot** (server-side) breeds parents by tournament selection, with fitness sharing so several idea families survive, within budgets.
- **Scouts:** X trends (Grok via OpenRouter) and Hugging Face papers.
- **Gold ideas become Claude Code project folders**, and can be filed into an *Idea workspace* (`INDEX.md` + `ideas/<slug>/`) after a duplicate check against the index, your repos and papers.
- **Hand-off to AI Scientist** for research ideas.
- **Two modes:** local single user (no login, loopback) or a shared server (GitHub/Google login, one tenant per person, keys encrypted with Tink).

## Pages

- [[User guide|User-Guide]]: every screen, with screenshots
- [[Configuration]]: app settings, board settings, environment variables
- [[Deployment]]: Docker, the GHCR image, running a shared server, CI
- [[API]]: Swagger UI, auth, CSRF, events
- [[Security]]: the shared-server model and its limits
- [[Development]]: building, testing, layout
