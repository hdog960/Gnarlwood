# Gnarlwood

Mobile-first creature-befriending and skilling RPG. Flagship project; preserve the original creative vision.

## Import status

Repository foundation established. The verified Claude-era source archive and playable build are pending full import. Do not treat this scaffold as a playable release.

## Intended layout

- `index.html`: generated Pages entry point.
- `source/`: canonical source, original module order and build script.
- `game/gnarlwood.html`: untouched October 23, 2026 baseline.
- `docs/`: original changelog and archival documentation.
- `STATUS.md` and `ROADMAP.md`: inherited status and future plans.
- `AGENTS.md`: development guardrails.

After import: `python3 source/build.py index.html`. Verify the initial output against the preserved baseline before modifying gameplay.
