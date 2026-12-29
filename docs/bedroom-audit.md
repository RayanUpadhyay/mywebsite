# The bedroom: realism audit

Taken on main (891b32e) with `?room`, before any change. Desktop is 1280x720 and the phone is 390x844 with touch. Each set was taken with Fancy graphics off and on, Reduce effects on, the light and dark themes, and `?weather=rain` and `?weather=night`. There were no page errors in any run.

How the room is lit now: a hemisphere light (.55) and an ambient light (.18), one sun (a directional light, .7, casting a 1024 px shadow map on desktop only, `shadowMap.enabled = fine`), the floor lamp (a point light, .9) and the hall light. There's no tone mapping and no post-processing in the room; both only run in the city. So Fancy graphics changes nothing in the bedroom today: under 3% of pixels differ, and those are the character and the floating particles.

## Floating objects and missing contact shadows

- On phones nothing has a shadow at all, because the shadow map is off there. Every piece of furniture looks pasted onto the floor.
- On desktop the only shadows come from the one sun. They fall off to one side and are faint under the strong hemisphere and ambient light. Nothing gets the dark line where it actually touches the floor: the desk legs, the chair, the record crate, the record table, the side table, the beanbag, the bookshelf, the floor lamp's base or the tree's presents.
- Things standing on surfaces have no contact shadow either: the laptop, phone and pencil cup on the desk, the papers, everything on the shelf (books, sleeves, gadgets, the box), and the plant pot.
- The wall frames (the six sleeves, the portrait, the boards, the corkboard) sit flat on the wall with no shadow line under or behind them.

## Light leaks, blown-out highlights and colour casts

- **The floor lamp blows out the AgriBridge wall.** The point light sits 45 cm from the side wall, so the wall round the map reads almost pure white. On the phone's map view the shade also covers the start of "AgriBridge" and of the line under it. This one hurts readability, so it's first on the list.
- The corners have no shading. Wall-to-wall, wall-to-floor and wall-to-ceiling joins are the same brightness as the middle of the wall, so the room reads as flat cards rather than a lit space.
- The ceiling is evenly lit, with a hot spot round the pendant. There's no falloff towards the edges.
- White surfaces clip: the bookshelf, the papers on the desk, the skirting and the door frame are at or near pure white in the dark theme, with no tonal detail.
- No colour casts that need fixing: the floor and walls are a warm peach under warm light, which is the room's look. The blue accent wall is flat but correct.
- The weather previews only change the window and its light beam. On a rainy or night preview the room itself is as bright as on a clear day, which is fine (the pendant is on), so nothing to fix there.

## Scale mismatches, and placement that looks too neat

- The floor planks are 42 cm wide and 1.7 m long (the texture's 8 rows repeated 3 times across 10 m). Real planks are 12 to 20 cm wide. The floor reads as tiles from across the room.
- The planks repeat every 3.3 m in both directions, with the same lightness pattern each time.
- The shelf is laid out in perfect rows: books stood straight and evenly spaced, gadgets centred in their bays, the album sleeves square to the shelf edge.
- The record crate's sleeves are evenly spaced and all at the same angle.
- The wall's six sleeves are an exact 3x2 grid. That one's deliberate and it frames the music, so I'd leave it.
- The desk is in order: the laptop square to the edge, the paper stack perfectly aligned.

## Surfaces that look like plastic, and visible tiling

- All the furniture uses `roughness .8, metalness 0` with flat colour: the chair, the speakers and the record table (flat grey boxes), the bookshelf, the side table, the lamp. There's no variation across a surface, so everything reads as the same matte plastic.
- The laptop is one flat grey with no brushed or anodised feel, and the speakers have no grille texture.
- The desk's wood grain tiles visibly: the same stripes repeat across its top.
- The walls are a flat colour (with a faint noise on some), with no paint texture or variation near the floor.
- The beanbag is a smooth sphere with no fabric or folds.

## What must stay exactly as it is

The portrait, the two paper boards, the AgriBridge map, the desk with the phone and the drawers, the crate and turntable, and the shelf all stay readable. No change may lower the contrast of their text or covers. The palette, brightness and mood stay the same. Every egg, label and marker, the drawers, the window weather, the clock, the character and the pet, and the Start here and Tour flights keep working.

## Frame time and draw calls before any change

Headless Chromium on SwiftShader (software rendering), so the milliseconds are only good for comparing before with after; on a real GPU the room runs at the display's rate. Draw calls and triangles are exact.

| Setting | Busiest view | Draw calls | Triangles | Median frame (SwiftShader) |
|---|---|---|---|---|
| Desktop, default | corner looking at the whole room | 834 | 41,298 | 167 ms (slowest view: 267 ms) |
| Desktop, Fancy on | same | 832 | 41,288 | 167 ms (slowest view: 267 ms) |
| Desktop, Reduce effects | same | 846 | 40,878 | 133 ms (slowest view: 133 ms) |
| Phone 390x844 | same corner | 452 | 29,576 | 67 ms (slowest view: 67 ms) |

Page size before: index.html is 3,192,244 bytes.

## After the five passes

| Pass | What changed |
|---|---|
| 1. Geometry and detail | Planks 24 rows to the texture, of seeded random lengths, so the floor no longer reads as tiles or repeats; chamfered edges on the bedroom's boxes; skirting on the two walls that had none and a cornice; pens in the cup. |
| 2. Materials | Roughness maps drawn on canvases: the floor's follows its planks (rougher joints, scuffs, fine scratches), and shared ones for wood, plaster, fabric, metal and the plastics. Desktop only, off with Reduce effects and at governor level 4. |
| 3. Grounding and light | Soft contact shadows under everything whose foot is on the floor (every leg, the crate, the beanbag, the shelf, which carries its own as it swings); gradients where the walls meet the floor and the ceiling; the floor lamp moved clear of the AgriBridge map's title and its light lowered into the shade (.9 to .72 by day, 1.3 to 1.1 at night); the env map's window moved to where the window really is; a faint reflection on the varnished floor (desktop only). |
| 4. Atmosphere | Light from the second paper's board and the AgriBridge map spills softly onto the wall round them, drawn behind the displays so nothing covers their faces. The room's existing distance fog (9 to 22 m) is unchanged: anything heavier only greys the far wall of a 10 m room. The dust in the window's beam was already there. |
| 5. Post-processing | With Fancy graphics on: ACES with a light grade (a little more colour, a slight S-curve, warmer shadows) in three's custom tone-mapping slot, so it costs no extra pass. The boards, map, screens, portrait and sleeves opt out and keep their exact colours. With Fancy off the room renders exactly as before. |

**Left as it is:** the wall round the AgriBridge map still reads near white by day. It faces the window, so both directional lights hit it square-on, and its value is far past white before tone mapping; darkening it would change the room's look. The map itself, its title and the download plate are clear and readable.

**Checks:** no page errors in any run (desktop and 390 px; Fancy on and off; Reduce effects; light and dark themes; `?weather=rain` and `?weather=night`). The coplanar audit from inside the room finds only the one pair main already had (the voicemail card). All interactive things are unchanged.

**Frame times** (SwiftShader, median of the slowest view, the overview from the doorway):

| Setting | Before | After | Draw calls (busiest view) |
|---|---|---|---|
| Desktop, default | 267 ms | 350 ms | 834 → 840 |
| Desktop, Fancy on | 267 ms | 350 ms | 832 → 844 |
| Desktop, Reduce effects | 117 ms | 133 ms | 846 → 856 |
| Phone 390x844 | 67 ms | 67 ms (every view the same as before) | 452 → 463 |

SwiftShader runs the shaders on the CPU, so the desktop's per-pixel cost (the roughness maps and the floor's reflection, which phones don't get) shows up far more than it would on a GPU, where the room runs at the display's rate. The frame-rate governor still steps everything new down: level 3 drops the tone mapping, level 4 the roughness maps, the floor's reflection and the corner shading.

**Page size:** index.html 3,192,244 → 3,214,173 bytes. Every texture is drawn on a canvas at load; nothing new is downloaded.
