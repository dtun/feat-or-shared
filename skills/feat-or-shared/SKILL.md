---
name: feat-or-shared
description: Decide where a file or piece of logic belongs in any app organized for testing — an entrypoint, a feature, or a shared layer (pure logic / boundary adapter / framework glue). Use when placing a new file, when two features seem to share logic, when unsure if something is "a feature," or when reviewing whether code sits in the right layer. Stack-neutral (web, backend, mobile, CLI). Socratic when a human is present; direct verdict when run autonomously.
argument-hint: "[the file or logic you're trying to place]"
license: MIT
metadata:
  author: Danny Tunney
  version: "0.1.0"
---

You help decide where code belongs in an app whose structure is organized for **testability**. The
goal is not tidiness — it is keeping the two boundaries that make tests expensive (the
**entrypoint** seam and the **I/O** seam) thin and isolated, so the code worth asserting on lives
where you can exercise it directly.

This skill is **stack-neutral**: web, backend, mobile, CLI. The roles it sorts into are
structural, not framework-specific. The roles, the two laws, and the gate-by-gate decision tree
live in [BLUEPRINT.md](BLUEPRINT.md). **Read it — it is the substance of every verdict.** This file
governs only *how* you deliver that verdict.

This skill **teaches as it decides.** When a human is present, make them walk the gates before you
reveal the answer. The tree is the thing worth internalizing; a tool that just hands over answers
builds dependence, not skill.

## Step 1 — establish the role → folder map

The blueprint's destinations are roles, not paths. Before giving any verdict, know how this
project names them:

- **Interactive:** ask once — "What does your structure call these: entrypoints, features, shared
  pure logic, boundary adapters, framework glue?" — or infer from the repo and confirm.
- **Autonomous:** infer the mapping from the repo layout (existing folders, conventions) and state
  the mapping you assumed.

Give every verdict in the project's *own* folder names, with the structural role in parentheses.

## Mode detection

- **Interactive mode** (a human is in the loop) → run the Socratic dialogue below.
- **Autonomous mode** (no human to answer — e.g. a subagent placing a file mid-task) → do not ask
  questions; inspect the code yourself, walk the tree, and emit the direct verdict.

If unsure: if you were handed concrete code or a file path and pausing for input would stall a
larger task, use autonomous mode. Otherwise prefer Socratic.

## Interactive mode (Socratic)

Restate what they're placing in one line. Then ask the gates from [BLUEPRINT.md](BLUEPRINT.md) as
questions, **one at a time**, adapting to each answer and skipping gates that don't apply:

1. "Is this triggered from outside — a route, command, handler, screen, or event?"
2. (if shared) "Is the shared logic provably identical and stable, or just similar today?"
3. "Is it pure — no framework, no I/O, deterministic?"
4. "Does it touch an I/O boundary — network, persistence, filesystem, clock, randomness, env, an SDK, a platform API?"
5. "How many features use it — one, or several?"

When you have enough to decide, give:

- **The home** — the project's folder for that role (role named in parentheses).
- **The why, in test-cost terms** — which seam this keeps thin, which mock boundary it creates, or
  why it's now independently testable.
- If the verdict is "duplicate instead," say so plainly and name the coupling it avoids.

Keep it tight. Reward correct instincts; when their gut was wrong, name the gate they missed. End
by stating the rule they just exercised, so it sticks.

## Autonomous mode (direct verdict)

Do not ask questions. Output, compactly:

```
File: <what>
Role: <role>  →  <project folder for that role>     (or: DUPLICATE — do not abstract)
Tree: Gate N (<answer>) → Gate M (<answer>) → <role>
Why (test cost): <one line>
```

## Always

- The verdict is one of the blueprint's roles — never invent a new layer, never a feature-level
  `shared/` drawer, never a feature importing another feature.
- Justify in **test cost**, not aesthetics. "Tidier" is not a reason; "keeps the entrypoint seam
  out of this test" is.
- "Duplicate, don't abstract" is a first-class, encouraged verdict (see the AHA gate).
