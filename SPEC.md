# LAST NIGHT — Game Specification (from Modi, 2026-12-11)

Hybrid 2D survival, city-building, and survivor colony management game.
The player must not only survive personally but also establish, develop, and
command an entire survivor settlement. The settlement system is a major part
of the game, not a decorative feature.

Note: Modi supplied sections 18–28 (settlement management). Sections 1–17
(core survival) were not supplied in this conversation; the build implements
a core survival loop (explore, gather, fight zombies, day/night) sufficient
to support the settlement systems below.

## 18. SETTLEMENT DEVELOPMENT

Allow the player to establish a settlement and gradually transform a small
survival camp into a fortified survivor town.

The player must be able to construct, upgrade, repair, and manage:

- Residential houses.
- Barracks.
- Medical centers.
- Farms.
- Greenhouses.
- Warehouses.
- Workshops.
- Blacksmith facilities.
- Weapon production facilities.
- Watchtowers.
- Defensive walls.
- Gates.
- Electrical generators.
- Water collection and purification facilities.
- Research facilities.

Every building must have a real gameplay purpose. Buildings should unlock new
technologies, production capabilities, jobs, and upgrades. Create multiple
upgrade levels for important structures. Settlement expansion must require
resources, workers, and construction time.

## 19. SURVIVOR RECRUITMENT

Allow the player to discover and recruit other survivors throughout the world:
abandoned houses, villages, military bases, hospitals, forest camps,
abandoned settlements, random rescue events.

Every survivor must have: unique name, character appearance, health, combat
skills, gathering skills, construction skills, medical skills, personality
traits, experience level, assigned profession. Individual statistics and
different strengths (excellent fighters but poor builders; skilled doctors,
engineers, hunters, farmers). Create a survivor management interface.

## 20. JOB ASSIGNMENT SYSTEM

Assign survivors to professions and workplaces: Guards, Soldiers, Builders,
Engineers, Farmers, Hunters, Resource collectors, Doctors, Researchers,
Craftsmen, Scavengers. Assigned survivors automatically perform tasks.
Production depends on: number of workers, individual skills, building level,
available resources, equipment, environmental conditions. Reassign anytime.

## 21. EXPEDITION AND MISSION SYSTEM

Interactive world map with locations explored through survivor expeditions.
Select survivors and send them on missions: collect wood, search abandoned
warehouses, find medicine, recover weapons, search military facilities,
rescue survivors, clear zombie-infested locations, find fuel, explore unknown
territories, recover rare crafting materials. Every mission: duration,
required survivor count, required equipment, success probability, danger
level, possible rewards, injury/death risks. Survivors unavailable while on
expeditions. Results depend on skills, equipment, difficulty, random events.
Mission events: additional survivors, zombie groups, rare loot, emergency
assistance. Mission reports and rewards.

## 22. SETTLEMENT ECONOMY

Track: Food, Water, Wood, Stone, Metal, Scrap, Medicine, Fuel, Ammunition,
Electricity. Residents consume food and water over time. Production
facilities generate resources. Buildings consume resources during
construction, maintenance, upgrades. Storage capacity; if full, production
stops or excess handled per storage rules. Low supplies → efficiency and
morale decrease.

## 23. SURVIVOR MORALE AND NEEDS

Needs: Hunger, Health, Rest, Safety, Morale. Good living conditions improve
productivity and morale; poor conditions reduce efficiency. Survivor
relationships and occasional settlement events. Survivors may become injured,
sick, unhappy, or temporarily unable to work. Meaningful without becoming an
unnecessarily complicated simulator.

## 24. SETTLEMENT DEFENSE

Settlement vulnerable to zombie attacks: defensive walls, gates, watchtowers,
traps, barricades, defensive positions, armed guards, ammunition management.
During attacks: defense-assigned survivors take positions, guards attack
nearby zombies, towers provide support, zombies attack walls/gates/structures,
structures can be damaged/destroyed, survivors injured/killed, player can
personally participate. Scale/difficulty increase with settlement size,
population, progression. Attack types: small raids, large hordes, special
infected assaults.

## 25. COMMAND AND MANAGEMENT INTERFACE

Dedicated settlement management interface: population overview, survivor
roster, profession assignments, resource inventory, building management,
construction queue, expedition management, defense overview, settlement
upgrades, mission reports. Manage while continuing to explore the world.

## 26. PLAYER AND SETTLEMENT PROGRESSION

Two interconnected progression systems. PLAYER: combat abilities, weapons,
health, stamina, survival skills, gathering efficiency. SETTLEMENT:
population capacity, building levels, production efficiency, defensive
strength, technology, research, expedition capabilities. Each benefits the
other.

## 27. IMPORTANT GAMEPLAY DESIGN

The player remains the main playable character. Not exclusively a
city-building simulator. The player personally explores, fights, gathers,
discovers locations, rescues survivors, participates in important missions.
Settlement management complements survival gameplay. Switch between direct
character control and management interfaces. Some activities continue in the
background while the player explores.

## 28. LONG-TERM GAMEPLAY GOAL

Transform a small group of survivors into a powerful, self-sufficient,
fortified settlement. Progression: 1. lone survivor → 2. small survival camp
→ 3. group of recruited survivors → 4. organized settlement → 5. fortified
town → 6. major survivor community capable of surviving massive zombie
hordes. Increasingly dangerous regions and valuable resources encourage
expansion and exploration. All settlement systems functional, interconnected,
and persistent across saved games.


## 29. CONTENT PASS NOTE (2026-12-11, Modi)

Added on top of sections 18–28: quest/chapter chain with rewards and perk
points; boss zombie every 7th night (slam telegraph, summon, charge, boss
health bar; defeat recoverable via campfire knockout); dog companion
(rescue quest, follow/fetch/bark/bite/pet/rename/levels, dog house);
zombie types runner/brute/spitter (acid)/exploder (fuse AoE) with
day/chapter-scaled composition; defense line-building for walls, gate,
spike + bear traps, manned watchtower bonus, auto turret (ammo/scrap),
auto-repair; weather (rain/fog/thunderstorm) and 7-day seasons with
winter warmth/firewood; events (trader, caravan, SOS rescue, crashed
plane). Explicitly NOT added per Modi: music, transport/vehicles.
Art direction: bold COMIC BOOK / graphic novel (ink outlines, cel
shading, heroic proportions, no cute/chibi), Crytek/Rockstar quality bar
(lush instanced vegetation, god rays, lived-in props, cinematic grading)
within web performance limits; clean minimal HUD and guiding circle kept.

## 30. V3.0 REDESIGN (Modi, overnight 2026-12-11/12)

Modi rejected the v2.x feel and ordered a proper game: addictive
wave/level-up loop (Vampire Survivors/Brotato/Archero) combined with the
colony system. Implemented as a clean-core rebuild reusing the comic
sprite cast and Three.js world:

- Day phase ~3.5 min: gather/build/survivors work/trader/SOS, night
  countdown, early-night button with XP bonus.
- Night waves escalate; boss every 5th wave; elites drop chests.
- XP gems -> level up -> choose 1 of 3 cards (new weapon / upgrade /
  passive), reroll + skip-heal. 9 weapons x5 levels + War Dog, 8
  passives, 6+6 slot caps, synergies.
- Buildings grant combat/economy buffs; survivors and dog fight at night.
- Death = run summary; colony + cores + meta upgrades persist; respawn
  next morning with base kit.
- One-thumb joystick, auto-fire everything, clean comic HUD, no music,
  no transport. Saves migrate with bonus cores.

## 31. V3.1 REAL 3D MODELS (Modi, 2026-12-12)

Modi rejected sprites ("нету никакой мобильности... сделай 3D-шные
модели, плавно чтобы двигались, как нормальная игра — Last Survival /
Kingdom"). Presentation replaced, loop unchanged:

- Articulated low-poly 3D characters (shoulder/elbow/hip/knee joints),
  per-type silhouettes, weapons in hands, 4-legged dog.
- Procedural animation: speed-matched gait, turn smoothing, accel
  easing, aim/strafe, per-weapon attacks, flinch/death, zombie
  shamble, dog trot/gallop.
- Title screen = live 3D camp orbit. No music, no transport.

## 32. V3.2 DAYS GONE ATMOSPHERE + FOG MAP (Modi, 2026-12-12)

"Игра уже лучшая, мне нравится. Оптимизировать графику, карту чтобы
туман закрывал и она расширялась в зависимости от уровня, скины чуть
ли не из Days Gone, атмосфера такая же, карта, дороги, всё остальное."

- PNW: pine forest, mist layers, muted palette, god rays, wet ground,
  puddles, rain, flashlight at night, string-light survivor camp.
- Highway + wrecked cars/bike (scenery only, no drivable transport),
  power lines, guardrails, signs; POIs: gas station, motel, ranger
  station, lake — loot nodes respawn at dawn.
- Drifter-biker hero skin, flannel/beanie survivors, pale freakers;
  procedural textures (flannel/denim/tattoo/asphalt/bark/shingle/rust).
- Fog-of-war world R3400; zones by score=level+2*(day-1): 1180 camp,
  1850 highway @4, 2550 gas+motel @9, 3250 deep forest+lake @15.
  Minimap fog clears where explored; hordes spawn from fog ring.
- Optimization: no outlines, material caches, instancing, zone culling.

## 33. V3.3 REAL ASSET MODELS (Modi, 2026-12-12)

"Чтобы всё выглядело как игра, а не сборщик кружочков и квадратиков.
Люди, животные, чистые герои, бегал с топором. Деревья — деревьями,
люди — людьми, зомби — зомби."

- Quaternius Zombie Apocalypse Kit (CC0) skeletal glTF cast embedded:
  Shaun hero, Lis/Matt/Sam survivors, Basic/Arm/Chubby/Ribcage
  zombies, German Shepherd; baked clips with crossfade state machine
  (idle/walk/run/gun variants/slash/death, zombie arms/attack, dog
  trot/run/bite). Weapon nodes in hand (axe/pistol/rifle/shotgun) +
  Quaternius wooden bow on hand bone.
- Quaternius nature via Poly Pizza (CC0): pine cluster, birch, autumn
  trees; animated bunny replaces procedural rabbits.
- gltf-transform optimization (simplify/quantize/texture/shared
  clips), base64 single file ~6.3 MB, GLTFLoader+SkeletonUtils r147.
  Procedural rigs = decode-time fallback only.
