# DyeCOOPIV — DPatch18

**Install the [original GTA IV Co-op installer](https://github.com/DanOSG/iv-coop/releases) first. DyeCOOPIV patches currently install on top of that installation; they are not standalone installers.**

Use GTA IV: The Complete Edition 1.2.0.59 on Windows. Once the original mod is installed, close the game on every PC. Back up `plugins/iv-coop.asi` and replace it with the file of the same name from the [DPatch18 ZIP](https://github.com/dyeness/DyeCOOPIV/releases/tag/dpatch18). Keep your existing INI files and saves. If the base mod is already installed, you do not need to reinstall it for this update. All players need DPatch18 (protocol 20).

## Changes

- Shared vehicles enter network range at 320 m and leave at 400 m. The host can choose 20, 32, 40, 48 or 64 ambient vehicles under **Multiplayer → Co-op Settings → Traffic cap**. The default is 40, including eight police slots. This does not force the game to generate distant traffic.
- Up to eight ordinary pedestrians can share network identities within a budget of 32 ambient NPCs. Hits on shared pedestrians and collisions involving shared vehicles use locally observed damage instead of requiring a second contact on the host. A three-second handoff window handles delayed vehicle hits after a driver change; it does not recover events after a full disconnect.
- Use **Multiplayer → Character → Model**, then **Save**, to choose a supported NPC model or the protagonist (Niko in the base game). Local model swaps preserve weapon slots, ammo, clip counts and the selected weapon. Clothing shops and wardrobe scripts run locally.

## Verification and limitations

The x86 plugin built successfully, the replication policy tests passed, and the archive and debug symbols were verified. Two-PC sessions have still shown missing police, connection loss and cutscene crashes under investigation. The release does not guarantee campaign completion or a particular frame rate.
