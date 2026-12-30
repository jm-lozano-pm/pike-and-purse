# Pike & Purse: Game Design Document

**Author:** JM Lozano · **Status:** v1 in development · **Last updated:** 30 December 2026

Pike & Purse is a turn-based medieval tactics game for the browser. You buy an army with a limited budget, then fight the computer on an 8×8 board. A battle takes 5 to 10 minutes.

It is my final project for Harvard's CS50x. See the [production plan](PRODUCTION_PLAN.md) for schedule and risks.

## Design pillars

1. **Tactics first.** The player should be able to trace every defeat to a decision.
2. **No luck.** Exact damage is shown before an attack is confirmed.
3. **Small and finished.** Three complete battles, with rules you learn by playing the first one.

### Out of scope for v1

Multiplayer, story, troops that level up, counterattacks, a map editor, saved games and mobile support.

## Core loop

1. See the map and the enemy's troop types, but not their quality.
2. Spend the budget on 3 to 6 units. Unspent points are lost.
3. Deploy the units on your back row.
4. Fight until one side wins, then retry or move on.

## Troops

The four types form a cycle. Each one beats one type, loses to another and is even with the rest.

| Type | Movement | Range | Beats | Loses to |
| --- | --- | --- | --- | --- |
| Swordsman | 4 | 1 | Spearman | Archer |
| Spearman | 3 | 1 | Cavalry | Swordsman |
| Cavalry | 5 | 1 | Archer | Spearman |
| Archer | 3 | 1–2 | Swordsman | Cavalry |

Each type comes in three qualities. Quality changes health and damage, never movement or the cycle.

| Quality | Cost | Health | Bonus damage |
| --- | --- | --- | --- |
| Recruit | 2 | 8 | 0 |
| Veteran | 3 | 10 | +1 |
| Elite | 4 | 12 | +2 |

Quality helps but does not replace tactics. Two recruit spearmen (4 points) can defeat one elite cavalry unit (4 points) in a single round.

## Battle rules

### Turns

- The player goes first and uses units in any order. The enemy then plays by the same rules.
- Each unit may move and then attack, once per turn. Both are optional.
- A move can be undone until that unit attacks or another unit moves.
- Movement and range are counted horizontally and vertically, never diagonally.
- Units can pass through allies but not enemies. Two units cannot share a tile.

### Damage

| Situation | Damage |
| --- | --- |
| Attacker has the advantage | 6 |
| Even match | 3 |
| Attacker has the disadvantage | 2 |
| Attacker's quality | +0, +1 or +2 |
| Defender in a forest | −1 |
| Melee unit attacking from a hill | +1 |

### Terrain

| Terrain | Movement cost | Effect |
| --- | --- | --- |
| Plains | 1 | None |
| Forest | 2 (cavalry: 3) | The unit inside takes 1 less damage |
| Hill | 2 | Archers: +1 range. Melee units: +1 damage |
| Water | Impassable | Creates chokepoints. Arrows can cross it |
| Bridge | 1 | None |

### Victory and defeat

- **Victory:** no enemy units remain.
- **Defeat:** no player units remain, or round 15 ends without a victory. The limit stops waiting from being the best tactic.

## Enemy

The enemy scores every available move and picks the best one. It uses no randomness, so the same situation always gets the same answer. If a unit cannot attack, it moves towards the nearest opponent.

| Level | How a move is scored | How it feels |
| --- | --- | --- |
| 1 | Damage dealt | Attacks whenever it can and overextends |
| 2 | Damage + 10 + the unit's cost, if it is defeated | Finishes wounded units and prefers expensive ones |
| 3 | Level 2 − half the damage it could take on that tile | Uses cover and avoids suicidal charges |

The enemy pays the same prices as the player. Each battle has three prepared enemy armies, used in a fixed order across attempts. Each army spends the full budget and mixes at least three types.

## Battles

| Battle | Terrain | Budget (player / enemy) | Qualities | Enemy level | What it teaches |
| --- | --- | --- | --- | --- | --- |
| 1. Open Field | Plains with some forest | 12 / 12 | Recruit, Veteran | 1 | The troop cycle; quantity against quality |
| 2. The Two Bridges | A river with two crossings | 16 / 16 | All | 2 | Blocking chokepoints and choosing where to cross |
| 3. The Hill | The enemy starts near a hill | 16 / 20 | All | 3 | Luring and splitting a stronger opponent |

Both sides start on opposite rows. No unit can attack during the first round from that distance.

## Interface

- **Army screen:** troop types, qualities, prices and points left.
- **Battle screen:** the board on the left; unit details and damage preview on the right.
- Selecting a unit highlights the tiles it can reach and the enemies it can attack.
- Hovering over an enemy shows where it can move and attack.
- Sides and troop types differ in shape as well as colour. One to three stripes show quality.

## Technology

Plain JavaScript, HTML and CSS, with no engine or libraries. Hosted on GitHub Pages.

| File | Contents |
| --- | --- |
| `index.html`, `style.css` | Page, menu and visual style |
| `data.js` | Troops, qualities, terrain, battles and enemy armies |
| `rules.js` | Budget, movement, range, damage, turns and battle results |
| `ai.js` | Enemy move scoring and selection |
| `ui.js` | Army screen, board, clicks and panels |
| `tests.html` | Rule tests |

`rules.js` and `ai.js` never touch the screen, so they can be tested on their own.

## Balance status

All numbers are starting values and have not been playtested yet. Changes will be recorded in `PLAYTESTING.md`.

## Use of AI

I use Claude (Anthropic) to help plan, draft documentation, review code and build parts of the interface. I make the design decisions and write the rules and enemy logic. AI-assisted code is cited in comments, as CS50 requires.
