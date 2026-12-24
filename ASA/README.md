# PatrolRepair (ASA)

An [AsaApi](https://github.com/bushome/AsaApi) plugin for ARK: Survival Ascended servers running Lost
Colony. It reports the state of the city patrols per patrol manager and, after each boot, removes what a
save load leaves broken, so the managers send out fresh mounted patrols.

## How it works

1. `PatrolRepair.Report` summarizes the last finished scan and starts a new one. Use `Report verbose` for manager details.
2. A scan looks at `ScanActorsPerTick` level actors per second, so a busy map takes a few seconds and no
   single tick does all the work.
3. Every living, unowned patrol creature is counted: **riders** (classes deriving from `RiderFamily`, the
   Thralls) and **mounts** (classes whose path contains `MountPathContains` or whose name ends with
   `MountClassEndsWith`). Each is grouped by the zone manager it is linked to. Garrison creatures of
   outposts (their `OwnerMission` is set) are counted on a separate line, and creatures without a manager
   link on another.
4. A rider counts as mounted when any of four links says so: its `MountedDino`, the actor it is attached
   to, a mount's passenger seats, or a mount's carried character. The line after each report says how many
   pairs each link found, and names any non-patrol classes riders are attached to.
5. Per manager the report shows riders (mounted / unmounted), unmounted riders that moved less than
   `StillDistance` since the previous scan, and mounts (ridden or not), next to the manager's own
   bookkeeping: `[linked count N, links M, reset version S/L]`. `linked count` is how many creatures the
   manager believes it has out, `links` how many it still holds a link to, and the reset version is the one
   stored in the save against the one this game build expects (the game resets patrols when they differ).
   Patrol managers also show their Blueprint's group bookkeeping, read by name from the class:
   `[groups small 8/8, medium 4/4, large 0/0 (at cap), group objects 0, saved S/M/L 8/4/0 (12 with no live
   member), validated, delay 0 s]`. The manager sends out a group of a size only while that size's count is
   below its cap, so `(at cap)` means it sends out nothing. The counts aren't saved: each load rebuilds them
   from the saved groups (`SavedGroups`, the only part kept in the save), and only a group breaking up lowers
   them. `group objects` is how many groups the manager holds in memory; `with no live member` counts saved
   groups no scanned creature belongs to. The log adds a `Saved patrol groups` section listing each saved
   group (`#id size members/latent live linked/anywhere`). If a field can't be found, the line says
   `groups not read` and why.
   - A `Patrol group objects` section lists each group object in memory with its own counts, which can
     differ from the saved entry: `#id size NumMembers/latent members listed/valid/awake nav N s`, then
     what keeps the game from breaking the group up. The game breaks up a group when no member has a
     target, its navigation time is at least 180 s old (or never set), its latent count is 0 and its awake
     members are at least its NumMembers; the group is only counted down if its id is in the saved groups
     with a latent count of 0. `blocked by nothing (should dissolve)` means none of these hold it.
   - A `Patrol spawn points of sizes below cap` section covers each manager that is below its cap on a
     size. Every spawn point of that size is put through the tests the game makes before it uses one: the
     game's own player, tame and structure distance checks, and no creature within 500 (small), 800
     (medium) or 1200 (large) units. Points marked `*` are still in the manager's remaining list; only
     those are tried until the list is empty. Only a scan started by `Report verbose` makes these tests, so after
     a boot or automatic scan the section is filled in the second time you run it. The manager line adds `spawn points S/M/L a/b/c`.
   - A `Patrol points` section lists each manager's patrol points: how many of their connections a new
     group of each size could start on (`free S/M/L`), and which group ids occupy the rest, each marked as
     a group object in memory, a saved group, both, or `unknown`. A new group starts only at a patrol point
     with a free connection, so `free S/M/L 0/0/0` means the manager can send nothing out even with
     usable spawn points.
   - Each patrol manager line ends with its spawn entries: the container class its Blueprint hands the
     game for a group of each size (`NPCSpawnEntriesGroupSmall/Medium/Large`), as
     `[spawn entries S/M/L A/B/C (class default)]` when all three match the class default, otherwise each
     size with `(default X)` where it differs. `none` means empty: a group sent out with no container
     has no members.
   - The game's `SpawnPatrolGroup` is hooked. The log shows the first three calls per manager per load
     (then every 100th): the group id, the container it got, where, and how many creatures it spawned.
     Each container's creature classes are listed once. A patrol manager loaded from a save can hand the
     game no container at all, so it keeps sending out groups with no members and the city stays empty.
     With `Spawning.RestoreSpawnEntries`, the manager's empty spawn entries are set from its class default
     (logged once per manager: `Spawn entries of ... were empty; set from the class default: ...`), and
     the call gets the container for its group's size. Its trace line then says `(restored)`.
   - Saved patrol groups with nothing left of them (no creature carries the group id, none waiting to be
     spawned again, no group object) still hold one of the manager's size slots, and nothing in the game
     ever frees them. On Lost Colony the game counts a group even when it spawns nothing (no player
     online); a save made then (a shutdown save, say) leaves a full set of empty groups, and after the
     restart every manager is at its cap and sends out no patrols. With `Spawning.DissolveOrphanGroups`,
     each scan dissolves them through the manager's own `OnGroupDissolved` and logs `Dissolved N saved
     patrol group(s) of ...` with the counts after. `Spawning.ScanAfterBootMinutes` runs one report-only
     scan after load so this happens without a command.
6. `PatrolRepair.Clean` plans from the last scan: everything that is not a mounted pair.
   - a manager's riders on foot and mounts nobody rides (`RemoveUnpaired`). A save load takes every rider
     off its mount; once a player is near only about a quarter get back on. The rest fill the manager's
     roster, so it never sends out new patrols.
   - riders and unridden mounts with no manager link (`RemoveUnlinked`). Every load leaves about 200 of
     these; nothing reclaims them.

   The managers refill with fresh mounted patrols within minutes, as long as their linked count isn't
   negative (`Clean.ResetNegativeLinkedCount` resets it). Mounted pairs and outpost garrisons are never
   removed.
7. `PatrolRepair.Clean confirm` queues the plan and removes `RemovalsPerTick` creatures per second. Each one
   is checked again just before: one that died, changed manager, got onto a mount or got a rider since the
   scan is left alone. `CleanAfterBootMinutes` runs one scan and clean that long after load;
   `AutoCleanMinutes` runs them on an interval. After a clean that removed something, one more report-only scan
   runs, because groups whose last creatures were removed still hold their slots (`Spawning.DissolveOrphanGroups`).
   If a scan or clean after boot fails, it is tried again a minute later, up to three attempts each.

Measured on a fresh save: before a restart, 388 mounted pairs and almost every mount ridden; after one
restart, with a player in the city, 95 pairs, about 280 empty mounts, about 1,200 riders on foot mostly
standing still, and 212 more riders without a manager link. The managers' `linked count` and `links` are 0
on a fresh save too, so the large negative counts on old saves do not matter. The game's own
`HandleResetPatrols`, called on a manager of an old save, changed nothing, so the plugin does not use it.

## Thrall gear and item skins

Patrol riders carry ordinary items with **official item skins** on them, and those skins are part of how the
Thralls look and fight. Seen on a Lost Colony test save (2026-11-23), logged as each item was rebuilt from the
save (`UPrimalItem.InventoryLoadedFromSaveGame`):

- Armor: `PrimalItemSkin_Thrall_T0_*` and `PrimalItemSkin_Thrall_T3_*` (shirt, shirt with cape, pants,
  gloves, boots) on hide, metal and arctic armor.
- Weapons: `PrimalItemSkin_Thrall_Sword_C`, `PrimalItemSkin_ThrallTekSword_C`, `PrimalItemSkin_Thrall_Whip_C`,
  `PrimalItemSkin_Thrall_MachinedSniper_C`, on normal and `_Cursed` weapons.

A weapon skin replaces the item's weapon class, so the rider spawns a Thrall weapon (`WeapSword_Cursed_Thrall_C`,
`WeapSword_Tek_Thrall_C`) rather than the plain one. Removing the skin from a Thrall's item would change its
weapon and look. Any plugin that strips or blocks item skins must leave NPC gear alone. CosmeticsDisabler does
this by team: it only strips items held by players or tribes (team 50000 and up), which skips the Thralls and
every other map's NPCs. This plugin never touches the riders' inventories.

## Build

**Shared API checkout (optional):** the project builds against `extern\AsaApi` by default. To build several plugins against one shared AsaApi checkout instead, set the MSBuild property `AsaApiDir` to that folder, for example in a `Directory.Build.props` placed above the repo; the submodule then doesn't need to be checked out.

Requirements: Visual Studio 2026 with the "Desktop development with C++" workload (v145 toolset), and Git.

AsaApi is a git submodule at `extern\AsaApi`. After cloning the repository:

```
git submodule update --init --recursive
```

1. Build `extern\AsaApi\AsaApi.sln` (**Release / x64**) so `AsaApi.lib` lands in `extern\AsaApi\out_lib\`,
   or copy `AsaApi.lib` there from the [AsaApi release](https://github.com/bushome/AsaApi/releases).
2. Open `PatrolRepair.sln`, select **Release / x64**, build.

`fmt` comes from vcpkg through the manifest in `vcpkg.json` (Visual Studio's bundled vcpkg; triplet
`x64-windows-static-md`).

The result is `out\PatrolRepair\`, containing `PatrolRepair.dll`, its `.pdb`, `PluginInfo.json`, `config.json`,
`config.commented.json` and `THIRD-PARTY-NOTICES.md`.

## Install

**VC++ runtime:** built with the v145 toolset (Visual Studio 2026) and `_DISABLE_CONSTEXPR_MUTEX_CONSTRUCTOR`, the same as AsaApi, so it also runs on servers with an older Visual C++ runtime. If the server crashes inside `std::mutex` or reports a missing `msvcp140.dll` entry point after installing, update the VC++ runtime DLLs in `ShooterGame\Binaries\Win64` (the latest files are in [ASABinaries](https://github.com/bushome/ASABinaries)) or install the current Visual C++ Redistributable (x64).

1. Copy the `out\PatrolRepair` folder to `ShooterGame\Binaries\Win64\ArkApi\Plugins\`. The folder and the DLL
   must keep the same name.
2. Start the server. It is only useful on Lost Colony; on other maps the report just finds no patrols.

## Using it

1. Run `PatrolRepair.Report` once to start the first scan, then again a few seconds later to see it.
2. Run `PatrolRepair.Report verbose` later to see which unmounted riders have stopped moving since the previous scan.
3. Compare a fresh save with one that has run for days. `Report verbose` writes the full manager report to the plugin log.
4. `PatrolRepair.Clean` to see what would go, `PatrolRepair.Clean confirm` to remove it,
   `PatrolRepair.Clean cancel` to stop a clean that is running. Try it on a copy of a save first.

## config.json

Comments are allowed. `configs\config.commented.json` has the same values with every setting explained.

| Setting | Default | Meaning |
|---|---|---|
| `General.Logging` | true | `false` turns off everything the plugin writes to the API log and the console, errors included. Commands still answer in chat and RCON. |
| `General.ScanActorsPerTick` | 5000 | Level actors a scan looks at per second. |
| `General.StillDistance` | 300 | Unreal units (300 = one foundation). An unmounted rider that moved less than this between two scans counts as not moving. |
| `General.ReportManagers` | 10 | Managers shown by `Report verbose`, most unmounted riders first. That command logs all managers. |
| `Patrols.RiderFamily` | `Thrall_Character_BP_Base_C` | Parent class of every patrol rider. |
| `Patrols.MountPathContains` | `/Thrall/Characters/RideableCreatures/` | Path part of patrol mount classes. |
| `Patrols.MountClassEndsWith` | `_Thrall_C` | Class name ending of the other patrol mounts (`Raptor_Character_BP_Thrall_C` and the like). |
| `Clean.RemovalsPerTick` | 10 | Creatures removed per second. |
| `Clean.RemoveUnlinked` | true | Remove riders and unridden mounts no patrol manager is linked to. |
| `Clean.RemoveUnpaired` | true | Remove patrol managers' riders on foot and mounts nobody rides. |
| `Clean.AutoCleanMinutes` | 0 | 0 = off; otherwise a scan and clean run on this interval, the first one interval after load. |
| `Clean.CleanAfterBootMinutes` | 10 | 0 = off; otherwise one scan and clean this many minutes after load. |
| `Clean.ResetNegativeLinkedCount` | true | After every scan, sets a patrol manager's linked count (`DirectLinkDinoCount`) back to 0 when it is below 0. A manager with a negative count sends out no patrols; this is what left the city empty. Counts of 0 or above are never touched. Each reset is logged. |
| `Spawning.RestoreSpawnEntries` | true | When a patrol manager sends out a group with no spawn entries container, its empty `NPCSpawnEntriesGroupSmall/Medium/Large` are set from the class default and the group gets the container for its size. Without it, such a manager's groups have no members. Each manager fixed is logged once. |
| `Spawning.DissolveOrphanGroups` | true | After every scan, dissolves saved patrol groups that have nothing left of them (no creature with the group id, none latent, no group object), through the manager's own `OnGroupDissolved`. These hold the manager's size slots for good; a full set of them keeps a manager from sending out patrols. Each manager fixed is logged. |
| `Spawning.ScanAfterBootMinutes` | 3 | Minutes after load for one report-only scan (no clean), so `DissolveOrphanGroups` runs without a command. 0 turns it off. |

## Commands

Admin console commands (`cheat PatrolRepair.Report`); all of them also work over RCON.

| Command | What it does |
|---|---|
| `PatrolRepair.Report` | Shows patrol and garrison counts from the last scan and starts a new scan. |
| `PatrolRepair.Report verbose` | Adds manager and link details and writes the full scan to the log. |
| `PatrolRepair.Clean [confirm\|cancel]` | Shows what a clean of the last scan would remove; `confirm` removes it (the scan must be at most 10 minutes old), `cancel` stops a running clean. |
| `PatrolRepair.ForceReset [confirm]` | Experimental. Shows how many patrol managers the last scan found; `confirm` sets each one's saved patrol reset version (`SaveForceResetPatrolsVersion`) to 0 so the game may reset their patrols on the next load. Takes effect only after `saveworld` and a restart. `count confirm` instead sets each manager's linked count (`DirectLinkDinoCount`) to 0 right away. Test on a copy of a save first. |
| `PatrolRepair.Reload` | Re-reads `config.json`. A broken file keeps the old settings and reports the error. |

## Tests

`tests\logic_tests.cpp` covers config parsing, the report and the clean plan. It needs no game and no Windows. From a Visual
Studio developer prompt in this folder:

```
cl /std:c++20 /EHsc /I extern\AsaApi\AsaApi\Core\Public /I src tests\logic_tests.cpp
logic_tests.exe configs\config.json --shipped
logic_tests.exe configs\config.commented.json --shipped
```

## Files

| File | Purpose |
|---|---|
| `src\Main.cpp` | Scan, manager bookkeeping, clean queue, commands. |
| `src\PatrolLogic.h` | Config parsing, report building and formatting, clean plan. No game dependencies. |
| `configs\config.json` | Default configuration. |
| `configs\config.commented.json` | The same configuration with every setting explained. Not read by the plugin. |
| `configs\PluginInfo.json` | Plugin metadata read by AsaApi. |
| `tests\logic_tests.cpp` | Stand-alone tests for `PatrolLogic.h` and the shipped config. |
| `vcpkg.json` | vcpkg manifest (fmt). |
| `extern\AsaApi` | AsaApi submodule the plugin builds against. |
