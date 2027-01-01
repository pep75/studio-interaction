# Porting guide: Unreal ↔ Unity

Filled in while the Unreal version is built; the Unity version follows it. One row per engine part a module uses.

| Concept | Unreal | Unity |
|---|---|---|
| Object in the level | Actor | GameObject |
| Behaviour | ActorComponent (C++ or Blueprint) | MonoBehaviour |
| Reusable object | Blueprint class | Prefab |
| Tunable data | JSON in `Data/`, read at start | the same JSON in `Data/` |
| Texts | String table from CSV | the same CSV |
| Input | Enhanced Input + OpenXR, OpenXRHandTracking | Input System + OpenXR + XR Hands |
| Sound | Sound Cue / MetaSound | AudioSource |
| Units | centimetres (converted from spec metres) | metres |
