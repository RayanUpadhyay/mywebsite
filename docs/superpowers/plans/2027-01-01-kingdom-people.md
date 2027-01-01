# The Kingdom's People Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Give the people of his kingdom real lives: names, jobs, homes, a daily routine, relationships and a few small favours, in the walled town and the four hamlets.

**Architecture:** Everything stays inside the `his kingdom, over the pass` block of `index.html`. The ten anonymous citizens (`KG.cits`) become ten named people from a table (`KG_FOLK`). The hamlets' still figures (today merged into the land mesh) become eight named, movable figures (`BY_FOLK`). Each person picks a spot from their routine by `cityHour()` and walks there, or goes indoors at night. What they say comes from per-person no-repeat pools filtered by hour, crown and mood. Favours are small step lists saved in `ru-kgd`.

**Tech Stack:** The single `index.html`, with vanilla JS and Three.js r128. There's no test suite: checks are headless Playwright scripts on the scratchpad's `pr1lib.js` harness (it seeds `ru-hour` and calls `kgEnter`).

**Spec:** the user's brief, "PR 1: give the people of his kingdom real lives" (quoted in Global Constraints), plus `CLAUDE.md`'s `His kingdom, over the pass` section and `docs/superpowers/specs/2026-12-27-patchwork-map-design.md`.

## Global Constraints

- Keep them as round wooden toy figures. Nothing may look like or name the block-building game.
- Rayan's character stays unnamed and talks about Rayan in the third person. Neither the king nor the kingdom gets a name.
- Lines are short and factual, about the person's own life: subtext over statement, no catchphrases, no villain talk. The school filter rule applies (no explicit words anywhere in the source).
- They keep copying his actions when he rings the bell (`kgAct`).
- The crown side plot stays. Its three hints now come from three particular people, in order.
- The routine runs on `cityHour()`: work in the morning, the market at midday, sitting out in the evening, indoors at night.
- Relationships: two people argue over a fence, two are friends, and one misses someone in a hamlet.
- The hamlets' folk get the same treatment, with fewer of them.
- There are two or three small favours of a few steps each, like the city's side quests, and they stay light.
- Mood: Known changes some lines; Troublemaker keeps four people indoors, Notorious six (the same counts as today's `out`).
- Reduced motion: nobody walks; people are placed at their spot. Lines, favours and the bell still work (the bell's pose, not its motion).
- Phones: no horizontal scroll at 390 px, and the Talk button is reachable. Every `localStorage` access goes in try/catch.
- Don't touch the frozen Mandalink regions. Function names must be unique. After the work, run the unused-code sweep and the `no-undef` comparison.
- Don't merge. The PR waits for the user.

## The people (decided)

Houses are today's six at `[[-38, 12], [-28, 18], [-38, 28], [-28, 34], [-38, -6], [-28, 0]]` (H0 to H5). Each has its door at `z + 2.55`, facing +z.

| id | Name | Job | Home | Morning (6–11) and afternoon (14–18) spot | Notes |
|---|---|---|---|---|---|
| oma | Oma | baker | H0 | bread stall | Pip's grandmother |
| pip | Pip | child | H0 | the garden's hedges, then the plaza | crown hint 1; ball favour |
| tobin | Tobin | well-keeper | H1 | the well (19, 34) | argues with Ansel over the fence; crown hint 2 |
| bex | Bex | bell-ringer | H2 | beside the bell (0, 10) | crown hint 3 |
| ansel | Ansel | builder | H3 | the build plaza's edge (−7.5, 0) | argues with Tobin |
| juno | Juno | gardener | H3 | the garden, by the hedges | Ansel's sister; friends with Marra |
| marra | Marra | weaver | H4 | cloth stall | friends with Juno |
| sefa | Sefa | carter, sells vegetables | H4 | veg stall | brings produce from the hamlets |
| dunn | Dunn | gatekeeper | H5 | south gateway (0, 48) | Lark's husband |
| lark | Lark | lamplighter | H5 | the lanterns at dusk, home by day | misses her brother Wren; letter favour |

The hamlets (`BY_HAM` order). Both people in a hamlet share its cottages:

| id | Name | Hamlet | Job | Work spot |
|---|---|---|---|---|
| wren | Wren | 0 (−240, −170) | shepherd | a field 30 m west of the green |
| brannoc | Brannoc | 0 | miller | the mill at (−110, −232) |
| ilsa | Ilsa | 1 (235, −120) | picks in the orchard | the orchard's near edge (270, −40) |
| dov | Dov | 1 | beekeeper | hives 20 m north of the green |
| mabli | Mabli | 2 (−110, −520) | cheesemaker | her cottage's front step |
| quill | Quill | 2 | miller | the mill at (−170, −400) |
| rook | Rook | 3 (130, −640) | farmer | a field 30 m south |
| nell | Nell | 3 | mends hedges | a hedgerow 25 m east |

None of these names are used anywhere else in `index.html` (checked; Hollis was taken, so it's not used).

**The routine** (`kgPlan(p, h)` returns a spot):
- 6 to 11: work.
- 11 to 14: the market (town people at or near the stalls; hamlet people at their well).
- 14 to 18: work.
- 18 to 21: sitting out (town people on the plaza benches, their front step or by the well; friends sit together; after the fence is settled Tobin and Ansel share a bench).
- 21 to 6: indoors. They walk to the door, then go out of sight. The house's window glow is on while anyone is home.

**New props:**
- A market row of four small stalls (bread, cloth, vegetables, toys) at z 26, x −12 to 12. The bread stall has an oven. These are solid in `KG.sol` and checked clear of the race route and the plaza.
- A low picket fence between H1 and H3 at z 26 (solid). The fence favour moves it to the middle.
- Window glow planes on each house (`zMat`), and two beehives.

## Review Focus

1. **The clock skipping.** The hour jumps (sleeping at home, `skipTo`, passing out) while you're in the kingdom. People should jump to their new spot, not walk for a minute or stand in a wall.
2. **Someone indoors is part of a favour step.** At night the favour giver is behind a door. Talking at their door must still advance or explain the step ("Lark's asleep. Come back in the morning.").
3. **Mood changing while a favour is open.** At Notorious, the person you need may be kept indoors. The step must still be reachable at their door.
4. **The bell rings with people out of sight.** `kgAct` must not make hidden people pose or pop into view.
5. **Old saves.** A `ru-kgd` without `fv`, or with `hint` 1 or 2 from before, must load; the hints carry on from the same number.

Each of these gets a check in the task that owns it (below).

---

### Task 1: Named people in the town, with routines

**Files:**
- Modify: `index.html` (the kingdom block: `KG_FOLK`, `kgPlan`, the citizen builder in `kgBuild`, `kgCitStep`; the market row, fence and window glow in `kgBuild`)
- Test: `S/kgp1.js` (scratchpad)

**Interfaces:**
- Produces:
  - `KG_FOLK`: an array of `{ id, n, job, home: 0–5, work: [x, z] | fn(h), shy: 0–2, col }`.
  - `kgPlan(p, h) → { at: [x, z], inside: bool, face?: number }`.
  - Each `KG.cits[i]` gets `.p` (its `KG_FOLK` row) and `.inside`.
  - `kgHome(i) → [x, z]` gives the door spot.
  - `kgWarp()` places everyone at their spot (used after a clock jump and under reduced motion).

- [ ] **Step 1: Write the check.** `S/kgp1.js` seeds `ru-hour` at 8, 12, 19 and 23 in turn, calls `kgEnter`, waits 2 s and asserts:
  - At 8, Tobin is within 3 m of (19, 34), and Dunn within 3 m of (0, 48).
  - At 12, at least six of the ten are within 8 m of the market row.
  - At 19, everyone visible is within 2 m of a bench, their front step or the well.
  - At 23, every citizen has `inside === true` and is hidden, and at least one house's glow is on.
  - Under `reduce`, the spots are the same (warped, not walked).
  - A clock jump from 8 to 20 with `CLOCK.off` puts everyone at their evening spot within 1 s.
  - No page errors.
- [ ] **Step 2: Run it. It fails** (there's no `KG_FOLK`).
- [ ] **Step 3: Implement** `KG_FOLK`, `kgPlan`, `kgHome`, `kgWarp`, the builder (each figure coloured from `col`: Pip smaller at 0.8 scale, Oma with an apron band, Bex with a small bell at the belt; all still round wooden toys) and the market row, fence and glow. `kgCitStep` walks each person to `kgPlan(p, cityHour()).at` at walking pace, slides round solids with `kgValid`, and warps when the target moved more than 30 m (a clock jump) or under `reduce`. The mood limit hides people by `shy` (shy 2 are the first two to stay in, shy 1 the next two) instead of by index.
- [ ] **Step 4: Run it. It passes.** Also run `node --check` on the extracted scripts.
- [ ] **Step 5: Commit** `"Kingdom: ten named people with homes, jobs and a day"`.

### Task 2: What they say, the crown hints, and the bell

**Files:**
- Modify: `index.html` (`KG_FOLK_SAY`, `kgFolkLine`, `kgTalk`; `kgAct` and `kgCitStep` for the bell)
- Test: `S/kgp2.js`

**Interfaces:**
- Consumes: `KG_FOLK`, `kgPlan` and `C.inside` from Task 1.
- Produces:
  - `KG_FOLK_SAY[id]`: `{ work, market, eve, door, lost, cold }`. Each entry is a string or `(c) => string` that returns `''` when it doesn't fit; `c` is `{ h, crown, mood }`.
  - `kgFolkLine(id, key) → string`: no repeat until that person's pool has been said, in memory only.
  - `KG_HINT = ['pip', 'tobin', 'bex']`.

- [ ] **Step 1: Write the check.** `S/kgp2.js` asserts:
  - Every person has at least 4 `work`, 3 `market`, 3 `eve`, 2 `door`, 2 `lost` and 2 `cold` lines.
  - Saying `work` for Oma eight times gives no repeat until all of hers are used.
  - With `crown` 0 and `hint` 0, talking to Tobin gives a `lost` line and leaves `hint` at 0; talking to Pip gives hint 1 and sets `hint` to 1.
  - An old save `{ v: 1, hint: 2 }` loads, and Bex then gives the third hint.
  - At Known (`crimTier` stubbed to 1), the `cold` pool is used for one talk in three.
  - Ringing the bell makes every visible person pose after their lag, while hidden people (indoors or over the mood limit) stay hidden and unposed.
  - Talking at a shut door at 23 gives a `door` line.
  - A word scan of the new text has 0 hard hits.
- [ ] **Step 2: Run it. It fails.**
- [ ] **Step 3: Write the lines and the code.** The lines are short and about their own lives. Some examples of the register:
  - Oma: "First batch is always for the gate. Dunn's up before anyone."
  - Tobin: "Forty buckets by noon. The well doesn't care who's king."
  - Lark: "Wren used to light these with me. He keeps sheep now."

  Relationships show in the lines: Tobin and Ansel on the fence, Juno and Marra about each other, Lark about Wren, Sefa about the hamlets. The hints are the existing three `KG_CIT` lines, said by Pip, Tobin and Bex. `kgSpots` adds "Knock" at a shut door at night.
- [ ] **Step 4: Run it. It passes.**
- [ ] **Step 5: Commit** `"Kingdom: their own lines by hour, crown and mood; hints from three people"`.

### Task 3: The hamlets' folk

**Files:**
- Modify: `index.html` (`BY_FOLK`; take the static folk out of the hamlet loop in `kgLand`; build the figures in `kgBuild`'s far-streaming scheme; `byFolkStep` from `kgStep`)
- Test: `S/kgp3.js`

**Interfaces:**
- Consumes: the builder, `kgPlan` and `kgFolkLine` (their rows live in the same `KG_FOLK_SAY` under their own ids).
- Produces: `BY_FOLK` rows shaped like `KG_FOLK`, with `ham: 0–3` in place of `home`; `byFolkStep(dt)`, which only steps and draws a figure within 160 m of you (120 with Reduce effects).

- [ ] **Step 1: Write the check.** `S/kgp3.js` asserts:
  - The three static folk per hamlet are gone from the merged mesh, and their `bySolid` circles are gone too (eight named figures take their place).
  - At 9, Brannoc is within 4 m of his mill, and Wren in his field.
  - At 12, both people in each hamlet are by its well.
  - At 23, they're indoors.
  - Standing 400 m away, no hamlet figure is stepped or drawn.
  - Talk works on each of them, and their lines don't repeat.
  - The draw-call count standing in the town is no higher than before plus 2.
- [ ] **Step 2: Run it. It fails.**
- [ ] **Step 3: Implement.** The figures are solid while standing still (the same as the old ones), and never solid while walking, so they can't trap you.
- [ ] **Step 4: Run it. It passes.**
- [ ] **Step 5: Commit** `"Kingdom: eight named people in the hamlets"`.

### Task 4: Three favours

**Files:**
- Modify: `index.html` (`KG_FAV`, `kgFav`, the `fv` field in `kgLoad`, `kgSpots`, Notes)
- Test: `S/kgp4.js`

**Interfaces:**
- Consumes: the people (Tasks 1 and 3), `kgFolkLine`, `cashAdd`, and `PHX.notes` (the same push pattern as `tunNote`).
- Produces:
  - `KG.s.fv = { letter: 0–3, fence: 0–4, ball: 0–2 }`, where `-1` means done.
  - `kgFav(id)` advances a favour and says its line.
  - `kgFavStep()` shows the ball's marker and moves the fence when done.

The favours:
1. **Lark's letter** (`letter`): Lark gives you a letter for Wren → Wren reads it and gives back a carved wooden bird → Lark puts it on her windowsill (a small prop that stays). Reward: ₹200 and a note.
2. **The fence** (`fence`): hear Tobin → hear Ansel → ask the king at the throne (he says "Halfway. Then it's nobody's.") → tell them both. The fence moves to the middle, and from then on they share a bench in the evening. Reward: a note, no cash.
3. **Pip's ball** (`ball`): Pip lost a wooden ball in the garden → it's behind one hedge, picked from `KG_HIDE` by a fixed hash → give it back. From then on Pip and Juno play catch at the plaza in the afternoon (not under reduced motion). Reward: a note.

- [ ] **Step 1: Write the check.** `S/kgp4.js` runs each favour from start to end by calling the Talk actions, and asserts:
  - The steps advance in order, and talking out of order gives a pointer line without skipping a step.
  - The rewards arrive once: reloading and repeating doesn't pay twice.
  - The notes are added once each.
  - At 23, with Lark indoors, "Knock" at H5 still advances the letter step.
  - At Notorious, where Lark is kept in by her `shy` value, the door still works.
  - The fence mesh and its solid rect move together, and the pair's evening spot is a shared bench.
  - No page errors.
- [ ] **Step 2: Run it. It fails.**
- [ ] **Step 3: Implement.** A favour giver with something to say shows a small "!" over their head (a sprite, hidden indoors).
- [ ] **Step 4: Run it. It passes.**
- [ ] **Step 5: Commit** `"Kingdom: three small favours"`.

### Task 5: Checks, docs and the PR

- [ ] The audits:
  - The coplanar audit in the town with the new stalls, fence, glows and hives.
  - The walk-through audit (nothing solid walkable, no walkable route blocked: the race route, the gateways, the well, the throne, the rules board, the bell).
  - 390 px and 1280 px, in light and dark themes.
  - Reduced motion and Reduce effects.
  - The word scan, the `node --check` of the inline scripts, the unused-code sweep, and the `no-undef` comparison against the previous run.
- [ ] Re-run `S/kgp1.js` to `S/kgp4.js` in turn, and check the Iron Reach, jungle and Hollowmere still load from the same scene (one of the existing `pr1lib` scripts).
- [ ] Update CLAUDE.md's `His kingdom, over the pass` section (the people, the routine, the hamlet folk, the favours, the `fv` save field).
- [ ] Take before-and-after screenshots: the plaza at 8, 12 and 19, a door at night, a hamlet at noon, and each favour's end. Send them, then open the PR, and don't merge.
