# AIO-Survey

A fieldwork web app and research notebook for a geography investigation into the social and environmental sustainability of tourism in Rotorua, New Zealand.

The Express and SQLite app collects surveys and environmental quality assessments (EQA). It also provides interview audio and transcript management, summary generation, and CSV exports. Use the [deployment guide](DEPLOY.md) for Docker and Node setup. The [`public/`](public) folder contains the web interface, and [`notes/`](notes) holds the linked research vault.

## Research vault (Obsidian)

`notes/` is an Obsidian vault — the team's shared research notebook for the hypothesis. It's plain markdown versioned with git: `git pull` before writing, `git push` when you stop. No Obsidian Sync subscription needed.

**Open it:** install [Obsidian](https://obsidian.md) (free) → *Open folder as vault* → pick the `notes/` folder of this repo. Start at `00 Home`.

**Pull data into it** (needs Node 18+):

```
npm run vault:import
```

Set `ADMIN_PASSWORD` — and `SURVEY_URL` if the app isn't on `http://localhost:3000`, e.g. the deployed URL — in `.env` at the repo root (already gitignored):

```
ADMIN_PASSWORD=...
SURVEY_URL=https://your-deployment.example.com
```

The import writes one note per interview (AI summary, stance-tagged key points, transcript) plus `Evidence Board`, `Survey Stats` and `EQA Scores` in `Analysis/`. Re-running is safe: in every auto-generated note, anything below the `%% ── your notes below this line are kept on re-import ── %%` marker is preserved.
