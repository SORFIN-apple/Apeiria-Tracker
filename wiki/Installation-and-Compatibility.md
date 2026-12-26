[Home](Home.md) · **Installation & Compatibility** · [Configuration & Multiplayer](Configuration-and-Multiplayer.md) · [Troubleshooting & FAQ](Troubleshooting-and-FAQ.md)

# Installation & Compatibility

## Required Runtime Stack

| Component | Requirement | Notes |
|---|---|---|
| **Minecraft** | `1.21.1` | Enforced range: `[1.21.1,1.21.2)` |
| **Mod Loader** | NeoForge `21.1.72+` | Built & verified on `21.1.268`; enforced range: `[21.1.72,21.2)` |
| **Java** | Java `21` | Standard JDK/JRE 21 required by MC 1.21.1 |
| **Library Dependencies** | None | Self-contained custom shaders, VBO rendering, and audio |
| **Languages** | English (`en_us`), Russian (`ru_ru`) | Bundled inside the mod |

---

## Installing Apeiria

- **Singleplayer:** Drop `apeiria-1.0.0.jar` into your Minecraft instance's `mods/` folder.
- **Multiplayer (Dedicated Server or LAN):** Apeiria **must be installed on BOTH the server and every connecting client**.
- **Audio recommendation:** Use headphones and keep Minecraft's **Master** and **Ambient/Environment** volumes enabled.

---

## Hard Incompatibilities (Enforced at Launch)

> **Vanilla NeoForge renderer required.**

- **Sodium, Embeddium, Iris, and Oculus — Hard Incompatible:**
  - Apeiria relies directly on Minecraft's vanilla NeoForge `1.21.1` rendering pipeline and custom GLSL shaders.
  - NeoForge explicitly blocks launch if `sodium`, `embeddium`, `iris`, or `oculus` are detected on the client.
  - Remove those mods before launching with Apeiria.
- **OptiFine — Unsupported** on NeoForge `1.21.1`.

---

## External System Interactions (Safety Disclosure)

Apeiria optionally displays **native OS system dialog windows** (Windows, Linux X11/Wayland, macOS) during late-game presentation:

- **Fully disableable:** Turn off `nativeIonaDialogs` and/or `nativeOsErrorDialog` at any time in **Mods → Apeiria → Config** (or `config/apeiria-client.toml`). The mod cleanly falls back to in-game dialogs and screens so nothing is skipped or broken.
- **Strictly safe:**
  - Never modifies, encrypts, or deletes Minecraft save files or unrelated user files.
  - Never runs PowerShell or downloads external scripts.
  - Closing the client at the end of the alternate finale (`crashGameOnTerminalCollapse`) is **disabled by default (`false`) in `1.0.0`** and is strictly opt-in.
  - Simulated world lockout (`simulateWorldLockout`) is **disabled by default (`false`)** and never touches disk saves.
