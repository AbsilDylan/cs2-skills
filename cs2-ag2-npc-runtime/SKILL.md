---
name: cs2-ag2-npc-runtime
description: "Diagnose and drive CS2 AnimGraph2 NPC presentation: graph contracts, controllers, typed parameters, Linux signatures, and Workshop delivery. Excludes gameplay AI and asset authoring."
---

# CS2 AnimGraph2 NPC Runtime

Inspect an existing Counter-Strike 2 AnimGraph2 NPC model, materialize its `CBaseAnimGraphController`, drive typed parameters safely from the server, and validate on a clean Workshop client.

**Scope boundaries:**
- **This skill:** server-owned model entities (`prop_dynamic_override`, etc.) carrying a `CBaseAnimGraphController`—graph contract extraction, controller materialization, Linux typed parameter bridge, and Workshop closure.
- **Not player pawns / 1P viewmodels:** client recomputes player and HUD-arms parameters from networked state; route weapon/item presentation to `$cs2-animgraph2-authoring`.
- **Not NPC gameplay or asset authoring:** route AI/NAV/collision/combat/lifecycle to `$cs2-server-npc-runtime` and character mesh/rig/ragdoll porting to `$cs2-player-model-porting`.

## Non-Negotiable Rules

1. **Inspect before guessing:** decompile `.vnmgraph_c` before naming any parameter, valid ID value, or transition.
2. **Diagnose in strict order:** `Resident` != materialized. Verify `primary` -> `definition` -> `instance` sequentially.
3. **Never write raw memory or patch `libserver.so`:** drive parameters strictly through verified engine functions with exact discovered types; never scan arbitrary pointers or retain raw graph/node pointers across frames.
4. **Game thread + lifetime guards:** marshal every native getter/setter onto the server game thread and revalidate handle/serial, deletion state, native pointer, controller, and instance immediately before calling.
5. **Strict uniqueness & fail-closed:** resolve signatures through the framework's gamedata/module API (unique match + `GetFunctionRange` entry check + live Bool/Float/ID probe); disable native writes cleanly if any check fails.
6. **Keep Vector/Target diagnostic-only** unless a calling convention and setter are independently proven for the exact build; never coerce them through Bool/Float/ID setters.
7. **`AcceptInput` (`SetAnimation`) is not AG2:** baked sequence inputs operate on legacy `eSequence` fallback (resetting playback rate to `1.0`) and never materialize or drive missing AG2 parameters.
8. **Stage safely & validate cleanly:** run deep probes first on an isolated non-player server with a watchdog; require explicit approval + backup/hash/diff/restore before editing `gameinfo.gi`; validate from the downloaded Workshop VPK on a clean client; never redistribute extracted Valve/third-party assets.

## Choose The Investigation Branch

| Observation | Diagnosis | Next reference |
|---|---|---|
| Need parameter names, types, valid IDs, transitions, clips, or events | Graph contract unknown | [graph-inspection.md](references/graph-inspection.md) |
| Model visible but static (`primary=0`, `definition=0`, `instance=0`) | Failure before AG2 materialization | [entity-and-controller.md](references/entity-and-controller.md) |
| `primary!=0`, `definition=0` | Graph chosen but definition failed to resolve | [packaging-and-validation.md](references/packaging-and-validation.md) |
| `definition!=0`, `instance=0` | Definition loaded but `CNmGraphInstance` missing | [entity-and-controller.md](references/entity-and-controller.md) |
| Instance exists but pose is wrong or static | Parameter type/value/FSM mapping issue | [behavior-and-animation.md](references/behavior-and-animation.md) |
| Managed API cannot write AG2 parameters on Linux | Need native typed parameter bridge | [linux-parameter-bridge.md](references/linux-parameter-bridge.md) |
| Works locally but static on a clean Workshop client | Missing addon root or incomplete VPK closure | [packaging-and-validation.md](references/packaging-and-validation.md) |
| Need AI, NAV, collision movement, combat, or lifecycle | Gameplay runtime scope | Use `$cs2-server-npc-runtime` |

## Choose The Framework Integration

- **ModSharp:** start from [examples/modsharp-ag2-npc-example](examples/modsharp-ag2-npc-example/) and [linux-parameter-bridge.md](references/linux-parameter-bridge.md) (`IGameData.Register/GetAddress/Unregister`, `GetFunctionRange`, ModSharp wrappers/frame hooks). Its gamedata keys are private aliases, not Valve symbols.
- **Other frameworks:** preserve the engine ABI, strict uniqueness, game-thread rule, lifetime guards, and fail-closed policy using that framework's documented APIs.
- **Unknown framework:** provide the engine-level contract and ask for the framework/version before emitting callable integration code.

## End-To-End Workflow

1. **Pin provenance & control:** record source/CS2 builds, asset paths, and one native CS2 positive control (e.g., chicken) using the same entity class. Label claims `static-observed`, `runtime-proven`, `inferred`, or `unverified`.
2. **Extract graph contract:** decompile `.vnmgraph_c` (`scripts/summarize_vnmgraph.py` for first pass, then verify transitions manually) into a table of Bool/Float/ID/Vector/Target parameters, valid IDs, clips, loop flags, and events.
3. **Close the resource tree:** verify model, graph, skeleton, every reachable clip, secondary skeleton, material, texture, particle child, and soundevent exist in the **downloaded Workshop VPK** (not just local loose files).
4. **Spawn & prove the ladder:** spawn `prop_dynamic_override` (never `info_target` as body) with `use_animgraph=1` and `m_bAnimGraphUpdateEnabled=true` per [entity-and-controller.md](references/entity-and-controller.md); log `primary -> definition -> instance` after spawn and a short deferred tick.
5. **Wire typed bridge (if needed):** resolve `GetType` + Bool/Float/ID setters via strict gamedata, convert names/IDs through `MakeGlobalSymbol` (`tier0`), probe live types before enabling writes, and disable cleanly on any mismatch.
6. **Project server state deterministically:** map `Spawning -> Idle -> Moving -> Windup -> Attacking -> Recovery -> Dead` to local forward/strafe velocity, proven IDs, and pulsed action booleans (keep one-shot durations server-side so idle writers never stomp them).
7. **Validate all 8 layers:** static closure -> runtime model entry -> `primary/definition/instance` nonzero -> live typed probe -> visual state playback -> remote observer sync -> clean Workshop VPK only -> broken-signature fail-closed canary.

## Deliverables

Record: provenance & dependency manifest, graph contract table, behavior-to-parameter map, `primary -> definition -> instance` diagnostic, gamedata/signature uniqueness & observation receipt, downloaded-VPK closure check, and clean-client validation results with explicit limitations.
