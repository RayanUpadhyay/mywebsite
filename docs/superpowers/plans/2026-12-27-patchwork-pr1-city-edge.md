# Patchwork map, PR 1: the city's edge. Implementation plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Remove Goa, Delhi and Mumbai (and the airport that only existed to fly between them), widen the water round Bangalore into a shallow shelf you can wade and swim plus deep water beyond, and make the Far Range read as one ring of mountains round all of it.

**Architecture:** All in `index.html`. Removal is deleting the "Other cities" block and the "Airports" block plus every call site, then sweeping unused names. The water reuses the island block (`ISLE`) and the lake's swimming (`poolStep`, `SWIM`). The ring is a repainted horizon band (`ISLE.band`) in the city and a matching band in the Far Range scene (`MTN.sc`).

**Tech Stack:** Vanilla JS, Three.js r128, Playwright + Chromium (swiftshader) for checks.

**Spec:** `docs/superpowers/specs/2026-12-27-patchwork-map-design.md`, section "1. The city's edge".

## Global Constraints

- Everything stays in `index.html`; Three.js stays on r128; no build step.
- Don't touch the frozen Mandalink regions (compare against `git show 4d3c6d1:index.html`).
- No explicit words in plain text (word scan: 0 new hits).
- Top-level function names stay unique.
- Phones: no horizontal scroll at 390 px, touch controls intact; reduced motion respected.
- Every `localStorage` access in `try/catch`.
- The city keeps its name, Bangalore. Mandalink island, Lanternfall, the Underforge, the curiosities, the side quests, the notes and logs are unchanged.
- No meteor or disaster explains the map. No story is added.
- Commits as rayanupadhyay, no attribution lines.

## Decisions this plan makes (not in the spec)

- **The airport goes too.** Its only purpose is flights between Bangalore and the three cities (`APT_CITIES`, `APT_OPEN`). Removing it removes the taxi stand on the east edge, the phone map's airport stand and `aptPhoneGo`. Saved key `ru-air` is cleared once.
- **The ferry stays, to the Far Range only.** `ISLE_TO` becomes the one entry `['mtn', 'The Far Range', 'the mountains all round the sea']`. The pier's sign reads `FERRY` / `THE FAR RANGE`.
- **The pass is PR 2.** It opens straight onto the kingdom, so building it now would be a dead end.

## Review Focus

1. A returning visitor whose save says they're in another city or the airport (`ru-xc-*`, `ru-air`, a pinned waypoint there) must land in Bangalore, with no errors. Test: seed those keys, load `?room`, enter, go to the city: no page errors, `zone === 'blr'`.
2. Walking or driving into the shallow shelf: walking is allowed and starts swimming, cars stop at the sand. Test in Task 3.
3. The `#worldBack` button, Go home and Travel, from the Far Range and from the shelf, must all still work. Test in Task 4.
4. Phone map zoomed all the way out at 390 px: the ring is drawn and nothing overflows. Test in Task 4.
5. Flock and the news feed used to list city boss wins (`XC_P` in the feed at the "Object.keys(XC_P)" line): no error and no city lines. Covered by Task 1's error check with the feed open.

---

### Task 1: Remove the three cities and the airport

**Files:**
- Modify: `index.html`

**Interfaces:**
- Produces: zones `'xc'`, `'xin'` and `'apt'` no longer exist; `ISLE_TO` has one entry; `clearOldTrips()` is not a function, the clearing is one `try` line next to the `retired stories` block.

- [ ] **Step 1: Baseline.** Save main's checks: `git show origin/main:index.html > $S/main.html`, run `undef.sh` on it to `$S/undef-main.txt`, and run the sweep. Expected: the 13 names already known.
- [ ] **Step 2: Write the smoke test** `$S/pr1-smoke.js` (Playwright, the existing fake-MQTT and three.js routing from `now.js`): seed `ru-xc-bom`, `ru-xc-goi`, `ru-xc-del` = `'{"visits":2,"bosses":["xb_toll"]}'` and `ru-air` = `'{"v":1,"flights":3,"last":"bom"}'`; load `?room`; click `#enterBtn`; call `travel('city')`; wait 6 s; open the phone's Flock. Assert: no `pageerror`; `localStorage` has none of the four keys; `window.__z = zone` reads `'blr'` (expose a read through the existing debug hook, or check `#worldBack` text).
- [ ] **Step 3: Run it on main.** Expected: FAIL (the keys are still there).
- [ ] **Step 4: Delete the blocks.** Remove from `// ======================= Airports:` to just before `// ======================= retired: Kiran`, which covers the airport, the taxi stand, the flight and the whole "Other cities" block. Then remove each call site the grep below lists: the `apt`/`xc` branches in `valid`, the web swing (7576–7591), `canSwing`, `povBtn.onclick`, `evValid`, `xcBack`/`xcFightEnd` in the event code, `aptPhoneOk`/`aptPhoneGo` and the `[data-apt]` click and button, the airport stand on the phone map, the `XC_P` lines in the news feed, `xcLight` in `hourNow0`'s fade, `xcCam` and its call in the frame loop, `xcBackLabel` in the stand-ins, the `#worldBack` branches. `aptPhoneOk` is also a general "phone actions allowed" check: keep its other uses working by replacing it with the condition minus the removed zones, named `phActOk()`.
  Grep: `grep -n "XC\.\|XC_\|xc[A-Z]\|APT\|apt[A-Z]\|'xc'\|'xin'\|'apt'" index.html`. Expected after: no matches outside the frozen regions and comments that say they were removed.
- [ ] **Step 5: Clear the old saves.** Next to the `retired stories` line add one `try` that removes `ru-air` and `ru-xc-bom`, `ru-xc-goi`, `ru-xc-del`.
- [ ] **Step 6: Point the ferry and the swim at the Far Range only.** `ISLE_TO` as above; the pier sign; `isleAsk`'s text drops "to the other cities" and "fly home from the airport there" (the Far Range's own back button brings you home); the island's first-visit line drops Goa.
- [ ] **Step 7: Sweep.** Repeat the unused-name sweep until nothing new appears; run `undef.sh` and diff against main. Expected: the same 13 sweep names; `undef` identical.
- [ ] **Step 8: Run the smoke test.** Expected: PASS, no page errors.
- [ ] **Step 9: Commit** `Remove Goa, Delhi, Mumbai and the airport`.

### Task 2: The Far Range all the way round

**Files:**
- Modify: `index.html` (`buildIsland`'s `pan` texture; `buildMtn`)

**Interfaces:**
- Consumes: `ISLE.band`, `MTN.sc`, `tex`.
- Produces: `rangePan(towardCity)` returns the painted canvas texture of the range; `buildIsland` uses `rangePan(false)`, `buildMtn` uses `rangePan(true)`.

- [ ] **Step 1: Write `rangePan(towardCity: boolean) -> THREE.Texture`.** It's the existing `ridge` painter moved out of `buildIsland`, painting overlapping snowy ridges over the full 0 to 1 width (no towers, no palms, no Goa hills): three layers, the far one 300 to 340 px tall with snow from 60%, the near one 110 to 170 px with no snow. With `towardCity`, the stretch u .45 to .55 is low sea with Bangalore's skyline (`towers`, the old helper) across it.
- [ ] **Step 2: Use it in `buildIsland`** for `ISLE.band`; in `buildMtn`, add the same kind of band (cylinder radius 600, its own material, `fog: false`, follows the camera like `ISLE.band` follows `BLC.sky`), rotated so the city sits behind the jetty (south).
- [ ] **Step 3: Check by eye.** Screenshot at 1280x720 and 390x844, day and night (`?weather` doesn't apply; use `CLOCK.off`), from the beach facing north, east, south, west, and from the Far Range jetty facing south. Expected: mountains in every direction from the city, no city silhouettes; the city's skyline across the water from the jetty.
- [ ] **Step 4: Commit** `The Far Range rings the city`.

### Task 3: The shallow shelf and deep water

**Files:**
- Modify: `index.html` (`ISLE`, `isleOk`, `blrValid` edge check, `buildIsland`, `isleStep`, `poolStep`, `driveStep`'s and `bringCar`'s water checks, `islePhMap`)

**Interfaces:**
- Produces: `ISLE.shelf = 470` (map units: the shallow water runs from the sand at 409 out to 470); `inShelf(mx, mz) -> boolean` is true past `ISLE.edge` and inside `ISLE.shelf`, off the pier.

- [ ] **Step 1: Test** `$S/pr1-shelf.js`: in the city, teleport to map (0, 430) through `pos` and `toLocal`; step forward 2 s with `keys.w`. Assert `SWIM.on === true` and `SWIM.lake === false`; teleport to (0, 468) facing out: the button reads `Swim out` and walking further keeps you inside 470; drive a car (`bringCar`) towards the beach: it stops before 409.
- [ ] **Step 2: Run it.** Expected: FAIL (you can't stand past 409 except on the pier).
- [ ] **Step 3: Implement.** `isleOk` allows `inShelf`; `poolStep`'s lake branch also swims when `inShelf` (same dive and tint, with `SWIM.sea = true` and its own line: "You wade into the sea. It's shallow for a long way out."); the sea's colour gets a lighter band (a second texture or vertex colours) between 409 and 470 so the shelf reads; a few sandbars (flat sand planes through `flatClip`) and buoys marking 470; `isleStep` moves the `Swim out` button to the shelf's edge (`edge > ISLE.shelf - 3`); cars and `bringCar` treat `inShelf` like the lake.
- [ ] **Step 4: Run the test.** Expected: PASS.
- [ ] **Step 5: Audits.** Coplanar audit within 60 m of (0, 430) and the walk-through audit along the beach. Expected: no new pairs.
- [ ] **Step 6: Commit** `A shallow shelf round the island, deep water beyond`.

### Task 4: Map, menus, docs and final checks

**Files:**
- Modify: `index.html` (`islePhMap`, the phone map's zoom limits, Help's text), `CLAUDE.md`, `README.md`

- [ ] **Step 1: Phone map.** Allow zooming out until the whole sea shows (span up to 1100); `islePhMap` draws the shelf in a lighter blue and the range as a ring of grey-white peaks at the frame's edge, labelled "The Far Range"; the pier's label says "Ferry to the Far Range". Test at 390x844: zoom out fully, screenshot, `scrollWidth === 390`.
- [ ] **Step 2: Ways home.** Test: from the Far Range, `#worldBack` (label "Ferry back to Bangalore") lands you on the pier; Travel → Bangalore streets works from the shelf while swimming. Expected: no page errors, `SWIM.on` false after.
- [ ] **Step 3: Docs.** CLAUDE.md: rewrite the 3D-world line (no other cities; the shelf; the ring; the airport gone), drop the "other cities" parts of the walk-through, layering, coplanar and vehicle-camera bullets, and fix any line naming Goa, Delhi, Mumbai, `xc*`, `XC_*` or `APT`. README: the same.
- [ ] **Step 4: Full checks.** Syntax check, `undef.sh` diff (same as main), sweep (the 13 names), word scan (0 new), frozen regions unchanged, the smoke, shelf and map tests, desktop and 390 px, a screenshot pass.
- [ ] **Step 5: Commit, push, PR.** Commit `Docs for the city's edge`; push the branch; open the PR with the screenshots.
