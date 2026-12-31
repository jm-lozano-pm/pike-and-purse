# Pike & Purse: Game Design Document

**Author:** JM Lozano · **Status:** design approved, development starts on 11 January 2027 · **Last updated:** 31 December 2026

Pike & Purse is a turn-based medieval tactics game for the browser. You buy an army with a limited budget, then fight the computer for control of a banner. A battle takes 5 to 15 minutes.

It is my final project for Harvard's CS50x. See the [production plan](PRODUCTION_PLAN.md) for schedule and risks, and the [decision log](DECISION_LOG.md) for the reasons behind the rules.

![Concept of the river battlefield](images/concept-battle.png)

*Concept art. The game is not playable yet.*

## Design pillars

1. **Tactics first.** The player should be able to trace every defeat to a decision.
2. **No luck in combat.** Exact damage, including the counterattack, is shown before an attack is confirmed.
3. **Quantity or quality.** Many recruits and a few elites should both be good choices.
4. **Small and finished.** Three complete battles, with rules you learn by playing the first one.

### Out of scope for v1

Multiplayer, story, troops that level up, a map editor, saved games, mobile support, a turn timer, and cities or castles as battlefields.

## Core loop

1. See the map and the enemy's troop types, but not their quality.
2. Spend the budget on at least 3 units. Unspent points are lost.
3. Deploy the units in your two starting columns.
4. Fight until one side wins, then retry, ask for a new map or move on.

## Troops

The four types form a cycle. Each one beats one type, loses to another and is even with the rest.

| Type | Beats | Loses to | Range | Trait |
| --- | --- | --- | --- | --- |
| Swordsman | Pikeman | Archer | 1 | The fastest infantry |
| Pikeman | Cavalry | Swordsman | 1 | Stops charges and strikes back at full strength |
| Cavalry | Archer | Pikeman | 1 | Charges |
| Archer | Swordsman | Cavalry | 1–2 | Attacks from a distance, but fragile |

Each type comes in three qualities.

| Quality | Cost | Bonus damage | Swordsman and pikeman health | Archer health | Cavalry health | Cavalry movement |
| --- | --- | --- | --- | --- | --- | --- |
| Recruit | 2 | 0 | 9 | 6 | 6 | 7 |
| Veteran | 3 | +1 | 12 | 9 | 10 | 6 |
| Elite | 4 | +2 | 14 | 11 | 15 | 5 |

Swordsmen move 4 tiles. Pikemen and archers move 3. Light cavalry is the fastest and weakest; heavy cavalry is the opposite.

With 30 points, a player can buy 15 recruits, 10 veterans or 7 elites.

## Battle rules

### Turns

- The player goes first and uses units in any order. The enemy then plays by the same rules.
- Each unit may move and then attack, once per turn. Both are optional.
- **Forced march:** swordsmen, pikemen and archers can move 1 extra tile if they do not attack.
- A move can be undone until that unit attacks or another unit moves.
- Movement and range are counted horizontally and vertically, never diagonally.
- Units can pass through allies but not enemies. Two units cannot share a tile.

### Damage

| Situation | Damage |
| --- | --- |
| Attacker has the advantage | 6 |
| Even match | 3 (archer: 2) |
| Attacker has the disadvantage | 2 |
| Attacker's quality | +0, +1 or +2 |
| Charge: cavalry that moved 2 tiles or more | +2 (against pikemen: 0) |
| Defender in a forest | −1 |
| Melee unit attacking from a hill | +1 |

**Counterattack:** a defender that survives and has the attacker in range strikes back with half its damage, rounded down, with a minimum of 1. Pikemen strike back with full damage.

### Terrain

| Terrain | Movement cost | Effect |
| --- | --- | --- |
| Plains, bridge and ford | 1 | None |
| Sand | 1 (cavalry: 2) | Slows cavalry |
| Forest | 2 (cavalry: 3) | The unit inside takes 1 less damage |
| Hill | 2 | Archers: +1 range, but they cannot shoot on the turn they climb. Melee units: +1 damage |
| Water | Impassable | Creates chokepoints. Arrows can cross it |
| Mountain | Impassable | Creates chokepoints. In v1, arrows can cross it |

### Banner

A banner stands in a 2×2 zone at the centre of the board. At the end of each round, the side with more units in the zone earns 1 point. A tie earns nothing.

The banner exists to punish waiting. See D-012 in the [decision log](DECISION_LOG.md).

### Victory and defeat

- **Victory:** no enemy units remain, or the player reaches 5 banner points.
- **Defeat:** no player units remain, or the enemy reaches 5 banner points.
- **After round 15:** the side with more points wins. A tie adds 4 extra rounds. If it is still a tie after them, the player loses.

## Enemy

The enemy scores every available move and picks the best one. It uses no randomness, so the same situation always gets the same answer.

| Level | How an attack is scored | If it cannot attack |
| --- | --- | --- |
| 1 | Damage dealt | Moves towards the nearest opponent |
| 2 | Damage − counterattack + 10 + the unit's cost, if it is defeated | Moves towards the banner |
| 3 | Level 2 − half the damage it could take on that tile | Moves towards the banner, avoiding dangerous tiles if it can |

The enemy pays the same prices as the player. Each battle has three prepared enemy armies, used in a fixed order across attempts. Each army mixes at least three types.

## Battles

The board is 16 tiles wide and 10 tiles high. The player starts on the left and the enemy on the right. Both sides always have the same budget.

| Battle | Possible maps | Budget | Qualities | Enemy level | What it teaches |
| --- | --- | --- | --- | --- | --- |
| 1. First Clash | Open field or coast | 16 | Recruit, Veteran | 1 | The troop cycle, charges and the banner |
| 2. The Crossing | River, strait or mountain pass | 24 | All | 2 | Blocking chokepoints and choosing where to cross |
| 3. The Hill | Central hill | 30 | All | 3 | Quantity against quality, facing a careful opponent |

### Generated maps

Each map comes from a recipe that keeps the tactical idea and varies the details.

| Recipe | What is fixed | What changes |
| --- | --- | --- |
| Open field | Plains with no water or mountains | Forests and hills |
| Coast | Sea and beach along the top or bottom edge | Edge, inlets and forests |
| River | A river with a central ford and two bridges | Position of the bridges |
| Strait | Sea above and below a central passage | Width of the passage |
| Mountain pass | A mountain range with a central gap and a side gap | Position of the side gap |
| The hill | A central hill with the banner on it | Forests and approaches |

Every generated map follows these rules:

- The enemy's half mirrors the player's half.
- The four banner tiles can always be reached.
- Each side has at least 15 usable starting tiles.
- A map with no path between the two sides is discarded.
- Retrying keeps the same map. A separate button generates a new one.

## Interface

| Screen | Contents |
| --- | --- |
| Home | Play, how to play, sound and battle selection |
| Prepare | Map, enemy troop types, army purchase and deployment |
| Battle | Full-screen map with the round, banner points and actions on top. Unit and attack details appear as cards over the map |
| Result | Losses, retry, new map or next battle |

- Selecting a unit highlights the tiles it can reach and the enemies it can attack.
- Wounded units show a health bar: green from 50%, yellow below 50% and red below 20%.
- Battle 1 includes five short tutorial tips. A "How to play" page is always available.

## Art and sound

![Concept of the four troop types in three qualities](images/concept-troops.png)

- 2D board game style. Each troop is a miniature on a base.
- **Side:** blue details and round bases for the player; red details and octagonal bases for the enemy.
- **Quality:** cloth and wood, helmet and mail, or plate armour, plus one to three gold stripes.
- **Sound:** added at the end. Five effects first (move, hit, arrow, victory and defeat), then music if there is time.

## Technology

Plain JavaScript, HTML and CSS, with no engine or libraries. Hosted on GitHub Pages.

| File | Contents |
| --- | --- |
| `index.html`, `style.css` | Page, screens and visual style |
| `data.js` | Troops, qualities, terrain, battles and enemy armies |
| `rules.js` | Budget, movement, range, damage, turns and battle results |
| `ai.js` | Enemy move scoring and selection |
| `maps.js` | Map recipes and generator |
| `ui.js` | Screens, board, clicks and cards |
| `tests.html` | Rule tests |
| `assets/` | SVG graphics |

`rules.js`, `ai.js` and `maps.js` never touch the screen, so they can be tested on their own.

## Balance status

The numbers come from simulated battles between identical computer players. They are a starting point, not proof that the game is balanced for people.

- With 30 points, no matchup between all-recruit, all-veteran and all-elite armies was won more than 67% of the time.
- **To watch:** all-cavalry armies won up to 70% of battles on open fields.
- **To watch:** elites were too strong against veterans in 24-point battles.

Changes after testing with people will be recorded in `PLAYTESTING.md`.

## Use of AI

I use Claude (Anthropic) to propose and challenge ideas, run balance simulations, draft documentation, create the artwork, review code and build parts of the interface. I make the design decisions and write the rules, the enemy and the map generator. AI-assisted code is cited in comments, as CS50 requires.
