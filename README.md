# feat-or-shared

An agent skill that decides **where a file or piece of logic belongs** in any app organized for
testing — an **entrypoint**, a **feature**, or a **shared** layer (pure logic / boundary adapter /
framework glue). It speaks the open `SKILL.md` format, so it loads into any agent that reads it —
not tied to one tool.

> **Stack-neutral.** Web, backend, mobile, CLI — the roles it sorts into are structural, not
> framework-specific. It decides by **test cost**, not tidiness: the verdict is wherever keeps the
> code worth asserting on far from the two boundaries that make tests expensive.

## The idea

Every codebase, on every platform, is shaped by the same two boundaries:

- **The entrypoint seam** — where the outside world triggers your code (HTTP route, CLI command, UI
  screen, queue/event handler, cron). Expensive to test because you must simulate the trigger. Keep
  entrypoints **thin**: parse input, call a feature, format output.
- **The I/O seam** — where your code touches what it doesn't control (network, persistence,
  filesystem, clock, randomness, env, SDKs, native APIs). Expensive because it's external and
  nondeterministic. Wrap it behind an **adapter** so tests swap real for fake at one place.

Everything between those boundaries is your own logic — cheap to test *if* the structure keeps it
away from them. Two questions decide that structure, and they rot a codebase when left unanswered:

- **Entrypoint vs feature** — a *trigger* (route/command/handler) is glue; a *feature* is the
  capability you can invoke without the trigger. Keep them separate.
- **Feature vs shared** — when two features seem to need the same thing: **shared code moves
  _down_, never _sideways_** (features never import each other; shared things hoist below both). And
  before hoisting, the AHA gate: *similar-today* is not *shared* — duplicate until the abstraction
  is proven, or you couple two features' test suites together.

## It teaches as it decides

- **Interactive** (a human is present) → **Socratic**: it asks you the gates one at a time and only
  reveals the verdict after you've reasoned. Retrieval practice disguised as a tool — it reinforces
  the model instead of letting it atrophy, and catches you when your gut is wrong.
- **Autonomous** (a subagent placing a file mid-task, no human to answer) → a **direct verdict**
  with the tree it walked, so it never stalls a larger run.

It works in *your* folder names: it maps the structural roles to whatever your stack calls them
(asks you, or infers from the repo), then gives every verdict in those terms.

## How it decides — the gates

```
Triggered from outside?      yes → Entrypoint            (keep it thin)
Shared but only similar?     yes → DUPLICATE              (stop — AHA)
Pure / deterministic?        yes → Shared: pure logic
Touches an I/O boundary?     yes → Shared: boundary adapter
Framework glue for 2+ feats? yes → Shared: framework glue
Used by one feature?         yes → inside that feature
```

## Files

| File | Role |
|------|------|
| [`skills/feat-or-shared/SKILL.md`](skills/feat-or-shared/SKILL.md) | The process: role→folder mapping, mode detection, the Socratic dialogue, and the autonomous verdict format. |
| [`skills/feat-or-shared/BLUEPRINT.md`](skills/feat-or-shared/BLUEPRINT.md) | The model: the two seams, the five roles, the two laws, the full gate-by-gate decision tree, and the "is this a feature?" check. |

## Install

With [skills.sh](https://skills.sh):

```sh
npx skills add dtun/feat-or-shared
```

Or place the skill folder wherever your agent loads skills from — a skill is just a directory
containing `SKILL.md`:

```sh
git clone https://github.com/dtun/feat-or-shared.git
ln -s "$PWD/feat-or-shared/skills/feat-or-shared" ~/.agents/skills/feat-or-shared
```

Then invoke with `/feat-or-shared [the file or logic you're trying to place]`.

## Grounding

Built on widely-shared structural principles rather than any one framework:
[bulletproof-react](https://github.com/alan2207/bulletproof-react/blob/master/docs/project-structure.md)'s
feature structure and import boundaries, Kent C. Dodds' [Testing Trophy](https://kentcdodds.com/blog/write-tests)
and [AHA programming](https://kentcdodds.com/blog/aha-programming), and Sandi Metz's *"duplication
is far cheaper than the wrong abstraction."*
