# Pike & Purse: Production Plan

**Owner:** JM Lozano · **Last updated:** 30 December 2026

**Target:** v1 released and submitted to CS50x by 19 February 2027.
**Effort:** 112 hours of work plus a 24-hour buffer, at 4 hours a day, Monday to Friday.
**Hard deadline:** 30 June 2027 (CS50x).

The rules and scope are in the [game design document](GDD.md).

## Schedule

Work starts on 4 January 2027, with 6 January off.

| Phase | Estimate (h) | Actual (h) | Target date | What can be tested | Status |
| --- | --- | --- | --- | --- | --- |
| 0. Setup | 8 | | 5 Jan | An empty page live on GitHub Pages | Not started |
| 1. Board | 8 | | 8 Jan | Map and units on screen | Not started |
| 2. Movement | 14 | | 14 Jan | Moving with terrain costs and undo | Not started |
| 3. Combat | 14 | | 19 Jan | A full battle between two people | Not started |
| 4. Army | 12 | | 22 Jan | Buying and deploying troops | Not started |
| 5. Enemy | 18 | | 29 Jan | A battle against the computer | Not started |
| 6. Battles | 14 | | 3 Feb | All three battles, start to finish | Not started |
| 7. Playtesting | 12 | | 8 Feb | A version adjusted after at least three players | Not started |
| 8. Release | 12 | | 11 Feb | README, video and CS50 submission | Not started |
| Buffer | 24 | | 19 Feb | | |

These are estimates. After phase 2, I will compare them with the actual hours and re-forecast the remaining phases.

## Risks

| Risk | Warning sign | Response |
| --- | --- | --- |
| The enemy takes longer than planned | Level 2 is not working by 28 January | Release without level 3 |
| One army always wins | The same army beats all three battles | Adjust costs first, then damage |
| Other coursework takes time | Fewer than 4 hours a day for the game | Move the dates and keep the scope |
| New ideas expand the scope | A task is not in this plan | Save it for version 2 |

## Cut order

If time runs short, features go in this order:

1. Alternative enemy armies (one per battle stays)
2. Battle 3
3. Enemy level 3
4. Enemy range preview

## Definition of done

- [ ] All three battles can be won and lost.
- [ ] At least two very different armies can win each battle.
- [ ] No battle can be won just by advancing and attacking the nearest enemy.
- [ ] A new player finishes battle 1 without help.
- [ ] All rule tests pass.
- [ ] I can explain every function in the code.

## Change log

| Date | Change | Reason |
| --- | --- | --- |
| 30 Dec 2026 | First version of the plan | Design v1 defined |
