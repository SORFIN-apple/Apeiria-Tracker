[Home](Home.md) | [Installation & Compatibility](Installation-and-Compatibility.md) | [Configuration & Multiplayer](Configuration-and-Multiplayer.md) | **Troubleshooting & FAQ**

# Troubleshooting & FAQ

### Game blocks launch with an incompatibility screen
Remove **Sodium**, **Embeddium**, **Iris**, **Oculus** and **OptiFine**. Apeiria requires the vanilla NeoForge 1.21.1 renderer.

### Low FPS in shader-heavy areas
Open **Mods -> Apeiria -> Config -> Client & Graphics**:
- Set `qualityPreset` to `LOW`
- Keep `adaptiveResolution` enabled and `targetFps` around `60`
- If needed, set `manualRenderScale` (for example `0.65`)

### Turning off native OS dialogs
In **Mods -> Apeiria -> Config -> Client & Graphics** (or `config/apeiria-client.toml`), set `nativeIonaDialogs = false` and `nativeOsErrorDialog = false`. Everything stays playable with in-game UI.

### Clearing `simulateWorldLockout`
Open **Mods -> Apeiria -> Config** from the Title Screen (or edit `config/apeiria-common.toml`), set `simulateWorldLockout = false` and rejoin the world. Save files on disk are untouched.

### Stuck player / quick exit
Run `/apeiria exit` (or `/apeiria exit <playerName>` as an operator).

### Resource pack reloads (`F3+T`)
Supported across Apeiria's custom renderers. If visuals glitch after swapping packs, restart the client and open a [bug report](https://github.com/SORFIN-apple/Apeiria-Tracker/issues/new/choose) with your `logs/latest.log`.
