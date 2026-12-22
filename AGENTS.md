# AGENTS.md - Skills Catalog

## ROLE

Any coding agent (Codex, Cursor, Copilot, etc.) working in this repo. Core rules match CLAUDE.md; keep both in sync.

## CONTEXT

Catalog of agent skills. The runtime that loads them lives in `~/.hermes/skills/`, `~/.claude/skills/`, etc. (out of scope for edits).

- `skills/<name>/SKILL.md` - required skill definition with YAML frontmatter
- `skills/<name>/references/` - on-demand docs loaded when the skill triggers
- `skills/<name>/scripts/` - executable helpers
- `install.sh` / `remote-install.sh` - end-user installers (bash, no deps)
- `scripts/` - repo tooling (`validate_skills.py`, `generate_site.py`, `sync_toc.py`)

## RULES

1. Bump `metadata.version` (semver) on every SKILL.md edit.
2. Quote any frontmatter string containing `:` `#` `-` `<` `>` `|` `,` `&` `?` `!`.
3. Keep each SKILL.md under 500 lines. Split overflow into `references/`.
4. Never edit `dist/` artifacts.
5. Never commit `*-workspace/` or local scratch files.
6. Never commit secrets or `.env`.
7. Never add `Co-Authored-By: Claude` to any commit message.
8. Do not commit or push without explicit user request.
9. Use Conventional Commits (`feat:`, `fix:`, `chore:`, `docs:`).
10. Skill `name` must exactly match its parent directory name (lowercase, hyphens).
11. Run validation against any skill you touched before declaring done.

## TECH

Markdown plus Python 3 and bash. No package manager or build step.

- Validate all skills: `python3 scripts/validate_skills.py`
- Test: `python -m pytest -q skills` (needs `pytest`, `pyyaml`)
- Scaffold a skill: `mkdir -p skills/<name> && touch skills/<name>/SKILL.md`

## FORMAT

- Commit: Conventional Commits, one theme per commit.
- Final answer: short; include validate/test summary lines.

## Subagents

- `skill-validator` (read-only): checks `name` equals directory name, version is semver, SKILL.md is at most 500 lines, frontmatter quoting.
- `skill-author`: drafts or edits one SKILL.md plus references. Reads the existing file first, matches neighboring skills, bumps version (patch for wording, minor for new capability). Never edits outside the target skill directory. Never commits.

## PITFALLS

- Known failing test: `skills/brand-name-checker/tests/test_risk_policy.py` (exact-collision early-exit assertion). Not caused by your change; do not edit it to pass.
- CI does not run the pytest suite; run it locally.
- Do not hand-edit generated output (`dist/`, `website/` data from `generate_site.py`).
- Skill validation passing does not prove the body is accurate; read what you changed.

## EXAMPLES

- Good: `fix(tasks-generator): handle empty deps` with version bumped and validation passing.
- Bad: editing a skill outside the task scope, or skipping the version bump.
