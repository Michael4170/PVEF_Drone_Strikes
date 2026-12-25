# PVEF - Drone Strikes: configuration

PVEF - Drone Strikes is an add-on for [PVE Framework (PVEF)](https://reforger.armaplatform.com/workshop/6A22BCD5749BFA2B-PVEFramework-PVEFCore). It sends enemy FPV drones after your players.

Every setting lives in one JSON file on the server. Players don't need to change anything.

- [Where the file is](#where-the-file-is)
- [Editing it](#editing-it)
- [Default config](#default-config)
- [Settings](#settings)
- [Scaling with player count](#scaling-with-player-count)
- [Safe zones](#safe-zones)
- [Test mode](#test-mode)
- [Example setups](#example-setups)
- [Troubleshooting](#troubleshooting)

## Where the file is

The mod creates the file the first time a round starts:

```
$profile:PVEF_DroneStrikes/config.json
```

`$profile:` is the game's profile folder:

| Running on | Location |
|---|---|
| Dedicated server | `<folder given to -profile>/profile/PVEF_DroneStrikes/config.json` |
| Workbench | `Documents/My Games/ArmaReforgerWorkbench/profile/PVEF_DroneStrikes/config.json` |

## Editing it

1. Start a round once so the file is created.
2. Change the values you want and save.
3. Restart the server.

- **Your file is never overwritten**, including when the mod updates.
- **You can leave settings out.** Anything missing uses its default.
- **Out-of-range numbers are corrected** to the limits listed below. The file itself isn't changed.
- **If the file has a typo** and can't be read, the mod runs on the defaults for that session and says so in the log.
- JSON doesn't allow comments or a comma after the last item.

## Default config

```json
{
  "enabled": true,
  "verboseLogging": false,
  "testMode": false,
  "playerFaction": "US",
  "dronePrefab": "{BA33C38A7715DBF8}Prefabs/Drones/PDS_StrikeDrone.et",
  "firstStrikeDelaySeconds": 900,
  "intervalTiers": [
    { "minPlayers": 0, "intervalSeconds": 1800 },
    { "minPlayers": 9, "intervalSeconds": 1200 },
    { "minPlayers": 21, "intervalSeconds": 900 },
    { "minPlayers": 36, "intervalSeconds": 600 }
  ],
  "intervalJitterSeconds": 300,
  "retrySeconds": 60,
  "minPlayersOnline": 1,
  "skipAboveGroundMeters": 25,
  "skipPlayersInVehicles": false,
  "safeZones": [],
  "protectMob": true,
  "mobSafeRadius": 300,
  "retargetRadius": 400,
  "spawnDistance": 700,
  "transitAltitude": 60,
  "transitSpeed": 18,
  "followRadius": 25,
  "followAltitude": 30,
  "followSpeed": 7,
  "followMinSeconds": 120,
  "followMaxSeconds": 180,
  "missMinMeters": 4,
  "missMaxMeters": 14,
  "directHitChancePct": 10,
  "diveSpeed": 22,
  "explodeWhenShotDown": true,
  "maxLifetimeSeconds": 600,
  "warnTitle": "Enemy drone",
  "warnText": "",
  "shotDownText": "",
  "announceRadius": 300
}
```

## Settings

Distances are in metres, times in seconds and speeds in metres per second.

### General

| Setting | Default | What it does |
|---|---|---|
| `enabled` | `true` | Turns the mod on or off. |
| `verboseLogging` | `false` | `false` keeps the log short. `true` adds every step the mod takes. See [Troubleshooting](#troubleshooting). |
| `testMode` | `false` | Fast timings for testing. See [Test mode](#test-mode). |
| `dronePrefab` | the mod's own drone | The drone to spawn. Only change it to a variant of `PDS_StrikeDrone.et`. A stock Realistic Combat Drones drone won't work. |

### Timing

Only one drone is up at a time across the whole server.

| Setting | Default | Limits | What it does |
|---|---|---|---|
| `firstStrikeDelaySeconds` | `900` | 0 or more | Wait after the round starts before the first drone. |
| `intervalTiers` | see below | | Wait between one drone finishing and the next launching, by how many players are online. See [Scaling with player count](#scaling-with-player-count). Shooting one down early doesn't cancel this wait. |
| `intervalJitterSeconds` | `300` | 0 or more | Random time added to or taken off each wait. It is capped at a sixth of the interval in use, so the defaults give 25 to 35 minutes at 30 minutes and 8 to 12 minutes at 10 minutes. |
| `retrySeconds` | `60` | 10 or more | How soon to check again when a drone is due but can't launch. |
| `minPlayersOnline` | `1` | 1 or more | Fewest players online, on any side, for a drone to launch. |

### Targets

The target is picked at random, with an equal chance for every player who qualifies. The same player can be picked twice in a row. Dead players are never picked.

| Setting | Default | Limits | What it does |
|---|---|---|---|
| `playerFaction` | `"US"` | | Faction key of the side being hunted. Use `""` to hunt every side. |
| `skipAboveGroundMeters` | `25` | 0 or more | Skips players higher than this above the ground, such as in helicopters. This also counts players on tall buildings. `0` turns the check off. |
| `skipPlayersInVehicles` | `false` | | `true` skips anyone sitting in a vehicle. |
| `safeZones` | `[]` | | Areas where players aren't picked. See [Safe zones](#safe-zones). |
| `protectMob` | `true` | | Makes the hunted side's MOB a safe zone, found automatically on every map. See [Safe zones](#safe-zones). |
| `mobSafeRadius` | `300` | 0 to 3000 | Size of the MOB safe zone. `0` turns it off. |
| `retargetRadius` | `400` | 0 or more | If the target dies, leaves or stops qualifying before the dive, the drone switches to the nearest player who qualifies within this distance of it. If there is nobody, it flies off. `0` means it never switches. |

### Flight

| Setting | Default | Limits | What it does |
|---|---|---|---|
| `spawnDistance` | `700` | 150 to 3000 | How far from the target the drone appears, in a random direction. |
| `transitAltitude` | `60` | 15 to 300 | Height above the ground while flying in. |
| `transitSpeed` | `18` | 3 to 60 | Speed while flying in, and when catching up with a target that has got away from it. |
| `followRadius` | `25` | 5 to 200 | Size of the circle it flies around the target. |
| `followAltitude` | `30` | 10 to 200 | Height above the ground while circling. Lower is easier to see and hit. |
| `followSpeed` | `7` | 1 to 40 | Speed while circling. |
| `followMinSeconds` | `120` | 10 or more | Shortest time it circles before diving. |
| `followMaxSeconds` | `180` | `followMinSeconds` or more | Longest time it circles before diving. |
| `maxLifetimeSeconds` | `600` | 120 or more | Removes any drone still flying after this long. Raised automatically if it's too short for the flight in and the circling. |

### Strike

When the dive starts, the drone locks onto a point near where the target is standing. It doesn't steer after that, so a moving target is harder to hit. It explodes on the first thing it touches.

| Setting | Default | Limits | What it does |
|---|---|---|---|
| `missMinMeters` | `4` | 0 or more | Smallest distance the aim point is moved away from the target. |
| `missMaxMeters` | `14` | `missMinMeters` or more | Largest distance the aim point is moved away from the target. |
| `directHitChancePct` | `10` | 0 to 100 | Percentage of dives aimed straight at the target, ignoring the two settings above. |
| `diveSpeed` | `22` | 5 to 80 | Dive speed. Faster gives less time to get clear. |
| `explodeWhenShotDown` | `true` | | `true`: the warhead goes off in the air where the drone was hit. `false`: the drone falls and is removed. |

### On-screen messages

Both messages are off by default, so the rotor sound is the only warning. Add text to turn one on.

| Setting | Default | Limits | What it does |
|---|---|---|---|
| `warnText` | `""` | | Shown to the target when the drone starts circling them. |
| `shotDownText` | `""` | | Shown to players near the drone when it is shot down. |
| `warnTitle` | `"Enemy drone"` | | Title used on both messages. |
| `announceRadius` | `300` | 0 or more | How close a player must be to the drone to see `shotDownText`. |

## Scaling with player count

More players means drones come round more often. There is still only one drone in the air at a time.

The count is the number of players online on the hunted side (`playerFaction`), alive or dead. With `playerFaction` set to `""`, it counts every player.

```json
"intervalTiers": [
  { "minPlayers": 0, "intervalSeconds": 1800 },
  { "minPlayers": 9, "intervalSeconds": 1200 },
  { "minPlayers": 21, "intervalSeconds": 900 },
  { "minPlayers": 36, "intervalSeconds": 600 }
]
```

| Players on the hunted side | Wait between drones |
|---|---|
| 1 to 8 | 30 minutes |
| 9 to 20 | 20 minutes |
| 21 to 35 | 15 minutes |
| 36 or more | 10 minutes |

| Field | Limits | What it does |
|---|---|---|
| `minPlayers` | 0 or more | The tier applies once at least this many players are online. The highest tier reached is used. |
| `intervalSeconds` | 60 or more | Wait between drones at that player count. |

- **The count is checked all through the wait.** If players join and the wait drops from 30 to 20 minutes, a drone that has already waited 22 minutes launches straight away. If players leave, the wait gets longer.
- **The order of the tiers doesn't matter.** They are sorted by `minPlayers`.
- **For a fixed wait** whatever the player count, use one tier: `[{ "minPlayers": 0, "intervalSeconds": 1800 }]`.
- **If you leave `intervalTiers` out**, or your file is from before this setting existed, the tiers above are used. The old `intervalSeconds` setting is no longer read.

## Safe zones

Players inside a safe zone aren't picked. If a target enters one while being followed, the drone switches to someone else or flies off.

### The MOB

The MOB is a safe zone by default, with nothing to set up. The mod finds the hunted side's HQ on each map and protects everyone within `mobSafeRadius` (300 m) of it. The log shows where it found it:

```
[PVEF-DS]   MOB protection: 1 HQ(s) at [1634, 915], safe within 300 m.
```

If the log says `no player-side HQ found`, add your MOB to `safeZones` by hand. Set `protectMob` to `false` to let drones hunt players at the MOB.

### Your own zones

Add more zones, such as an airfield or a forward base, under `safeZones`. They work alongside the MOB.

```json
"safeZones": [
  { "name": "Main base", "x": 4500, "z": 7000, "radius": 400 },
  { "name": "Airfield", "x": 5100, "z": 3900, "radius": 300 }
]
```

| Field | What it does |
|---|---|
| `name` | A label for the log. |
| `x`, `z` | Centre of the zone in world coordinates. `x` is east-west and `z` is north-south. The coordinates above are only examples. |
| `radius` | Size of the zone in metres. Defaults to 300 if left out. |

A safe zone stops players being targeted. It doesn't block explosions, and it doesn't stop a drone that is already diving.

## Test mode

Set `"testMode": true` to see a drone quickly. It replaces these settings while it's on:

| Setting | Value in test mode |
|---|---|
| `firstStrikeDelaySeconds` | 60 |
| `intervalTiers` | one tier: 300 seconds at any player count |
| `intervalJitterSeconds` | 0 |
| `followMinSeconds` and `followMaxSeconds` | 30 |

Everything else in your file still applies, so you need to be on the hunted faction. **Turn it off before going live.** The log shows a warning while it's on.

## Example setups

Change these values in your file and leave the rest as they are.

**Easier:** more time to react and wider misses, with a warning on screen.

```json
"followMinSeconds": 180,
"followMaxSeconds": 240,
"missMinMeters": 8,
"missMaxMeters": 20,
"directHitChancePct": 0,
"warnText": "A drone is circling you. Shoot it down!"
```

**Harder:** less time to react, tighter misses and a faster dive.

```json
"followMinSeconds": 60,
"followMaxSeconds": 90,
"missMinMeters": 2,
"missMaxMeters": 8,
"directHitChancePct": 25,
"diveSpeed": 30
```

**More often:** every 20 minutes for a small group, down to every 6 minutes for a full server.

```json
"intervalTiers": [
  { "minPlayers": 0, "intervalSeconds": 1200 },
  { "minPlayers": 10, "intervalSeconds": 720 },
  { "minPlayers": 30, "intervalSeconds": 360 }
]
```

## Troubleshooting

Log lines from the mod start with `[PVEF-DS]`. The log is kept short: a few lines when the round starts, then one line when a drone launches and one when it ends.

```
[PVEF-DS] Loaded $profile:PVEF_DroneStrikes/config.json.
[PVEF-DS] Running. Hunting US. First drone in 900 s, then by players online: 0+ players 30.0 min, 9+ players 20.0 min, 21+ players 15.0 min, 36+ players 10.0 min.
[PVEF-DS] MOB protection: 1 HQ(s) at [1634, 915], safe within 300 m.
[PVEF-DS] Drone #1 launched at PlayerName (3).
[PVEF-DS] Drone struck 9 m from PlayerName (3).
```

| Log message | What it means |
|---|---|
| `Running. Hunting US...` | The mod started. The line shows the first delay and the player-count tiers. |
| `MOB protection: ... HQ(s) at ...` | Where the MOB safe zone is. |
| `no player-side HQ found` | The MOB couldn't be found on this map. Add it to `safeZones`. |
| `Drone #... launched at ...` | A drone is on its way to that player. |
| `Drone struck ... m from ...` | It reached the end of its dive. |
| `Drone shot down by ...` | A player shot it down. |
| `Drone breaking off: ...` | It lost its target and flew away. The reason follows. |
| `Disabled in config` | `enabled` is `false`. |
| `could not be parsed` | There's a typo in the file, often a missing comma or quote. The defaults are in use. |
| `dronePrefab ... does not load` | Check that Realistic Combat Drones is loaded and that `dronePrefab` is correct. |
| `TEST MODE is ON` | Test timings are in use. Turn `testMode` off before going live. |

### More detail

Set `"verboseLogging": true` to see everything the mod decides, for example:

| Log message | What it means |
|---|---|
| `Drone due but no eligible player ... Skipped: ...` | Nobody qualifies right now. Each player is listed with the reason, such as `in safe zone MOB (212 m from it, safe within 300 m)`. |
| `Next drone in about ... min` | When the next drone is due at the current player count. |
| `... hunted player(s) online - drones now every ... min` | The player count moved into another tier. |
| `Drone on ... following` / `Drone diving on ...` | The drone has started circling, or started its dive. |
| `No intervalTiers in the file` | Your file has no tiers, so the built-in ones are used. |

If a drone is due and nothing appears in the log, check that at least `minPlayersOnline` players are online, then turn on `verboseLogging` to see who is being skipped and why.
