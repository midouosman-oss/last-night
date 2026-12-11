# LAST NIGHT 3D — Survival & Settlement

A hybrid survival, city-building and survivor-colony management game with a
**3D top-down presentation in the spirit of Marvel Ultimate Alliance**:
angled follow camera, hero team fighting beside you and unlockable special
abilities — with a deliberately clean screen: no reticle, damage numbers,
labels or overlay clutter. The art is stylized cartoon, not realism:
saturated painted colours, soft rounded shapes, chunky big-headed heroes,
puffy tree crowns, candy roofs, cozy warm nights, and cartoon-scary
zombies with big eyes (hit puffs instead of gore). A soft glowing
**guiding circle** on the ground marks where the hero is heading.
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

### Simple control — the default (phone + desktop)

**You only move the cursor. The hero does everything else himself.**

| Input | What happens |
|---|---|
| **Drag finger / move mouse** | Hero walks to the glowing guiding circle at the cursor (smooth follow, slows on arrival, sprints when far; the circle dims when he arrives) |
| **Tap a place** (phone) | Hero walks there — and auto-works on arrival |
| **Cursor over a tree / rock / bush / scrap / pond** | Hero walks over and chops / mines / picks / salvages / collects automatically |
| **Zombie nearby** | Hero aims and shoots (or melee-fights) automatically, keeps a safe distance with guns, reloads by himself |
| **Walk over loot crates** | Searched automatically; a better weapon found is equipped automatically |
| **Abilities** | Fire themselves smartly: Molotov into zombie clusters, Grenade into big packs, Adrenaline at low HP, Rally during raids |
| **Eat / drink / heal / flashlight** | Automatic when needed (flashlight at night) |
| **🤝 Recruit button** | Appears when a survivor is near — one tap and they join |
| **🏗 BUILD button** | Pick a structure card, tap the ground — hero walks to the site and builds |
| **🏘 MENU button** | Settlement, survivors, jobs, expeditions, research, defense |
| **Pinch** (phone) / **wheel** (desktop) | Camera zoom |

The HUD is minimal in Simple mode: four key resources top-left, a small
clock top-center, a slim health bar bottom-left, and BUILD / MENU / pause
bottom-right. Hunger, thirst, weapon and every other resource live in MENU.
The cursor is just a small dot and ring, and the soft gold guiding
circle on the ground shows the destination — there is no aiming sight,
aim line, target label, enemy health bar, damage number, combo counter
or floating loot text; resource gains pulse quietly in the HUD and hints
appear one at a time. WASD still works on desktop and overrides the cursor
while held.

### Manual modes (Pause → Control mode)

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
