# CS2 runtime particle factory compatibility

## Reflected or compiled does not mean loadable

CS2 has reported the following runtime warnings for authored VPCF files:

```text
Function "C_INIT_RandomRotation" not found while loading particle system
Function "C_INIT_RandomAlpha" not found while loading particle system
Function "C_INIT_RandomTrailLength" not found while loading particle system
```

Do not introduce these three legacy initializer identities into CS2 effects.
Their presence in a schema/help catalogue, or successful VPCF compilation and
serialized readback, does not prove registration in CS2's runtime factory.
The runtime warning means that the requested initializer did not load.
Keep the schema evidence intact; this is a runtime compatibility observation,
not a reason to delete accurate reflected declarations or blacklist all
unfamiliar Source 2 classes.

## Authoring and repair

- For new random float attributes, inspect `C_INIT_InitFloat` with a typed
  `m_InputValue` provider and the exact output attribute. In the observed CS2
  contract, roll is field 4 (radians), alpha field 7, and trail length field 10.
  Verify units, stage and renderer use in the target game; do not mechanically
  copy degree-valued legacy rotation parameters into a float provider.
- When retaining an approved appearance, first compare the parsed document
  before/after omitting the refused blocks. A replacement can change the look
  because an ignored block was previously doing nothing. Replace only when
  the intended behavior calls for it, then verify natively.
- Scan the complete authored child graph, compile, inspect nondefault property
  retention and reopen the actual effect in PET/game. Confirm absence of factory
  warnings separately from the visual and timing checks.
- A neighboring `CWorldRendererMgr::ServiceWorldRequests long frame` message
  does not establish a causal relationship with missing particle functions.

## Evidence and limits

The user supplied these CS2 runtime messages on 27 October 2026 while revising
the DEATH effect. The authoring installation inspected that day identified
ClientVersion 2000935, PatchVersion 1.41.9.2, SourceRevision 11162119. The pasted
log itself has no build stamp; do not claim it independently pins those warnings
to that exact executable or that the regression began in this revision.
An independent production repair dated 24 October also removed the same three legacy
classes, with parsed-document equality checks rather than visual substitutions.

This records observed CS2 incompatibility, not a supported-version allowlist or
a claim about other Source 2 games. Recheck if later target-native evidence
shows a changed runtime registration. Schema metadata, native compilation,
property retention, runtime loading and pixels remain separate evidence.
