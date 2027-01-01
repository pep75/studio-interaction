# Studio Interaction

Reusable VR player interaction framework of PepStudio, for Unreal and Unity.

- Works with controllers, with hands only (hand tracking), or with both. The project chooses which sources it allows; the player chooses among them in the settings.
- PCVR and standalone, Quest 3 and Pico 4 Ultra. Core on standard OpenXR only; a thin adapter per headset where a profile is missing.
- Benchmark: Half-Life: Alyx.

| Folder | What |
|---|---|
| `docs/` | Engine-agnostic specification (one design, two engines) |
| `Unreal/` | Unreal plugin (first; Unreal 5.9) |
| `Unity/` | Unity package (after Unreal, same spec and same test room) |

Studio rules: `AGENTS.md` of `pep75/studio-agents` (rule "Player interaction is one studio framework"). Findings: `knowledge/vrInteraction.md` there.
Status: specification only. No code yet.
