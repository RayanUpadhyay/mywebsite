# The patchwork map: design

Status: approved by Rayan on 27 Dec 2026 ("ok build it"), with the Archive of Sounds dropped. Revised on 28 Dec 2026: no gates anywhere beyond the Far Range. The world beyond is one connected land, and the climb over the range is the only way in and out of Bangalore (see "Revision: one world beyond the range").

## Why

Rayan wants the 3D world beyond the city to feel like a patchwork of separate domains side by side, each with its own look and rules (the feel of a "battleworld"), without copying anything from Marvel. The map isn't explained by a disaster or the meteor: the domains simply are like that. The point is fun exploration. Story lives in the Paid in Full series; the new places only get minor side plots, except one region that has a short story of its own.

## Goals

- Bangalore stays the heart of the world, cut off by a wide ring of water and, beyond it, the Far Range: a ring of mountains that separates the city from everything else.
- Beyond the Far Range: a set of domains, each distinct to look at and to play, reached through passes in the range.
- Rayan's character gets a small kingdom of his own that he rules, the first domain over the pass.
- Some domains carry Rayan's projects (playfully, but every claim about his work stays true); others are just for fun.
- Phones keep working: 390 px, touch controls, reduced motion, smooth frame rates.

## Non-goals

- No rename of the city (the "New BLR" idea was dropped).
- No explanation of why the map is shaped this way: no meteor, no disaster, no world ruler.
- No changes to Mandalink island (it exists outside space and time; its code is frozen), Lanternfall, the Underforge, the city's side stories (the curiosities; Meera, Ravi uncle, Mr. Kamath), or the notes and logs in the prison and the crypt. All of those stay.

## Anti-goals (a failure even if it works)

- Anything that reads as a copy of Marvel: the name Battleworld; one ruler of the whole patchwork; X-Men names (mutant, X-anything), a school for gifted youngsters, a bald telepath, a magnetic villain in a helmet, robots that hunt the powered people; Doctor Doom's look or ways (see the villain below).
- Anything that reads as a copy of Avatar: tall blue-skinned people, the name Pandora, the sacred glowing willow, its creatures.
- Anything from the block-building game the site never names.
- A big story on the site. The games stay low-key: no "coming in Part 3" lines.
- Invented achievements or facts about Rayan in the project domains.

## Constraints

- Everything stays in `index.html`; Three.js r128; no build step.
- The site's rules from `CLAUDE.md`: the word filter, the frozen Mandalink regions, no Marvel/DC (the two companion skins are the only exception), Rayan's character unnamed and speaking about Rayan in the third person, the dialogue rules (short lines, subtext, every villain has a reason, no catchphrases or monologues), factual content, the coplanar and walk-through audits, unique function names.

## Revision: one world beyond the range (28 Dec 2026)

Rayan's ruling: Bangalore is the only closed-off place, and **climbing the Far Range to the summit and crossing the ridge** is the one way in and out. Beyond the ridge there are no gates, arches, buttons or fades between regions: every region joins the next by open land, with a border you can see (the ground changes colour, a line of low border stones) and walk straight across.

- **One scene** (the kingdom's, zone `'kgd'`). The Mapmakers' Town is the hub in the middle, where ten sectors meet; his kingdom is the sector nearest the range, right below the far side; the other nine sectors are the domains still to come.
- **Domains not built yet** are open but unfinished ground (bare earth tinted towards what's coming, survey stakes and string), and are painted on the horizon in the direction they lie. Nothing names them yet.
- **Streaming:** each built place has a near group and a cheap far silhouette, swapped by distance; the ground is one grid in culled chunks. Phones keep the frame rate of the kingdom alone.
- **His kingdom** keeps its town wall as part of its look, with open gateways (south to the valley road, north to the road to the Mapmakers' Town). He stays in his own kingdom: past its border he waits at the north gateway.
- **The climb** (its own PR): the gate on the Far Range's east coast and its trail of blue cairns go. The climb to the summit has its dangers and checkpoints; at the flag you see Bangalore behind you and the patchwork ahead (the Far Range's horizon painted with the domains on that side); "Cross the ridge" brings you down into the kingdom's valley, facing back up at the range; "Back over the pass" returns you to the summit. After the first climb a rope line makes later crossings quick. Built on 28 Dec 2026: three checkpoints (base camp, the halfway hut, high camp), a slip sends you back to the last one and nobody gets hurt; the dangers are scree, a rockfall gully, wind on a ledge (Hold on touch), ice (crouch for grip), a whiteout with glowing cairns and a snow bridge that cracks, with a warmth meter up high.

This replaces approach 1 below: the domains are no longer separate places behind passes.

## Approaches considered

1. **Each domain is its own place, entered through a pass in the Far Range** (like Lanternfall and the Underforge: a level far under the map, built the first time you go in, one loaded at a time). Light on phones. The phone map shows all the domains side by side, so the patchwork reads on the map; crossing a border is a short transition. First chosen; replaced on 28 Dec by approach 2 (see the revision above).
2. One continuous world beyond the range, walking from domain to domain. The most seamless; it needs near and far versions of everything, which the revision does with streaming. **Chosen on 28 Dec.**
3. Option 1 plus low-detail outlines of the neighbouring domains on each border's horizon. A good later add-on once the domains exist.

## The plan

### 1. The city's edge (first PR)

- Remove Goa, Delhi and Mumbai and everything only they use (the `XC_*` / `xc*` code, their shops, bosses, traffic, train, the ferry, the pier's swim menu and `ISLE_TO`), then sweep what's left unused and run the `no-undef` comparison.
- A much wider ring of water round Bangalore: a shallow, swimmable band near the shore, deep water further out.
- The Far Range becomes a ring of mountains round all of it, with a pass for each domain (one at first, opening more as domains are added).
- The phone map zooms out to show the city, the water, the range and the domains.

### 2. His kingdom (second PR)

The first domain over the pass. A small, cheerful place he rules; all play, no plot (a small side plot at most).

- A little castle to explore, with a throne room: he sits on the throne, and you can sit on it too.
- Little block citizens who copy whatever he does.
- A big build plaza: his take-turns building, scaled up.
- A hide-and-seek garden and a short race round the walls.
- A board of his "royal rules": jokes and welcomes.
- It shifts with his mood, which already follows your criminal profile (a festival when he's Gentle, quiet and stern when he's Cold).
- No name for him or the kingdom on the site; no block-building-game look or words.

### 3. The Mapmakers' Town (third PR)

The centre, where the borders meet, ruled by nobody, reached on foot from the kingdom (no gate). Everyone here draws the patchwork: the walls are covered in maps of the other domains, many of them wrong and argued over. Each domain you visit adds to your own map, which you can pin up beside theirs. Paths lead from here to the other domains.

### 4. The other domains (one PR each)

Project domains (true to the work):
- **The Neuron Fields** (the second paper): a landscape that is a feed-forward network, six districts in the six emotion colours, signals you can set off. Labelled as an illustration.
- **The Syntax Woods** (the first paper): trees grown as dependency trees, one sentence each, to climb; the Dependency Preservation Score carved at the entrance.
- **The Terraces** (AgriBridge): 28 fields, one per state, Karnataka's in gold where it was tested; open the water channels to fill them; the word for market in English, Hindi, Marathi and Kannada.

Fun domains:
- **The Iron Reach** (built: the slag yard, the foundry and the core, each a fight; beating the Foreman shuts it down)**:** a factory domain run by hostile robots (drones, walkers and a big one guarding the core) that attack anyone who comes in. Fights through the existing staged-fight engine and the Ironside Arms weapons, with cover. The robots don't hunt the powered people.
- **The powered town, Hollowmere** (built: the Gifted in a hidden valley behind a ridge with one cleft; the long sleep, Nima's beads, and one quiet meeting with Ranger at Asha's bedside; his reason left open) (the one with a story): a hidden town of people born with abilities, feared by the outside world. They have their own word for themselves and their own powers. A short, self-contained story, in which you meet the villain.
- **The glowing jungle** (built: two hill villages joined by living root bridges, glowing frogs, the floating islands and the glider to the nest)**:** giant trees and plants that light up at night, creatures that glow at a touch, floating islands in their own look, and a flying creature to ride over the canopy. Under the glow, hill villages and living root bridges grown from tree roots, as in Meghalaya, so it has a culture of its own.
- **The Kite Coast:** a windy cliff village where everyone flies kites. Messages go by kite, each family's colours hang over its door, the sky is always full of them and in the evening the whole village flies at once. Learn to fly one, read the messages overhead, climb to the oldest kite-maker's lookout.
- **The Wandering Town:** a town on huge wheels that never stops crossing a salt plain; markets, gardens and rooftops that sway as it rolls; people who never stand still. Climb between its levels, watch the view change, help at the front, where they steer by the stars.
- **The Garden of Retired Machines:** where old robots go once they stop working. They tend the gardens slowly, play board games, repair each other and remember their old jobs: the quiet opposite of the Iron Reach.

Dropped: the Drowned Market, the Signal Flats, the Scrap Belt, the Crossing, the Archive of Sounds (Rayan: "no sounds stuff") and the gimmick-based ideas (the Giant's Garden, the Sky Docks, the Gravity Quarter, the Clockwork City, the Fairground). Rayan wants each place defined by who lives there and how they live, not by one trick.

Minor side plots: a few domains get a small one each, like the city's side quests (a giver, a few steps, a reward). Proposed: the Kite Coast, the Wandering Town, the Garden of Retired Machines and the kingdom. The project domains stay plot-free, so nothing is ever claimed about Rayan's work through a story.

### The villain: Ranger (in the powered town)

**Ranger**, a magician and scientist who wears a mask, important in Paid in Full 3. You meet him in the powered town. Everyone, on the site and in the games, calls him Ranger. His real name is **Soham**, kept for Paid in Full 3: that game is the first place his real name and his face are revealed, so neither appears anywhere a player can see (not on the site, not in Past Due). "Soham" is written only in `STORY.md` and the planning docs. On the site he stays low-key: no lore, no teasers. His own design, not Doom's:

- **His look:** a smooth pale mask (porcelain-like, a single thin line of gold across it), a long dark coat hung with brass instruments. No armour suit, no metal face plate, no green hood or cloak.
- **His magic:** spells cast as glowing diagrams and equations drawn in the air: magic and science as one method.
- **What he doesn't have:** a homeland like Latveria, a name like Victor, robot doubles, a rival who stretches, talking about himself in the third person, or rule over the whole patchwork. He's one domain's problem.
- **His voice:** short lines, subtext, no monologue or catchphrase; he has a reason.
- **Canon first:** he's written into `STORY.md` in RayanUpadhyay/paidinfull before the site's region is built, so the site and the games agree. Meeting him on the site is a quiet hint, with no mention of the game.

## Left to Rayan

- His reason, and his part in Paid in Full 3. (His name is settled: Ranger, real name Soham, revealed only in Paid in Full 3.)
- His reason (left open for now; the town is built without it). The powered people call themselves the Gifted, and the town is Hollowmere (decided).
- Which domains get side plots, if not the four proposed.
- The order of the domain PRs after the first three (proposed: the Iron Reach, the powered town, the jungle, the Kite Coast, the Wandering Town, the Garden, then the three project domains).

## Left to the builder

- The exact layout and size of each domain, how the passes look, the transitions, the props and the side plots' details, within the rules above.
- Phone budgets: lower counts and simpler shading with Reduce effects, as the Underforge does.
