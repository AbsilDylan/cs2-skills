---
name: source2-particle-behavior
description: "Design and diagnose native Source 2 particle emission, providers, motion, lifetime, CPs and rendering, using typed contracts and documented or measured evidence."
---

# Native Source 2 Particle Behavior

Translate particle visual intent into properties with explicit units, providers, coordinate spaces, and lifecycles. Use `$source2-particle-schema` for exact class/field identities, enums, and defaults.

## Reference Families (Open Only What Applies)

- [observed-patterns.md](references/observed-patterns.md): projectiles, world trails, zero-speed facing, short events, CP defaults from PET cases.
- [providers.md](references/providers.md): literal/random/attribute/CP sources, maps, curves, evaluation context.
- [initializers.md](references/initializers.md): point/shell/box spawn, local velocity, offsets, captured attributes.
- [emission-time.md](references/emission-time.md): bursts, streams, delays, duration, capacity, stop/restart rules.
- [motion-lifetime.md](references/motion-lifetime.md): gravity, drag, forces, radius curves, fades, decay.
- [control-points-children.md](references/control-points-children.md): data vs transforms, spaces, attachments, child inheritance.
- [rendering.md](references/rendering.md): sprite/model/trail/rope selection, orientation, alpha, sequences, materials.
- [composition-cases.md](references/composition-cases.md): concrete experiments, expected observations, and open boundaries.
- [evidence.md](references/evidence.md): scope of bundled [native-compiler-evidence.json](references/native-compiler-evidence.json) (13 compile/readback cases) and [native-help-facts.json](references/native-help-facts.json) (22 hashed Valve help facts)—read specific entries on demand, not whole JSON files.

## Evidence & Testing Rules

1. **Label every behavioral claim:** **Typed** (schema), **Documented** (Valve help), **Serialized** (compile/readback), **Measured** (native runtime), or **Unknown**. Treat third-party viewer renderers as probe hints, never Valve runtime oracles.
2. **Check inherited operator controls first:** read inherited timing, strength, and end-cap fields before blaming the primary field; preserve valid native tokens even if a viewer cannot render them.
3. **Use omitted / default / nondefault controls on readback:** native compilers drop unknown fields and omit default-valued keys.
4. **Pin reproducible checks:** record game/build, dependency hashes, CP bindings, initial attributes, RNG controls, timestep, operator order, camera/material, and lifecycle events. Test one property in isolation before expanding compositions.
