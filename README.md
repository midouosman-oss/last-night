# LAST NIGHT — Waves & Colony

**Current build: v3.3 — REAL MODELS** (badge on the title screen;
hard-refresh if you don't see "★ V3.3 — REAL MODELS ★").

## v3.3 — real asset models (no more circles/squares)

Modi: "чтобы всё выглядело как игра, а не сборщик кружочков и
квадратиков… деревья были деревьями, люди были людьми, зомби были
зомби, герой бегал с топором."

- Characters are now real skeletal glTF models from the Quaternius
  **Zombie Apocalypse Kit (CC0)**: hero Shaun (cap, beard, backpack),
  survivors Lis/Matt/Sam, zombies Basic/Arm/Chubby/Ribcage (mapped to
  shambler/runner/spitter/exploder/brute/boss with scale+tint), and a
  German Shepherd dog. ~20 baked animation clips each: Idle, Walk,
  Run, Walk/Run_Gun, Slash (axe), Stab, Punch, HitReact, Death;
  zombies Walk/Run/Run_Arms/Run_Attack/Idle_Attack; dog
  Idle/Walk/Run/Attack/Eating. Clip crossfades, speed-matched stride
  timeScale, smooth turning, attack one-shots synced to fire rate.
- Weapons are model nodes in the hand — Axe/Pistol/Rifle/Shotgun
  toggle with the active weapon; a Quaternius wooden bow (CC0, via
  Poly Pizza) is attached to the hand bone for the bow.
- Trees are real models too (Quaternius via Poly Pizza, CC0): pine
  clusters, birch, autumn trees (tinted olive), replacing cone
  canopies; rabbits are an animated Quaternius bunny. Harvest-node
  culling (<1550 units) and sway kept.
- Assets optimized with gltf-transform (simplify, texture resize,
  quantization, shared animation clips across same-rig characters)
  and embedded base64: single offline file ~6.3 MB. GLTFLoader +
  SkeletonUtils (three.js r147 examples, MIT) embedded. Procedural
  rigs remain only as an instant fallback for the ~1s decode.
- Loop, fog map, colony, cards, joystick, minimap, saves unchanged.
  No music, no drivable transport.
- Credits: models by Quaternius (quaternius.com), CC0 1.0 — free for
  commercial use, no attribution required.

## v3.2 — Days Gone atmosphere + fog map that expands with level

Modi liked v3.1 and asked for: optimized graphics, a map covered by fog
that opens up as you level, skins/atmosphere almost like Days Gone —
roads and everything. Loop, animation and controls unchanged.

- Pacific Northwest mood: dense pine/fir forest, drifting mist, muted
  cinematic palette, overcast light, god rays, wet ground, puddles,
  frequent rain, dawn mist / dusk orange / blue night + hero flashlight.
- The Old Highway runs north–south east of camp: cracked asphalt with
  faded markings, gravel shoulders, wrecked cars and a fallen bike
  (scenery/loot, nothing drivable), power lines, guardrails, road
  signs, ruined gas station, roadside motel, ranger station, lake+dock.
- Skins: hero is a drifter biker (backwards cap, beard, denim vest with
  patches over flannel, tattooed arms, rifle sling); survivors in
  flannel/beanies/hunting gear; zombies pale freaker-like. Procedural
  canvas textures: flannel, denim, tattoos, asphalt, bark, shingles, rust.
- Fog map: world is bigger (R 3400) but ringed by a living fog wall.
  Zones open as score (level + 2 per night survived) grows:
  Camp Clearing → The Old Highway (4) → Gas Station & Motel (9) →
  Deep Forest & Lake (15). Minimap with fog-of-war: explored terrain
  clears, boundary + POIs + night zombie dots shown. Night hordes
  emerge from the mist.
- Optimization: ink outlines removed, shared material caches, instanced
  pines/ferns/grass, zone culling (locked zones not drawn), quality
  Auto still protects resolution.

## v3.1 — real 3D animated models (sprites removed)

Modi rejected sprite characters: no mobility, not a normal game. v3.1
replaces every character with articulated 3D models (Last Day on Earth /
State of Survival style) and smooth procedural animation, keeping the
v3.0 wave/colony loop exactly:

- Jointed hero/survivors (woman, farmer, medic, hunter)/zombie types
  (shambler, runner, spitter, exploder, brute, crowned boss) and a
  4-legged dog — shaped geometry, clothing, backpacks, hats, beards.
- Walk/run cycles matched to speed (no foot sliding), idle breathing,
  smooth turning (no snapping), acceleration/deceleration easing,
  strafe-aiming with upper-body twist, attack animation per weapon
  (bow draw/release, rifle/pistol recoil, shotgun pump, axe chop,
  throw), zombie shamble with reaching arms, runner sprint, brute
  stomp, dog trot/gallop/tail-wag/bite lunge, hit flinch, death fall.
- Weapons visible in hands and switch with the active weapon.
- Living 3D camp behind the title screen (slow orbit, hero draws bow).
- File shrank to ~750 KB (630 KB of sprite data removed); old v3 saves
  load unchanged.

## v3.0 — overnight redesign: wave + level-up roguelite × colony

Modi's brief: the old game wasn't fun. v3.0 rebuilds the core around the
addictive loop — **wave of enemies → level up a skill → next wave → add
another weapon** — fused with the colony system.

- **DAY (3.5 min, calm):** colony time. Walk near trees/rocks/bushes/scrap
  to gather automatically; survivors work and haul resources; tap BUILD
  (compact bottom bar, Homes/Work/Defense/Decor) to place buildings.
  Countdown to night is always visible; **NIGHT ▸** starts it early for
  bonus XP. Trader and SOS-rescue events happen by day.
- **NIGHT = WAVES:** escalating zombie waves (3 waves night 1, up to 6),
  wave banner + counter + zombies-left. Shamblers, runners, spitters,
  exploders, brutes, golden elites (treasure chest) and a **boss every
  5th wave** (The Hollow King: summons, slam, charge, boss bar).
- **LEVEL UP:** zombies drop XP gems (magnet vacuum). Level up pauses the
  game: **choose 1 of 3 cards** — new weapon, weapon upgrade, or passive.
  Reroll (Workshop adds more) or skip to heal. Weapons stack and ALL fire
  automatically; you only move with the corner joystick and kite.
- **9 weapons × 5 levels:** Recurve Bow (pierce), Pistol, Rifle (burst),
  Shotgun (pellet cone), Orbit Axes, Molotov (fire pools), Storm Coil
  (chain lightning), Turret Drone, Spike Nova, plus War Dog upgrades.
  **8 passives:** speed, armor, regen, magnet, crit, luck, vitality,
  fire rate. Synergies: nova spreads molotov fire; drones conduct
  lightning. Max 6 weapons + 6 passives per run.
- **Colony = power:** Forge +9% damage each, Farm regen + dawn food,
  Watchtower auto-turret, Walls funnel zombies (they must break them),
  Barracks survivors fight harder, Workshop +rerolls, Infirmary heal aura
  + revive once per night, Warehouse +gathering, House +population
  (a survivor moves in), Dog House buffs the dog, Lanterns slow zombies.
  Survivors gather by day and shoot beside you at night; the dog bites
  and fetches gems.
- **Death:** run summary (nights, waves, level, kills, build). The colony,
  buildings and **Zombie Cores** persist; you wake next morning with your
  bow. Cores (elites/bosses) buy 5 permanent meta-upgrade tracks in
  COLONY → Permanent Upgrades.
- **Controls:** one thumb — corner joystick (edge = sprint), pinch zoom,
  WASD/arrows + mouse on desktop. Clean comic HUD: HP, XP bar + level,
  day/wave pill, resources, weapon icons with level pips. No reticle, no
  damage-number spam (crit pops only), no music, no transport.
- **Saves:** colony + run auto-save (localStorage `ln3-save`), meta/cores
  in `ln3-meta`. A v2.x save is remembered with +6 bonus Cores.
  Character editor: name, outfit tint, starting perk (Hunter/Medic/
  Scavenger/Sprinter). Quality Auto/High/Medium/Low in pause.

---

## Previous versions

# LAST NIGHT 3D — Survival & Settlement

**Current build: v2.4 — Sprites** (the version badge is shown on the title
screen and in the pause menu, so you can always tell which build you are
running — if you don't see the red "V2.4 — SPRITES" badge, hard-refresh
the page to drop a cached copy).

### v2.4 changes (2.5D sprite characters)

- **Generated comic sprites:** hero, survivors, zombies and the dog are now
  hand-drawn-style comic artwork (chroma-keyed, trimmed, embedded as
  compressed WebP) rendered as camera-facing billboards in the 3D world,
  Don't Starve style — soft blob shadows, crisp filtering, correct scale
  against houses and trees, horizontal flip by move/aim direction.
- **Hero poses:** idle with bow, walk, run, bow full draw, bow release,
  rifle aim, axe chop and pistol aim, switched by state with procedural
  life on top — step-synced bob/tilt/squash, breathing, footstep dust,
  hit flash and shake. No sliding statues.
- **Bow cycle:** nock (reach to quiver, bow lowered) -> raise -> draw ->
  hold -> release -> reload pause, with a real arrow projectile, arc,
  trail and recoverable arrows. Crossbow maps to the rifle pose with the
  same timing. Auto-combat keeps the bow out at range and swaps to melee
  only when a zombie gets in the hero's face.
- **Cast:** survivor woman (machete) and farmer (shotgun) sprites with
  profession tints; shambler / runner / brute / exploder / spitter zombie
  sprites with tint and scale variation; the boss is the brute sprite
  scaled huge with a gold crown and mutation tint; German shepherd dog
  with follow trot, bite lunge and pet hearts. Corpses fall flat and fade.
- **Editor:** hero choice and outfit tint now wash over the sprite artwork
  (accent ring under the hero matches), name and perks unchanged.
- World, buildings, trees, joystick + auto-actions, collisions, zones,
  clean HUD and crisp rendering are unchanged.

### v2.3 changes (quality pass)

- **Crisp image:** Auto quality now starts on High on phones too; the FPS
  watchdog steps shadows/particles/vegetation down before ever touching
  resolution, and dynamic resolution never drops below a crisp floor
  (1.5x CSS pixels). MSAA antialiasing, max anisotropic filtering,
  mipmapped textures, less ground shimmer.
- **Bow done properly:** full draw -> hold -> release -> quiver reload
  cycle with bending limbs, moving string, visible nocked arrow, quiver
  on the back, real arrow flight with a slight arc and trail, and
  creak/twang/whoosh/thunk sounds. Crossbow likewise. Auto-combat kites
  while reloading; survivors shoot real arrows too.
- **Collision everywhere:** hero, survivors, zombies, dog and wildlife
  collide with buildings, houses, trees, rocks, walls, fences, props,
  cars, campfire, tent and pond edges, with sliding and unstuck
  steering. Gates pass for your people; zombies still batter walls and
  buildings when blocked.
- **Habitation zones:** camp core, residential NW (houses), work yard E,
  farm belt S, defense perimeter ring, dog area by the fire — readable
  via dirt paths, fences, signposts and clearings, with a legend in
  MENU -> Overview and sectors on the minimap. Survivors follow a daily
  routine (home -> work -> campfire evening -> home at night; guards
  patrol the ring / man towers). Build mode shows a soft zone hint.
  Deer graze meadows and flee to the forest, rabbits keep to bushes,
  birds flock over fields and roost in trees at night, crows haunt
  ruins/corpses, fireflies gather at water, wolves circle in the deep
  forest at night and shun campfire light. Ambient zombies live in
  ruins/forest/roads, not in the settlement core by day; raids still
  approach from outside the perimeter.
- **Compact build menu:** slim bottom strip with Homes / Work / Defense /
  Decor category tabs, small icon+name+cost cards, horizontal scroll,
  affordability tint, selected card highlighted, tiny zone hint — the
  world stays visible, portrait included. New Decor buildings: Lantern
  Post, Bench & Firepit, Flower Bed.
- **One art direction:** single ink/paper/amber comic palette across
  world, title, HUD and panels; flat panels with ink borders and offset
  shadows instead of generic gradients; drawn line icons and resource
  dots instead of emoji UI; one display + one text font; redesigned
  title screen; smoother camera shake; pooled FX (no per-frame geometry
  allocation); torso breathing pop and hit-flash traversal fixed.

### v2.2 changes

- **Corner joystick control (new default):** a ring with a knob in the
  bottom-left corner — drag the knob in any direction and the hero moves
  that way (analog speed, push to the edge to sprint); release and he
  stops and idles. There is **no guiding circle on the map** in this mode.
  Chopping, shooting, looting, healing and abilities stay automatic when
  targets are in range; the hero never wanders or chases on his own.
  Works with finger on phone and mouse drag on desktop; WASD/arrows also
  move. Simple cursor / Cursor / Twin-stick remain in Pause → Control mode.
- **Camp spawn point:** the hero always starts at the same clear spot just
  south of the campfire, camera framed on him — on New Game and Continue.
- **Calmer pacing:** a full day now lasts ~11 real minutes (was 4), a
  season lasts 14 in-game days (was 7); weather, random events, trader
  visits and node respawns are spaced out to match. The clock pill shows
  a small day-progress bar.
- **Fewer trees, more zombies:** scattered trees 240 → 132 (clearings
  around camp, forest still lush), ambient zombies 26 → 44 with faster
  top-up, night raids are bigger and arrive in larger batches.
- **Performance:** Auto quality on phones starts at Medium with aggressive
  dynamic resolution; pixel-ratio caps, shadow map size/update rate,
  particle/rain counts and vegetation density all reduced; fewer ink
  outlines; distance culling for houses/buildings/characters; throttled
  labels/minimap/props updates; no per-frame allocations in the grass sway.

### v2.1 changes

- **Characters rescaled to the world:** hero/survivors are now ~56 units
  tall instead of ~96 (house walls 52, doors raised to 42, roofs ~86,
  trees ~110) — the hero stands at the eaves and is dwarfed by trees and
  roofs, Marvel Ultimate Alliance framing. Zombies match (shambler ≈ hero
  height; the boss still towers at ~134), the dog's back is at the hero's
  waist, deer/rabbits scaled to match. Weapon, muzzle flash, tracers,
  swing arc, name tags and the guiding circle were resized consistently;
  movement speed and combat ranges are unchanged.
- **Camera pulled back:** default zoom 810 → 900 with a slightly lower
  pitch (58° → 53°), zoom range widened to 480–2100 (pinch / mouse
  wheel), so the settlement and surroundings are readable and the hero
  occupies a modest part of the screen (~5% of screen height in landscape,
  down from ~8%).
- **Version badge** on the title screen and in pause; title screen made
  unmistakably comic (ink-framed hero art, halftone, bold outlined logo).

A hybrid survival, city-building and survivor-colony management game with a
**3D top-down presentation in the spirit of Marvel Ultimate Alliance**:
angled follow camera, hero team fighting beside you and unlockable special
abilities — with a deliberately clean screen: no reticle, damage numbers,
labels or overlay clutter. The art is **bold comic book / graphic novel**
(not cute, not realism): strong ink outlines, flat cel shading with hard
shadow edges, heroic proportions, determined faces, gaunt comic-horror
zombies with glowing eyes, deep teal nights and warm amber days, subtle
halftone dots — plus lush instanced vegetation, dawn/dusk god rays and a
lived-in settlement full of props. Direction comes from the
**corner joystick**; the old guiding circle only appears in Simple cursor mode.
Runs in any modern browser.
**No install, no build step, no internet needed** — Three.js and all sprite
art are embedded in the single file.

## How to play

Open **`index.html`** in your browser (double-click it) and press **New Game**.
First you create your character (hero, name, outfit tint, headgear, backpack,
starting perk), then Day 1 begins. Your progress autosaves to the browser;
**Continue Settlement** restores it. Old saves from the 2D version load too.

You are the main character. Explore, gather, fight and recruit personally —
while your settlement works, produces and defends itself around you.
One short hint at a time teaches the game; the current objective lives in MENU.

### Controls

| Key | Action |
|---|---|
| **W A S D** / arrows | Move |
| **Mouse** | Aim · **Click / hold** attack (auto weapons fire while held) |
| **Mouse wheel** | Camera zoom (close action ↔ settlement overview) |
| **Shift** | Sprint (stamina) · **C** sneak (zombies detect you later) |
| **E** | Gather · search houses/loot · recruit survivors |
| **1 / 2 / Q / Tab** | Melee / ranged / swap / cycle owned weapons |
| **R** | Reload · **L** flashlight · **N** mute |
| **3 / 4 / 5 / 6** | Abilities: Molotov · Grenade · Adrenaline Rush · Rally Shout |
| **F / G / H** | Eat · Drink · Heal |
| **B** | Build mode (pick a card, click the ground; Shift-click to place several walls) |
| **M** | Settlement management |
| **X** | Expeditions |
| **P** / Space | Pause (volume, mute, character editor, save) |
| **F5** or 💾 button | Save (autosaves too) |
| **Esc** | Close panel / cancel build |

### Joystick control — the default (phone + desktop)

**Drag the corner ring to move. The hero does everything else himself —
and stands still when you let go.**

| Input | What happens |
|---|---|
| **Drag corner knob** (finger or mouse) | Hero moves that way, analog speed; edge = sprint |
| **Release the knob** | Hero stops and idles — he never moves on his own |
| **Walk next to a tree / rock / bush / scrap / pond** | Hero chops / mines / picks / salvages / collects automatically |
| **Zombie in range** | Hero aims and shoots (or melee-fights) automatically and reloads by himself — he does not chase |
| **Walk over loot crates** | Searched automatically; a better weapon found is equipped automatically |
| **Abilities** | Fire themselves smartly: Molotov into zombie clusters, Grenade into big packs, Adrenaline at low HP, Rally during raids |
| **Eat / drink / heal / flashlight** | Automatic when needed (flashlight at night) |
| **🤝 Recruit button** | Appears when a survivor is near — one tap and they join |
| **🏗 BUILD button** | Pick a structure card, tap the ground to place it |
| **🏘 MENU button** | Settlement, survivors, jobs, expeditions, research, defense |
| **Pinch** (phone) / **wheel** (desktop) | Camera zoom |

The HUD is minimal in Joystick mode: four key resources top-left, a small
clock with day-progress bar top-center, the corner joystick bottom-left
with a slim health bar above it, and BUILD / MENU / pause bottom-right.
Hunger, thirst, weapon and every other resource live in MENU.
There is no guiding circle on the map and no aiming sight,
aim line, target label, enemy health bar, damage number, combo counter
or floating loot text; resource gains pulse quietly in the HUD and hints
appear one at a time. WASD/arrows also move on desktop.

### Manual modes (Pause → Control mode)

- **Simple cursor** — move the cursor and the hero follows the guiding
  circle, acting automatically (the pre-v2.2 default).
- **Cursor** — trackpad-style cursor on the right 2/3 of the screen, tap =
  click/attack, hold = fire, left joystick moves. Full manual control.
- **Twin-stick** — left joystick moves, right joystick aims + fires with aim
  assist; USE / WEAPON / RELOAD / LIGHT / SNEAK buttons.
- **Off** — keyboard + mouse only.

Pause also has **Graphics quality** (Auto/High/Medium/Low — Auto scales pixel
ratio, shadow map size/update rate, particle and rain counts, and dynamically
lowers resolution if the frame rate drops) and a **Fullscreen** button. On
iPhone Safari, fullscreen may be blocked for web pages — "Add to Home Screen"
gives the cleanest full-screen play. Landscape is recommended; portrait works.

### A living world

Bird flocks cross the sky, rabbits hop and scatter, deer graze and flee,
crows gather at corpses, butterflies drift by day and fireflies glow at
night. Trees sway and bushes rustle as you brush past, grass waves, cloud
shadows drift, puddles shimmer, campfire sparks fly, chimney smoke rises,
the forge glows. Survivors visibly chop, farm, hammer and carry crates home,
patrol, stretch, look around and chat in pairs. Heroes and zombies are
smooth, chunky cartoon models (big heads and eyes, rosy cheeks, layered
bright clothing, backpacks, oversized detailed weapons) with antialiased
rendering — no more blocky pixel people, and no gritty realism.

## Combat & abilities

- **16 weapons**, bright and distinct in hand and in the HUD: Pipe, Nail Bat,
  Machete, Tomahawk, Fire Axe, Glock, Beretta, 1911, Desert Eagle, Shotgun,
  Hunting Bow and Crossbow (silent, arrows recoverable), Hunting Rifle,
  AK-47 (powerful, wild), M4 (accurate auto), AK-117 (glowing prototype).
  Find them in houses and expeditions (military sites hold the best), or craft
  them at the Blacksmith / Weapon Production. Guards and Soldiers equip from
  the same pool and improve with level and buildings.
- **Abilities** cost energy (blue bar; kills refill it) and unlock by level:
  🔥 Molotov (Lv1, burning ground), 💣 Grenade (Lv2, launches zombies),
  ⚡ Adrenaline Rush (Lv3, speed + damage), 📣 Rally Shout (Lv4, heal + buff
  your team). Click the ability icons or press 3–6.
- **Clean combat feedback**: knockback and brief hit-stop, with particles,
  muzzle flash, tracers, screen shake and the hurt vignette kept subtle.
  No reticle is ever drawn on an enemy.
- Zombies hear gunfire, see you in a cone (sneaking and rain shrink it),
  separate instead of stacking, runners zigzag, brutes smash structures.
  Defeated zombies fade away softly; hits show cartoon puffs, not gore.

## The loop

**By day:** chop trees, mine rocks, salvage scrap, pick berries, collect water,
search abandoned houses, recruit survivors you find at camps and ruins.
Build inside the golden circle. Assign jobs. Send expeditions.

**By night:** darkness falls and a raid comes for your settlement — bigger every
night, a horde every third night. Lit windows, campfire and tower lamps push
back the dark; your flashlight (L) helps. Walls, gates, traps, watchtowers
and guards fight automatically (they consume ammunition); you fight in person.
Survive 7 nights for the first victory milestone, then keep growing.

**Progression:** Lone Survivor → Survival Camp → Settlement → Fortified Town →
Survivor Community. You level up (combat, gathering, survival, abilities);
the settlement levels up (population, buildings, technology, defense).

## Systems

- **16 buildings**, each with a real 3D model, purpose and 2–3 upgrade levels:
  House (population), Barracks (guard/soldier cap + damage), Medical Center
  (healing, medicine), Farm & Greenhouse (food; greenhouse needs electricity),
  Warehouse (storage), Workshop (scrap→metal), Blacksmith (melee/bows/arrows),
  Weapon Production (ammo/firearms, needs electricity), Watchtower (auto-fire),
  Wall & Gate (block zombies), Spike Trap, Generator (fuel→electricity),
  Water Purifier, Research Facility. Construction rises with scaffolding;
  damaged buildings crack and smoke; destroyed ones burn and can be rebuilt.
- **Survivors** have unique names, hero portraits, health, four skills
  (combat, gathering, construction, medical), personality traits, level/XP,
  equipped weapon and needs (hunger, rest, morale, safety). Recruit them in
  the world, via rescue events and expeditions. Housing limits population.
- **11 jobs**, reassignable anytime: Guard (patrols, shoots), Soldier (escorts
  you), Builder, Engineer (repairs, boosts power/water), Farmer, Hunter,
  Collector (visibly hauls wood/stone/scrap), Doctor, Researcher, Craftsman,
  Scavenger. Production scales with skill × building level × morale.
- **10 expedition locations** (forest, hospital, military base, ruins…) with
  duration, team size, danger, computed success chance, optional ammo/medkit
  equipment, loot, rescue and weapon chances, injury/death risk and a full
  report on return. Teams are unavailable while away.
- **Economy:** food, water, wood, stone, metal, scrap, medicine, fuel,
  ammunition and electricity (supply vs demand). Residents eat and drink;
  storage capacity caps stockpiles; shortages crush morale and productivity.
- **Research:** 8 technologies (reinforced walls, farming, medicine, weapon
  smithing, logistics, power grid, combat training, survival doctrine).
- **Defense:** raids scale with day, population and settlement size; shamblers,
  runners (day 2+) and brutes (day 3+); zombies break walls/gates/buildings,
  guards and towers burn ammunition, traps slow and wound. Defense tab shows
  strength vs expected raid size.
- **Atmosphere & sound:** dynamic sun with soft shadows, dawn/day/dusk/night
  grading, fog and rain weather, campfire/window/tower lights, smoke, embers
  and drifting leaves. Rendering detail is in the world itself: 512–1024px
  procedural wood/bark/foliage/shingle/metal/stone/plaster/dirt/ground
  textures with bump detail, trimmed buildings and houses (corner posts,
  eaves, ridge beams, framed doors and windows, signs, stone steps, contact
  shadows), layered tree canopies with branches, mossy rocks, berry bushes,
  and instanced flowers, fallen logs, stumps and pebbles. Detail-prop
  density and particle counts scale with the graphics quality setting. Synthesized WebAudio sound
  (gunshots, melee, groans, gathering, building, UI, birds/wind by day,
  tension drone by night, raid horn) — starts on first click, **N** mutes,
  volume in the pause menu.
- **Events:** traders, sickness, supply caches, rescues at the gate, morale
  moments. **Persistence:** full save/load in `localStorage` (autosave +
  manual), including your character look, owned weapons and arrows.

## Quests, chapters & the boss

A quest chain guides the whole game — the current quest sits in one clean
line under the clock and in **MENU → Overview** (with progress). Quests pay
resources, XP and ⭐ perk points (spend them in Overview: +HP, +damage,
+speed). Every **7th night (7, 14, 21…)** is a **boss night**: a bigger
horde plus a huge boss zombie with a health bar — it slams the ground
(red telegraph ring: move!), summons minions and charges. Killing it pays
big loot and starts the next, harder chapter. If you are knocked out you
wake by the campfire — defeat is recoverable, never a hard reset.

## Your dog

A lost dog waits west of camp (quest 3). Walk to it and it joins you:
follows at your heel, **fetches nearby loot**, **barks** when zombies are
close, **bites** attackers, sleeps by the campfire at night and levels up.
Pet it with the 🐾 button, rename it in MENU → Overview, and build a
**Dog House** for a stronger bite and faster fetching.

## Zombie types

- **Shambler** — the classic. **Runner** — small and fast, weaves.
- **Brute** — slow tank, smashes walls. **Spitter** — keeps its distance
  and lobs acid globs (the hero kites it automatically).
- **Exploder** — puffs up and pops with a cartoon blast: keep away!
- **Boss** — every 7th night (see above).
The mix gets spicier as days and chapters grow; the hero auto-prioritises
exploders and spitters and runs from a lit fuse.

## Settlement defense

**Walls** are placed as a **line**: tap the start point, tap the end point
(a golden preview shows the line). Add a **Gate**, **Spike Traps**,
**Bear Traps** (snap + long stun, then repair), a manned **Watchtower**
(a Guard posted nearby makes it faster and stronger) and an **Auto Turret**
(rapid fire; uses ammo, or scrap in a pinch). Zombies path around and
attack walls first. The hero auto-repairs damaged buildings he stands
near; Builders keep the worst damage patched.

## Weather & seasons

Rain (water collects, thirst eases, crops drink), fog (zombies see much
less), thunderstorms (lightning flashes, thunder, rare strikes) and
overcast days roll through. **Seasons change every 7 days** — spring
(petals, faster crops), summer (heat: thirstier), autumn (falling leaves),
winter (snow, snow-capped roofs, and a **warmth meter**: stay near the
campfire or indoors, keep firewood coming, or you freeze). The season and
weather icons sit in the clock; details live in MENU → Overview.

## Events

- **Trader** — arrives some mornings at the edge of camp; walk over and
  tap 🧳 Trade for a simple exchange panel.
- **Caravan** — bigger trades, a weapon deal and a recruitable guard.
- **SOS signal** — a survivor trapped by zombies; rescue them for a reward.
- **Crashed plane** — a smoking wreck full of loot, guarded by zombies.
Active events are marked with a golden ring and listed in MENU → Overview
with a **🧭 Go there** button. (No music and no vehicles — by design.)

## Tips for night 1

1. Chop ~6 trees, build a **House**, then recruit the nearest survivor and
   make them a **Collector** or **Farmer**.
2. A **Farm** + **Water Purifier** keeps everyone fed; a few **Walls** and a
   **Watchtower** (or a **Guard**) make the first night much easier.
3. Save ammunition: melee (1) and bows are quiet — gunfire attracts zombies.
4. Smash crates for loot; shoot red barrels when zombies cluster near them.
5. Be home before 20:00. The banner warns you at dusk. Flashlight: **L**.

## Files

- `index.html` — the whole game (single self-contained file, ~1.7 MB:
  Three.js + embedded sprite art, works offline).
- `index-2d.html` — the original 2D canvas version, kept as a fallback.
- `SPEC.md` — the original design specification.
- `sprites/` — source sprite sheets (heroes, zombies, weapons, buildings, props).
- `screenshots/` — 2D version; `screenshots-3d/` — 3D desktop; `screenshots-mobile/` — phone layout; `screenshots-cursor/` — cursor mode; `screenshots-simple/` — Simple mode, alive world, hero close-up;
  `screenshots-clean/` — clean-screen HUD, combat without a reticle,
  detailed settlement day/night, build, hero, portrait and desktop.

## Known limitations

- Cursor touch controls are the phone/tablet default (twin-stick still available in Pause settings); desktop keyboard + mouse is unchanged.
- Survivors use simple steering (no pathfinding); they may hug walls briefly.
- A very large settlement + horde is ~900 draw calls: smooth on a normal
  laptop GPU, slow in software rendering.
- Balance is tuned for a first session; late-game economy may need tweaking
  after real playtesting.
