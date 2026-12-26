[Home](Home.md) | **Installation & Compatibility** | [Configuration & Multiplayer](Configuration-and-Multiplayer.md) | [Troubleshooting & FAQ](Troubleshooting-and-FAQ.md)

# Installation & Compatibility

### Requirements
| Component | Requirement | Notes |
|---|---|---|
| Minecraft | `1.21.1` | Range `[1.21.1,1.21.2)` |
| Mod Loader | NeoForge `21.1.72+` | Tested on `21.1.268`, range `[21.1.72,21.2)` |
| Java | Java `21` | Standard for MC 1.21.1 |
| Dependencies | None | No external library mods needed |
| Languages | English (`en_us`), Russian (`ru_ru`) | Included in the jar |

### Installing
- **Singleplayer:** put `apeiria-1.0.0.jar` into your `mods/` folder
- **Multiplayer / LAN:** install the mod on **both the server and every client**
- Headphones with Master and Ambient/Environment sound enabled are strongly recommended

### Incompatible Mods
Apeiria relies on Minecraft's vanilla NeoForge 1.21.1 renderer for its custom shaders and offscreen passes:
- **Sodium, Embeddium, Iris, Oculus:** incompatible, NeoForge will refuse to launch if any of these are installed
- **OptiFine:** unsupported on NeoForge 1.21.1

### Native System Dialogs
During late-game sequences, Apeiria optionally shows native OS dialog windows (Windows, Linux X11/Wayland, macOS):
- You can turn them off anytime in **Mods -> Apeiria -> Config** (`nativeIonaDialogs` and `nativeOsErrorDialog`) to use in-game UI instead without skipping anything
- The mod never modifies or deletes save files or user files, and never runs PowerShell
- Closing the client at the end of the alternate finale (`crashGameOnTerminalCollapse`) is off (`false`) by default
- Simulated lockout (`simulateWorldLockout`) is also off (`false`) by default and never touches saves on disk
