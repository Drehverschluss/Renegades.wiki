# Paladin

A heavy tank that is always available. 75 health, 6 attack damage, speed 0.23, knockback resistance 0.6.

## Behavior

Advances slowly and heavily:

- a wide overhead swing, a shoulder check up close and a ground slam;
- a **whirlwind spin** that hits everything around it several times;
- a **leap** at targets 6–14 blocks away that lands with a ground impact (radius 6 and 3 blocks high, attack damage
  × 1.0). It only leaps to safe spots: at most 1.5 blocks higher or lower, no block in the way of the arc (walls,
  ceilings), solid ground under the whole path, no water or lava (`enableLeap` in `[combat]`, default `true`).
- **Brace:** after a heavy hit (8+ damage), and once when its health drops below 40 %, it braces for 2.5 seconds
  (`enableBrace`, default `true`). With a shield in the off hand it raises it and blocks like a player (only hits from
  the front; an axe disables the shield for 5 seconds and ends the brace), without one it takes half damage. While
  bracing it is hardly pushed back.
- **Last stand:** below 20 % health no more bracing, it gets faster, and its big attacks are ready again at once.

Its equipment is either a two-handed weapon or a one-handed weapon with a shield.

## Countering it

- Get behind it or use an axe while it braces with a shield.
- Keep moving when it is 6–14 blocks away: the leap lands with an area impact.
- Save burst damage for the last stand below 20 %.

## Gear

| Tier | Without class mods | With Paladins & Priests |
|---|---|---|
| 1 (up to 1500 blocks) | chainmail; iron axe, or iron sword + shield | paladin armor; iron claymore or great hammer, or iron mace + iron kite shield |
| 2 (1500–4000 blocks, Nether) | iron; iron/diamond axe, or iron/diamond sword + shield | crusader armor; diamond claymore or great hammer, or diamond mace + kite shield |
| 3 (beyond 4000 blocks, End) | diamond; diamond axe, or diamond sword + shield | netherite crusader armor; netherite claymore or great hammer, or netherite mace + kite shield |

Details: [Equipment and drops](Equipment-and-Drops).

**Uniques** (with Arsenal and Paladins & Priests): unique claymores and hammers replace a diamond/netherite claymore or
great hammer (0.25 % per entry); unique maces and shields replace a diamond/netherite mace or kite shield (0.125 % per
entry, two rolls).

## Config

`enableLeap`, `enableBrace` in `[combat]`. No caster_visuals keys.
