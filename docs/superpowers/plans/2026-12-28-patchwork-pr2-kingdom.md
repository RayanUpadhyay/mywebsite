# Patchwork map, PR 2: the pass and his kingdom. Implementation plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A pass through the Far Range leads to a small, cheerful kingdom that Rayan's character rules. It has a castle with a throne, little citizens who copy him, a build plaza, a hide-and-seek garden, a race round the walls, a board of royal rules and one small side plot (his lost crown). Its look follows his mood.

**Architecture:** All in `index.html`, in one block headed `his kingdom, over the pass` placed right after the Far Range block. It is its own scene and zone (`'kgd'`, scene `KG.sc`, built once by `kgBuild`), entered like the Far Range (`mtnEnter`'s pattern). Movement is checked by `kgValid` (bounds plus solid rects `KG.sol`), and `kgStep` keeps you on the flat ground. Interactions use one button (`KG.btn`, E), shown when you're within reach of a spot in `KG_SPOTS`, as the island's ferry button works. He is his own copy of the figure (`window.ruAvatarModel`, as the Underforge's `huHero`), not the room companion `RUF`, which stays untouched.

**Tech Stack:** Vanilla JS, Three.js r128, Playwright + Chromium (swiftshader).

**Spec:** `docs/superpowers/specs/2026-12-27-patchwork-map-design.md`, section "2. His kingdom".

## Global Constraints

- Everything in `index.html`; r128; no build step; top-level function names unique.
- Rayan's character has no name anywhere, and nor does the kingdom. He speaks in his own voice, about Rayan in the third person, factually, with short lines.
- Nothing that looks like or names the block-building game: the citizens are round wooden toy figures (cylinder body, sphere head), the blocks are the plain bevelled colour blocks the build corner already uses.
- No meteor, no disaster, no story beyond the small crown side plot.
- The word filter, the frozen Mandalink regions, phones at 390 px, reduced motion (no running about, but every line and action still works), and every `localStorage` access in `try/catch`.
- Saved as `ru-kgd` (`{ v: 1, seen, crown, hint, race, built: [[i, j, h]…] }`).

## Review Focus

1. Leaving mid-activity (Back over the pass, Go home, Travel) during the race or hide and seek must reset the activity and leave no HUD behind. Test in Task 4.
2. A reload while in the kingdom: the page starts in the room as usual, with no errors and the saved crown and race best kept. Test in Task 4.
3. Reduced motion: he doesn't run the race or hide by walking; the race is your own time trial, and hide and seek places him at once. Test in Task 4.
4. Touch at 390 px: the action button never overlaps the joystick or Jump, and the race HUD fits. Test in Task 4.
5. The criminal profile changing while you're inside: the mood updates within a few seconds without rebuilding the scene. Test in Task 3.

---

### Task 1: The pass in the Far Range, and the kingdom's ground, walls and castle

**Interfaces:**
- Produces:
  - `KG` (state);
  - `kgBuild()`, `kgEnter()`, `kgLeave()`, `kgValid(x, z) -> boolean`, `kgStep(dt, now)`;
  - `KG_PASS = [230, 80]` (Far Range coordinates of the gate);
  - `mtnEnter(at)`, where `at` is an optional `[x, z, yaw]`.

- [ ] Test `pr2-kingdom.js` (Playwright, `pr1lib.js`), part 1:
  1. Go to the city, then `mtnEnter()`.
  2. Assert the cairn trail reaches the pass: every blue cairn's height from `mtnH` is above 0, and a straight walk between consecutive cairns stays `mtnValid`.
  3. Teleport beside the gate. The button reads `Through the pass (E)`; press it. `zone === 'kgd'`.
  4. Walk from the arrival point through the town gate to the castle door, keys held for 12 s: you reach within 4 m of the door.
  5. `#worldBack` reads `Back over the pass`. Click it: `zone === 'mtn'`, and you're within 6 m of the gate.
  6. No page errors.
- [ ] Run it. Expected: FAIL (`kgEnter` not defined).
- [ ] Build it:
  - **In the Far Range:** a stone gate at `KG_PASS`, facing out to sea, and a second trail of blue-lit cairns from the jetty to it.
  - **The kingdom's ground:** an 80 m valley road from the pass's far side to the town's south gate, a 132 m square town wall with corner towers and a gate gap (`|x| < 4`), cobbles in the town, grass outside, and the Far Range painted round it (`rangePan(false)`).
  - **The castle at the north:** a 36 x 28 m keep, four towers, a door gap of 5 m. Inside, a throne room with a floor, a ceiling, a dais, the throne, banners and lamps.
  - Everything uses `decor` (one merged mesh per material group).
  - Hook it in: `valid`'s zone chain, `sceneOf`, the `#worldBack` handler, `isleStep`-style E key handling, and the frame loop (next to `mtnStep`).
- [ ] Run the test. Expected: PASS.
- [ ] Coplanar audit inside the throne room and at the gate (`copn.js` with `__NEAR` 40). Expected: no pairs.
- [ ] Commit `The pass and the kingdom's walls and castle`.

### Task 2: Him, the citizens and the throne

**Interfaces:**
- Produces:
  - `KG.king = { m, x, z, ry, act, t }`;
  - `kgKingStep(dt, t)`;
  - `kgAct(name)` with name `'wave' | 'jump' | 'dance' | 'bow' | 'cheer' | 'sit'`;
  - `KG.cits` (an array of citizen groups);
  - `kgSay(key, args)` with pools in `KG_SAY`.

- [ ] Test, part 2:
  1. On arrival, he stands at the town gate and greets you. The bubble's text is from `KG_SAY.hello`.
  2. Walk into the throne room: he walks to the throne and sits (`KG.king.act === 'sit'` within 20 s).
  3. Press E at the throne, `Take the throne`: you're seated, and the button reads `Stand up`.
  4. Press E at the plaza's bell: `kgAct('wave')` runs, and within 2 s every visible citizen's `act` is `'wave'`.
  5. No page errors.
- [ ] Run it. Expected: FAIL.
- [ ] Build it:
  - **Him:** the figure in the skin he's wearing (`blkSkinImg(blkSkinId())`), following you at 2 m, or going to wherever an activity puts him. His bubble is `#rufBub`, placed by projecting his head into screen space.
  - **Ten citizens:** round wooden figures in varied colours, wandering between benches, each copying his current act after a 0.3 to 1 s delay.
  - **Taking the throne:** sets your position and view each frame until you stand up.
  - **`KG_SAY` pools**, 4 to 6 lines each:
    - `hello`, `back`, `throne`, `rules`, `bell`, `idle`;
    - `race_go`, `race_win`, `race_lose`;
    - `hide_go`, `hide_found`, `hide_give`;
    - `build`;
    - `crown_lost`, `crown_hint1`, `crown_hint2`, `crown_hint3`, `crown_found`.
  - **The royal rules board:** six rules, as jokes and welcomes.
- [ ] Run the test. Expected: PASS.
- [ ] Commit `He rules: the king, the citizens and the throne`.

### Task 3: Things to do, the side plot and the mood

**Interfaces:**
- Consumes: `kgAct`, `kgSay`, `KG.king`.
- Produces:
  - `kgRaceStart()`, `kgHideStart()`, `kgPut(i, j)`;
  - `kgMood() -> 0..3`, which is `crimTier()`;
  - `KG.s` (the save).

- [ ] Test, part 3:
  1. **Build plaza:** E on cell (2, 3) places a block. Within 2 s he places one next to it, so the plaza has 2 blocks, and a reload keeps them.
  2. **Race:** set `reduce = false` and start. He runs four checkpoints. Teleport through the checkpoints in order: the result is a win and `KG.s.race` holds your time. Out of order: the checkpoint doesn't count.
  3. **Hide and seek:** start, wait 3.5 s; he is at one of `KG_HIDE`. Teleport within 2 m: found.
  4. **Crown:** talk to three citizens in turn, and `KG.s.hint` goes 1 → 3. At the well, `Look in the well` finds the crown: `KG.s.crown === 1` and he wears it.
  5. **Mood:** set `CRIM.p = 30`; within 3 s the banners are grey and only 4 citizens are out. Set it back to 0: festival bunting.
  6. No page errors.
- [ ] Run it. Expected: FAIL.
- [ ] Build it:
  - **The build plaza:** a 10 x 10 grid of 1.2 m cells, blocks up to 4 high, taking turns, at most 200 blocks, saved.
  - **The race:** the loop inside the walls (checkpoints at four corners, then back to the start), with a race HUD (`.kgrace`). He runs at 92% of your sprint speed. Under reduced motion it's a time trial.
  - **Hide and seek:** in the east garden, with 6 hiding spots behind hedges and 90 s to find him.
  - **The crown:** he hasn't got it on the first visit. Three citizens give hints in order; the well at the garden's edge has it. Once found, he wears it on every visit.
  - **The mood (`kgMoodApply`):**
    - Gentle: bunting, lanterns, citizens dance now and then.
    - Uneasy: plain.
    - Hardened: banners grey, 6 citizens out.
    - Cold: grey, 4 out, and his idle lines from the `idle_cold` pool.
- [ ] Run the test. Expected: PASS.
- [ ] Commit `Things to do in the kingdom, the crown and his mood`.

### Task 4: Edges, docs and shipping

- [ ] Test `pr2-edges.js`:
  - **Leaving mid-race:** `#worldBack` mid-race leaves no `.kgrace` and resets the activity. Same for Go home mid hide and seek.
  - **Reload:** reload after finding the crown; enter again: he wears it, and the best race time is kept.
  - **Reduced motion:** with reduced motion, the race starts as a time trial and hide and seek places him at once.
  - **Phone layout:** at 390 x 844 with touch, the action button doesn't overlap the joystick or Jump, `scrollWidth` is 390, and the race HUD is inside the viewport.
- [ ] Run, fix, re-run until it passes.
- [ ] **Docs.** In CLAUDE.md, add a bullet for the kingdom (where it is, how you get there, what's in it, the save, the rules about his voice and the look). Mention the pass in the 3D-world line. In README, one line.
- [ ] **Checks.** Syntax, `undef` diff, sweep, word scan, frozen regions, all three test files.
- [ ] **Ship.** Commit `Docs for the kingdom`, push, open the PR with screenshots.
