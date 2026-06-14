# BLUEPRINT.md

The model behind every `feat-or-shared` verdict: the roles a file can play, the two laws, the
decision tree, and the "is this a feature?" check. It is **stack-neutral** — the roles are
structural, not framework-specific. You map each role to whatever folders your stack uses.

## Why this is universal

Every codebase, on every platform, is shaped by the same two boundaries that make tests
expensive. Organizing for testability means keeping each file as far from both as it can be.

| Seam | What it is | Why it's expensive to test | Defense |
|------|-----------|----------------------------|---------|
| **Entrypoint** | Where the outside world triggers your code: HTTP route, CLI command, UI screen, queue/event handler, cron job. | You must simulate the trigger — a request, a navigation, `argv`, an event payload. | Keep entrypoints **thin**: parse input, call a feature, format output. No logic. |
| **I/O** | Where your code touches what it doesn't control: network, database/persistence, filesystem, clock, randomness, env, third-party SDKs, native/platform APIs. | Nondeterministic and external — slow, flaky, needs real infrastructure. | Wrap each behind an **adapter** so tests swap real for fake at one seam. |

Everything between those boundaries is your own logic — cheap to test *if* you keep it away from
them. That "keeping away" is what the structure is for.

## The roles (the only valid destinations)

These are structural roles, not folder names. Map them to your stack (examples are illustrative,
not prescriptive):

| Role | What it is | Maps to (examples) |
|------|-----------|--------------------|
| **Entrypoint** | Thin trigger-glue. Composes a feature, passes parsed input. | Expo route, Express controller, CLI command, Lambda handler, Next route handler |
| **Feature** | A vertical slice of ONE domain capability — its own UI/handlers + logic + state + data access + types — behind a public API. Integration-testable as a unit. | `features/<name>/`, a module, a package |
| **Shared: pure logic** | Pure, dependency-free helpers reused across features. Unit-test islands. | `utils/`, `lib/` (pure), `common/` |
| **Shared: boundary adapter** | Wraps an external dependency or I/O. The mock seam. | `adapters/`, `infra/`, `gateways/`, `clients/`, `lib/<dep>/` |
| **Shared: framework glue** | Reusable framework-bound pieces used by 2+ features. | UI components, hooks, middleware, decorators |

## The two laws

1. **Shared code moves DOWN, never SIDEWAYS.** Features are siblings that never import each other.
   Anything two features share is hoisted to a layer *below both*. There is no feature-level
   `shared/` folder — it always grows from 2 consumers to 30. (Enforce with import-boundary
   lint rules where your stack supports them.)
2. **Entrypoints are thin.** Separate *what triggers the code* from *what the code does*. The
   trigger (route / command / handler) is glue; the capability is a feature you can invoke
   **without** the trigger. If you can't test the behavior without simulating the entrypoint, the
   logic is in the wrong place.

## The decision tree

Walk the gates in order. The first that matches decides the role.

**Gate 0 — Is it an entrypoint?** Is it triggered by the outside world (a route, command, handler,
screen, event)? → **Entrypoint.** Then enforce *thin*: it parses input and calls a feature. If it
holds real logic, that body belongs in a feature; the entrypoint just calls it.

**Gate 1 — Is it shared, or just similar?** (Only when two+ places want it.) Provably *identical
and stable*, or merely *similar today*?
- Similar / speculative → **DUPLICATE. Stop.** A wrong abstraction couples two features so a
  change to one breaks the other's tests. *"Duplication is far cheaper than the wrong
  abstraction"* (Sandi Metz). Extract on the third stable consumer, not the second (Kent C. Dodds,
  [AHA — Avoid Hasty Abstractions](https://kentcdodds.com/blog/aha-programming)).
- Identical & stable → continue; it gets hoisted *below* both features.

**Gate 2 — Is it pure?** No framework, no I/O, deterministic — data in, data out?
→ **Shared: pure logic.** Unit-test island.

**Gate 3 — Does it touch an I/O boundary?** Network, persistence, filesystem, clock, randomness,
env, an SDK, a native/platform API? → **Shared: boundary adapter** — the mock seam, one clean
place to swap real for fake. If it's a cohesive cluster of domain types + logic around one
dependency, give it a named module.

**Gate 4 — Is it framework glue used by 2+ features?** A reusable UI component, hook, middleware,
or decorator? → **Shared: framework glue.** Build/test once; every consumer inherits the
confidence.

**Gate 5 — Is it used by exactly one feature?** → **inside that feature.** Colocated so an
integration test grabs the whole feature as one unit, the way it's actually used.

**Tie-breaker (one feature vs shared):** start it INSIDE the feature. Promote to a shared layer
only when a second real consumer appears. Premature sharing creates coupling integration tests
hate — as bad as premature abstraction.

## Compressed

```
Triggered from outside?     yes → Entrypoint        (keep it thin)
Shared but only similar?    yes → DUPLICATE          (stop — AHA)
Pure / deterministic?       yes → Shared: pure logic
Touches an I/O boundary?    yes → Shared: boundary adapter
Framework glue for 2+ feats?yes → Shared: framework glue
Used by one feature?        yes → inside that feature
```

## "Is this even a feature?" check (use when Gate 5 is in doubt)

A real feature passes all four:

1. **Nameable** to a non-engineer in one sentence (domain noun + verbs).
2. **Deletable** as a unit — remove it + its entrypoints, the rest still compiles.
3. **Cohesive** — its files change together.
4. **Vertical** — owns its slice (interface + logic + data + types) behind one public API.

If it fails these, it's probably shared (horizontal), not a feature (vertical). Features cut
*down* through the layers for one domain; shared layers cut *across* many features.
