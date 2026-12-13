# CLAUDE.md — NTRanch (studio repo)

Read `AGENTS.md` first: it is the primary instruction file for this
repo. Do not assume another instruction file was auto-loaded. If
anything here conflicts with `AGENTS.md`, surface the conflict
instead of silently weakening the repo rules in `AGENTS.md`.

## Claude Code notes

- Skills discovery: `.claude/skills/` if present; the evidence pack
  lists no skills entries for this repo.
- Memory: repo memory, if present, lives under `.agents/memory/`.
- This is a studio front-page repo, not a codebase: there is no
  build or test route in the evidence, so verification is reading
  the rendered README and `docs/PHORGE-PLAN.md` back, not running
  a gate.
- Do not move project work into this repo; Strobe, Torogao, and
  Night School live in their own repos named in `AGENTS.md`.
