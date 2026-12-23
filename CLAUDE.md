# CLAUDE.md - Agent Skills Catalog

## ROLE

Claude Code working on the skills catalog: edit skills and repo tooling safely, small reviewable changes.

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
- Final answer: short; state what changed and paste the validate/test summary lines.
- Token efficiency: do not re-read files you just wrote, do not echo large blocks, batch related edits.

## PITFALLS

- Known failing test: `skills/brand-name-checker/tests/test_risk_policy.py` (exact-collision early-exit assertion). Not caused by your change; do not edit it to pass.
- CI does not run the pytest suite; run it locally.
- Do not hand-edit generated output (`dist/`, `website/` data from `generate_site.py`).
- Skill validation passing does not prove the body is accurate; read what you changed.

## EXAMPLES

- Good: `docs(brand-name-checker): clarify exit rule` with version bumped 1.2.0 to 1.2.1 and `validate_skills.py` passing.
- Bad: editing SKILL.md without a version bump, or committing without being asked.
