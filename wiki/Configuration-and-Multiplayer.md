[Home](Home.md) · [Installation & Compatibility](Installation-and-Compatibility.md) · **Configuration & Multiplayer** · [Troubleshooting & FAQ](Troubleshooting-and-FAQ.md)

# Configuration & Multiplayer

All settings can be adjusted in-game (including from the Title Screen) under **Mods → Apeiria → Config**, or by editing the two TOML files in `<instance>/config/`.

---

## Gameplay & World (`config/apeiria-common.toml`)

| Section | Key | Default | Description |
|---|---|---:|---|
| `[finale]` | `crashGameOnTerminalCollapse` | `false` | Opt-in. When `false`, closing the ending dialog cleanly returns you to the Overworld. When `true`, cleanly saves/restores your position and exits the Minecraft client. |
| `[finale]` | `simulateWorldLockout` | `false` | Opt-in simulated lockout screen (actual save files are never modified; disabling immediately restores access). |
| `[world]` | `enableSurfaceVoidWells` | `true` | Generate rare weathered stone wells in the Overworld leading down into Apeiria. |
| `[world]` | `enableBedrockVoidEntry` | `true` | Allow entering Apeiria by falling beneath Overworld bedrock. |
| `[world]` | `enableSleepEntry` | `true` | Allow the ultra-rare (`0.1%`) anomalous sleep entry from an Overworld bed. |
| `[world]` | `enableSecretSectorNull` | `true` | Allow rare anomalous detours during transitions. |
| `[world]` | `corruptedPlayerAllowWorldTraces` | `true` | Allow rare subtle world traces during exploration. |
| `[horror]` | `enableHorrorEvents` | `true` | Master toggle for procedural atmospheric/horror events. |
| `[horror]` | `horrorEventFrequency` | `1.0` | Global pacing multiplier (`0.25`–`2.0`; lower = calmer, higher = more frequent). |
| `[horror]` | `allowDarkOverworldTreeFalls` | `true` | Allow natural trees to topple in the dark stratum (never affects player-built structures; audio-only when `false`). |

---

## Client & Graphics (`config/apeiria-client.toml`)

| Section | Key | Default | Description |
|---|---|---:|---|
| `[finale]` | `nativeIonaDialogs` | `true` | Use native OS dialog boxes during late-game encounters (`false` = in-game dialog UI). |
| `[finale]` | `nativeOsErrorDialog` | `true` | Use a native OS error dialog at the end of the alternate finale (`false` = in-game screen). |
| `[dark_overworld]` | `minDarknessFloor` | `0.00` | Client-only minimal visibility floor (`0.00`–`0.08`) for completely unlit areas. Does not change server rules. |
| `[graphics]` | `qualityPreset` | `MEDIUM` | Shader quality preset (`LOW`, `MEDIUM`, `HIGH`, `ULTRA`) for shader-heavy areas. |
| `[graphics]` | `adaptiveResolution` | `true` | Automatically scales internal shader resolution to stay near `targetFps`. |
| `[graphics]` | `targetFps` | `60` | Target FPS (`30`–`240`) for adaptive resolution. |
| `[graphics]` | `manualRenderScale` | `0.0` | Fixed internal shader scale override (`0.0` = auto, or `0.35`–`1.00`). |
| `[graphics]` | `temporalUpscaling` | `true` | Temporal anti-aliasing / upscaling (TAA) for smoother shader rendering. |

---

## Multiplayer & Operator Commands

- Apeiria is server-authoritative and supports co-op play on dedicated servers and LAN.
- Multi-stage puzzle sectors stay open while teammates are still inside and automatically reseal once all players have departed.
- Your Overworld bed or Nether Respawn Anchor is preserved when descending and restored when returning.

### Operator Commands (OP Level 2+)

- `/apeiria enter` — Begin the descent.
- `/apeiria exit [player]` — Safely return yourself (or a specified player) to the Overworld.
- `/apeiria next` — Advance into Void Fall toward the next stratum.
- `/apeiria sector <target>` — Transfer directly to an active stratum.
- `/apeiria final` — Enter the final area.
- `/apeiria status` — Show compact position and descent status.
