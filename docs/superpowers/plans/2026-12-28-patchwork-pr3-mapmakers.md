# Patchwork map, PR 3: the Mapmakers' Town and one world beyond the range. Implementation plan

> **Revised 28 Dec 2026 (Rayan):** no gates anywhere beyond the Far Range. The fork, its arch and the separate `'mmt'` zone below were built and then replaced: the kingdom and the town are regions of one connected scene (zone `'kgd'`), joined by open land with visible borders, ten sectors round the town, unfinished ground and a painted horizon for the domains not built yet, and near/far streaming. Tests: `pr3-mmt.js` (walkable path from the kingdom into the town, every opening open, a border crossed on foot in one zone, the arguments, your map, streaming, no gate functions left) and `pr3-edges.js` (leaving, reload, phone, draw calls).

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A round town where the domains' borders meet, ruled by nobody. It has these parts:

- Six mapmakers, each with their own map of the patchwork on the wall, all different and mostly wrong.
- A floor map in the plaza that nobody agrees on.
- Three arguments you can settle with something you've really done.
- Your own map, which fills in as you visit places and which you pin up beside theirs.
- A road from the kingdom.

**Architecture:** All in `index.html`, one block headed `the Mapmakers' Town`, right after the kingdom's block. It works like the kingdom:

- its own scene and zone (`'mmt'`, scene `MM.sc`, built once by `mmBuild`);
- movement checked by `mmValid`, using circles `MM.circ` and the ring wall;
- one action button (`MM.btn`, E), chosen by `mmSpots`.

It's reached from a fork off the kingdom's valley road. `kgEnter(at)` takes an optional `[x, z, yaw]`, so coming back lands you at the fork.

**Tech Stack:** Vanilla JS, Three.js r128, Playwright + Chromium (swiftshader).

**Spec:** `docs/superpowers/specs/2026-12-27-patchwork-map-design.md`, section "3. The Mapmakers' Town".

## Global Constraints

- Everything in `index.html`; r128; no build step; top-level function names unique.
- No ruler, no story. The arguments are the only plot. No lines about domains that aren't built yet: the floor map shows blank patches marked "?", and nothing more.
- The mapmakers are ordinary people (`avatar(crowdLook(n))`), with short lines in their own voices. Rayan's character isn't here.
- Saved as `ru-mmt` (`{ v: 1, seen, pin, set: [] }`).
- The usual rules apply:
  - the word filter;
  - the frozen Mandalink regions;
  - phones at 390 px;
  - reduced motion;
  - every `localStorage` access in `try/catch`;
  - no coplanar faces.

## Review Focus

1. Leaving by Go home or Travel from the town hides its button. Test in Task 2.
2. A save with all three arguments settled reloads with the corrected maps and the reward not paid twice. Test in Task 2.
3. An argument can't be settled without the fact: no button, and a hint of where to go. Test in Task 1.
4. A 390 px phone: no sideways scroll, and the button clears the joystick. Test in Task 2.

---

### Task 1: The fork, the town, the mapmakers, the arguments and your map

**Interfaces:**
- Produces:
  - `MM`, `MM_PEOPLE`, `MM_ARGS`;
  - `mmBuild()`, `mmEnter()`, `mmLeave()`, `mmValid(x, z)`, `mmStep(dt, now)`;
  - `mmSettle(id)`, `mmMapDraw(canvas)`;
  - `kgEnter(at)`.

- [ ] **Test `pr3-mmt.js`:**
  1. In the kingdom, at the fork, the button reads `To the Mapmakers' Town`. Press it: `zone === 'mmt'`.
  2. Walk in from the gate for 6 s: still in the town, valid the whole way.
  3. At Bento, with `ru-summit` unset, the button reads `Talk to Bento` (no settling). Set `MTN.done = true`: it reads `Settle it: the flag on the summit`. Press it: `MM.s.set` includes `'flag'`.
  4. At the "Your map" board, `Pin up your map`: `MM.s.pin === 1`.
  5. Settle the other two (with `KG.s.crown = 1` and `EXP.survey = true`): `CASH.v` goes up by exactly 500, once.
  6. `Back to the kingdom road`: `zone === 'kgd'`, within 6 m of the fork.
  7. No page errors.
- [ ] Run it: FAIL.
- [ ] Build it. Run it: PASS. Coplanar audit at the plaza, a map wall and the gate: 0 pairs. Commit.

### Task 2: Edges, docs, ship

- [ ] **Test `pr3-edges.js`:**
  - **Leaving:** Go home from the town hides `MM.btn`, and the zone is no longer `mmt`.
  - **Reload:** a seeded save with all three settled reloads with three corrected maps, and `CASH.v` doesn't change on entering.
  - **Phone:** at 390 x 844 with touch, `scrollWidth` is 390 and the button clears `#joy` and `#jumpBtn`.
- [ ] **Docs:** a bullet in CLAUDE.md, a note in the 3D-world line, a line in README.
- [ ] **Checks:** syntax, undef, sweep, word scan, frozen regions, and every PR 2 and PR 3 test.
- [ ] Commit, push, open the PR.
