# AGENTS.md

If you have access to Ryan's private context repo (`arnaudin/context`, on his Mac at `~/Documents/Claude/context`), read these first:

1. `AGENTS.md` there: how to work on Ryan's projects (writing style, git, secrets).
2. `projects/voronoi-maker.md` there: this project's commands, rules, gotchas and current state.

## Essentials

- Never change the manifest id.
- Same seed + params must give a byte-identical SVG; geometry and color use separate RNG streams.
- `dist/` is committed on purpose. Rebuild before committing source changes.
- No network access, no analytics.
- Write in American English, plainly, with no em dashes.

## Before you finish

If you learned something the next agent needs, update `projects/voronoi-maker.md` in the context repo too. Commit it straight to `main` there and push; no branch or pull request needed.
