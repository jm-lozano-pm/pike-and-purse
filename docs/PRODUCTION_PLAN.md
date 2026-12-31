# Pike & Purse: Production Plan

**Owner:** JM Lozano · **Last updated:** 31 December 2026

**Target:** v1 released and submitted to CS50x by 18 March 2027.
**Effort:** 139 hours of work plus a 56-hour buffer, at 4 hours a day, Monday to Friday.
**Hard deadline:** 30 June 2027 (CS50x).

The rules and scope are in the [game design document](GDD.md). Daily progress is on the [production board](https://github.com/users/jm-lozano-pm/projects/1).

## Schedule

Work starts on 11 January 2027, after the Christmas holidays.

| Phase | Estimate (h) | Actual (h) | Target date | What can be tested | Status |
| --- | --- | --- | --- | --- | --- |
| Pre-production | | | 10 Jan | Approved design, art direction and tools | In progress |
| 0. Setup | 8 | | 12 Jan | Page live on GitHub Pages, with a test page | Not started |
| 1. Board | 8 | | 14 Jan | 16×10 map and units on screen | Not started |
| 2. Movement | 16 | | 20 Jan | Moving, forced march and undo | Not started |
| 3. Combat | 20 | | 27 Jan | A battle between two people, with charges, counterattacks and the banner | Not started |
| 4. Army | 14 | | 2 Feb | Buying and deploying troops | Not started |
| 5. Enemy | 20 | | 9 Feb | A battle against the computer | Not started |
| 6. Battles, maps and tutorial | 29 | | 18 Feb | All three battles, on generated maps | Not started |
| 7. Playtesting | 12 | | 23 Feb | Results from at least three players | Not started |
| Buffer: fixes and sound | 56 | | 15 Mar | Problems fixed and lost days recovered | Not started |
| 8. Release | 12 | | 18 Mar | README, video and CS50 submission | Not started |

These are estimates. After phase 2, I will compare them with the actual hours and re-forecast the remaining phases.

The buffer sits between playtesting and release because that is when problems with players will appear.

## Risks

| Risk | Warning sign | Response |
| --- | --- | --- |
| The enemy takes longer than planned | Level 2 is not working by 8 February | Release without level 3 |
| The map generator takes longer than planned | It does not work with three recipes by 16 February | Release with three fixed maps |
| One army always wins | The same army beats all three battles | Adjust costs first, then damage |
| Battles feel too long | Playtests go over 15 minutes | Lower the budgets |
| Other coursework takes time | Fewer than 4 hours a day for the game | Use the buffer, then move the dates |
| New ideas expand the scope | A task is not on the production board | Save it for version 2 |

## Cut order

If time runs short, features go in this order:

1. Music
2. Map generator (one fixed map per battle stays)
3. Alternative enemy armies (one per battle stays)
4. Battle 3
5. Enemy level 3
6. Enemy range preview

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
| 30 Dec 2026 | First version of the plan: 112 hours, release on 19 February | Design v1 defined |
| 31 Dec 2026 | 139 hours, release on 12 March | Larger board, counterattacks, banner, map generator and tutorial; more time for fixes and lost days |
| 31 Dec 2026 | Start on 11 January, release on 18 March | Christmas holidays; same hours and same buffer |
