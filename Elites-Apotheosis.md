# Elites (Apotheosis)

With [Apotheosis](https://www.curseforge.com/minecraft/mc-mods/apotheosis) installed, renegades can be elites. The
integration is optional; nothing from Apotheosis is bundled.

## How a renegade becomes an elite

- **Augment:** Apotheosis' augment `random_affix_items` (`data/apotheosis/apothic_augments`, 12 % of monster spawns,
  not from (trial) spawners) gives a monster a random affix item. A renegade keeps its class gear instead: for each such
  item one of its own pieces gets affixes and that item's rarity (the piece in the same slot, otherwise another free
  piece). How often this happens is set through Apotheosis' own augment data; packs that add more augments with
  `random_affix_item` get elites with several upgraded pieces.
- **Elite set:** with `fullSetEliteChance` (see below) all worn pieces that can take affixes get affixes, all with the
  same rarity, rolled for the world tier like Apotheosis' own loot. It replaces the augment for that renegade, so no
  piece is upgraded twice. Elite sets are saved as `RenegadesElite.Set` in the entity NBT.
- **Rare items** get affixes like any other piece, unless their entry sets `"allow_affixes": false` (an augment then
  upgrades another piece). See [Equipment and drops](Equipment-and-Drops#rare-items).

## Title

An elite shows its rarity as a title, the whole name in the rarity's color: "Rare Warrior Renegade", with an elite set
"Rare Elite Warrior Renegade" (best rarity if several pieces were upgraded). The wording comes from the language keys
`entity.renegades.elite` and `entity.renegades.elite_set`; the rarity name from Apotheosis' `rarity.<id>` keys. It is
not a custom name, so elites despawn like other renegades and a name tag still wins.

## Drops

Upgraded pieces drop by the normal drop rules (chance, `requirePlayerKill`, 25–75 % durability) and keep their affixes
and rarity.

## Affix effects

Attribute affixes work for renegades like for players. Hit affixes trigger on melee hits, arrows and thrown knives;
projectile affixes on arrows (and on knives from the off-hand dagger). Spells do not trigger weapon affixes.

## Options

| Option (section `[elite]`) | Default | Effect |
|---|---|---|
| `apotheosisEliteGear` | `true` | Augment items upgrade the renegade's own pieces. If false, Apotheosis has no effect on renegade gear (and there are no elite sets). |
| `fullSetEliteChance` | `0.0` | Chance per spawn (not from (trial) spawners, only while a player is in the world) for an elite set. E.g. `0.02` = 2 %. |

## Debug command

`/renegades spawnelite <class> <rarity> [set]` spawns a renegade like a spawn egg and makes it an elite with that
rarity (one piece, or with `set` all pieces). `/renegades reequip` rolls new gear and removes the elite state. See
[[Commands]].
