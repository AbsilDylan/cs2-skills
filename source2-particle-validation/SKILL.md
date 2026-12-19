---
name: source2-particle-validation
description: "Validate CS2 particles with the native compiler, compiled-property readback, resource closure and PET/game observations; keep runtime and visual evidence separate."
---

# Validate CS2 Particle Effects

Keep four evidence layers strictly independent—passing one never implies another: **compilation**, **property retention**, **runtime behavior**, and **visual appearance**. Build numbers date observations; they are not a version allowlist.

## Reference Map

- [native-compilation.md](references/native-compilation.md): `compile_native.py` commands, budgets, CS2 updates, authorized addons, `--viewer-cli` capture.
- [compiled-readback.md](references/compiled-readback.md): ignored fields, compiled imports, omitted defaults vs dropped keys.
- [visual-validation.md](references/visual-validation.md): motion, live CPs, material appearance, PET vs in-game discrepancies.
- [cs2-runtime-factory-compatibility.md](references/cs2-runtime-factory-compatibility.md): `Function ... not found while loading particle system` (`C_INIT_RandomRotation`, `C_INIT_RandomAlpha`, `C_INIT_RandomTrailLength` -> use `C_INIT_InitFloat`).
- [observed-evidence.md](references/observed-evidence.md): historical build-scoped findings for probe guidance only.

## Compile Safely In An Isolated Addon

Run [scripts/compile_native.py](scripts/compile_native.py) (Python 3.10+ stdlib + installed CS2 Workshop Tools) with absolute `--cs2-root`, `--source-root` (preserving resource-relative paths), `--work-root`, and `--effect-root`:

1. Run `--plan` first to audit the staged inventory without writing files or invoking tools.
2. Re-run without `--plan`: stages a fresh isolated addon, compiles textures before dependent assets, rejects symlinks/existing destinations, and logs commands, hashes, warnings, and outputs without touching other addons or game configs.

## Verification Rules

1. **Close dependencies explicitly:** compile the full child graph and inventory external materials, textures, and models separately—compiler exit 0 never proves Workshop closure.
2. **Prove property retention with nondefault controls:** unknown keys are silently dropped while default keys may be stripped; verify with a known nondefault value in fresh readback. Never delete valid native properties just because a decoder lacks support.
3. **Prove live CP behavior:** test both CP 0 and nonzero CPs under translation, rotation, and post-emission movement; distinguish effects on newly spawned particles, living particles, children, and attractors.
4. **Report exact evidence & gaps:** deliver build/source digests, command/exit status, fresh output hashes, warnings, readback, runtime factory log check, and observed PET/in-game behavior. Mark unrun checks explicitly and keep portable reports free of absolute local user paths.
