[Home](Home.md) · [Installation & Compatibility](Installation-and-Compatibility.md) · [Configuration & Multiplayer](Configuration-and-Multiplayer.md) · **Troubleshooting & FAQ**

# Troubleshooting & FAQ

### Game refuses to launch with an incompatibility screen
Remove **Sodium**, **Embeddium**, **Iris**, and **Oculus** (and **OptiFine**). Apeiria requires the vanilla NeoForge `1.21.1` renderer for its custom shader pipelines.

---

### Low FPS in shader-heavy areas
Open **Mods → Apeiria → Config → Client & Graphics**:
1. Set `qualityPreset` to `LOW`.
2. Ensure `adaptiveResolution` is `true` and set `targetFps` to `60`.
3. Optionally set `manualRenderScale` (e.g., `0.65`) if you prefer a fixed render scale.

---

### I don't want native OS dialog windows popping up
Open **Mods → Apeiria → Config → Client & Graphics** (or edit `config/apeiria-client.toml`) and set:
- `nativeIonaDialogs = false`
- `nativeOsErrorDialog = false`

Everything remains 100% playable using Apeiria's built-in in-game UI.

---

### I turned on `simulateWorldLockout` and want to clear the lockout screen
Open **Mods → Apeiria → Config** from the Title Screen (or edit `config/apeiria-common.toml`), set `simulateWorldLockout = false`, and rejoin your world. Your actual save files are never modified.

---

### A player is stuck or wants to leave immediately
Any server operator (OP level 2+, or singleplayer with cheats enabled) can run:
```text
/apeiria exit
```
or for another player:
```text
/apeiria exit <playerName>
```

---

### Reloading resource packs (`F3+T`)
Resource pack reloads are supported across Apeiria's custom renderers. If something looks broken right after swapping resource packs, restart the client and attach `logs/latest.log` in an [issue report](https://github.com/SORFIN-apple/Apeiria-Tracker/issues/new/choose).

---

### How to report a bug effectively
1. Upload `logs/latest.log` (or the crash log from `crash-reports/`) to [mclo.gs](https://mclo.gs/).
2. Open a [Bug Report](https://github.com/SORFIN-apple/Apeiria-Tracker/issues/new/choose) and fill in your Apeiria version, NeoForge version, OS, play mode, and reproduction steps.
