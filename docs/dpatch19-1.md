# DyeCOOPIV — DPatch19.1

Install the upstream GTA IV Co-op base installer first. Close the game and replace `plugins/iv-coop.asi` on both PCs. Keep your existing INI and saves.

The stock food counter and gun shop scripts now always run locally and are excluded from host story replication, irrespective of the user's script list. Normal shop prerequisites, opening conditions and funds still apply. If the burger seller is unavailable, the joiner can use **Multiplayer → Buy burger ($5)**. With health above 100 and below 200 this restores health to 200 and charges the local wallet only after health increases. It cannot revive a dead player or charge for a meal at full health.

Partner markers are checked twice per second while a remote participant's puppet exists. A deleted or incorrectly bound marker is reacquired; an unintentionally hidden one is shown again if partner blips are enabled. This does not override intentional hiding of the whole HUD. Game behavior still requires two-PC testing.
