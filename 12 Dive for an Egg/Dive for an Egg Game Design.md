---
title: Dive for an Egg Game Design
date: 2026-12-19
tags: [project, dive-for-an-egg, game-design, diving, collection]
status: untested
---

# Dive for an Egg Game Design

*Dive for an Egg* is Sachin's original Roblox game: players dive down one enormous water chute, spear fish that burst out of holes in the walls, and carry them back up to the surface to sell for cash. Each stage is deeper, darker and richer than the last, so the flashlight, oxygen tank and weapon you own decide how far you can go. The art is the chunky, flat-shaded low-poly look of the "steal / for a …" simulators ([[Steal a Brainrot]], [[Steal An Egg]]). The loop borrows depth progression and rarity telegraphing from [[Fisch]] and the rarity table and upgrade ladder from [[Steal and Collect Tycoon Formula]]. Nothing here has been built or playtested yet; every number is a starting point to tune.

## Pitch in one line

"Dive deeper, see less, catch crazier fish." A 10-second clip shows a diver's flashlight sweeping a black wall, a hole glows gold, and a Legendary fish bolts out: that is the thumbnail and the TikTok.

## Design decisions

- **Where fish go (decided by Sachin, 2026-12-19):** no aquarium and no passive income. You **carry** your catch: you start able to hold **one fish**, and carry-capacity upgrades let you hold more. Swim it up to the surface and **sell it at the dock** for cash. A full hand means you must surface before you can catch again, which is the core risk-vs-greed choice.

Readings I chose (change any of them):

- **The "Egg":** every stage has rare **nest holes** that drop an egg instead of a fish. Eggs hatch into **diving pets** with perks (light radius, oxygen, luck). At the very bottom sits the **Abyss Egg**, the game's namesake trophy.
- **Stealing:** left out of the first version. Snatching a carried fish from another diver is listed under open decisions as a phase 2 hook.
- "Snipe for an Egg" and "Chop a Tree for an Egg" were named as style references; the vault has no profiles for them yet, so style rules below come from the notes on [[Steal An Egg]], [[Steal a Brainrot]] and [[Voxel and Brainrot Model Style]] (unverified match).

## Core loops

| Loop | Length | What happens |
|---|---|---|
| Minute | 30–90 s | Dive → scan walls with light → a hole rattles → fish bursts out → aim and fire → short reel tug → hold the fish (full hands = time to surface) → watch oxygen |
| Session | 10–20 min | Surface before oxygen runs out → sell fish at the dock → buy spear, tank, light or fins → push one stage deeper |
| Long term | days–weeks | Fill the Fishdex per stage, hatch every pet, rebirth for a permanent cash multiplier, reach the Abyss Egg, chase mutations and Secret fish |

Fail state: running out of oxygen floats you to the surface and **drops every fish you were carrying**. Risk vs. greed is the core tension: dive deeper for a better fish, or surface now with what you hold.

## The chute: stages

One vertical shaft, about 60 studs wide, with side caverns. Each stage is gated by gear, not a hard wall: you *can* swim deeper, but without light you see nothing and without pressure rating your oxygen drains three times faster.

| # | Stage | Depth (studs) | Visibility | Light needed | Pressure suit | Top rarity found | New hazard |
|---|---|---|---|---|---|---|---|
| 1 | Sunny Shallows | 0–80 | Clear, sun rays | None | None | Rare | None (tutorial) |
| 2 | Kelp Drop | 80–220 | Green haze | None | Tier 1 | Epic | Kelp tangles slow you |
| 3 | Coral Shelf | 220–400 | Blue fade | Glowstick helps | Tier 2 | Epic | Spiky urchins (knockback) |
| 4 | Twilight Wall | 400–650 | Dim, 40-stud sight | Flashlight required | Tier 3 | Legendary | Current vents push you sideways |
| 5 | Midnight Trench | 650–1000 | Black, 15-stud sight | Headlamp+ | Tier 4 | Mythic | Eels hide in holes and bite |
| 6 | The Abyss | 1000–1500 | Black, only your light and bioluminescence | Floodlight | Tier 5 | Secret | Big shadow creature drifts past (scare, no damage) |
| 7 | The Nest | 1500+ | Glowing egg chamber | Any | Tier 6 | Abyss Egg | Timed: the egg opens once per server hour |

Visibility per stage comes from swapping `Atmosphere` Density/Haze/Color and a `ColorCorrectionEffect` on the client as the player's depth crosses a threshold, tweened over 1.5 s. Deep stages need **Future** lighting so the player's `SpotLight` flashlight casts real shadows on the walls ([[Lighting and Atmosphere]]). Give players a brightness slider: [[Fisch]] added one because its dark zones were hard to read.

## Fish holes

- Every wall has **hole spawners** placed by tag (`CollectionService` tag `FishHole`). Holes belong to a stage and carry a rarity-weighted table.
- A hole telegraphs before a fish appears: bubbles at 2 s, rattle at 1 s, rim glow in the fish's **rarity colour** at 0.5 s. Rare+ holes also play a rising chime, so you hear rarity before you see it (a [[Fisch]] lesson).
- Fish dart out on a short spline, swim a lap, then try to return to a hole. Higher rarities are faster, have more HP and dodge once.
- **Nest holes** (about 1 in 40 holes per stage) drop an egg on a timer instead of fish.
- Spawning, HP and catch results live on the server; the client only plays the swim. See [[Security and Anti-Exploit]].

## Rarity ladder

Seven tiers plus mutations. Drop rates are per spawn at that rarity's home stage; deeper stages shift the table up. Colours follow the usual simulator rarity reading ([[Reward and Rarity VFX]]).

| Tier | Colour | Base rate | Sell value vs Common | Where first found | Reveal |
|---|---|---|---|---|---|
| Common | Grey | 60% | 1× | Stage 1 | Small splash |
| Uncommon | Green | 25% | 4× | Stage 1 | Splash + sparkle |
| Rare | Blue | 10% | 15× | Stage 1 | Chime, blue rim |
| Epic | Purple | 4% | 75× | Stage 2 | Purple burst, catch pose |
| Legendary | Gold | 0.9% | 500× | Stage 4 | Server announcement, gold beam |
| Mythic | Red/pink | 0.1% | 5,000× | Stage 5 | Screen tint, slow-mo catch |
| Secret | Rainbow / black | 0.01% | 50,000× | Stage 6 | Server-wide siren, name in chat |

**Mutations** roll on top of any fish and are materials, not new meshes ([[Voxel and Brainrot Model Style]]): Gold (×3), Diamond (×8), Glowing (×5, deep stages only), Rainbow (×20), Ghost (×50, event only). **Size** rolls from Tiny to Colossal (×0.5–×4). Species × mutation × size gives thousands of variants from about 40 species, which is cheaper than modelling 400 fish.

If luck can be bought with Robux, publish exact odds and follow [[Monetization Patterns]].

## Weapons ladder

Aim is the skill. A hit starts a 1–2 s **reel tug**: hold to pull, release when the fish thrashes (one input, like [[Fisch]]'s reel bar but shorter). Missing the tug lets the fish escape back to its hole.

| # | Weapon | Range (studs) | Reload | Damage | Notes |
|---|---|---|---|---|---|
| 1 | Wooden Spear | 6 (melee jab) | 0.8 s | 1 | Starter. Must get close. |
| 2 | Bone Spear | 8 | 0.7 s | 2 | First shop buy |
| 3 | Throwing Spear | 25 (thrown, retrieve) | 2.0 s | 3 | Teaches aiming at range |
| 4 | Speargun | 35 | 1.5 s | 4 | First "gun"; bolt on a line |
| 5 | Harpoon Gun | 50 | 1.2 s | 7 | Faster reel tug |
| 6 | Twin Harpoon | 50 | 1.2 s | 2 × 6 | Two bolts, hits dodgers |
| 7 | Shock Harpoon | 60 | 1.0 s | 10 + stun | Stuns for 1 s, no dodge |
| 8 | Sonar Harpoon | 70 | 1.0 s | 14 | Auto-locks the nearest fish within 10° |
| 9 | Abyss Lance | 90 | 0.8 s | 25 | Endgame; glowing beam trail |

Weapon skins are cosmetic only, so a paid skin never changes stats.

## Gear ladders

| Gear | Tiers | What it does |
|---|---|---|
| Oxygen tank | 30 s → 60 → 90 → 150 → 240 → 400 | Dive time |
| Pressure suit | Tier 0 → 6 | Stage you can stay in without fast drain |
| Light | None → Glowstick (8-stud glow) → Flashlight (cone 40) → Headlamp (hands free, 50) → Floodlight (wide, 70) → Sonar Pulse (pings fish holes through darkness every 10 s) | Visibility |
| Fins | 1.0× → 1.3× → 1.6× → 2.0× | Swim speed, mostly for surfacing fast |
| Carry capacity | 1 → 2 → 3 → 5 → 8 → 12 fish | Fish you can hold per dive. Starts at one. Carried fish show on your back, so others see what you caught |

## Surface dock

- **Sell dock:** step on the dock pad to sell everything you carry; price = base × rarity × mutation × size. Legendary+ sales play a dock-wide fanfare (social proof).
- **Fishdex wall:** the first catch of each species is recorded and its silhouette lights up.
- **Shops** on the dock: Weapons, Gear, Pets/Eggs, Sell Fish.
- **Rebirth:** reset cash and gear tiers, keep pets and Fishdex, gain permanent ×1.5 cash. Requires having sold one Legendary.

## Eggs and pets

- Each stage's nest egg hatches into one of 3–4 pets for that stage (for example a Lantern Jelly that widens light radius, a Puffer that adds oxygen, a Crab that adds luck).
- The Abyss Egg is the hardest item in the game: one per server hour, the first player to touch it wins it, and it hatches a Mythic+ pet. That moment is the server's shared event.
- Pets follow the diver and are cheap to render: one mesh, idle bob in code.

## Multiplayer and social

- 12–16 players per server share one chute, so you see other divers' lights below you and hear their Legendary announcements.
- Friends who dive together get +10% luck (party bonus) ([[Social Features and Multiplayer Hooks]]).
- Leaderboards: deepest dive, rarest fish, total caught.

## Monetization (first pass)

Passes: 2× cash, +50% oxygen, auto-sell commons, VIP dock, +1 carry capacity. Products: instant oxygen refill (only on the surface, so it never saves a dive mid-water), luck potions, egg hatch speed. Keep the deepest stages reachable for free players; see [[Monetization Patterns]].

## Art, audio and effects direction

- **Models:** low-poly flat-shaded meshes, one palette texture per model, 8–16 colours each and about 32 game-wide. Fish 2–6 studs, wall holes as reusable mesh pieces. Mutations are colour swaps plus particles. Pipeline: [[Dive for an Egg Asset Pipeline]].
- **Lighting:** bright saturated shallows that fade to blue, then black. Bioluminescent emissive spots on deep walls double as navigation.
- **Audio:** muffled underwater bed that gets lower and quieter with depth, bubble breaths that speed up below 25% oxygen, rarity chimes from holes. Plan the hole-reveal cue as one shared VFX and audio timeline with [[VFX and Audio Brief]].
- **Reference for dark-water tone:** [[Pressure]] (official page only; no playthrough recorded).

## Technical notes

- Server owns spawns, fish HP, hit checks (raycast validated against weapon range and reload) and catch results. Client sends "fire at direction", never "I caught X" ([[Networking and Remotes]]).
- Fish are server models with network ownership kept on the server; the swim wiggle is animated on each client so it costs no replication ([[Dive for an Egg Asset Pipeline]]).
- `StreamingEnabled` with the chute split by stage so deep geometry is not streamed to surface players ([[Performance Budgets and Optimization]]).
- Save cash, gear tiers, carry capacity, pets, Fishdex and rebirths with session locking ([[Data Saving and Player Profiles]]).

## MVP build order

1. Chute stages 1–3, swimming, oxygen and surfacing.
2. Fish holes, 3 rarities, Wooden Spear and Speargun with reel tug.
3. Carry limit (start at 1), sell dock, gear shop, data saving.
4. Stages 4–5, flashlight, Legendary + Mythic, server announcements.
5. Eggs and pets, rebirth, passes.
6. Stages 6–7, Abyss Egg event, Secret fish, mutations.

## Open decisions

- Snatching carried fish from other divers (phase 2 hook) or keep it peaceful?
- Can players hurt each other's catches underwater (steal a speared fish mid-reel) or not?
- R15 avatars swimming in Terrain water, or custom swim in a part volume ([[Swim and Other Movement]])?

## References

- [General specifications](https://create.roblox.com/docs/en-us/art/modeling/specifications) — official doc · 20,000-triangle per-mesh limit for imported fish and props
- [Atmosphere class](https://create.roblox.com/docs/reference/engine/classes/Atmosphere) — official doc · properties swapped per depth stage
- [Paid random items](https://create.roblox.com/docs/production/monetization/paid-random-items) — official doc · odds disclosure if luck or eggs are sold
- Vault notes: [[Fisch]] · [[Fish It]] · [[Steal a Brainrot]] · [[Steal An Egg]] · [[Steal and Collect Tycoon Formula]] · [[Pet Egg and Gacha Systems]] · [[Fishing Systems]] · [[Characters Pets and Creatures]]

Links: [[Dive for an Egg MOC]] · [[00 Home]]
