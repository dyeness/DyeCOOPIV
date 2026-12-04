# DyeCOOPIV

Play GTA IV's story together on separate PCs. One player hosts their save; the others join the host's world. **DyeCOOPIV** is an independently maintained fork by [dyeness](https://github.com/dyeness) of [DanOSG's GTA IV Co-op](https://github.com/DanOSG/iv-coop). It has its own builds and release schedule. Changes offered upstream are proposals, not official upstream updates.

**[Download DPatch19.1](https://github.com/dyeness/DyeCOOPIV/releases/tag/dpatch19.1)** · [Patch notes](docs/dpatch19-1.md) · [Upstream project and base installer](https://github.com/DanOSG/iv-coop/releases)

**Install the [base mod with the original project's installer](https://github.com/DanOSG/iv-coop/releases) first. For now, DyeCOOPIV patches install on top of that installation; they are not standalone installers.**

## Install or update

1. Each player needs GTA IV: The Complete Edition **1.2.0.59** on Windows. If you haven't installed the base co-op mod and its ASI loader/FusionFix setup, install the upstream baseline first. The fork ZIP is a plugin update, not a standalone installer or a copy of the game.
2. Close GTA IV on **every PC**. Back up `plugins/iv-coop.asi` and replace it with the file of the same name from the DPatch19.1 ZIP. Keep your own saves and INI files. The plugin filename hasn't changed.
3. Restart the game. Use the in-game phone's **Multiplayer** menu to host or join. Use DPatch19.1 on both PCs; protocol **21** is incompatible with DPatch18.

## What's different in DPatch19.1

- **Local shops:** food and weapon shop scripts run locally. Joiners also have a **Buy burger ($5)** fallback in the phone menu.
- **Partner markers:** missing or hidden markers are repaired when partner blips are enabled and the remote character exists.
- **Included from [DPatch19](docs/dpatch19.md):** up to 24 ordinary walkers within a 48-NPC budget, an experimental foot officer targeting a wanted joiner, boat and helicopter eligibility for shared traffic, and a respawn interpolation fix.

## Earlier changes from DPatch18

- **Shared traffic:** cars enter network interest at 320 m and leave at 400 m. The host can choose **20, 32, 40, 48 or 64** ambient vehicles in `Multiplayer → Co-op Settings → Traffic cap` (default 40, including eight police slots). The engine still needs to load the vehicles; this is not a graphics draw-distance override.
- **Pedestrians and collisions:** up to eight ordinary walkers share identities within the 32-NPC ambient budget. Reported damage to a shared NPC or vehicle doesn't require a second hit on the host. A short ownership-handoff window handles delayed vehicle collisions.
- **Characters and inventory:** the host can select supported NPC models and the client can select the protagonist (Niko in the base game). Use `Multiplayer → Character → Model`, then Save. A local model swap preserves weapons and ammo. Clothing-store scripts remain local.

## Testing and known limits

DPatch18 was built and regression-tested offline and has since been used in two-PC sessions. Those sessions still show occasional missing police, connection loss and cutscene crashes under investigation. DPatch19.1 passed offline checks; the new police, air/water traffic, shopping and marker changes still need two-PC validation. Not every ambient entity is shared. No FPS or campaign-completion guarantee.

For fork-specific reports, include the build, episode, host/client roles, steps and timestamps from both PCs. Review logs for private information before sharing. Send upstream-specific reports to the [original tracker](https://github.com/DanOSG/iv-coop/issues).

DyeCOOPIV credits DanOSG and upstream contributors for the original mod. Neither this fork nor its maintenance updates are official releases of Rockstar Games, TJGM or FusionFix.
