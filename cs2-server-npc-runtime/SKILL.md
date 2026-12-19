---
name: cs2-server-npc-runtime
description: "Design, audit, and debug server-authoritative CS2 NPC gameplay: lifecycle, AI, navigation, collision movement, combat, scheduling, hot reload, and validation. Excludes asset authoring."
---

# CS2 Server NPC Runtime

Build or audit server-authoritative Counter-Strike 2 NPC gameplay independently of animation backend (AnimGraph2, a verified named-sequence input, or static body).

**Scope boundaries:**
- **This skill:** entity ownership, identity, perception, behavior planning, NAV & collision movement, combat, death, cleanup, bounded scheduling, hot reload, and validation.
- **`cs2-ag2-npc-runtime`:** inspecting an existing model's compiled AG2 graph, materializing `CBaseAnimGraphController`, or driving typed AG2 parameters.
- **`cs2-player-model-porting` / `cs2-animgraph2-authoring`:** authoring character meshes/rigs or custom weapon/item/NPC AnimGraph2 graphs and clips.

The bundled C# file ([ServerNpcRuntimeSkeleton.cs](examples/ServerNpcRuntimeSkeleton.cs)) is a compilable framework-neutral design scaffold, not a drop-in plugin. Every new integration starts `unverified` until proven by unit tests and a current-build canary.

## Non-Negotiable Rules

1. **Server authority:** health, targeting, movement intent, action timing, damage, and death live in server state; animation is only a projection.
2. **Separate static vs mutable data:** keep immutable archetype profiles apart from per-instance runtime state.
3. **Real identity:** identify entities by full handle (index + serial) plus a managed world generation—never a raw entity index or cached wrapper.
4. **Transactional spawn:** one dispatch owner; any failure rolls back the entity and every owned child/effect.
5. **Game-thread engine isolation:** keep engine wrappers and traces on the game thread. Workers receive immutable value snapshots only and commit behind world-, entity-, and request-generation guards.
6. **World teardown barrier:** on world deactivation, cancel managed work and forget native wrappers without dereferencing, killing, restoring, or stopping them.
7. **Deterministic combat:** model attacks as `Windup -> Active -> Recovery` with entry tokens and absolute deadlines; revalidate target, range, faction, LOS, and ownership at impact.
8. **Typed failure facts:** surface `NoNav`, `NoPath`, `Blocked`, `Stuck`, and `UnsupportedTraversal` distinctly to behavior; never silently turn path failure into straight-line pursuit or teleport rescue.
9. **Single hull & single publish:** share one collision hull contract across NAV eligibility, sweeps, steering, and arrival; publish at most one authoritative transform per movement tick.
10. **Bounded work & isolation:** cap pending requests, traces, and spawn counts; stagger cadences with jitter and LOD; isolate extension/event callbacks so one exception never aborts the frame or leaks unintended native damage.
11. **Idempotent cleanup:** explicitly release bodies, children, timers, sounds, particles, pending paths, planner actions, and listeners with bounded retries.
12. **Native & provenance safety:** `AcceptInput` is generic entity-I/O dispatch, not AG2 control (a verified named-sequence input is only a separate fallback); never retain raw graph/node pointers across frames, write guessed offsets, or redistribute extracted Valve/third-party models.

## Choose The Work Branch

| Need or symptom | Primary reference |
|---|---|
| Host architecture, entity identity, spawn rollback, generations, scheduling, hot reload, teardown | [architecture-lifecycle-and-scheduling.md](references/architecture-lifecycle-and-scheduling.md) |
| NAV provenance, typed path results, hull sweeps, steps, falls, sliding, async path workers | [navigation-and-locomotion.md](references/navigation-and-locomotion.md) |
| Perception, attack FSMs, safe damage, death, AG2/sequence projection, bones | [perception-combat-and-presentation.md](references/perception-combat-and-presentation.md) |
| Repository audit checklist, layered validation gates, production readiness | [review-and-validation.md](references/review-and-validation.md) |
| Framework-neutral C# blueprint to adapt to your server API | [minimal-runtime-blueprint.md](references/minimal-runtime-blueprint.md) & [ServerNpcRuntimeSkeleton.cs](examples/ServerNpcRuntimeSkeleton.cs) |
| Existing model is visible but AG2 is static or parameters cannot be set | Use `cs2-ag2-npc-runtime` |

## End-To-End Workflow

1. **Freeze the contract:** record CS2 build, server platform, framework commit, map/NAV provenance, tick rate, entity class, hull, model rights, factions, animation strategy, target NPC count, and evidence labels (`static-observed`, `runtime-proven`, `inferred`, `unverified`).
2. **Define ownership & spawn transaction:** separate archetype profile, instance state, entity handle + world generation, resource owners, active cleanup vs world-forget behavior, and per-frame caps.
3. **Wire the unidirectional pipeline:**
   `game-thread observations -> perception/threat snapshot -> behavior/action FSM -> path request/result -> collision-checked motor -> combat impact transaction -> animation/effects projection`
4. **Model explicit lifecycle states:**
   `Materializing -> Spawning -> Idle <-> Moving -> AttackWindup -> AttackActive -> AttackRecovery -> Dead -> Removed` (plus `Falling`/`Stunned` interrupts and typed failure results).
5. **Schedule bounded work:** stagger perception, replanning, and route refreshes; run immutable graph search on bounded workers with request coalescing; measure deadlines in real seconds rather than hardcoding `64`.
6. **Project presentation:** drive typed AG2 parameters (via `$cs2-ag2-npc-runtime`), a verified named-sequence fallback, or static body + effects; protect spawn/attack/reaction/death one-shots from locomotion writers.
7. **Validate in layers:** pure state/path/damage/cleanup unit tests -> fake-port rollback/unload tests -> isolated server entity/collision/trace tests -> two-NPC and multi-NPC budget tests -> round reset/map change/hot reload/slot-reuse tests -> clean Workshop client test (when shipping custom assets) -> fail-closed signature canary.

## Deliverables

Produce only what the task needs: runtime/ownership contract, lifecycle & action diagrams, NAV/hull capability matrix, scheduling budgets, combat & presentation mappings, rollback/cleanup procedures, build-scoped native receipts, and layered test/canary evidence with explicit limitations.
