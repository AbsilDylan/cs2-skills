---
name: source2-particle-control-points
description: "Author and diagnose native CS2 particle control points, transforms, providers, attachment drivers and child bindings using offline typed contracts."
---

# Native Particle Control Points

Define every effect's explicit CP contract: index (`0..63`, plus per-property sentinels like `-1`), role, value kind (transform vs scalar/vector data), coordinate space, external driver, internal writer, readers, and update cadence. **CP0 and CP1 have no universal endpoint convention**—never overload a geometric endpoint with scalar data unless explicitly designed that way.

## Reference Map

- [input-contract.md](references/input-contract.md): native typed inputs, rotations, and real driver configs.
- [patterns.md](references/patterns.md): beams, distance controls, animation, and child CP mappings.
- [native-classes.md](references/native-classes.md): selecting CP/transform/provider/path class families.
- [corpus-evidence.md](references/corpus-evidence.md): provenance and serialized-vs-reflected boundaries.

## Offline Typed Contract Lookup (Python 3 stdlib)

Run from this skill directory or via absolute path (embedded CS2 snapshot: 213 classes, 62 enums, 5,249 fields):

```text
python scripts/cp_contracts.py --list --contains ControlPoint --limit 100
python scripts/cp_contracts.py --class C_OP_DistanceBetweenCPsToCP --summary
python scripts/cp_contracts.py --class C_OP_DistanceBetweenCPsToCP --field m_nOutputCPField
python scripts/cp_contracts.py --module particleslib --class CParticleVecInput --summary
python scripts/cp_contracts.py --module animationsystem --enum ParticleAttachment_t
python scripts/cp_contracts.py --verify
```

## Authoring & Verification Rules

1. **Protect external CPs:** verify root/child reader and writer order before allocating derived outputs—a pre-emission writer can overwrite a game-supplied target.
2. **Preserve exact casing & provider families:** `m_TransformInput`, `m_transformInput`, `PF_TYPE_*`, `PVEC_TYPE_*`, and `PT_TYPE_*` are distinct; never write 4-component quaternions into `QAngle` or floats where a provider struct is required.
3. **Separate PET preview drivers from runtime bindings:** a saved preview setup does not prove in-game entity/attachment binding. Use verified runtime spawning APIs (never invent API names).
4. **Verify beyond compilation:** test distinct endpoint/scalar values, a translated origin, non-identity rotation, and post-emission motion; verify fresh readback + live drivers. Validate lookup portability with `python -m unittest discover -s scripts -p "test_*.py" -v`.
