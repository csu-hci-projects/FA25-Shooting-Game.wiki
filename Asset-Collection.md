# Unity asset tool box

---

## Player, Camera & Core

- **Starter Assets – First Person Character Controller**  
  _Drop-in movement + Input System; great baseline for FPS._  
  **Where to get:** Unity Asset Store (search **“Starter Assets – First Person Character Controller”**).  
  **Pipelines:** Built-in / URP / HDRP

- **Cinemachine**  
  _Smart cameras; easy scoped zoom, sway, and camera shake._  
  **Where to get:** Unity Package Manager or Asset Store (search **“Cinemachine”**).  
  **Pipelines:** Built-in / URP / HDRP

---

## Weapons & Props (models)

- **Low/Modern Weapons (Free packs)**  
  _Use for enemy loadouts or alternate player weapons._  
  **Where to get:** Unity Asset Store (search **“Free rifle,” “Free sniper,” “Low Poly Guns,”** etc.).  
  **Tip:** Use a separate scope overlay (UI) with Cinemachine FOV zoom for best results.

---

## VFX (muzzles, impacts, blood)

- **Sprite/Flipbook Muzzle Flashes (Free)**  
  _Cheap and effective for long-lens shots._  
  **Where to get:** Unity Asset Store (search **“muzzle flash free”**).

- **Blood/Impact Decals (Free)**  
  _Screen or world decals for hit feedback._  
  **Where to get:** Unity Asset Store (search **“blood decals free”**, **“bullet hole decals”**).

- **Decal Projector (URP/HDRP built-in)**  
  _Project bullet holes/impact marks without spawning meshes._  
  **Docs:** URP/HDRP Decal Projector (search in Unity docs).

---

## Sky & Lighting

- **AllSky Free – 10 Skyboxes**  
  _Quick HDR skybox cubemaps for outdoor ranges._  
  **Where to get:** Unity Asset Store (search **“AllSky Free 10 Skybox”**).

- **Poly Haven HDRIs (CC0)**  
  _Huge library of HDRI lighting environments._  
  **Link:** https://polyhaven.com/hdris

---

## Terrain & Nature (long-range sightlines)

- **Terrain Tools Sample Asset Pack**  
  _Terrain layers, stamps, example content._  
  **Where to get:** Unity Asset Store (search **“Terrain Tools Sample Asset Pack”**).

- **Nature Starter Kit 2**  
  _Trees, grass, rocks for outdoor maps._  
  **Where to get:** Unity Asset Store (search **“Nature Starter Kit 2”**).

- **Yughues Free Rock Materials**  
  _PBR rock textures for cliffs and cover._  
  **Where to get:** Unity Asset Store (search **“Yughues Free Rock Materials”**).

---

## UI (reticles, scope overlays, HUD icons)

- **Crosshair/Reticle Packs (Free)**  
  _Scope overlay frames, crosshairs, dot sights._  
  **Where to get:** Unity Asset Store (search **“crosshair pack free”**).

- **Kenney UI & Icons (CC0)**  
  _Clean icons for ammo, weapons, gear, settings._  
  **Link:** https://kenney.nl/assets

---

## Audio (footsteps, UI, shots/foley)

- **Kenney Sound Packs (CC0)**  
  _UI clicks, pickups, impacts, ambience, more._  
  **Link:** https://kenney.nl/assets

- **Free Footstep SFX**  
  _Concrete/dirt/grass/wood steps for stealth reads._  
  **Where to get:** Unity Asset Store (search **“footstep free”**).

---

## Animation

- **Mixamo (Free)**  
  _Auto-rig + download rifle aim/reload/walk/run idles (FBX for Unity)._  
  **Link:** https://www.mixamo.com/

---

## AI & Navigation

- **A* Pathfinding Project (Free)**  
  _Robust nav for patrols/guards, grid or navmesh graphs._  
  **Link:** https://arongranberg.com/astar

- **Unity NavMesh Components (Official, Free)**  
  _Extras for baking/streaming/linking NavMeshes._  
  **Link:** https://github.com/Unity-Technologies/NavMeshComponents

---

## Post-Processing (sell the scope feel)

- **Post-processing (Built-in: PPv2; URP/HDRP: integrated)**  
  _Vignette, grain, chromatic aberration, and DOF to make scopes look tight._  
  **Where to get:**  
  - Built-in: search **“Post-processing v2 GitHub”**  
  - URP/HDRP: via Volume components (built-in)

---

## Scope Effects (how-to resources)

- **Three common approaches**  
  1) **FOV zoom** with Cinemachine + UI overlay  
  2) **Render Texture** with a secondary zoom camera in the scope mesh  
  3) **Shader Graph** zoom/distortion for stylized scopes  
  _Search on YouTube/Docs: “Unity sniper scope FOV vs render texture vs shader graph”._

---

## Quick Setup Order

1. **Starter Assets – First Person** → basic movement + Input System.  
2. **Cinemachine** → add a virtual camera for scope zoom and subtle sway.  
3. **UI Scope Overlay** → crosshair/scope frame in Screen Space – Overlay.  
4. **Post-processing** → vignette + slight DOF when scoped.  
5. **Decals/VFX** → bullet holes (Decal Projector) + muzzle flash sprites.  
6. **Terrain & Sky** → Nature Starter Kit 2 + AllSky/Poly Haven HDRI.  
7. **AI** → A* or NavMesh Components for patrol routes.  
8. **Audio** → footsteps + weapon/UI SFX from Kenney.

---

## Notes

- Prefer **Decal Projector** for impacts in URP/HDRP—cleaner and cheaper than spawning meshes.  
- Keep scoped FOV changes snappy but not instant (ease in/out 0.05–0.15s).  
- For long-range maps, use **fog** and **occlusion culling** to keep performance stable.  
- Always check each asset’s license before shipping (Unity EULA or CC0 are usually fine).

---
