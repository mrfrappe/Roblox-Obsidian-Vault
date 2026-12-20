---
title: Dive for an Egg Game Design
date: 2026-12-20
tags: [project, dive-for-an-egg, game-design, diving, collection]
status: untested
---

# Dive for an Egg Game Design

*Dive for an Egg* is Sachin's original Roblox game: players dive down one enormous water chute, **tag** fish that burst out of holes in the walls, and each tagged fish turns into an **egg** that rolls a rarity, from Common to Universal. You carry the egg up, take it home and hatch the fish into **your own pool**. Oxygen is the wall: you start with about 15 seconds of breath, and rebreathers and tanks let you go deeper, where it is darker and the fish are rarer. The art is the chunky, flat-shaded low-poly look of the "steal / for a …" simulators ([[Steal a Brainrot]], [[Steal An Egg]]). The loop borrows depth progression and rarity telegraphing from [[Fisch]] and the roll-reveal from [[Sols RNG]]. Nothing here is final; every number is a starting point to tune.

## Pitch in one line

"Hold your breath, tag a fish, watch the egg roll." A 10-second clip shows a diver's flashlight sweeping a black wall, a fish bolts out, the spear hits, and an egg swells bigger and bigger until it lands on **1 in 24,000 · Universal**.

## Decisions so far

| Topic | Decision | Source |
|---|---|---|
| Depth limiter | **Oxygen**. Start with ~15 s of breath, upgrade to a rebreather, then tanks | Sachin, 2026-12-20 |
| Catching | Tag a fish with your spear or harpoon; it turns into an **egg** and plays a rarity roll | Sachin, 2026-12-20 |
| Rarity | The **same species** comes in every tier, Common up to Universal; odds shown as "1 in N" | Sachin, 2026-12-20 |
| Home base | Each player has a **personal pool** at their plot; fish you hatch swim in it. Replaces pens and aquariums | Sachin, 2026-12-20 |
| Carrying | You carry a limited number of eggs, starting at **one**; upgrades add more | Sachin, 2026-12-19 |
| Depth levels | Sachin will send the list; the stage table below is a placeholder | Pending |
| Does the pool earn cash? | **Undecided** | Open |
| Hatch at home or on the spot? | Leaning home pool; hatch-on-tag is the alternative | Open |

## Core loops

| Loop | Length | What happens |
|---|---|---|
| Minute | 15–90 s | Dive → scan walls → a hole rattles → fish bursts out → aim and tag → egg roll plays → hands full or oxygen low, so swim up |
| Session | 10–20 min | Surface → carry egg to your plot → hatch it into your pool → buy a better spear, oxygen or light → push deeper |
| Long term | days–weeks | Complete the Fishdex in every tier, chase Divine and Universal versions of favourite fish, fill and upgrade the pool |

**Fail state:** run out of oxygen and you black out, float to the surface and **lose the eggs you were carrying**. Pool fish are never lost. Every dive is "one more fish, or surface now?".

## Oxygen

Oxygen is the only hard gate. Depth is never walled off: you *can* swim down, but if you cannot get back up you lose your eggs. Show a bubble meter and a ghost marker for "point of no return" (the depth where remaining oxygen just covers the swim up at current speed).

| # | Oxygen gear | Air | Unlock idea |
|---|---|---|---|
| 0 | Own breath | 15 s | Start |
| 1 | Rebreather | 30 s | First shop buy |
| 2 | Small tank | 60 s | Early game |
| 3 | Twin tanks | 100 s | Mid game |
| 4 | Deep tank | 160 s | Twilight depths |
| 5 | Abyss rig | 240 s | Late game |
| 6 | Nautilus pack | 360 s | Endgame |

- Base swim speed ~16 studs/s, so 15 s of breath is roughly 120 studs down and back. Fins raise speed (1.0× → 1.3× → 1.6× → 2.0×) and so stretch every tank.
- Bubble breaths speed up below 25% air; the screen edges darken below 10%.
- Air bubbles drifting from vents in some caverns refill a few seconds, which gives route choices.

## The chute: stages (placeholder until Sachin sends the levels)

One vertical shaft, about 60 studs wide, with side caverns. Deeper stages are darker and roll better eggs.

| # | Stage | Depth (studs) | Visibility | Light needed | Air needed (approx) | Luck bonus |
|---|---|---|---|---|---|---|
| 1 | Sunny Shallows | 0–80 | Clear, sun rays | None | Breath | 1× |
| 2 | Kelp Drop | 80–220 | Green haze | None | Rebreather | 1.5× |
| 3 | Coral Shelf | 220–400 | Blue fade | Glowstick helps | Small tank | 2× |
| 4 | Twilight Wall | 400–650 | Dim, 40-stud sight | Flashlight | Twin tanks | 3× |
| 5 | Midnight Trench | 650–1000 | Black, 15-stud sight | Headlamp | Deep tank | 5× |
| 6 | The Abyss | 1000–1500 | Black, bioluminescence only | Floodlight | Abyss rig | 8× |
| 7 | The Floor | 1500+ | Glowing chamber | Any | Nautilus pack | 12× |

Visibility per stage comes from swapping `Atmosphere` Density/Haze/Color and a `ColorCorrectionEffect` on the client as depth crosses a threshold, tweened over 1.5 s. Deep stages need **Future** lighting so the player's `SpotLight` flashlight casts shadows ([[Lighting and Atmosphere]]). Add a brightness slider, as [[Fisch]] did for its dark zones. Light gear: None → Glowstick (8-stud glow) → Flashlight (cone 40) → Headlamp (hands free, 50) → Floodlight (70) → Sonar Pulse (pings holes every 10 s).

## Fish holes

- Wall **hole spawners** placed by tag (`CollectionService` tag `FishHole`). Each hole belongs to a stage and a short list of species.
- A hole telegraphs before a fish appears: bubbles at 2 s, rattle at 1 s, fish pops out at 0 s.
- Fish dart out on a short spline, swim a lap, then try to return. Deeper species are faster and dodge once.
- Spawning and tag hits live on the server; the client only plays the swim ([[Security and Anti-Exploit]]).

## Tag → egg roll

1. Spear hits the fish. It freezes, glows and **curls into an egg** (0.4 s).
2. The egg **rolls**: tier names flash on a ring around it, starting at Common, and with each step up the egg swells bigger, shakes harder and changes colour. Low results stop after 1–2 steps; a Universal climbs through every tier for about 4 s.
3. The roll lands with a banner: species name, tier, and odds such as **"1 in 200"**. Legendary and up play a server-wide announcement.
4. The egg goes into your hands (carry slots). If your hands are full you cannot tag until you surface.

The server decides the tier the moment the tag is confirmed and sends the result; the client only plays the build-up, so the roll cannot be faked ([[Networking and Remotes]]).

## Rarity ladder

Every species can roll every tier, so you can own a Common Clownfin and a 1 in 24,000 Universal Clownfin. The odds below are the base chance per egg before stage luck; Sachin's example range of 1 in 100 to 1 in 24,000 sits at the top of the ladder.

| Tier | Colour | Base odds | Look on the fish |
|---|---|---|---|
| Common | Grey | 1 in 2 | Base colours |
| Uncommon | Green | 1 in 5 | Brighter palette |
| Rare | Blue | 1 in 25 | Blue rim light |
| Epic | Purple | 1 in 100 | Purple glow + sparkles |
| Legendary | Gold | 1 in 400 | Gold skin, light beam |
| Mythical | Red | 1 in 2,000 | Fire-red skin, embers |
| Divine | White-gold | 1 in 8,000 | Halo, white glow, choir sting |
| Universal | Cosmic/galaxy | 1 in 24,000 | Galaxy texture, orbiting stars |

Stage luck divides the odds (Stage 5's 5× makes Legendary about 1 in 80). Tier looks are materials and particles on the **same mesh**, never a new model ([[Voxel and Brainrot Model Style]]). Size (Tiny to Colossal) can roll on top for extra variety. If luck boosts are sold for Robux, publish exact odds ([[Monetization Patterns]]).

## Weapons ladder

Aim is the skill. A hit tags the fish; higher tiers reach further, reload faster and track dodgers. The weapon models are being remade in Studio (the first versions looked wrong); Sachin is gathering references.

| # | Weapon | Range (studs) | Reload | Notes |
|---|---|---|---|---|
| 1 | Wooden Spear | 6 (jab) | 0.8 s | Starter |
| 2 | Bone Spear | 8 | 0.7 s | First upgrade |
| 3 | Throwing Spear | 25 | 2.0 s | Thrown, then retrieved |
| 4 | Speargun | 35 | 1.5 s | First gun |
| 5 | Harpoon Gun | 50 | 1.2 s | |
| 6 | Twin Harpoon | 50 | 1.2 s | Two bolts, hits dodgers |
| 7 | Shock Harpoon | 60 | 1.0 s | Stuns, no dodge |
| 8 | Sonar Harpoon | 70 | 1.0 s | Soft lock within 10° |
| 9 | Abyss Lance | 90 | 0.8 s | Endgame |

## Home plot and pool

- Every player gets a plot with a **personal pool**. Walk up with an egg and press Hatch: the egg cracks at the pool edge and the fish dives in. The pool shows off your best fish to everyone walking past.
- Pool upgrades add slots and size (start ~6 fish). When full, you choose which fish to release or sell.
- **Undecided:** whether pool fish earn cash over time (Steal a Brainrot style income) or the money comes from selling fish and eggs. The rest of the design works either way.
- Fishdex board by the pool: each species × tier you have hatched lights up.

## Carrying and upgrades

| Upgrade | Tiers |
|---|---|
| Carry slots (eggs held) | 1 → 2 → 3 → 5 → 8 |
| Oxygen | See the oxygen table |
| Fins | 1.0× → 1.3× → 1.6× → 2.0× |
| Light | Glowstick → Flashlight → Headlamp → Floodlight → Sonar Pulse |
| Pool size | 6 → 10 → 16 → 24 → 40 fish |

## Multiplayer and social

- 12–16 players share one chute, so you see other divers' lights below you and hear their Divine rolls.
- Pools sit side by side around the dock, so a Universal fish is public bragging.
- Friends diving together get +10% luck ([[Social Features and Multiplayer Hooks]]). Leaderboards: deepest dive, rarest roll, Fishdex completion.

## Monetization (first pass)

Passes: +1 carry slot, +50% oxygen, 2× luck, bigger pool, instant hatch. Products: luck potions, oxygen refill bought on the surface only (never mid-dive), egg skip-animation. Keep every stage reachable for free players ([[Monetization Patterns]]).

## Art, audio and effects direction

- **Models:** low-poly flat-shaded meshes, one palette texture per model. Fish 2–6 studs, wall holes as reusable pieces. Pipeline: [[Dive for an Egg Asset Pipeline]].
- **Egg roll** is the signature cue: plan its growth, colour steps, sound rises and banner as one timeline with [[VFX and Audio Brief]] and [[Reward and Rarity VFX]].
- **Audio:** muffled underwater bed that gets lower with depth, breathing that speeds up as air runs out, a rising tone during the roll.
- **Dark-water tone reference:** [[Pressure]] (official page only).

## Technical notes

- Server owns spawns, tag hits (raycast checked against range and reload), egg tier rolls, oxygen and blackouts. Client sends "fire at direction", never "I caught X".
- Fish swim wiggle is animated on each client by bones ([[Dive for an Egg Asset Pipeline]]).
- `StreamingEnabled`, with the chute split by stage ([[Performance Budgets and Optimization]]).
- Save cash, upgrades, pool contents and Fishdex with session locking ([[Data Saving and Player Profiles]]).

## MVP build order

1. Chute stages 1–3, swimming, breath meter, blackout and surfacing.
2. Fish holes, Wooden Spear and Speargun, tag → egg roll with all 8 tiers.
3. Carry slot (1 egg), home plot and pool, hatching, data saving.
4. Oxygen and gear shop, stages 4–5, flashlight, server announcements.
5. Remaining stages (from Sachin's level list), pool upgrades, passes.

## Open decisions

- Does the pool earn cash, or do you sell fish?
- Hatch at the home pool (current plan) or on the spot when tagged?
- Can other players steal eggs you are carrying, or fish from your pool?
- Depth levels: waiting on Sachin's list.

## References

- [General specifications](https://create.roblox.com/docs/en-us/art/modeling/specifications) — official doc · 20,000-triangle per-mesh limit for imported fish and props
- [Atmosphere class](https://create.roblox.com/docs/reference/engine/classes/Atmosphere) — official doc · properties swapped per depth stage
- [Paid random items](https://create.roblox.com/docs/production/monetization/paid-random-items) — official doc · odds disclosure if luck is sold
- Vault notes: [[Fisch]] · [[Sols RNG]] · [[Steal a Brainrot]] · [[Steal An Egg]] · [[Steal and Collect Tycoon Formula]] · [[Pet Egg and Gacha Systems]] · [[Swim and Other Movement]]

Links: [[Dive for an Egg MOC]] · [[00 Home]]
