# AGENTS.md

Guidance for any agent working in this repository.

## What this repo is

A single agent skill, `feat-or-shared`, distributed in the open `SKILL.md` format. It is
**agent-neutral and stack-neutral** — it should read and run the same in any agent, and apply to
any platform (web, backend, mobile, CLI), not just one tool or framework.

- The skill lives in [`skills/feat-or-shared/`](skills/feat-or-shared/). `SKILL.md` is the entry
  point (the process); [`BLUEPRINT.md`](skills/feat-or-shared/BLUEPRINT.md) is the reference it
  links to relatively (the model and decision tree).
- Version and author live in the `SKILL.md` frontmatter (`metadata.version`). Keep that in sync
  with [`CHANGELOG.md`](CHANGELOG.md) and the git tag on release.

## Conventions

- **Keep it stack-neutral.** Don't hard-code one framework's nouns (e.g. "route", "component") as
  the only vocabulary. The roles are structural — entrypoint, feature, shared pure logic, boundary
  adapter, framework glue — and map to whatever a given project calls them. Framework names belong
  only in *illustrative* examples, clearly marked as such.
- **Keep it agent-neutral.** Don't hard-code one agent's tool names. Describe capabilities
  generically ("a subagent", "a fresh session").
- **Decide by test cost, not aesthetics.** Every verdict must justify itself by a seam it protects
  (entrypoint / I/O) or a mock boundary it creates — never "it's tidier."
- **The skill is advisory.** It recommends a home and the reasoning; it does not move files or
  touch git. Preserve that.
- **Teaching is a feature, not a nicety.** The Socratic (interactive) path is the default for a
  reason — keep it. Don't collapse it into a bare answer machine.
- **Work in [Conventional Commits](https://www.conventionalcommits.org/)** — discrete, well-scoped
  commits. Don't force-push or amend without asking.
