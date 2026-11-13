# howls-ba

Standalone Claude Code plugin (3 BA-role skills `ba-srs`, `ba-design`, `ba-ui` in `skills/`); the `howls-skills` marketplace lives in its own repo: https://github.com/howls-skills/howls-skills-marketplace.git.

## Version source

- `.claude-plugin/plugin.json` → `version`.
- After a release: sync the `version` of the `howls-ba` entry in `.claude-plugin/marketplace.json` of the marketplace repo.

## Version bump + changelog rules (mandatory)

- Every commit that changes content ⇒ the same commit bumps the version and adds a `CHANGELOG.md` entry. No bump when only `CLAUDE.md` or `.gitignore` changes.
- Semver: patch = fix, docs, refactor with no behaviour change; minor = new skill/reference/template/command, backward-compatible behaviour change; major = renaming a skill or command, an output path under `.howl/ba/`, the SRS / design / ADR frontmatter structure, or default behaviour.
- Several changes in one commit ⇒ take the highest level, bump once.
- Changelog entry: `## [x.y.z] - YYYY-MM-DD` (today, ISO), groups `### Added / Changed / Fixed / Removed`, each line says what changed for the user.
- No smoke test yet (no scripts); if scripts are added, add `tests/` and run them before committing.
- After committing: `git tag v<version>`.
- Commit messages follow Conventional Commits, in Vietnamese.

## Conventions

- CLAUDE.md in English; README + CHANGELOG follow DOC_LANG (Vietnamese); commit messages Conventional Commits in Vietnamese; skill content (SKILL.md, references, templates) in English.
- SKILL.md ≤ 200 lines; details in `references/`, samples in `templates/`.
- Do not put project names, URLs, personal names or machine paths in skills; stack conventions are detected from the user's repo.
- Each rule lives in one skill only; other skills (including howls-pm, howls-dev, howls-tester) point to it by skill name.
- Skill names are `ba-<function>`; each skill has one line loading the project override `.claude/skills/<skill>-x-*` (naming rules: `pm-evolve` of howls-pm, `references/constitution.md`).
- BA only writes the SRS, design, ADRs and `DESIGN.md` (UI); no task plans, no code, no test cases.
