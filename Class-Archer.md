# Archer

A ranged fighter that is always available. 40 health, 4 attack damage, speed 0.28, no knockback resistance.

## Behavior

- Fights with a bow or a crossbow and keeps 8–13 blocks from its target. With a bow it stands turned sideways, bow arm
  towards the target; with a crossbow it holds it with both hands.
- Standing still, it shoots **aimed shots** and **four-arrow volleys**.
- When the target gets too close, too far or out of sight, or an ally stands in the line of fire, it runs to a new
  firing position with a clear view (circling around the target instead of past it), snap-shooting and throwing traps
  on the way.
- When the target lowers its guard (stops attacking, lands, drinks or eats, is low on health, or stands near a trap),
  it shoots faster.
- If the target gets right next to it, it **shoves** it away.

**Shots** work like those of skeletons (bow) and pillagers (crossbow): the arrow comes from the held weapon, so its
enchantments (Power, Flame, Punch, Multishot, Piercing; Quick Charge shortens the shot cooldowns) apply; arrows cannot
be picked up, a shield blocks them, and mob-level projectile bonuses (e.g. Dynamic Difficulty) apply. Shots need line
of sight but no height limit, so a target on a pillar is still shot at. Arrows of renegades fly through allies and
bystanders. `damageMultiplier` in `[strength]` also scales its arrows.

**Traps** (three per throw, `enableTraps` in `[combat]`, default `true`) arm after 2 seconds and go off when an enemy
comes within 2 blocks: radius 2.5 and 3 blocks high, attack damage × 1.5. They vanish after 8 seconds or when the
archer dies, are not saved and drop nothing.

## Countering it

- Close the distance quickly or use cover – it needs line of sight.
- A shield blocks its arrows.
- Do not stand near its traps; they arm after 2 seconds.

## Gear

| Tier | Without class mods | With Archers |
|---|---|---|
| 1 (up to 1500 blocks) | leather, bow or crossbow | archer armor, composite longbow or crossbow |
| 2 (1500–4000 blocks, Nether) | chainmail, bow or crossbow | ranger armor, royal longbow, mechanic shortbow, heavy or rapid crossbow |
| 3 (beyond 4000 blocks, End) | iron, bow or crossbow | netherite ranger armor, netherite longbow, shortbow, heavy or rapid crossbow |

With Archers Expansion, the tundra hunter, war archer and deadeye sets are added in tiers 2 and 3 (netherite versions
in tier 3). Details: [Equipment and drops](Equipment-and-Drops).

**Uniques** (with Arsenal and Archers): unique longbows replace a royal/netherite longbow, unique heavy crossbows a
(netherite) heavy crossbow, 0.5 % per entry. Short bows and rapid crossbows have no unique.

## Config

`enableTraps` in `[combat]`. No caster_visuals keys.
