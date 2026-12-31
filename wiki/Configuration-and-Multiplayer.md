[Home](Home.md) | [Installation & Compatibility](Installation-and-Compatibility.md) | **Configuration & Multiplayer** | [Troubleshooting & FAQ](Troubleshooting-and-FAQ.md)

# Configuration & Multiplayer

Settings can be edited in-game (including from the Title Screen) under **Mods -> Apeiria -> Config**, or directly in `<instance>/config/`.

### Gameplay (`config/apeiria-common.toml`)
| Key | Default | Range / Values | What it does |
|---|---:|---|---|
| `crashGameOnTerminalCollapse` | `true` | `true`, `false` | Cleanly saves/restores your Overworld position and closes the Minecraft client at the end of the finale. Set to `false` to return directly to the Overworld instead |
| `horrorEventFrequency` | `1.0` | `0.25` - `2.0` | Global frequency multiplier for atmospheric events (`1.0` = default, lower = calmer, higher = more frequent) |

### Graphics (`config/apeiria-client.toml`)
| Key | Default | Range / Values | What it does |
|---|---:|---|---|
| `qualityPreset` | `MEDIUM` | `LOW`, `MEDIUM`, `HIGH`, `ULTRA` | Overall GPU shader rendering quality preset for shader-heavy areas |
| `adaptiveResolution` | `true` | `true`, `false` | Dynamically adjusts internal shader resolution from live GPU timing to stay close to `targetFps` |
| `targetFps` | `60` | `30` - `240` | Target framerate used by adaptive resolution |
| `temporalUpscaling` | `true` | `true`, `false` | Temporal upscaling (TAA) to smooth scaled shader rendering |

### Multiplayer & Operator Commands
- Works on dedicated servers and LAN; puzzle areas stay open while teammates are inside and reset once everyone leaves
- Overworld beds and Nether Respawn Anchors are preserved while descending and restored on exit

OP level 2+ commands:
- `/apeiria enter` - begin the descent
- `/apeiria exit [player]` - safely return yourself (or another player) to the Overworld
- `/apeiria next` - drop into Void Fall toward the next stratum
- `/apeiria status` - show current sector and coordinates