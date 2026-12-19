---
name: source2-particle-materials
description: "Create and diagnose native Source 2 particle textures, flipbooks, VTEX/MKS and material bindings in CS2 or Deadlock, with compilation and resource closure."
---

# Source 2 Particle Textures And Materials

Author owned source images, renderer-appropriate VTEX/MKS/VMAT bindings, and verified compiled dependency closures for CS2 or Deadlock. Establish target game, build, renderer class, and existing assets before choosing shaders or keys—CS2 and Deadlock do not share guaranteed shaders or defaults, and s&box is a separate target.

## Reference Map

- [textures.md](references/textures.md): sprites, trails, alpha/RGB conventions, MKS flipbooks, VTEX sampling.
- [materials.md](references/materials.md): spritecard direct VTEX vs VMAT, model opacity masks, refraction, shader controls.
- [compile-and-closure.md](references/compile-and-closure.md): native compilation, imports, generated textures, dependency closure.
- [evidence.md](references/evidence.md): inspected builds, exact resource identities, and owned controls.

## Authoring Rules

1. **Minimal asset set from visual intent:** decide soft smoke vs luminous glow, single sprite vs scrolling trail vs flipbook, loop vs one-shot, tint, ground intersection, and view distance.
2. **Prefer direct VTEX when supported:** native sprite/trail renderers can bind `.vtex` directly—only create a `.vmat` when the renderer/model/shader actually requires one. Never transplant Source 1 `UnlitGeneric`, `$basetexture`, `$additive`, or `$translucent` into `.vmat`.
3. **Verify alpha before compensating in engine:** inspect true alpha over dark and light backgrounds; transparent PNG/TGA pixels alone do not configure blend mode, depth test, or soft particles.
4. **Verify bindings with native compile + readback:** unknown keys can be dropped silently—use a known nondefault control to distinguish default stripping from unsupported inputs. Keep local Valve inspection separate from redistributable assets.

## Deterministic Owned Test Asset Generator (Python stdlib)

Run from this skill directory to generate RGBA TGA frames, MKS flipbooks, manifests, and optional `.vtex` from [linear-rgba-test.vtex](assets/linear-rgba-test.vtex) (linear RGBA8888, no mipmaps—adapt production compression deliberately; see [native-texture-evidence.json](assets/native-texture-evidence.json)):

```text
python scripts/make_test_texture.py --output <new-directory> --kind sprite
python scripts/make_test_texture.py --output <new-directory> --kind trail
python scripts/make_test_texture.py --output <new-directory> --kind flipbook --frames 8 --fps 24
python scripts/make_test_texture.py --output <new-directory> --kind flipbook --size 64 --frames 8 --fps 24 --resource-path materials/owned_test/flipbook.vtex
```

Place outputs under the content directory matching `--resource-path` before compiling, and deliver source assets, dependency list (game vs authored), and separate evidence layers (source checks, compile/readback, preview, native render).
