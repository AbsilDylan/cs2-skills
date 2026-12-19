---
name: source2-particle-reference-research
description: "Research native particle, material and texture examples in local CS2 or Deadlock VPKs using bounded extraction, provenance and offline observations."
---

# Research Source 2 References

Turn local VPK particle, material, and texture assets into verifiable facts without flooding context or redistributing game files. Treat Deadlock observations as leads only—never assume a Deadlock class, field, or default exists identically in CS2.

## 1. Query Bundled Offline Observations First

Read [native-vpk-observations.md](references/native-vpk-observations.md) (coverage, limits, and [vpk-ingestion-2026-10-15.md](references/vpk-ingestion-2026-10-15.md) provenance), then query on demand with Python 3.10+ stdlib (no game/network required):

```text
python scripts/query_observations.py --game cs2 --search Render --limit 20
python scripts/query_observations.py --game cs2 --class C_OP_RenderSprites --stage m_Renderers
python scripts/query_observations.py --game cs2 --class C_OP_RenderSprites --field "m_vecTexturesInput[].m_hTexture"
python scripts/query_observations.py --game deadlock --class C_OP_RenderLightBeam --stage m_Renderers
```

Each read verifies SHA-256 and size against the index (caps: 4 MiB/file, 128 KiB JSON output). Historical numeric min/max stats are withdrawn (integer scalars were excluded); frequencies are stored observations, not defaults or allowed ranges.

## 2. Bounded Local VPK Inventory & Extraction

Read archives in place; always extract into a fresh working directory (limits: 64 files, 64 MiB/file, 256 MiB total; CRC32-verified with SHA-256 `vpk-reference-manifest.json`). Do not assume all `.vpcf_c` live under `particles/`.

```text
python scripts/vpk_reference.py inventory --vpk "PATH/pak01_dir.vpk" --extension vpcf_c --prefix particles/ --limit 100
python scripts/vpk_reference.py inventory --vpk "PATH/pak01_dir.vpk" --extension vpcf_c --contains smoke --limit 20
python scripts/vpk_reference.py inventory --vpk "PATH/pak01_dir.vpk" --extension vmat_c --extension vtex_c --prefix materials/particle/ --limit 20
python scripts/vpk_reference.py extract --vpk "PATH/pak01_dir.vpk" --entry particles/example.vpcf_c --output "WORK/new-extraction"
```

## 3. Targeted Decompilation & Reproducible Inspection

Inspect extracted `*_c` files with an installed Source2Viewer-CLI / ValveResourceFormat (check `--help` and `--version` first; verified on VRF 19.2.0—output includes summary + external refs, not pure KV3; see [VRF CLI docs](https://github.com/ValveResourceFormat/ValveResourceFormat/blob/master/docs/guides/command-line.md)):

```text
Source2Viewer-CLI --input "WORK/new-extraction/particles/example.vpcf_c" --block DATA
python scripts/inspect_vpk_with_vrf.py --vpk "PATH/pak01_dir.vpk" --vrf "TOOLS/Source2Viewer-CLI.exe" --game cs2 --entry particles/example.vpcf_c --output "WORK/new-inspection"
```

For full-archive scans (`--all-particles --max-files 20000`), check `coverage.complete = true` (exit code `2` = incomplete) and read [standalone reproduction limits](references/native-vpk-observations.md#independent-reproduction-with-the-bundled-tools).

## 4. Evidence Discipline & Self-Check

- Separate four claims: **observed in file**, **declared by schema**, **accepted by compiler (readback)**, and **visually verified in engine**.
- Record game/build, entry path, CRC/SHA-256, decoder version, class/stage, exact property path, and limits. Never treat an absent key as unsupported or an observed value as a default.
- Reproduce effect principles using your own original sources/assets; keep extracted Valve payloads local.
- Verify offline catalogue integrity anytime with `python scripts/audit_observations.py` and `python -m unittest discover -s scripts -p "test_*.py" -v`.
