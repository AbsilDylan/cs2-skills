---
name: cs2-player-model-porting
description: "Port, repair, and validate CS2 player models: skeletons, weights, materials, 1P body geometry, hitboxes, ragdolls, cloth safety, and Workshop closure."
---

# CS2 Player Model Porting

Build or repair a reproducible Counter-Strike 2 player-character port against the currently installed CS2 player skeleton and runtime contract. Treat geometry, animation compatibility, materials, 1P visibility, bullet hitboxes, ragdoll physics, and cloth bone safety as separate contracts—compilation proves only that `resourcecompiler.exe` accepted the files.

**Scope boundaries:**
- **This skill:** player mesh, canonical skeleton, bind pose, weights, materials, player ModelDoc (including wiring existing world/UI/view graph resources), 1P player-body geometry, hitboxes, ragdoll/cloth safety, and player-model Workshop closure.
- **`$cs2-animgraph2-authoring`:** authoring/patching VNMClip/VNMGraph, private weapon/item roots, graph-only agent variants, or hand deformation occurring only on a custom weapon grip.
- **`$cs2-server-npc-runtime` / `$cs2-ag2-npc-runtime`:** using a ported body as a server-controlled NPC or driving its `CBaseAnimGraphController`.

Complete and validate a required character port here first before handing its ModelDoc graph slots to `$cs2-animgraph2-authoring` or its body to `$cs2-server-npc-runtime`.

## Load The Relevant References

| Phase or repair focus | Reference |
|---|---|
| Source classification, inventory, canonical target extraction, semantic mapping, axes & scale | [source-classification-and-target-contract.md](references/source-classification-and-target-contract.md) |
| Bind transforms, weight repair, seams, accessories, 1P player-body/sleeve geometry | [retargeting-skinning-and-geometry.md](references/retargeting-skinning-and-geometry.md) |
| Character materials, player ModelDoc wiring, bullet hitboxes, ragdoll physics, cloth-bone crash guard | [materials-modeldoc-and-physics.md](references/materials-modeldoc-and-physics.md) |
| Deterministic builds, static/compiled/in-game QA, reporting, symptom diagnosis | [build-validation-and-diagnostics.md](references/build-validation-and-diagnostics.md) |

For a complete port, read all four in order; for a focused repair, read the matching reference plus [build-validation-and-diagnostics.md](references/build-validation-and-diagnostics.md).

## Required Tools

Discover installed paths dynamically—this contract-driven skill bundles no Blender add-on, binary profile, or universal retargeter:
CS2 Workshop Tools (`resourcecompiler.exe`), Blender (with SourceIO / DMX / FBX add-ons as needed), Source2Viewer / ValveResourceFormat, color-space-safe image tooling, and project-local deterministic QA scripts (record exact tool versions/hashes in the build report).

## Non-Negotiable Rules

1. **Authorized inputs only:** record creator, source, license, and redistribution status; mark unresolved rights `blocked` and refuse public artifact handoff.
2. **Read-only originals & private addon paths:** hash every untouched input; never overwrite base-game files or Valve global paths; keep extracted Valve references local (never commit/publish stock skeletons, textures, or donor PHYS payloads).
3. **Untrusted-file safety:** disable Blender embedded script auto-execution on untrusted `.blend` files and review scripts before running.
4. **Exact canonical skeleton:** extract from the current installed CS2 build—never redraw by eye or hardcode historical bone/hitbox/mass counts as permanent truth.
5. **Preserve skinning & measure A/B:** keep source skinning unless evidence proves it unusable; change one hypothesis at a time; never hide anatomical defects by deleting expected visible geometry.
6. **Fail closed on structural errors:** reject undeclared bones, unweighted vertices, `> 4` weights/vertex, unnormalized/non-finite weights, or unexpected topology changes.
7. **Guard cloth bones against ragdoll teardown crashes:** ensure custom cloth/jiggle bone indices never exceed the bone count of any active player model's ragdoll skeleton during dynamic model swaps or respawns (see [materials-modeldoc-and-physics.md](references/materials-modeldoc-and-physics.md)).
8. **Inspect compiled `VMDL_C` & test real states:** validate stress poses, 1P/3P, bullet traces, death ragdolls, and clean Workshop client delivery before declaring success.

## 8-Step Porting Workflow

1. **Classify & inventory** untouched source files, rig, weights, materials, axes, and provenance.
2. **Extract & hash** a current official CS2 player model contract locally.
3. **Build semantic rig profile** and normalize orientation/scale.
4. **Retarget bind geometry** via measured full-matrix or swing-scale transform.
5. **Repair weights, seams, accessories**, and dedicated 1P sleeve/body geometry.
6. **Author materials & ModelDoc**, wiring current world/UI/view graphs, canonical attachments, bullet hitboxes, ragdoll PHYS (with non-zero masses + joints), and safe cloth bone bounds.
7. **Build deterministically** and audit both editable `VMDL` and compiled `VMDL_C`.
8. **Validate in-game** (source vs final renders, stress poses, 1P/3P, firearm hitboxes, death ragdoll + model-swap respawn stability, clean Workshop VPK) and emit the machine-readable evidence report.

## Completion Gate

Declare finished only when all asset invariants pass: exact current canonical skeleton (plus declared extensions only), valid vertex groups, zero unweighted vertices, normalized finite `<= 4` influences, clean 1P/3P geometry, current graph/attachment wiring, verified bullet hitboxes, articulated ragdoll with non-zero masses/joints and safe cloth indices, verified materials, and clean-client Workshop evidence with recorded hashes and redistribution status.

If only compilation and static QA passed, report `compiled-validated; in-game validation pending`.
