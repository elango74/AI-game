# SkyStrike — 3D Fighter Jet Game (Three.js)

**Play Live (Desktop & Mobile):** https://elango74.github.io/AI-game/

A single-file Three.js fighter jet game built step by step with procedural PBR visuals, post-processing effects, realistic flight physics, weapons, radar, and fly-through obstacles.

## Features
- **Step 1 — Detailed PBR Jet & Lighting:** Procedural twin-tail fighter jet (`MeshStandardMaterial` / `MeshPhysicalMaterial`), generated PMREM environment map, directional sun shadows, ACES Filmic tone mapping.
- **Step 2 — Ridged Multifractal Terrain:** Endless pooled LOD chunk terrain with analytical normals, vertex-colored grass/rock/snow slopes, and distance fog.
- **Step 3 — Procedural Foliage:** Instanced pines, broadleaf trees, cypresses, and bushes placed deterministically by height, slope, and clustering noise.
- **Step 4 — Particle Simulation:** Fixed-size GPU particle pools for boost exhaust, bullet smoke trails, explosions, sparks, and terrain/water impact debris.
- **Step 5 — Procedural City:** 7×7 block city with roads, window/roughness textures, penthouses, spires, and spatial AABB collision checks.
- **Step 6 — Screen-Space Reflections (SSR):** Optimized `0.35×` SSR pass for water and building glass with environment-map fallback.
- **Step 7 — Ocean Wave Spectrum:** Multi-directional Gerstner waves with shoreline flattening, depth coloring, and animated foam.
- **Step 8 — Ray-Marched Vapor:** Half-resolution depth-aware transonic vapor cone and wingtip vortex trails.
- **Step 9 — Volumetric Clouds:** Precomputed `64³` seamless 3D noise cumulus layer with sun lighting, bilateral depth-aware upscaling, and Low/High quality modes.
- **Step 10 — God Rays:** Quarter-resolution screen-space light shafts occluded by terrain, buildings, clouds, and the jet.
- **Step 11 — Anamorphic Lens:** Quarter-resolution HDR bright-pass streaks, flare ghosts, and mild bloom with per-effect intensity sliders.
- **Enemy Radar:** Lower-left heading-up circular radar with orange/red dots, altitude chevrons, attacking-behind warning banner, and Web Audio mute toggle.
- **Fly-Through Obstacles:** Twin-tower sky-bridge city gates, valley stone arches, rock pillar pairs, and floating golden lake rings (`+250` score + ammo refill).
- **Realistic / Arcade Flight Modes:** Momentum, banked turns, gravity energy exchange, throttle, stall warning, G-force, dynamic follow camera, shake, boost FOV, and procedural Web Audio soundscape.
- **5 Camera Views (`P`):** Chase, Far Chase, Cockpit (with instruments), Nose Cam, and Cinematic.
- **4 Weapons & Flares:** Machine Gun (`1`, overheat), Homing Missiles (`2`, lock-on), Rockets (`3`, ×3 burst + splash), Pulse Laser (`4`, energy bar), and Flares (`F`, decoy enemy missiles).

## Controls
| Key | Action |
| --- | --- |
| `W` / `S` or `↑` / `↓` | Pitch |
| `A` / `D` or `←` / `→` | Bank / Turn |
| `Shift` | Boost / Afterburner |
| `C` / `Ctrl` | Brake / Lower Throttle |
| `Space` / Click | Fire Selected Weapon |
| `1–4` / `Q` | Select / Cycle Weapons |
| `F` | Deploy Flares |
| `P` | Cycle Camera Views |
| `R` | Restart (after Game Over) |

### Mobile / Touch Controls
Automatically enabled on phones and tablets (portrait & landscape):
- **Left Virtual Joystick:** Drag to roll/turn and pitch smoothly (multi-touch supported).
- **Right Action Pad:** Hold `FIRE`, `BOOST`, or `BRK` (brake); tap `FLR` (flares), `WPN` (cycle weapon), or `CAM` (cycle camera view).
- **FX Button (top-right):** Opens/closes the collapsible graphics, flight mode, camera, and volume drawer.

## Play Locally
Serve the folder with any static HTTP server and open `index.html` in a modern WebGL2 browser:
```bash
python -m http.server 8080
```
