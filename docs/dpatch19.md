# DyeCOOPIV — DPatch19 test build (protocol 21)

Install the [original GTA IV Co-op installer](https://github.com/DanOSG/iv-coop/releases) first. DyeCOOPIV is a patch on top, not a standalone installer. Close the game on all PCs, back up and replace `plugins/iv-coop.asi`. Keep your saves and INI. All peers need this build.

- The ambient budget increases from 32 to 48 peds, including up to 24 ordinary walkers instead of eight. Publication still checks the exact host handle on the following frame; native pool reserves remain enabled. The cap is not a guaranteed on-screen count.
- The host can dispatch one shared foot officer targeting each wanted cooperative client, independently of the host's own wanted level. The target must have a live host-side replica and a safe spawn point 15–60 m away. Dispatch retries rather than placing an officer at invalid coordinates. This is not a guarantee of streamed navigation anywhere on the map or a full vehicle/air dispatch system.
- Crewed helicopters and boats are no longer rejected by ambient traffic's road-model filter. They use shared vehicle IDs and existing transform, crew and seat replication. There is no separate rotor, wave or flight simulation protocol.
- On a dead-to-alive player snapshot transition, discard pre-respawn poses. A reordered death packet must not put a hospital respawn back in the old corpse pose.

In the DPatch18 captures, both processes survived the final disconnect. The client's player-state stream stopped and the connection was lost; the exact relay/network cause was not recorded. A separate host crash was a null read during ped rendering at cutscene FAU1_A (`faustin1`). The offending actor is unknown. This release does not claim to fix those crashes or transport loss.

Suggested two-PC check: separate the players, leave the host at zero stars, give the client wanted stars and check for the same officer on both machines. Compare a moving helicopter and boat, pilot/driver and seat changes. Die and respawn at the hospital. Save both logs with the local time of any discrepancy. These gameplay checks are not part of offline verification.
