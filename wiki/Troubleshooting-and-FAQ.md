[Home](Home.md) | [Installation & Compatibility](Installation-and-Compatibility.md) | [Configuration & Multiplayer](Configuration-and-Multiplayer.md) | **Troubleshooting & FAQ**

# Troubleshooting & FAQ

### Game blocks launch with an incompatibility screen
Remove **Sodium**, **Embeddium**, **Iris**, **Oculus** and **OptiFine**. Apeiria requires the vanilla NeoForge 1.21.1 renderer.

### F3 debug screen shows `Minecraft 24w31b-int`
This is an intentional atmospheric detail from Apeiria. Your Minecraft 1.21.1 / NeoForge installation is completely untouched.

### Low FPS in shader-heavy areas
Open **Mods -> Apeiria -> Config -> Graphics**:
- Set `qualityPreset` to `LOW`
- Keep `adaptiveResolution` enabled and `targetFps` around `60`

### Stopping Minecraft from closing at the end of the finale
Open **Mods -> Apeiria -> Config -> Gameplay** (or edit `config/apeiria-common.toml`) and set `crashGameOnTerminalCollapse = false`. Your saves and inventory are always safe either way.

### Stuck player / quick exit
Run `/apeiria exit` (or `/apeiria exit <playerName>` as an operator).

### Resource pack reloads (`F3+T`)
Supported across Apeiria's custom renderers. If visuals glitch after swapping packs, restart the client and open a [bug report](https://github.com/SORFIN-apple/Apeiria-Tracker/issues/new/choose) with your `logs/latest.log`.