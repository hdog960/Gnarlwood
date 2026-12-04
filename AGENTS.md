# Gnarlwood development instructions

Gnarlwood is a flagship project and the owner's first game. Preserve its creative identity, lore, gameplay, mobile-first design, and authored content. Never silently remove or redesign systems.

- Work from `source/`, not generated `index.html`. Preserve the ordered module assembly and shared GW namespace unless an explicitly justified migration is approved.
- Keep `game/gnarlwood.html` immutable as the original Claude-era build. Preserve historical documentation and all supplied modules. Tag the complete verified import before gameplay changes.
- Rebuild `index.html` with `python3 source/build.py index.html`. Check reproducibility and generated output in each change.
- Reconstruct automated browser tests before substantial feature work; historical 935/935 checks are reported, not independently reproduced. Exercise actual walking, tapping, saves, and mobile UI rather than only state injection.
- Protect player saves. GitHub Pages is a new origin; Claude cloud saves are not transferred. Do not claim cloud sync or old-save compatibility without evidence.
- Separate inherited plans from newly approved decisions. Record known limitations, tests, failures, and exact checkpoints. No unapproved monetization, multiplayer, engine replacement, or version 1.0 declaration.
