# AGENTS.md — NTRanch (studio repo)

## What this repo is

The public studio repo for Nice Thoughts Ranch, an independent
game studio building story-driven games about desire, attention,
and the choice to be seen. The mascot and host is Nancy T. Rae
(Neto-chan). This repo carries the studio's front page (`README.md`),
its logo (`ntranch-logo.png`), and `docs/` (`PHORGE-PLAN.md` in the
evidence pack) — it is not a game or tool codebase.

## What the README names

- **STROBE** — first title in development: a character-driven game
  following ten heroines; design bible (the cast book) is the
  separate `NTRanch/Strobe` repo. STROBE is an adults-only (18+)
  title.
- **The Surrender Curriculum** — now publishing: a ten-lesson
  binaural hypnosis audio series on itch.io; adults-only (18+)
  listening.
- The workshop: Night School (study programme, `NTRanch/night-school`),
  Torogao (character-animation editor, `NTRanch/Torogao`), and the
  jam wall of fourteen small games from the Torogao Jam Program.
- Contact surfaces in the README: itch.io (`ntranch.itch.io`),
  YouTube (`@NTRanchOfficial`), web (`ntranch.io`).

## Build / run entry points

None for code: the evidence pack shows no build file, package
manifest, or source tree. `flake.nix` provides only a reproducible
dev environment (fleet pin) whose dev shell carries `git`.

## Conventions

- Keep studio claims in this repo aligned with the README: project
  work itself lives in its own repos (Strobe, Torogao, night-school),
  not here.
- Adult titles and listening are labelled adults-only (18+) in the
  README; keep that labelling intact in any edit to those sections.

## Agent memory and skills

- Repo memory, if present, lives under `.agents/memory/`; check it
  before starting.
- Skills slots, if present, are `.claude/skills/` for Claude Code;
  the evidence pack lists no skills entries for this repo.
