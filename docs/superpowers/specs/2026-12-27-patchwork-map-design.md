# The patchwork map: design

Status: draft for Rayan's approval. Nothing here is built yet.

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

## Approaches considered

1. **Each domain is its own place, entered through a pass in the Far Range** (like Lanternfall and the Underforge: a level far under the map, built the first time you go in, one loaded at a time). Light on phones. The phone map shows all the domains side by side, so the patchwork reads on the map; crossing a border is a short transition. **Chosen** (Rayan didn't object to it as the pick).
2. One continuous world round the whole range, walking from domain to domain. The most seamless, but far too heavy for phones and needs near and far versions of everything.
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

### 3. The Crossing (third PR)

A neutral market town where the borders meet, ruled by nobody. A hub with paths to the other domains.

### 4. The other domains (one PR each)

Project domains (true to the work):
- **The Neuron Fields** (the second paper): a landscape that is a feed-forward network, six districts in the six emotion colours, signals you can set off. Labelled as an illustration.
- **The Syntax Woods** (the first paper): trees grown as dependency trees, one sentence each, to climb; the Dependency Preservation Score carved at the entrance.
- **The Terraces** (AgriBridge): 28 fields, one per state, Karnataka's in gold where it was tested; open the water channels to fill them; the word for market in English, Hindi, Marathi and Kannada.

Fun domains:
- **The Iron Reach:** a factory domain run by hostile robots (drones, walkers and a big one guarding the core) that attack anyone who comes in. Fights through the existing staged-fight engine and the Ironside Arms weapons, with cover. The robots don't hunt the powered people.
- **The powered town** (the one with a story): a hidden town of people born with abilities, feared by the outside world. They have their own word for themselves and their own powers. A short, self-contained story, in which you meet the villain.
- **The glowing jungle:** giant trees and plants that light up at night, creatures that glow at a touch, floating islands in their own look, and a flying creature to ride over the canopy (it takes in the old Hanging Forest idea).
- **The Drowned Market:** a bazaar under a lake; swim between the stalls and dive for finds.
- **The Signal Flats:** a salt desert at night with giant dishes to turn and hidden tones to find.
- **The Scrap Belt:** fields of old machines; dig up parts and ride the old carts.

Minor side plots: a few domains get a small one each, like the city's side quests (a giver, a few steps, a reward). Proposed: the Drowned Market, the Signal Flats, the Scrap Belt and the kingdom. The project domains stay plot-free, so nothing is ever claimed about Rayan's work through a story.

### The villain (in the powered town)

A magician and scientist who wears a mask, important in Paid in Full 3. His own design, not Doom's:

- **His look:** a smooth pale mask (porcelain-like, a single thin line of gold across it), a long dark coat hung with brass instruments. No armour suit, no metal face plate, no green hood or cloak.
- **His magic:** spells cast as glowing diagrams and equations drawn in the air: magic and science as one method.
- **What he doesn't have:** a homeland like Latveria, a name like Victor, robot doubles, a rival who stretches, talking about himself in the third person, or rule over the whole patchwork. He's one domain's problem.
- **His voice:** short lines, subtext, no monologue or catchphrase; he has a reason.
- **Canon first:** he's written into `STORY.md` in RayanUpadhyay/paidinfull before the site's region is built, so the site and the games agree. Meeting him on the site is a quiet hint, with no mention of the game.

## Left to Rayan

- His name, his reason, and his part in Paid in Full 3.
- The powered people's own word for themselves, and the town's name.
- Which domains get side plots, if not the four proposed.

## Left to the builder

- The exact layout and size of each domain, how the passes look, the transitions, the props and the side plots' details, within the rules above.
- Phone budgets: lower counts and simpler shading with Reduce effects, as the Underforge does.
