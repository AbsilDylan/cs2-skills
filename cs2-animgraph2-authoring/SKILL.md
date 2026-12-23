---
name: cs2-animgraph2-authoring
description: "Author, compile, debug, and package CS2 AnimGraph2 graphs and clips for NPCs, weapons, and items: CNmGraphDocument, 1P/3P roots, routing, and Workshop delivery."
---

# CS2 AnimGraph2 Authoring

Build reproducible AnimGraph2 (`CNmGraphDocument`, `.vnmgraph`, `.vnmclip`) resources for server-owned NPCs and weapon/item presentation against the currently installed CS2 toolchain. Treat clip authoring, graph selection, client identity, player graph ownership, prediction, and Workshop delivery as separate contracts—compilation proves syntax acceptance only.

**Scope boundaries:**
- **This skill:** original `CNmGraphDocument` sources, NPC and weapon/item VNMClip/VNMGraph resources, private 1P/3P graph roots, weapon presentation surfaces, prediction-aware proxy routing, and Workshop closure.
- **`$cs2-player-model-porting`:** player mesh, rig, skin weights, 1P body geometry, hitboxes, or ragdolls.
- **`$cs2-ag2-npc-runtime`:** server-side `CBaseAnimGraphController` materialization and typed parameter writes for NPCs.
- **`$cs2-server-npc-runtime`:** NPC AI, navigation, collision, combat, and lifecycle.

## 1P vs 3P Weapon Animation Ownership (Current AG2 CS2)

Do not assume Source 1 viewmodel isolation—current CS2 unifies character and weapon animations under player-owned AG2 graphs:

| Surface | Where animations actually live | Practical consequence |
|---|---|---|
| **1P hands & arms** | Active **player model's `hudmodel`** AG2 graph (`viewmodel.vnmgraph` -> branch -> variation matching `weapon_type`), **not** solely the weapon VMDL | Custom 1P weapon swings require either private player `hudmodel` roots (per-agent) OR an addon-wide global VData/graph override (`scripts/weapons.vdata` / `m_szWorldModelAg2Override`, e.g., standalone Workshop maps). |
| **1P/3P moving weapon parts** (slides, rotors, barrels) | `m_secondaryAnimations` tracks inside the **character clips** + matching weapon skeleton | Secondary weapon motion is compiled into the character clip; Blender parent, DMX export parent, and runtime `wpn` attachment are distinct. |
| **3P player body** | Active **player model's `worldmodel`** AG2 graph routed by `weapon_type` (`m_szAnimClass` else `m_szName`) and `weapon_category` (`m_WeaponType`) | Reusing a stock VData class lets **every stock agent** play stock 3P poses on your custom weapon mesh. Truly custom 3P moves (new slash, spell cast) require private player `worldmodel` roots (graph-only agent variants). |
| **Client `weapon_type` identity** | Mounted client VData (`scripts/weapons.vdata_c`) | A server plugin alone **cannot** register a new client `weapon_type`; `scripts/weapons.vdata` is global/addon-wide (cannot be scoped per player from server) and must be rebuilt after game updates. |

## Select The Relevant Reference

| Need or failure | Reference |
|---|---|
| Greenfield `CNmGraphDocument` authoring, deterministic IR, compiler profiling, L0 fixture, typed controls | [source-graph-authoring.md](references/source-graph-authoring.md) |
| Bundled manifest, stock extraction, Blender 1P/3P rigs, DMX/VNMClip pipeline, safe staging, receipts | [portable-tooling.md](references/portable-tooling.md) |
| Model/clip contracts, skeleton choice, external motion roundtrips, editable VNMClip docs, ResourceCompiler behavior | [authoring-and-compilation.md](references/authoring-and-compilation.md) |
| Proxy identity, private graph families, 1P/3P routing, floating locomotion, ability overlays, IK, long actions, sentinels, guarded binary transforms | [graph-routing-and-patching.md](references/graph-routing-and-patching.md) |
| Packer roots, clean-client delivery, VData identity, prediction-safe server integration, runtime diagnosis | [workshop-runtime-and-debugging.md](references/workshop-runtime-and-debugging.md) |
| Misaligned weapons, cosmetic agent overrides, secondary roots, hand fitting, charge/rotor, muzzle & audio | [weapon-presentation-contracts.md](references/weapon-presentation-contracts.md) |

## Non-Negotiable Rules

1. **Current toolchain is authority:** record build/revision, tool/source hashes, commands, warnings, and exact evidence level; treat Nm compiler registrations and node schemas as build-profiled and never promote compiled graphs across compiler fingerprints.
2. **Private namespaces only:** generate graphs, clips, and models under private paths. Never shadow Valve paths or write loose files into base `game/csgo`. Keep locally extracted Valve references outside git and public artifacts.
3. **Keep 1P and 3P strictly separate:** separate skeletons, clips, graph instances, object models, and validation views; preserve required attachments and final hand-IK topology on player graphs.
4. **Compiler-frame DMX export:** export clip DMX in the compiler frame (Source 2 Viewer `>= 19.2` convention); raw older decompile axes compile cleanly but render off-screen/invisible.
5. **No runtime patching or silent config edits:** prefer editable source compilation; limit binary graph transforms to offline hash-gated private copies. Any CS2/Workshop config edit or global `scripts/weapons.vdata` override requires explicit approval, backup + hash, diff, and restore plan.
6. **Respect prediction & server authority:** do not fight native client prediction every tick; model long actions with explicit cancel, completion, restoration, and stale-callback guards. Never try to drive a client HUD graph through a server model controller.
7. **Prove routes and VPK closure:** verify compiled resources and downloaded Workshop VPK closure on initial integration or delivery failures (routine fast-path deploys may reuse asset evidence with transport/health checks).

## Evidence Ladder (Never Skip Or Alias Stages)

```text
static-observed -> source-authored/generated -> roundtrip-valid (optional)
-> compiled -> inspected -> packaged -> downloaded-vpk-inspected -> mounted
-> route-proven -> first-person-validated / third-person-validated / gameplay-validated
-> in-game-validated
```

## Architectures & Workflow

- **Server-owned NPC graph (no proxy / no 1P HUD):** follow [source-graph-authoring.md](references/source-graph-authoring.md)'s promotion ladder to author private model + graph + skeleton + clips, then hand controller materialization/writes to `$cs2-ag2-npc-runtime` and AI/nav/combat to `$cs2-server-npc-runtime`.
- **Weapon / item proxy end-to-end:**
  1. **Inventory baseline:** record native proxy class, client `weapon_type`, variation suffix, 1P/3P skeletons, graph family, action set, and prediction constraints.
  2. **Declare manifest:** define private namespaces, 1P/3P sets, compile order, artifact policy, and package allowlist; run preflight checks.
  3. **Author & inspect clips:** build against exact current skeletons; put moving weapon parts in `m_secondaryAnimations` (keep Blender parent, DMX export parent, and runtime `wpn` attachment distinct); compile in dependency order and semantically inspect outputs.
  4. **Build private graph roots:** recreate routing under a unique namespace, preserve IK, and cover both action and locomotion/category branches for 3P holds.
  5. **Prove routes with sentinels:** verify unmistakable poses for draw, idle, action, inspect, reload, return-to-idle, and negative controls before polishing animation quality.
  6. **Package allowlisted closure:** exclude stock compiler dependencies and blocked templates; inspect staged and downloaded Workshop VPK.
  7. **Integrate server proxy & validate:** configure proxy/agent models (preserving cosmetic/role selection), restore state on switch/cancel/death/disconnect/map change/unload, and validate on both owner and clean remote observer clients.

## Completion Contract

Report the exact achieved evidence stage only. Declare complete only when untouched authorized sources reproduce the build, paths are private (or any global VData override is explicitly authorized/scoped), every artifact byte has a redistribution basis, hashes are linked end-to-end, all applicable 1P/3P/observer/negative-control branches pass, and remaining limits are explicit.
