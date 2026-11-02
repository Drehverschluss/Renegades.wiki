# Berserker

A relentless two-hander. **Requires [Berserker RPG](https://www.curseforge.com/minecraft/mc-mods/berserker-rpg)** (see
[Classes that need other mods](Classes#classes-that-need-other-mods)). 65 health, 7 attack damage, speed 0.27,
knockback resistance 0.4.

## Behavior

Always presses forward with a two-handed berserker axe and gets more dangerous the more health it has lost. It never
parries, blocks, dodges or retreats. Between its abilities it swings the axe in quick two-handed strikes. Its attacks
are its own (no spells cast), modelled on the spells of the mod:

| Ability (caster_visuals key) | Effect |
|---|---|
| Rage (`rage`, permanent) | Below 50 % health, rising linearly to 10 %: up to +40 % damage, +25 % movement speed and 20 % shorter attack cooldowns. Red rage particles, more the lower its health. Taken back when healed (`enableBerserkerRage` in `[combat]`, default `true`) |
| Bloody strike (`bloody_strike`) | Heavy overhead blow (attack × 1.3) with Bleed for 5 s. On a hit the berserker hurts itself for 10 % of the damage (never below one heart; then not at all) and gets Blood Sacrifice with 4 absorption (cooldown 5 s) |
| Apprehend (`apprehend`) | Lunges at a target 4–8 blocks away and swings wide (120°, reach 5, × 0.6): targets hit are pulled up to it (never into lava, fire, water or off a drop, never through walls) and get Apprehend (−4 armor) for 6 s (cooldown 12 s) |
| Guillotine (`guillotine`) | Against a target 5–10 blocks away: a roar and a ring on the ground mark the landing spot for 0.75 s, then it leaps there (safe landing, free arc, ±1.5 blocks height, like the paladin's leap) and strikes everything within 2 blocks: × 1.5, +20 % per harmful effect on the target (bleed, apprehend, ...), at most +60 %. Step out of the ring to dodge (cooldown 18 s, `enableGuillotine` in `[combat]`, default `true`) |
| Second wind (`second_wind`, once per life) | Below 30 % health: Blood Reckoning – absorption for missing health (Berserker RPG's config, 60 %, at most 20), and when it ends after 8 s, 40 % of the remaining absorption heals |

The effects (Bleed, Blood Sacrifice, Apprehend, Blood Reckoning) are the real ones from Spell Engine and Berserker RPG.
Berserker RPG also makes berserker axes disable shields they hit, for the berserker too. Its abilities keep their
cooldown (only rage shortens it); the plain swings are shortened like other attacks.

## Countering it

- Step out of the marked ring when it roars – the guillotine lands there.
- Finish it quickly once it is low: rage makes it faster and stronger, and second wind gives it absorption.
- Expect your shield to be disabled by its axe.

## Ability keys (caster_visuals)

`rage`, `bloody_strike`, `apprehend`, `guillotine`, `second_wind` (particles and sounds only). Bundled looks:
`berserker_rpg:wild_rage`, `bloody_strike`, `apprehend`, `northerners_guillotine`, `blood_reckoning`. This class always
uses the spell look. See [Spell looks](Spell-Looks-Spell-Engine).

## Gear

| Tier | With Berserker RPG |
|---|---|
| 1 (up to 1500 blocks) | wildling armor, iron berserker axe |
| 2 (1500–4000 blocks, Nether) | northling armor, diamond berserker axe |
| 3 (beyond 4000 blocks, End) | netherite northling armor, netherite berserker axe |

Without the class mod (a renegade saved earlier): leather armor and an iron axe.

**Uniques** (Berserker RPG, need Arsenal too): unique berserker axes 1 and 2 replace a diamond/netherite berserker axe,
0.25 %.

## Config

`enableBerserkerRage`, `enableGuillotine` in `[combat]`.
