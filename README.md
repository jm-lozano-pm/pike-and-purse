# Pike & Purse

**A turn-based medieval tactics game where you choose between a big army and a good one.**

> **Status: in development.** The design is ready and coding starts on 11 January 2027. The first release is planned for 18 March 2027.

![Concept of a river battle between a blue and a red army](docs/images/concept-battle.png)

*Concept art. The game is not playable yet.*

- **Play:** <https://jm-lozano-pm.github.io/pike-and-purse/> (placeholder page until the first version)
- **Video demo:** coming with the release
- **Progress:** [production board](https://github.com/users/jm-lozano-pm/projects/1)

## Description

Pike & Purse is my final project for [CS50x](https://cs50.harvard.edu/x/), Harvard's introduction to computer science. It runs in the browser, with nothing to install.

Before each battle you get a budget. Thirty points buy 15 recruits, 10 veterans or 7 elites, or any mix in between. Then you lead that army against the computer on a 16×10 board.

There is no luck in combat. You see the exact result of every attack before you confirm it, so a defeat comes from your decisions.

## How to play

1. **Look at the map** and the types of troops the enemy brings.
2. **Buy your army** and place it on your side of the board.
3. **Move and attack** with each unit, then end your turn.
4. **Win** by defeating every enemy or by holding the banner for five points.

Each troop beats the next one: **swordsman → pikeman → cavalry → archer → swordsman**.

![The four troop types in three qualities, for both sides](docs/images/concept-troops.png)

## Design choices

These are the three decisions that shaped the game most. The [decision log](docs/DECISION_LOG.md) has the rest, including the ones I changed.

- **Alternating turns instead of real time.** Real time needed more development time and knowledge than I have today.
- **A budget instead of fixed armies.** I wanted players to choose between quantity and quality, an idea inspired by Total War.
- **A banner in the centre.** In early simulations, the side that waited won 99% of battles. The banner gives both sides a reason to move.

## Project documents

| Document | What it covers |
| --- | --- |
| [Game design document](docs/GDD.md) | Rules, troops, maps, enemy and screens |
| [Production plan](docs/PRODUCTION_PLAN.md) | Schedule, estimates, risks and what gets cut first |
| [Decision log](docs/DECISION_LOG.md) | What I chose, what I rejected and why |

Playtest results and a postmortem will be added as the project advances.

## Files

The game uses plain JavaScript, HTML and CSS, with no engine or libraries.

| File | What it does | Status |
| --- | --- | --- |
| `index.html` | The page that loads the game | Placeholder |
| `style.css` | Visual style | Planned |
| `data.js` | Troops, terrain, battles and enemy armies | Planned |
| `rules.js` | Movement, damage, turns and victory | Planned |
| `ai.js` | How the enemy chooses its moves | Planned |
| `maps.js` | Map generator | Planned |
| `ui.js` | Screens and interaction | Planned |
| `tests.html` | Tests for the rules | Planned |

## Use of AI

I use Claude, by Anthropic, as a collaborator:

- **I do:** the design decisions, the game rules, the enemy and the map generator.
- **Claude does:** the artwork, balance simulations, documentation drafts, code reviews and parts of the interface.

AI-assisted code is cited in comments, as CS50 requires.

## Author

**JM Lozano**, Valencia, Spain.

## License

Code released under the [MIT License](LICENSE).
