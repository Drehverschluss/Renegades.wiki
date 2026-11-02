# Equipment and drops

What a renegade wears is defined by datapacks, not by code. Equipment is chosen when the mob spawns naturally, from a
spawn egg or spawner, or via `/summon` without NBT (`/summon` with NBT keeps vanilla behavior: no equipment is chosen).

## Equipment pools

Files live in `data/<namespace>/renegades/equipment_pools/<any path>.json`; each file belongs to one mob. All files
for the same mob are merged, and a file at the same path in a higher datapack replaces the one below (e.g. to override
the bundled data in `data/renegades/renegades/equipment_pools/warrior/`). `/reload` applies changes.

```json
{
  "neoforge:conditions": [{ "type": "neoforge:mod_loaded", "modid": "rogues" }],
  "entity": "renegades:warrior",
  "fallback": false,
  "entries": [
    {
      "id": "rogues_tier1",
      "weight": 10,
      "conditions": {
        "dimensions": ["minecraft:overworld"],
        "min_distance": 0,
        "max_distance": 1500,
        "min_y": -64,
        "max_y": 320,
        "min_level": 1,
        "max_level": 44
      },
      "equipment": {
        "head": "rogues:warrior_armor_head",
        "chest": "rogues:warrior_armor_chest",
        "legs": "rogues:warrior_armor_legs",
        "feet": "rogues:warrior_armor_feet",
        "mainhand": ["rogues:iron_double_axe", "rogues:iron_glaive"],
        "offhand": "#c:tools/shield"
      }
    }
  ]
}
```

| Field | Meaning |
|---|---|
| `neoforge:conditions` | Optional; standard NeoForge load conditions. The whole file is skipped if they fail. |
| `entity` | The mob this file is for. |
| `fallback` | Default `false`. Fallback entries are only used if no regular entry matches. |
| `entries` | On spawn, one entry is picked as a whole (weighted) from all matching regular entries, otherwise from the matching fallback entries. If nothing matches, the mob spawns without equipment. |
| `entries[].id` | Name for logs and debug commands. |
| `entries[].weight` | Default `1`. |
| `entries[].conditions` | See below. |
| `entries[].equipment` | Slots `head`, `chest`, `legs`, `feet`, `mainhand`, `offhand`. A value is an item id, a `#tag` (random item of the tag), an item object (see below) or a list of these (one is picked at random). Missing slots stay empty. |
| `entries[].variant` | Optional; a class variant the mob takes when this entry is chosen (wizard: `fire`, `frost`, `arcane`; elemental wizard: `aqua`, `terra`, `wind`; bard: `battle`, `guardian`). Without it, or with an unknown value, the variant is random. Other classes ignore it. |

Invalid files or entries (broken JSON, unknown items, empty tags) are skipped with a warning in the log.

### Conditions

All optional; all given ones must match; ranges are inclusive.

| Condition | Meaning |
|---|---|
| `dimensions` | List of dimension ids. |
| `min_distance` / `max_distance` | Horizontal distance in blocks from the world spawn. |
| `min_y` / `max_y` | Height of the spawn position. |
| `min_level` / `max_level` | Mob level; needs a level source (see below). |

**Mob levels:** `min_level` / `max_level` need a level source. With [Dynamic Difficulty](https://github.com/muon-rw/Dynamic-Difficulty)
installed, the mob's level is used and the chosen set matches the level the mob ends up with. Without a level source,
level conditions are ignored.

### Item objects

An item object adds enchantments to an item or tag:

```json
"mainhand": [
  { "item": "minecraft:diamond_sword", "enchantments": { "minecraft:sharpness": 3 } },
  { "item": "minecraft:bow", "enchant_with_levels": { "min": 15, "max": 25 } }
]
```

| Field | Meaning |
|---|---|
| `item` | Item id or `#tag`. |
| `enchantments` | Optional; fixed enchantments with their levels. |
| `enchant_with_levels` | Optional; random enchantments like an enchanting table with a level between `min` and `max` (applied first; fixed enchantments are added on top). |

Unknown enchantment ids are ignored with a warning in the log; the rest of the entry stays valid.

## Bundled gear and tiers

Each class has a **vanilla fallback** pool by distance only, valid in every dimension, and – for the classes with a
class mod – pools with the **class sets in three tiers**. The bundled files are in
`data/renegades/renegades/equipment_pools/` in one folder per class: `warrior/`, `rogue/`, `paladin/`, `archer/`,
`wizard/`, `priest/`, `elemental_wizard/`, `berserker/`, `bard/` and `forcemaster/`.

| Tier | Vanilla fallback (all dimensions) | Class sets |
|---|---|---|
| 1 | up to 1500 blocks from the world spawn | Overworld, up to 1500 blocks |
| 2 | 1500–4000 blocks | Overworld 1500–4000 blocks, and always in the Nether |
| 3 | beyond 4000 blocks | Overworld beyond 4000 blocks, and always in the End |

In the vanilla fallback, weapons of the middle tier get random enchantments of level 5–15, those of the far tier of
level 15–25 (for the priest, whose hoe does nothing in combat, the chest piece instead). The gear per class and tier is
listed on each class page ([[Classes]]):

- warrior with Rogues & Warriors: warrior / berserker / netherite berserker armor with double axes or glaives;
- rogue with Rogues & Warriors: rogue / assassin / netherite assassin armor with a dagger or sickle and a dagger in the
  off hand;
- paladin with Paladins & Priests: paladin / crusader / netherite crusader armor with a claymore or great hammer, or a
  mace with a kite shield;
- archer with Archers: archer / ranger / netherite ranger armor with the bows or crossbows of the tier, plus, with
  Archers Expansion, the tundra hunter, war archer and deadeye sets in tiers 2 and 3;
- wizard with Wizards: wizard robe with a novice wand or wizard staff (random variant), then the fire, frost or arcane
  robes with the wand and staff of their school, then the netherite versions;
- priest with Paladins & Priests: priest robe with an acolyte wand, holy wand or holy staff, then the prior robe with a
  diamond holy wand or staff, then the netherite versions;
- elemental wizard, berserker, bard and forcemaster with their class mods (see their pages); without the mod only a
  plain leather fallback for renegades saved earlier.

**Debug commands** (permission level 2): `/renegades pools <entity>` lists the loaded entries, `/renegades reequip
<targets>` rolls the equipment again at the mob's current position and shows which entry was chosen and why.

## Drop rules

Configured in `[drops]` of the server config (see [[Configuration]]).

| Option | Default | Effect |
|---|---|---|
| `armorDropChance` | `1.0` | Chance for each armor piece to drop. |
| `weaponDropChance` | `1.0` | Chance for each held item (main and off hand) to drop. |
| `requirePlayerKill` | `true` | Equipment only drops if a player killed the mob or hit it shortly before. |
| `dropDurabilityMin` / `dropDurabilityMax` | `0.25` / `0.75` | Each dropped item with durability keeps a random share of its max durability in this range (rolled per item; wear from the fight does not matter). Items without durability or unbreakable items are unchanged; nothing drops broken. `1.0` / `1.0` drops everything undamaged. |
| `rareItemChanceMultiplier` | `1.0` | Multiplies the chance of every rare item (see below). `0` = no rare items, `100` = for testing. |

Items with Curse of Vanishing (or any `prevent_equipment_drop` effect) never drop; Looting raises the chance like for
vanilla mob equipment. The regular loot tables (`renegades:entities/<class>`) are empty by default and can be filled
by datapacks.

## Rare items

Very rarely, a renegade wears a special item (e.g. a unique weapon) instead of one piece of its pool equipment. It is
rolled right after the pool set on spawn (all spawn types) and on `/renegades reequip`, and drops like the rest of the
equipment (drop rules above). One entry per file in `data/<namespace>/renegades/rare_items/<name>.json`; a file with
the same path in a later datapack replaces it (e.g. `"chance": 0.0` switches an entry off). `neoforge:conditions` are
supported; items of mods that are not installed are left out, and an entry without any item left is dropped.

```json
{
  "neoforge:conditions": [{"type": "neoforge:mod_loaded", "modid": "arsenal"}],
  "entity": "renegades:rogue",
  "slot": "mainhand",
  "chance": 0.00125,
  "items": ["arsenal:unique_dagger_1", "arsenal:unique_dagger_2", "arsenal:unique_dagger_sw"],
  "replaces": "#renegades:rare_replace/dagger_t2_t3",
  "conditions": {"dimensions": ["minecraft:overworld"]},
  "allow_affixes": true
}
```

| Field | Meaning |
|---|---|
| `entity` | One id or a list. |
| `slot` | `mainhand`, `offhand`, `head`, `chest`, `legs` or `feet`. |
| `chance` | Per spawn, multiplied by `rareItemChanceMultiplier`. Every matching entry is rolled once; at most one rare item per slot. Empty slots are never filled. |
| `items` | An item, `#tag`, list or object like in the equipment pools (`item`, `enchantments`, `enchant_with_levels`). |
| `replaces` | Optional; only replaces a worn piece that matches (item, list or `#tag`); without it, any worn piece in the slot. This keeps the class working (a unique claymore only replaces a claymore, never the mace of the shield set) and ties the rarity to the pool tier. |
| `conditions` | Optional; like in the equipment pools. |
| `allow_affixes` | Optional, default `true`. With Apotheosis, rare items get affixes like any other piece of an elite; `false` = never (an augment then upgrades another piece). |

### Bundled rare items

Included only with Arsenal from the RPG Series and the class mod; for the Elemental Wizard instead with the mod that the
class mod needs for the staff (see the table). The uniques replace the tier 2-3 weapon of the same type (tags
`renegades:rare_replace/*`), so about 1 in 400 renegades with tier 2-3 gear carries one:

| Class | Unique | Replaces | Chance per entry |
|---|---|---|---|
| Warrior | double axe, glaive | diamond/netherite double axe, glaive | 0.25 % |
| Rogue | dagger (main and off hand), sickle | diamond/netherite dagger, sickle | 0.125 % (two rolls per rogue) |
| Paladin | claymore, hammer | diamond/netherite claymore, great hammer | 0.25 % |
| Paladin | mace, shield | diamond/netherite mace, kite shield | 0.125 % (two rolls) |
| Archer | longbow, heavy crossbow | royal/netherite longbow, (netherite) heavy crossbow | 0.5 % (short bows and rapid crossbows have no unique) |
| Wizard | damage staffs with the variant's school | fire/frost/arcane staff (not wands) | 0.5 % |
| Priest | healing staffs | diamond/netherite holy staff (not wands) | 0.5 % |
| Elemental Wizard | Crystal Aqua / Ruby Terra / Aeternium Wind staff of its element (Elemental Wizards RPG registers them only with Better End / Better Nether / Better End), or the Valkyrie Elementalist Staff (only with Aether) | aqua/terra/wind staff of tier 2-3 (not wands) | 0.5 % |
| Berserker | unique berserker axes 1 and 2 (Berserker RPG, need Arsenal too) | diamond/netherite berserker axe | 0.25 % |
| Bard | unique lutes (battle) and lyres (guardian) (Bards RPG, need Arsenal too) | diamond/netherite lute or lyre | 0.5 % |
| Forcemaster | unique knuckles 1 and 2 (Forcemaster RPG, need Arsenal too), main hand only | diamond/netherite knuckle | 0.25 % |

**Debug command:** `/renegades rareitems` lists the loaded entries per class (slot, chance, items, replaces).
