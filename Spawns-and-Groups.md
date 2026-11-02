# Spawns and groups

## Natural spawns

Renegades do not use the vanilla monster spawning (whose mob cap is usually full). They have their own spawn timer:
every `spawnIntervalSeconds` each player gets one attempt that succeeds with `spawnChance`. A successful attempt looks
for a free spot with solid ground `minDistance`–`maxDistance` blocks around the player, on the surface or (with
`allowUnderground`) in a cave, picks a spawn group (see below) whose leader may spawn in that biome, and spawns it as a
natural spawn. No attempts on Peaceful, with `doMobSpawning` off or for spectators.

With the defaults (one attempt per minute, chance 0.03) that is about 1.8 spawns per hour and player.

### Biomes per class

Which biomes a class may spawn in is set by the biome tag `#renegades:spawns/<class>`, e.g. `#renegades:spawns/warrior`
(default: `#minecraft:is_overworld`, `#minecraft:is_nether`, `#minecraft:is_end`). Override the tag in a datapack to
change it. Entities of other mods used as leaders use `#renegades:spawns/<namespace>/<path>`.

```json
// data/renegades/tags/worldgen/biome/spawns/warrior.json – warriors only in the Overworld
{ "replace": true, "values": [ "#minecraft:is_overworld" ] }
```

### Options

In `[spawns]` of `renegades-server.toml` (see [[Configuration]]):

| Option | Default | Effect |
|---|---|---|
| `spawnIntervalSeconds` | `60` | Seconds between two attempts per player. |
| `spawnChance` | `0.03` | Chance per attempt (60 attempts per hour × 0.03 ≈ 1.8 spawns per hour and player). |
| `minDistance` / `maxDistance` | `24` / `64` | Horizontal distance from the player in blocks. |
| `allowUnderground` | `true` | Half of the attempts look for a cave spot within 32 blocks of the player's height. |
| `requireDarkness` | `false` | `true` uses the normal monster light rules. |
| `maxNearby` | `3` | No spawn (and no further group members) if this many renegades are within `capRadius` of the spawn position or of the nearest player. |
| `capRadius` | `128` | Radius in blocks for `maxNearby`. |
| `persistentNaturalSpawns` | `true` | Renegades from natural spawns, spawn eggs and commands never despawn. Renegades from (trial) spawners always despawn like monsters. |
| `noSpawnInColonies` | `true` | With MineColonies installed: no natural spawns (leaders and group members) inside a colony. Spawn eggs, spawners and commands are not affected. |

## Spawn groups

When a renegade spawns naturally, it can bring company. Templates live in
`data/<namespace>/renegades/spawn_groups/<any path>.json`, one template per file. The file id (e.g.
`renegades:warrior_pair`) is the template id. A file at the same path in a higher datapack replaces the bundled one,
`neoforge:conditions` are supported, and invalid files are skipped with a warning in the log.

```json
{
  "leader": "renegades:warrior",
  "weight": 2,
  "conditions": { "dimensions": ["minecraft:overworld"], "min_distance": 500 },
  "members": [
    { "entity": "renegades:warrior", "min": 1, "max": 1 }
  ]
}
```

| Field | Meaning |
|---|---|
| `leader` | The mob whose natural spawn can create this group. |
| `weight` | Default `1`; must be greater than 0. |
| `conditions` | Optional; same conditions as in [equipment pools](Equipment-and-Drops#conditions), checked at the leader's position. |
| `members` | Optional; `entity`, `min` (default `1`) and `max` (default `min`) per member type. No members = the leader spawns alone. |

### How a group is picked

The spawn timer picks a template by weight among all templates whose leader may spawn in the biome and whose
conditions match; that decides which class spawns. The spawned leader then picks its final template among its own
templates, now with its mob level known (none matching = alone). Members spawn on free ground next to the leader, roll
their own equipment and never start a group of their own; members that do not fit (no valid spot, `maxNearby`
reached) are left out. Spawn eggs always spawn a single renegade.

### Group behavior

All members share a group id: if a player attacks one, the members within 32 blocks attack that player; without a
target, members walk back to the group when they are more than 12 blocks away.

### Bundled groups

| Template | Leader + members | Weight | Needs |
|---|---|---|---|
| `warrior_solo` | warrior | 8 | – |
| `warrior_pair` | warrior + warrior | 2 | – |
| `rogue_solo` | rogue | 6 | – |
| `warrior_rogue` | warrior + rogue | 2 | – |
| `paladin_solo` | paladin | 5 | – |
| `paladin_warrior` | paladin + warrior | 2 | – |
| `archer_solo` | archer | 5 | – |
| `warrior_archer` | warrior + archer | 2 | – |
| `paladin_archer` | paladin + archer | 1 | – |
| `wizard_solo` | wizard | 4 | – |
| `warrior_wizard` | warrior + wizard | 2 | – |
| `paladin_wizard` | paladin + wizard | 1 | – |
| `priest_solo` | priest | 2 | – |
| `warrior_priest` | warrior + priest | 3 | – |
| `paladin_priest` | paladin + priest | 2 | – |
| `warrior_archer_priest` | warrior + priest + archer | 1 | – |
| `elemental_wizard_solo` | elemental wizard | 3 | Elemental Wizards RPG |
| `warrior_elemental_wizard` | warrior + elemental wizard | 2 | Elemental Wizards RPG |
| `paladin_elemental_wizard` | paladin + elemental wizard | 1 | Elemental Wizards RPG |
| `berserker_solo` | berserker | 4 | Berserker RPG |
| `berserker_pair` | berserker + berserker | 1 | Berserker RPG |
| `warrior_berserker` | warrior + berserker | 2 | Berserker RPG |
| `berserker_priest` | berserker + priest | 1 | Berserker RPG |
| `bard_solo` | bard | 1 | Bards RPG |
| `warrior_bard` | warrior + bard | 3 | Bards RPG |
| `paladin_bard` | paladin + bard | 2 | Bards RPG |
| `berserker_bard` | berserker + bard | 1 | Bards RPG and Berserker RPG |
| `forcemaster_solo` | forcemaster | 4 | Forcemaster RPG |
| `forcemaster_pair` | forcemaster + forcemaster | 1 | Forcemaster RPG |
| `forcemaster_priest` | forcemaster + priest | 1 | Forcemaster RPG |

The six original classes have a total weight of 48. The class mods add their groups on top: the elemental wizard (6)
is about as common as the wizard; the berserker (8 of 62 with Berserker RPG) about as often as the wizard (7); the bard
(7 of 69 with Bards RPG) rarely spawns alone, as a supporter; the forcemaster (6 of 75) a bit rarer than the berserker.
The spawn timer still makes one attempt per interval, so the total spawn rate stays the same. `warrior_archer_priest`
only spawns complete with `maxNearby` 3 when no other renegade is near; otherwise the archer is left out first.

## Despawning

With `persistentNaturalSpawns = true` (default), renegades from natural spawns, spawn eggs and commands never despawn.
Renegades from (trial) spawners always despawn like monsters. Elites do not get a custom name, so they follow the same
rules.

## MineColonies

With MineColonies installed and `noSpawnInColonies = true` (default), renegades never spawn naturally inside a colony –
neither leaders nor group members. Spawn eggs, spawners and commands are not affected. `/renegades stats` counts
positions that were rejected because they were in a colony.

## Debug commands

`/renegades groups <leader>` lists the templates, `/renegades spawngroup <id>` spawns one at your position like a
natural spawn, `/renegades nearby` lists the renegades within `capRadius` with group, spawn type, persistence, health,
attack damage, invisibility and the combat state, `/renegades stats [reset]` shows the spawn timer's attempts, failures
by reason and spawns since server start. See [[Commands]].
