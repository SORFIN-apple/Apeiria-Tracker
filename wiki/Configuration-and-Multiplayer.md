[Home](Home.md) | [Installation & Compatibility](Installation-and-Compatibility.md) | **Configuration & Multiplayer** | [Troubleshooting & FAQ](Troubleshooting-and-FAQ.md)

# Configuration & Multiplayer

Settings can be edited in-game (including from the Title Screen) under **Mods -> Apeiria -> Config**, or directly in `<instance>/config/`.

### Gameplay & World (`config/apeiria-common.toml`)
| Section | Key | Default | What it does |
|---|---|---:|---|
| `[finale]` | `crashGameOnTerminalCollapse` | `false` | If `true`, cleanly saves/restores your position to Overworld and closes the client after the ending dialog. When `false`, returns you directly to the Overworld |
| `[finale]` | `simulateWorldLockout` | `false` | Opt-in simulated lockout screen (never modifies actual save files; turning it off restores access right away) |
| `[world]` | `enableSurfaceVoidWells` | `true` | Generate rare stone wells on the Overworld surface leading down into Apeiria |
| `[world]` | `enableBedrockVoidEntry` | `true` | Allow entering Apeiria by falling below Overworld bedrock |
| `[world]` | `enableSleepEntry` | `true` | Rare `0.1%` chance for an anomalous sleep entry from an Overworld bed |
| `[world]` | `enableSecretSectorNull` | `true` | Allow rare anomalous detours during transitions |
| `[world]` | `corruptedPlayerAllowWorldTraces` | `true` | Allow subtle world traces during exploration |
| `[horror]` | `enableHorrorEvents` | `true` | Toggle procedural atmospheric/horror events |
| `[horror]` | `horrorEventFrequency` | `1.0` | Frequency multiplier (`0.25` to `2.0`, lower = calmer) |
| `[horror]` | `allowDarkOverworldTreeFalls` | `true` | Allow natural trees to fall in the dark stratum (never touches player builds; audio-only if `false`) |

### Client & Graphics (`config/apeiria-client.toml`)
| Section | Key | Default | What it does |
|---|---|---:|---|
| `[finale]` | `nativeIonaDialogs` | `true` | Use native OS dialog boxes in late-game encounters (`false` uses in-game dialog UI) |
| `[finale]` | `nativeOsErrorDialog` | `true` | Use native OS error dialog at the end of the alternate finale (`false` uses in-game screen) |
| `[dark_overworld]` | `minDarknessFloor` | `0.00` | Client-only minimum brightness (`0.00` to `0.08`) in completely unlit areas |
| `[graphics]` | `qualityPreset` | `MEDIUM` | Shader quality (`LOW`, `MEDIUM`, `HIGH`, `ULTRA`) |
| `[graphics]` | `adaptiveResolution` | `true` | Dynamically adjusts internal shader resolution to stay close to `targetFps` |
| `[graphics]` | `targetFps` | `60` | Target FPS (`30` to `240`) for adaptive scaling |
| `[graphics]` | `manualRenderScale` | `0.0` | Manual shader scale override (`0.0` = auto, or `0.35` to `1.00`) |
| `[graphics]` | `temporalUpscaling` | `true` | Temporal upscaling / anti-aliasing (TAA) for shader passes |

### Multiplayer & Operator Commands
- Works on dedicated servers and LAN; puzzle sectors stay open while teammates are inside and reset once everyone leaves
- Overworld beds and Nether Respawn Anchors are preserved while descending and restored on exit

OP level 2+ commands:
- `/apeiria enter` - start the descent
- `/apeiria exit [player]` - return yourself (or another player) to the Overworld
- `/apeiria next` - drop into Void Fall toward the next stratum
- `/apeiria sector <target>` - teleport directly to a stratum
- `/apeiria final` - enter the final area
- `/apeiria status` - show current sector and coordinates
