# Materials, ModelDoc, Hitboxes, And Physics

Use this reference for character materials, wiring the player ModelDoc to
current existing runtime resources, bullet hitboxes, and ragdoll physics.

Prerequisite: validate the final retargeted geometry and weights with
[retargeting-skinning-and-geometry.md](retargeting-skinning-and-geometry.md).

## Contents

1. Build materials correctly
2. Wire the player ModelDoc runtime contract
3. Add bullet hitboxes
4. Build a real ragdoll

## Phase 11: build materials correctly

Map every source slot explicitly to a Source 2 material.

Use:

- opaque rendering for ordinary skin, cloth, and armor;
- alpha test or masked rendering for hair cards, holes, and hard cutouts;
- translucency only for genuinely transparent surfaces;
- a shader that actually compiles the required self-illumination inputs for
  emissive regions.

Avoid global blend/translucency for cutout textures. It can make the entire
character appear ghostlike and introduce sorting artifacts.

Validate:

- albedo color space;
- normal-map interpretation and channel convention;
- alpha range and intended cutoff;
- roughness/metalness inputs;
- emissive mask in the compiled material data;
- backface policy;
- all material remaps in the compiled model.

For genuinely translucent effects, treat opacity edits as numeric contracts.
If the requested result is half the current opacity, multiply the existing
opacity scale by `0.5`; do not replace it with an arbitrary absolute value.
After compilation, inspect the compiled VMAT and confirm the shader and exact
opacity parameter survived the resource compiler.

A local transparent-looking hole may be separated topology, inverted normals,
or divergent seam weights even when the material is fully opaque.

## Phase 12: wire the player ModelDoc runtime contract

Derive the exact structure from a current official player model. The editable
VMDL normally needs equivalents of:

- `RenderMeshList` and `LODGroupList` (`LOD0 / LOD1 / LOD2` + dedicated 1P arms);
- ordered bodygroups for third- and first-person choices;
- `MaterialGroupList` and remaps;
- `BoneConstraintList` (procedural twist and scapula constraints matching the
  current official player skeleton);
- `AttachmentList`;
- `HitboxSetList`;
- `PhysicsShapeList` and `PhysicsJointList`;
- `GameDataList` with physics body markup (`CPhysicsBodyGameMarkupData`) and
  ambient-occlusion shadow proxies (`ao_proxy_capsule_list`);
- `NmSkeletonList`;
- `AnimGraph2List`.

Reference the current worldmodel and viewmodel skeleton resources and the
current world, UI, and view AnimGraph2 graphs. Do not rely only on legacy
animation includes or historical graph-name fields.

This phase wires existing current graph resources into a player model. Creating
or patching VNMClip/VNMGraph resources, private roots, weapon variations, or
runtime `weapon_type` routing belongs to `$cs2-animgraph2-authoring`.

Preserve canonical weapon attachments such as the weapon pivot, weapon bone,
and left/right hand attachments. Verify their compiled parent hierarchy.

### External player-attached VFX vs embedded `ParticleList`

Avoid embedding persistent cosmetic or ability particle systems directly in a
player model's `ParticleList` whenever the effect requires dynamic runtime
color tinting (e.g., `CP1` RGB), owner-only 1P suppression, or clean removal
during visibility/state toggles. Embedded `ParticleList` systems are harder to
suppress per-viewer or re-tint at runtime.

Instead, expose calibrated named attachments in `AttachmentList` (bound to the
target canonical bone with explicit local axes) and spawn standalone `.vpcf`
systems externally onto those attachments (see `$source2-particle-authoring`
and `$source2-particle-control-points`).

## Phase 13: add bullet hitboxes

Physics shapes are not bullet hitboxes. Add the current official player hitbox
set separately and bind each shape to a valid canonical bone.

Cover head, neck, torso, pelvis, arms, hands, thighs, lower legs, and feet as
defined by the current official reference. Audit the compiled VMDL_C to confirm
that the hitbox set survived compilation.

Re-verify compiled head and neck hitbox bounds after any `head_0` / neck weight
repair: tightening rigid skull weights can alter auto-fitted head capsules.

Typical symptom of missing hitboxes: the character renders and animates, and
melee may still interact, but firearm traces pass through it.

## Phase 14: build a real ragdoll

Treat these as four independent layers:

1. bullet hitbox set;
2. editable physics shapes (`PhysicsShapeList`);
3. conical ragdoll joints (`PhysicsJointList` -> `PhysicsJointConical`) and
   shape-to-bone gameplay markup (`CPhysicsBodyGameMarkupData`);
4. compiled PHYS bodies with non-zero masses and articulated joints.

ModelDoc can compile visible physics shapes while producing zero masses or no
joints. The resulting player may remain standing after death and then vanish.

**Preferred native editable path:** reproduce the articulated ragdoll directly
in editable project-owned ModelDoc using `PhysicsShapeList` capsules/hulls,
`PhysicsJointConical` joint limits/friction, and `CPhysicsBodyGameMarkupData`
(plus explicit density/surface properties). `resourcecompiler.exe` compiles
this pure editable setup directly into real non-zero-mass articulated PHYS
bodies with joints—no donor-PHYS byte copying is required and the output is
fully reproducible and redistributable.

**Diagnostic fallback note:** only if a specific CS2 update temporarily breaks
native editable PHYS emission, completion is blocked for release until editable
compilation is restored. A hash-gated, local-only official reference comparison
may still be used strictly as an offline `experimental-diagnostic` check
(keeping distribution status `blocked`, never modifying base-game files, and
never copying or redistributing Valve donor PHYS payloads across incompatible
skeletons or into release artifacts).

### Cloth-bone vs ragdoll skeleton crash guard

Custom player models that ship dynamic cloth or jiggle chains with bone indices
higher than the bone count of stock (or other custom) player ragdoll skeletons
can crash CS2 clients during client-side ragdoll teardown on respawn or
mid-round model swaps.

- Verify that any custom cloth/simulation chain either stays within the active
  ragdoll bone-count contract across all player models used on the server or is
  removed/baked to standard skinned bones when dynamic model swapping is active.
- Always test rapid death -> ragdoll -> respawn -> model-swap transitions
  between the ported model and stock CS2 agents on a clean client before
  clearing the port for multiplayer servers.

Continue with
[build-validation-and-diagnostics.md](build-validation-and-diagnostics.md) and
do not claim completion from ModelDoc or PHYS compilation alone.
