# WARZONE: SKYFALL // Tactical Browser Battle Royale

[![Play Live](https://img.shields.io/badge/PLAY_LIVE-GitHub_Pages-22c55e?style=for-the-badge)](https://notimedude.github.io/skyfall/)
[![itch.io](https://img.shields.io/badge/Play_on-itch.io-fa5c5c?style=for-the-badge&logo=itchdotio&logoColor=white)](https://abbaskmta.itch.io/skyfall)
[![Three.js](https://img.shields.io/badge/Built_With-Three.js_r160-000000?style=for-the-badge&logo=threedotjs)](https://threejs.org/)
[![Web Audio API](https://img.shields.io/badge/Audio-Procedural_Web_Audio-38bdf8?style=for-the-badge)](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API)

A zero-dependency, single-file 3D Tactical Battle Royale built in Three.js and WebGL. Drop from high altitude into 45-combatant matches featuring grid-snapped fortifications, driveable vehicles, shrinking toxic gas zones, and dynamic mid-match tsunami floods.

> **Play Now (PC / Laptop Browser Recommended):** **[https://notimedude.github.io/skyfall/](https://notimedude.github.io/skyfall/)**

---

## Key Features

* **Two-Phase Tactical Match Flow:**
  * **Phase 1 — HALO Vortex Insertion:** High-altitude freefall with nose-dive acceleration, tactical glider deployment, and aerial Wyvern encounters.
  * **Phase 2 — Ground & Aquatic Royale:** Shrinking toxic gas ring, 3-story enterable buildings, loot crates, and a mid-match **Tsunami Flood** that submerges the map and spawns apex sea predators.
* **Three Distinct Battlegrounds:**
  * *Floating Sky-Islands Archipelago* (connected by jump pads)
  * *Erangel / Verdansk Valley*
  * *Desert Canyon Caldera*
* **6-State Tactical AI & Difficulty Scaling:** Bots patrol, flank, take cover behind buildings, deploy defensive walls under fire, and scale across **Easy**, **Medium**, and **Hard** difficulties.
* **7-Weapon Arsenal & Vehicles:** M4A1 Tactical AR (2x Holo), MP5-SD SMG, HDR .50 Cal Sniper (4x Scope), Desert Eagle .50, Combat Karambit, M67 Frag Grenades, and Tactical Warhead Launcher—plus pilotable **Juggernaut Exo-Suits**, **LTV Humvees**, and **A-10 Warthog Jets**.
* **Grid-Snapped Building & Full 3D AABB Physics:** Construct walls, ramps, and overhead roofs on a 45° tactical grid with solid 6-face collision detection.
* **Zero-Asset Procedural Engine:** All PBR terrain/concrete/camo textures, sky shaders, object-pooled tracers/particles, and synthesized gunshots/explosions are generated at runtime in a single HTML file (`127 KB`).

---

## Controls

| Key / Input | Action |
| :--- | :--- |
| **`W` `A` `S` `D`** | Move / Swim |
| **`Mouse` + `Click`** | Aim (Pointer Lock) / Fire Weapon |
| **`Right-Click`** | Aim Down Sights (ADS / Sniper Scope) |
| **`Space`** | Jump / Deploy Glider (Mid-Air) / Swim Up |
| **`Shift`** | Sprint / Freefall Nose-Dive |
| **`C`** | Tactical Slide / Dive Underwater |
| **`J`** | Jetpack Thrusters |
| **`Q` / `X` / `V`** | Build Wall / Ramp / Floor or Roof (10 Mats) |
| **`H`** | Insert Armor Plate (+50 Shield) |
| **`E`** | Loot Crate / Enter or Exit Vehicle |
| **`G`** | Drop Tactical Warhead (While Piloting Jet) |
| **`1` – `7`** | Switch Weapons |
| **`R`** | Reload |

---

## Game Modes

* **45-Player Solos BR** — Every operator for themselves.
* **22 vs 23 Squad Plunder** — Large-scale team warfare with allied squad markers.
* **Snipers Only** — Long-range HDR .50 Cal elimination match.
* **Knives & Melee Only** — High-speed close-quarters Karambit combat.
* **Bombs & Nukes Only** — Explosive ordnance chaos.
* **Pistols Only** — Heavy sidearm precision duels.

---

## Local Development

No build tools, bundlers, or `npm install` steps are required:

```bash
git clone [https://github.com/notimedude/skyfall.git](https://github.com/notimedude/skyfall.git)
cd skyfall
# Open index.html directly in Chrome, Edge, Brave, or Firefox
