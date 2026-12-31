[Home](Home.md) | **Installation & Compatibility** | [Configuration & Multiplayer](Configuration-and-Multiplayer.md) | [Troubleshooting & FAQ](Troubleshooting-and-FAQ.md)

# Installation & Compatibility

### Requirements
| Component | Requirement | Notes |
|---|---|---|
| Minecraft | `1.21.1` | Range `[1.21.1,1.21.2)` |
| Mod Loader | NeoForge `21.1.72+` | Tested on `21.1.268`, range `[21.1.72,21.2)` |
| Java | Java `21` | Standard for MC 1.21.1 |
| Dependencies | None | No external library mods needed |
| Language | English (`en_us`) | Included in the jar |

### Installing
- **Singleplayer:** put `apeiria-neoforge-1.21.1-0.8.0.jar` into your `mods/` folder
- **Multiplayer / LAN:** install the mod on **both the server and every client**
- Headphones with Master and Ambient/Environment sound enabled are strongly recommended

### Incompatible Mods
Apeiria relies on Minecraft's vanilla NeoForge 1.21.1 renderer for its custom shaders and offscreen passes:
- **Sodium, Embeddium, Iris, Oculus:** hard incompatible — NeoForge will refuse to launch if any of these are installed
- **OptiFine:** unsupported on NeoForge 1.21.1

### Native System Dialogs & Finale Close
During late-game sequences, Apeiria shows native OS dialog windows (Windows Win32, Linux X11/Wayland including Flatpak, macOS `osascript`), automatically falling back to in-game UI if no native dialog backend is available:
- At the end of the finale, Apeiria cleanly closes Minecraft by default (`crashGameOnTerminalCollapse = true`) **after** safely saving the world and restoring your Overworld position and inventory
- You can turn off client closing anytime in **Mods -> Apeiria -> Config** (`crashGameOnTerminalCollapse = false`) to return directly to the Overworld instead
- The mod never accesses the network, never modifies or deletes save files or OS files, and never runs PowerShell