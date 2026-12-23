---
name: source2-particle-authoring
description: "Create and revise native CS2 particle effects from prompts: layered VPCF, providers, control points, resources and native validation."
---

# Source 2 Particle Authoring

Turn visual intent into editable native CS2 assets: a root `.vpcf`, child systems, owned resources, and a concise CP/validation contract. Default to CS2; if another Source 2 game is requested, verify its schema and toolchain first. Open only the references needed—query the JSON catalogues on demand rather than loading them into context.

## Reference Map

| Need | Reference |
|---|---|
| Composition, quality tiers, particle population budgets | [planning.md](references/planning.md) |
| Smoke, fire, beam, model-fragment, animated-mesh swarm, attraction, player-attached & multi-plane recipes | [composition-recipes.md](references/composition-recipes.md) |
| Native VPCF syntax/provider distinctions & common pitfalls | [native-contracts.md](references/native-contracts.md) |
| What bundled data and native checks actually prove | [evidence-map.md](references/evidence-map.md) |
| Manual compilation/validation handoff | [delivery.md](references/delivery.md) |
| Starting example evidence and limits | [example-evidence.md](references/example-evidence.md) |

## Workflow

1. **Plan before writing:** establish target game/toolchain, emission trigger/duration, scale, silhouette, motion, color/alpha curves, independent child layers, CP/attachment contract, resource choices, and particle budget. Ask only when a missing fact changes the deliverable.
2. **Author native `.vpcf` directly:** use child systems whenever layers need independent timing, population, motion, renderer, or material behavior. Preserve unknown fields when editing existing files; never silently replace requested mesh/model geometry with a billboard sprite.
3. **Query exact schema contracts before introducing unfamiliar fields:** use `$source2-particle-schema` (run from its skill directory) to search classes, discover fields in pages (`--limit 20`, follow `next_offset`), and batch exact `--field` contracts:
   ```sh
   python scripts/schema_catalog.py search --module particles --kind class --contains Render --limit 20
   python scripts/schema_discover.py --module particles --class C_OP_RenderSprites --contains texture --limit 20
   python scripts/schema_catalog.py query --module particles --class C_OP_RenderSprites --field m_vecTexturesInput
   ```
   Follow declared class/enum dependencies; do not load `catalogue.md` or whole-class summaries for routine effects.
4. **CS2 runtime factory guard:** **never** emit `C_INIT_RandomRotation`, `C_INIT_RandomAlpha`, or `C_INIT_RandomTrailLength` in CS2 effects—CS2 refuses them at runtime even when reflection or `resourcecompiler.exe` accepts them. Use `C_INIT_InitFloat` with a typed `m_InputValue` provider (see `$source2-particle-validation` for the CS2 runtime factory note).
5. **Define CPs, dependencies & clean shipping boundaries:**
   - Specify every CP's index, role, coordinate space, writer, readers, and update cadence (consult `$source2-particle-control-points` / `$source2-particle-behavior` for complex rigs).
   - Deliver all authored children and list every material/texture/model dependency with origin/status (never invent plausible Valve asset paths; use `$source2-particle-materials` for owned textures/flipbooks/VMATs).
   - Keep PET test drivers separate from the production root so shipping files pull only the production dependency graph.
6. **Compile & report exact evidence:** compile with the target toolchain (`$source2-particle-validation` or [delivery.md](references/delivery.md)) and report root asset, editable sources, CP/resource contracts, completed checks, and remaining unverified visual/runtime gaps. Never treat exit code 0 or reflection as visual proof.

## Starting Assets

- **Minimal layered seed:** [layered impact root.vpcf](assets/layered-impact/particles/skill_examples/layered_impact/root.vpcf) + sibling children (see [example-evidence.md](references/example-evidence.md)).
- **Two-point CP + owned RGBA/VTEX example:** [cyan tether](assets/cyan-tether/README.md) (compile- and readback-checked; runtime motion/pixels unverified).
