# CS2 Agent Skills

Evidence-driven, portable AI-agent skill packages for **Counter-Strike 2** community-server NPC runtime design, AnimGraph2 authoring, player-model porting, and native Source 2 particles.

Designed for **Claude Code**, **Codex / ChatGPT**, **Gemini CLI**, and **Google Antigravity** using the open `SKILL.md` standard (progressive disclosure: concise root `SKILL.md` files to keep token overhead low, deep `references/*.md` loaded on demand, and zero-dependency Python 3 stdlib query/validation scripts).

> **Unofficial Community Project:** Not affiliated with or endorsed by Valve. Contains original documentation, offline schema snapshots, and source tooling only—never extracted Valve resources, compiled game assets (`*_c`, `.vpk`, `.so`, `.dll`), client binary locators, or third-party assets without permission.

---

## Skills Overview (11 Skills)

### NPC Runtime & AnimGraph2

| Skill | Scope |
|---|---|
| [`cs2-server-npc-runtime`](cs2-server-npc-runtime/SKILL.md) | Server-authoritative NPC gameplay independently of animation backend: identity, lifecycle, AI, navigation, collision movement, combat, cleanup, bounded scheduling, hot reload, and validation |
| [`cs2-ag2-npc-runtime`](cs2-ag2-npc-runtime/SKILL.md) | Existing AG2 NPC presentation: compiled graph inspection, `CBaseAnimGraphController` materialization, typed Bool/Float/ID parameters, Linux signature recovery, and Workshop closure |
| [`cs2-animgraph2-authoring`](cs2-animgraph2-authoring/SKILL.md) | Original `CNmGraphDocument`, `.vnmgraph`/`.vnmclip` authoring for NPCs and weapons/items, 1P (`hudmodel`) vs 3P (`worldmodel`) ownership, `m_secondaryAnimations`, private roots, proxy prediction, and Workshop delivery |
| [`cs2-player-model-porting`](cs2-player-model-porting/SKILL.md) | Player-character asset porting: canonical skeleton retargeting, skinning, materials, ModelDoc wiring, 1P sleeves/body geometry, hitboxes, articulated ragdolls, cloth-bone crash safety, and Workshop closure |

### Native Source 2 Particles

| Skill | Scope |
|---|---|
| [`source2-particle-authoring`](source2-particle-authoring/SKILL.md) | Layered native CS2 `.vpcf` creation and revision: planning, composition recipes, typed providers, CP contracts, CS2 runtime factory guards, and validation handoff |
| [`source2-particle-schema`](source2-particle-schema/SKILL.md) | Offline provenance-pinned CS2 particle schema lookup (`particles` / `particleslib` classes, inherited fields, enums, metadata, defaults) + optional local Valve editor help |
| [`source2-particle-behavior`](source2-particle-behavior/SKILL.md) | Emission, providers, motion, lifetime, control points, children, and rendering with strict evidence labels (`Typed`, `Documented`, `Serialized`, `Measured`, `Unknown`) |
| [`source2-particle-control-points`](source2-particle-control-points/SKILL.md) | Typed CP contracts (`0..63`), endpoint beams, attachment drivers, distance parameters, and child-system bindings |
| [`source2-particle-materials`](source2-particle-materials/SKILL.md) | Owned particle sprites, trails, flipbooks, VTEX/MKS/VMAT authoring, direct-VTEX vs VMAT bindings, and deterministic test texture generation |
| [`source2-particle-validation`](source2-particle-validation/SKILL.md) | Isolated native compilation (`compile_native.py`), compiled-property readback, CS2 runtime factory checks, dependency closure, and PET/in-game visual acceptance |
| [`source2-particle-reference-research`](source2-particle-reference-research/SKILL.md) | Bounded local VPK discovery, CRC32/SHA-256 verified extraction, VRF inspection, and separate CS2/Deadlock offline observations |

### Quick Routing Guide

- **NPC gameplay, lifecycle, NAV, collision movement, combat, or hot reload** -> `cs2-server-npc-runtime`
- **Inspecting or driving an existing AG2 NPC model (`CBaseAnimGraphController`)** -> `cs2-ag2-npc-runtime`
- **Custom weapon 1P/3P animations, private agent graph roots, or greenfield `CNmGraphDocument` authoring** -> `cs2-animgraph2-authoring`
- **Porting a player character mesh, skeleton, sleeves, hitboxes, ragdoll, or fixing cloth/ragdoll teardown crashes** -> `cs2-player-model-porting`
- **Creating or debugging CS2 `.vpcf` effects** -> start with `source2-particle-authoring` and install the companion `source2-particle-*` specialists together (a single skill install does not auto-fetch siblings).

---

## Install Across AI Agents

All 11 skills share the same portable `SKILL.md` format. Because individual installations do not auto-fetch sibling skills, install the full repository (or every skill folder in your domain) when workflows span multiple areas.

### Claude Code

Install as a Claude Code marketplace plugin:

```text
/plugin marketplace add AbsilDylan/cs2-skills
/plugin install cs2-skills@absildylan-cs2-skills
```

Invoke explicitly with `/cs2-skills:<skill-name>` (e.g., `/cs2-skills:cs2-animgraph2-authoring`, `/cs2-skills:cs2-player-model-porting`, `/cs2-skills:source2-particle-authoring`), or copy individual skill folders into `.claude/skills/` (project) or `~/.claude/skills/` (user). For Claude.ai, zip one skill folder per upload; for the Claude API, pass via the Skills API.

### Codex & ChatGPT

Install via `$skill-installer` in Codex:

```text
$skill-installer install https://github.com/AbsilDylan/cs2-skills/tree/main/cs2-server-npc-runtime
$skill-installer install https://github.com/AbsilDylan/cs2-skills/tree/main/cs2-ag2-npc-runtime
$skill-installer install https://github.com/AbsilDylan/cs2-skills/tree/main/cs2-animgraph2-authoring
$skill-installer install https://github.com/AbsilDylan/cs2-skills/tree/main/cs2-player-model-porting
$skill-installer install https://github.com/AbsilDylan/cs2-skills/tree/main/source2-particle-authoring
$skill-installer install https://github.com/AbsilDylan/cs2-skills/tree/main/source2-particle-schema
$skill-installer install https://github.com/AbsilDylan/cs2-skills/tree/main/source2-particle-behavior
$skill-installer install https://github.com/AbsilDylan/cs2-skills/tree/main/source2-particle-control-points
$skill-installer install https://github.com/AbsilDylan/cs2-skills/tree/main/source2-particle-materials
$skill-installer install https://github.com/AbsilDylan/cs2-skills/tree/main/source2-particle-validation
$skill-installer install https://github.com/AbsilDylan/cs2-skills/tree/main/source2-particle-reference-research
```

Or copy skill directories into `$CODEX_HOME/skills` (`~/.codex/skills` by default). Each skill includes `agents/openai.yaml` metadata for Codex. For ChatGPT Projects / Custom GPTs, upload the desired `SKILL.md` and `references/*.md` files as project knowledge.

### Gemini CLI & Google Antigravity

Clone the repository and link or copy the skill directories into your agent skills root (`~/.agents/skills/` or `<workspace>/.agents/skills/` for Antigravity, or `~/.gemini/skills/` / `.gemini/skills/` for Gemini CLI):

```bash
git clone https://github.com/AbsilDylan/cs2-skills.git
mkdir -p ~/.agents/skills
for d in cs2-skills/cs2-* cs2-skills/source2-particle-*; do
  ln -s "$(pwd)/$d" ~/.agents/skills/"$(basename "$d")"
done
```

On Windows PowerShell:

```powershell
git clone https://github.com/AbsilDylan/cs2-skills.git
New-Item -ItemType Directory -Force "$HOME\.agents\skills" | Out-Null
Get-ChildItem .\cs2-skills -Directory | Where-Object { Test-Path (Join-Path $_.FullName "SKILL.md") } | ForEach-Object {
  Copy-Item -Recurse -Force $_.FullName (Join-Path "$HOME\.agents\skills" $_.Name)
}
```

---

## Bundled Tooling & Examples

- **Particle tooling (`source2-particle-*`):** Offline schema (`schema_catalog.py`, `schema_discover.py`) and CP (`cp_contracts.py`) query scripts, bounded VPK inventory/extraction (`vpk_reference.py`, `inspect_vpk_with_vrf.py`), deterministic RGBA/MKS/VTEX test texture generator (`make_test_texture.py`), and isolated native compiler driver (`compile_native.py`). See [the particle evidence map](source2-particle-authoring/references/evidence-map.md).
- **NPC runtime scaffold (`cs2-server-npc-runtime`):** [`examples/ServerNpcRuntimeSkeleton.cs`](cs2-server-npc-runtime/examples/ServerNpcRuntimeSkeleton.cs) is a compilable, framework-neutral, asset-free C# design scaffold (entity handles, bounded FSM, impact latching, rollback, cleanup, world-forget semantics).
- **ModSharp AG2 example (`cs2-ag2-npc-runtime`):** [`examples/modsharp-ag2-npc-example`](cs2-ag2-npc-runtime/examples/modsharp-ag2-npc-example/) demonstrates `IGameData` registration, `GetFunctionRange` checks, Bool/Float/ID probing, and game-thread writes (MIT-licensed separately; contains zero game assets).
- **AnimGraph2 tooling (`cs2-ag2-npc-runtime` & `cs2-animgraph2-authoring`):** `summarize_vnmgraph.py` summarizes locally decompiled VNMGraphs; [`portable-tooling.md`](cs2-animgraph2-authoring/references/portable-tooling.md) documents the manifest-driven Blender -> compiler-frame DMX (`m_secondaryAnimations`) -> VNMClip -> ResourceCompiler pipeline. Local Valve-derived references stay under `.local/` and are never packaged.

---

## Validate

Run all dependency-free repository checks before publishing (use `python -B` / `PYTHONDONTWRITEBYTECODE=1` so no `__pycache__` is created):

```text
python -B tools/validate_skills.py
python -B -m unittest discover -s tools/tests -v
python -B -m unittest discover -s cs2-ag2-npc-runtime/tests -v
python -B -m unittest discover -s cs2-animgraph2-authoring/tests -v
python -B -m unittest discover -s source2-particle-control-points/scripts -p "test_*.py" -v
python -B -m unittest discover -s source2-particle-reference-research/scripts -p "test_*.py" -v
python -B -m unittest discover -s source2-particle-schema/scripts -p "test_*.py" -v
python -B -m unittest discover -s source2-particle-validation/scripts -p "test_*.py" -v
python -B -m unittest discover -s source2-particle-materials/scripts -p "test_*.py" -v
python -B source2-particle-schema/scripts/schema_catalog.py verify
python -B source2-particle-control-points/scripts/cp_contracts.py --verify
python -B source2-particle-reference-research/scripts/audit_observations.py
python -B tools/validate_skills.py
dotnet run --project cs2-server-npc-runtime/tests/ServerNpcRuntimeSkeleton.Tests.csproj -c Release --artifacts-path <temporary-directory-outside-this-repository> --disable-build-servers
npx --yes --package=@anthropic-ai/claude-code@2.1.197 -- claude plugin validate . --strict
```

---

## Compatibility Evidence

All native offsets, signatures, graph layouts, tool behavior, and stock assets are build-scoped evidence rather than permanent APIs.

| Area | Recorded evidence | Portability status |
|---|---|---|
| Server NPC navigation/runtime | Managed architecture, framework-neutral scaffold, and offline NAV-artifact contract; no current native `CNavMesh` ABI or signature profile is bundled | Prefer offline NAV artifacts; any native NAV read bridge requires exact binary provenance, bounded reads, isolated canary validation, and fail-closed behavior |
| NPC Linux typed AG2 bridge | ModSharp gamedata example plus recovery procedure in [`linux-parameter-bridge.md`](cs2-ag2-npc-runtime/references/linux-parameter-bridge.md); example signatures observed 2026-08-31 with no raw RVAs | Revalidate uniqueness, `factory` distances, function entries, and live Bool/Float/ID probes after every CS2 update; Vector/Target remain unsupported |
| AnimGraph2 clip tooling & 1P/3P ownership | Blender 4.1.1 + CS2 tools profile in [`portable-tooling.md`](cs2-animgraph2-authoring/references/portable-tooling.md); compiler-frame DMX rule and `m_secondaryAnimations` observed on build `2000899`; M249/M134 evidence in [weapon presentation evidence](cs2-animgraph2-authoring/references/weapon-presentation-contracts.md#8-evidence-and-limits) | Windows CS2 toolchain; revalidate proxy identity (`m_szAnimClass` / `m_szName`), VData overrides, and clean-client closure on each target build |
| Player-model porting | Contract-driven guidance + cloth-bone vs ragdoll teardown crash guard; no bundled dated runtime receipt | Derive and hash a current official player model reference before each port |
| Native particle workflows | Provenance-pinned schema/CP catalogues, portable tests, compile/readback observations, and CS2 runtime factory refusal records (`C_INIT_RandomRotation`/`Alpha`/`TrailLength`) | Match the installed game's schema and compiler; compilation does not prove runtime loading or visual appearance |

---

## Licensing

Unless otherwise noted, repository-authored content is licensed under the [Apache License 2.0](LICENSE). Every third-party input or locally extracted Valve-derived reference retains its own provenance, copyright, and redistribution terms.
