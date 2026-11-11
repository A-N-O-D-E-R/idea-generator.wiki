# User guide

## The board

![Board](images/01-board.png)

- **Seed bar** (bottom): type an idea or paste a link (`Enter`). A link is read and distilled into a seed.
- **Canvas:** pan and zoom (`+`, `−`, fit or `f`). Families cluster by a force layout; a ball grows with its score and wears its medal colour. Hover an idea to light up its lineage.
- **Cross:** drag one idea onto another, or *Cross with …* in the idea panel, then click the partner.
- **Top bar:** board menu (switch, new, delete), *Manual / Auto* (autopilot), *Scouting*, *Trends*, *Report*, *Exhibition*, *Export* (Markdown), ⚙ board settings, 🔑 app settings, language (SV/EN).

## The overview panel

With no idea selected, the right panel shows the **evolution** line (generation, mean score of the first and latest bred ideas, best), the **board summary** (*Summarize the board*: themes, strongest ideas, gaps, next steps), the **Elo ranking** and the **top ideas**.

*Duel* compares two of the 8 best judged ideas with the judge model, twice with the order swapped; if the two answers disagree it is a draw. Elo starts at 1000, K = 32.

## An idea

![Idea panel](images/02-idea.png)

Scores with the jury's reason, Elo, keywords, and actions:

- **Branch out:** three new ideas grown from this one.
- **Cross with …:** fuse with another idea.
- **Judge again**, **Medal** (keep the jury's or set one by hand).
- **Announce:** send the idea to other boards as a guest; it is judged against their goal.
- **New board from idea:** a board whose goal is this idea.
- **To AI Scientist** (when configured): submits an ideation job.
- **Claude Code project:** writes a folder with `CLAUDE.md` (brief, MVP, first steps, open questions, lineage, verdict), `README.md`, `idea.json`, a gitignored `vault/`, and `git init`. On a shared server: *Download (.zip)*.

## Trends

![Trends](images/03-dashboard.png)

Keyword trends across your boards: ideas per keyword per day, change against the previous period, mean jury score. Click a keyword for its ideas.

## Report

![Report](images/04-report.png)

Totals, medals, spend, *Write conclusions* (an AI synthesis across boards), every project with its start command, and one card per board. *Export* gives Markdown.

## Board settings

![Board settings](images/05-board-settings.png)

Language, creation flow (system, branch and cross prompts; save as, update or delete templates), jury guidance, *the jury turns gold ideas into projects*, scouts and their focus, models per role, autopilot (mode, pace, steps per hour, USD per day) and **Keep several idea families alive** (fitness sharing on the jury's keywords).

## App settings

![App settings](images/06-app-settings.png)

Provider keys and addresses (OpenRouter, Anthropic, OpenAI, Azure/Foundry, Ollama, MLX, LM Studio, any OpenAI-compatible URL) with a *Test* button, models per role (`provider:model`), the global USD per day limit, and, in local mode, the projects folder, the Idea workspace and the code folders. Keys are stored on the server, encrypted, and never sent back: the field shows *saved*.

## Exhibition mode

Fullscreen, the camera follows new ideas, visitors type seeds. Runs together with the autopilot.

## Signing in (shared server)

![Sign in](images/08-sign-in.png)

Each GitHub or Google account is its own tenant with its own boards, ideas, templates and encrypted keys.
