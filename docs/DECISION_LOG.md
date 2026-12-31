# Pike & Purse: Decision Log

This log records the decisions that shape the game: what I chose, what I rejected and what it cost. When a decision changes, I add a new entry and mark the old one as replaced.

I use Claude (Anthropic) to propose options, challenge ideas and run simulations. I make the final decision.

| ID | Date | Area | Decision | Status |
| --- | --- | --- | --- | --- |
| D-001 | 30 Dec 2026 | Product | Make a game for the CS50x final project | Accepted |
| D-002 | 30 Dec 2026 | Design | Put tactics first, with no luck in combat | Accepted |
| D-003 | 30 Dec 2026 | Design | Use alternating turns | Accepted |
| D-004 | 30 Dec 2026 | Design | Buy an army with a limited budget | Accepted |
| D-005 | 30 Dec 2026 | Scope | Leave counterattacks out of v1 | Replaced by D-011 |
| D-006 | 30 Dec 2026 | Technology | Use JavaScript with no game engine | Accepted |
| D-007 | 30 Dec 2026 | Production | Develop in a public repository | Accepted |
| D-008 | 30 Dec 2026 | Art | Use 2D miniatures instead of icon tokens | Accepted |
| D-009 | 30 Dec 2026 | Design | Generate maps from recipes | Accepted |
| D-010 | 30 Dec 2026 | Scope | Include sound effects in v1, leave music until last | Replaced by D-015 |
| D-011 | 31 Dec 2026 | Design | Add counterattacks | Accepted |
| D-012 | 31 Dec 2026 | Design | Add a banner in the centre of the board | Accepted |
| D-013 | 31 Dec 2026 | Design | Give cavalry a charge and a clear trade-off | Accepted |
| D-014 | 31 Dec 2026 | Production | Move the release from 19 February to 12 March | Replaced by D-018 |
| D-015 | 31 Dec 2026 | Production | Leave all sound until the end | Accepted |
| D-016 | 31 Dec 2026 | Interface | Make battles full screen on a 16×10 board | Accepted |
| D-017 | 31 Dec 2026 | Scope | Leave a turn timer for version 2 | Accepted |
| D-018 | 31 Dec 2026 | Production | Start after the holidays and release on 18 March | Accepted |

---

## D-001: Make a game for the CS50x final project

- **Options:** any software project, such as a web app, a tool or a game.
- **Decision:** a small, finished game.
- **Why:** my long-term goal is to work in game production.
- **Trade-off:** a game needs rules, art, balance and playtesting as well as code.

## D-002: Put tactics first, with no luck in combat

- **Options:** prioritise tactics, humour, tension or another feeling.
- **Decision:** tactics. Exact damage is shown before every attack.
- **Why:** a defeat should come from the player's decisions.
- **Trade-off:** without luck, maps, troops and budget must create all the variety.

## D-003: Use alternating turns

- **Options:** real time, alternating turns, visible enemy intentions, or simultaneous secret orders.
- **Decision:** alternating turns.
- **Why:** real time would take more development time and knowledge that I do not have yet.
- **Trade-off:** the game needs a computer opponent that plays well, which is now one of the main risks.

## D-004: Buy an army with a limited budget

- **Options:** fixed armies, or armies bought with points.
- **Decision:** four troop types in three qualities. The player and the computer pay the same prices.
- **Why:** I want players to choose between quantity and quality. The idea comes from Total War, and from medieval armies, where some troops were much better equipped than others.
- **Trade-off:** one more screen, one more phase and more combinations to balance.

## D-005: Leave counterattacks out of v1

- **Options:** defenders strike back, or they do not.
- **Decision:** no counterattacks in the first version.
- **Why:** it kept the first version of the rules simpler.
- **Trade-off:** attacking first is stronger.
- **Status:** replaced by D-011 one day later.

## D-006: Use JavaScript with no game engine

- **Options:** plain JavaScript in the browser, or a game engine.
- **Decision:** plain JavaScript, HTML and CSS.
- **Why:** anyone can play with one click, and I can explain every part of the code.
- **Trade-off:** I have to build things an engine would give me.

## D-007: Develop in a public repository

- **Options:** publish at the end, or work in public from the first day.
- **Decision:** public from the first day, with documents in English.
- **Why:** the process is part of what I want to show.
- **Trade-off:** mistakes and changes of plan are visible too.

## D-008: Use 2D miniatures instead of icon tokens

- **Options:** icon tokens, 2D miniatures, pixel art or 3D.
- **Decision:** 2D miniatures with blue details for the player and red for the computer. Claude creates the graphics.
- **Why:** the first icon tokens did not convince me. Drawn soldiers show troop type and quality through their equipment.
- **Trade-off:** more detail to read at a small size, so base shape and stripes repeat the key information.

## D-009: Generate maps from recipes

- **Options:** three fixed maps, fully random maps, or maps generated from recipes.
- **Decision:** recipes such as coast, river, strait and mountain pass. Three fixed maps are built first as a fallback.
- **Why:** each battle keeps its tactical idea while the details change.
- **Trade-off:** about 12 more hours of work. Cities and castles move to version 2.

## D-010: Include sound effects in v1, leave music until last

- **Options:** no sound, effects only, or effects and music.
- **Decision:** five short effects during development, and music only if there is time left.
- **Why:** effects add life to the game at a low cost.
- **Trade-off:** time spent on sound before the game is fully playable.
- **Status:** replaced by D-015 one day later.

## D-011: Add counterattacks

- **Options:** keep D-005, or let defenders strike back.
- **Decision:** a surviving defender strikes back at half strength. Pikemen use their full strength.
- **Why:** without them, waiting and hitting first was too good. I wanted attacking to have a cost.
- **What I learned:** simulations showed that counterattacks alone did not solve the problem. That led to D-012.
- **Trade-off:** one more number for the player to consider, so the game shows it before every attack.

## D-012: Add a banner in the centre of the board

- **Options:** counterattacks alone, a round limit alone, or an objective worth fighting for.
- **Decision:** holding the centre earns 1 point per round, and 5 points win the battle.
- **Why:** in simulations without a banner, the side that waited won 99% of battles. On the final board, with the banner, it wins 28%.
- **Trade-off:** one more rule to teach. The tutorial covers it.

## D-013: Give cavalry a charge and a clear trade-off

- **Options:** the same movement for every quality, or a different role for each one.
- **Decision:** light cavalry is the fastest and weakest, and heavy cavalry is the opposite. Cavalry hits harder after moving, except against pikemen.
- **Why:** light and heavy cavalry should feel different, and a charge should reward movement.
- **Trade-off:** harder to balance. All-cavalry armies are on the list to watch in playtests.

## D-014: Move the release from 19 February to 12 March

- **Options:** cut features, release on 26 February, or release in mid-March.
- **Decision:** 12 March, with a 56-hour buffer between playtesting and release.
- **Why:** I want time to fix problems and to cover days when I cannot work on the game.
- **Trade-off:** three more weeks before I have a finished game to show.

## D-015: Leave all sound until the end

- **Options:** keep D-010, or move all sound to the buffer.
- **Decision:** all sound at the end, with effects first and music second.
- **Why:** sound makes the game more immersive, but it does not change the basic experience.
- **Trade-off:** the first playtests will be silent.

## D-016: Make battles full screen on a 16×10 board

- **Options:** a square-like board next to a side panel, or a wide board with the interface on top.
- **Decision:** a wide board that fills the screen, with armies on the left and right.
- **Why:** in the first mockup, the battle looked too small.
- **Trade-off:** the new shape broke the balance, so I had to adjust health values with new simulations.

## D-017: Leave a turn timer for version 2

- **Options:** a time limit in every battle, an optional mode, or no timer.
- **Decision:** no timer in v1. It may return as an optional mode.
- **Why:** the game rewards thinking, and a timer would punish players who choose large armies.
- **Trade-off:** battles may take longer than planned, so playtests will measure their length.

## D-018: Start after the holidays and release on 18 March

- **Options:** start on 4 January as planned, start on 11 January and use part of the buffer, or start on 11 January and move every date.
- **Decision:** start on 11 January and move every date. The release goes from 12 to 18 March.
- **Why:** the first week of January is still a holiday in Spain, and I want to enjoy it. I keep the full buffer for real problems.
- **Trade-off:** the game comes out six days later, still more than three months before the CS50x deadline.

---

## Template

```
## D-000: Title

- **Options:**
- **Decision:**
- **Why:**
- **Trade-off:**
```
