# Metro Awakening FlatXR PC Mod

Play Metro Awakening on a monitor with a keyboard and mouse, without a VR headset. FlatXR is an unofficial, experimental mod for Windows 10 and 11 x64. You need your own compatible copy of the game.

**[Download the December preview ZIP](https://github.com/jock1111/metro-awakening-flatxr/releases/download/v2026.12.12-preview/Metro-Awakening-FlatXR-Installer-2026.12.12.zip)** · [Release notes, installer and checksums](https://github.com/jock1111/metro-awakening-flatxr/releases/tag/v2026.12.12-preview)

The ZIP contains the unsigned Windows installer, setup instructions, supported game fingerprints and the installer's SHA-256 checksum. You only need the ZIP. The game and optional voice packs are separate.

## What's new in 2026.12.12

- Change equipment shortcuts in **Settings → Key Bindings**, or press **F2** at the main or pause menu. Choose a key, press its replacement and select **Apply**. Assigning an occupied key swaps the two shortcuts.
- Tap **F** for the flashlight or hold it to crank the charger. **L** or **M** toggles the lighter. **Q** or **4** uses a medkit.
- Use **E** to operate supported doors, connect a held charger to a nearby port or start climbing. Use **W/S** to climb and **E** to detach.
- The update revises the crosshair, aiming and reload poses, weapon cycling, ammo display and backpack interactions. It also changes loading artwork scaling and pause menu placement.
- FlatXR advances past the VR motion warning and standing/seated setup automatically. The game includes spiders. Check the arachnophobia option in the game settings if needed.

![FlatXR key bindings panel with primary and alternate controls](docs/key-bindings.png)

*The key bindings panel rendered by the offline test app.*

## Before you install

Setup and the launcher check three game files against [the supported build](Supported-build.json). The executable hash starts with `c5d4ab74a0e82983`. If setup reports a mismatch, please include your build ID in a [compatibility report](https://github.com/jock1111/metro-awakening-flatxr/issues).

**Known limits** — Steam gameplay and a complete campaign playthrough still need verification. Some VR interactions can be awkward, and players have reported getting stuck at the top of the Mushroom Farm ladder.

## Install or update

1. Close Metro Awakening, extract the ZIP and run `Metro-Awakening-FlatXR-Setup-2026.12.12.exe`.
2. Select the folder containing `Impact` and `Impact.exe`. In Steam, use **Properties → Installed Files → Browse**.
3. Start your game client and sign in to the account that owns the game. Launch **Metro Awakening PC** and choose the voice language, or run `Play-FlatXR-English.cmd` in the game folder for English.
4. If you're updating from November, install in the same folder. Setup keeps your existing `FlatXR/flatxr.ini`. To switch from the old **Q** grab binding to **C** grab and **Q** medkit, open **Key Bindings → Restore Defaults → Apply**. Change individual keys instead if you want to keep your other shortcuts.

For a detected Steam installation, setup installs the [Steam App ID metadata](https://partner.steamgames.com/doc/api/steam_api) used by the custom launcher.

## Default controls

| Action | Key or mouse button |
| --- | --- |
| Move and look | WASD and mouse |
| Sprint / crouch / hop | Shift / Ctrl / Space |
| Interact / off-hand grab or release | E / C |
| Fire / aim / reload | Left click / right click / R |
| Weapon selector | Hold Tab, select with mouse or wheel, release Tab |
| Backpack / use selected item | I / E or left click |
| Flashlight / crank charger | Tap F / hold F |
| Draw or stow charger / crank | Tap Y / hold Y |
| Handgun / primary / grenade | 1 / 2 / 3 |
| Medkit | Q or 4. On ladders Q lets go. |
| Gas mask / filter / lighter | G / T / L or M |
| Holster / throw | H / middle click |
| Skip opening caption pages | Hold Space |
| Recenter view | Home |

In the key editor, Delete clears a shortcut and Esc cancels key capture. Other controls and view settings are in `FlatXR/flatxr.ini`.

## Repair, uninstall and feedback

Rerun setup to repair an installation. Uninstall through Windows Installed Apps or `FlatXR/setup/unins000.exe` to restore the original loader and settings for VR play. Backups are in `FlatXR/setup/original`. Recovered configuration edits are in `FlatXR/Recovered files`.

[Report a problem](https://github.com/jock1111/metro-awakening-flatxr/issues) with your Windows version, game build, installer result, chapter and the steps that triggered it. For Steam, include your Steam build ID.

FlatXR uses a custom OpenXR runtime and UE4SS. Third-party licenses and notices are included with the installer.
