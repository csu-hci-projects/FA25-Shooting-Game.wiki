# Unity Assets 

---

## Player, Camera & Core

- **Starter Assets – First Person Character Controller**  
  Drop-in movement + Input System; great FPS baseline.  
  https://assetstore.unity.com/packages/essentials/starter-assets-firstperson-updates-in-new-charactercontroller-pa-196525

- **(Optional) Starter Assets: Character Controllers – URP**  
  Updated character controllers tailored for URP projects.  
  https://assetstore.unity.com/packages/essentials/starter-assets-character-controllers-urp-267961

- **Cinemachine (free)**  
  Smart cameras; easy scoped FOV zoom, sway, and blends.  
  https://docs.unity3d.com/Packages/com.unity.cinemachine@latest/

---

## Weapons & Props (models)

- **SVD Sniper Rifle (FREE)**  
  Simple, game-ready SVD for prototyping.  
  https://assetstore.unity.com/packages/3d/props/guns/sniper-rifle-svd-6980

- **Low Poly Weapons Vol. 1 (FREE pack)**  
  Variety of low-poly guns for enemies/alt weapons.  
  https://assetstore.unity.com/packages/3d/props/guns/low-poly-weapons-vol-1-151980

- **Kenney – Blaster Kit (CC0)**  
  Stylized/placeholder weapons; CC0 license.  
  https://kenney.nl/assets/blaster-kit

---

## VFX (muzzles, impacts, blood)

- **Sprite Muzzle Flashes (FREE)**  
  Flipbook muzzle flashes that work with any pipeline.  
  https://assetstore.unity.com/packages/2d/textures-materials/sprite-muzzle-flashes-83068

- **Blood Splatter Decal Package (FREE)**  
  World/screen blood decals for hit feedback.  
  https://assetstore.unity.com/packages/2d/textures-materials/blood-splatter-decal-package-7518

- **Decal Projector (built in: URP/HDRP)**  
  Use decals for bullet holes/impacts instead of spawning meshes.  
  URP: https://docs.unity3d.com/Packages/com.unity.render-pipelines.universal@12.0/manual/renderer-feature-decal.html  
  HDRP: https://docs.unity3d.com/Packages/com.unity.render-pipelines.high-definition@10.2/manual/Decal-Projector.html

---

## Sky & Lighting

- **AllSky Free – 10 Skyboxes**  
  Quick HDR skybox cubemaps for outdoor ranges.  
  https://assetstore.unity.com/packages/2d/textures-materials/sky/allsky-free-10-sky-skybox-set-146014

- **Poly Haven HDRIs (CC0)**  
  Massive library of unclipped HDRIs.  
  https://polyhaven.com/hdris

---

## Terrain & Nature (long-range sightlines)

- **Terrain Sample Asset Pack (FREE)**  
  Terrain layers, sample assets, and materials.  
  https://assetstore.unity.com/packages/3d/environments/landscapes/terrain-sample-asset-pack-145808

- **Nature Starter Kit 2 (FREE)**  
  Trees, grass, rocks for outdoor maps.  
  https://assetstore.unity.com/packages/3d/environments/nature-starter-kit-2-52977

- **Yughues Free Rock Materials (FREE)**  
  PBR rock textures for cliffs/cover.  
  https://assetstore.unity.com/packages/2d/textures-materials/stone/yughues-free-rock-materials-12962

---

## UI (reticles, scope overlays, HUD icons)

- **Simple Modern Crosshairs: Pack 1 (FREE)**  
  Clean crosshairs you can adapt into scope overlays.  
  https://assetstore.unity.com/packages/2d/gui/icons/simple-modern-crosshairs-pack-1-79034

- **FPS Icons Pack (FREE)**  
  Ammo/weapon/gear icons for HUD.  
  https://assetstore.unity.com/packages/2d/gui/icons/fps-icons-pack-45240

---

## Audio (footsteps, UI, foley)

- **Footsteps – Essentials (FREE)**  
  Solid, clean footstep set.  
  https://assetstore.unity.com/packages/audio/sound-fx/foley/footsteps-essentials-189879

- **Kenney Sound Packs (CC0)**  
  Tons of UI/foley sounds, public-domain.  
  https://kenney.nl/assets

---

## Animation

- **Mixamo (FREE)**  
  Auto-rig + rifle aim/reload/walk animations (FBX for Unity).  
  https://www.mixamo.com/

---

## AI & Navigation

- **A* Pathfinding Project (FREE)**  
  Robust pathfinding for patrols/guards.  
  https://arongranberg.com/astar/download

- **Unity NavMesh Components (Official, free)**  
  Add-ons for baking/streaming/linking NavMeshes.  
  https://github.com/Unity-Technologies/NavMeshComponents

---

## Post-processing (sell the scope feel)

- **Built-in RP: Post-processing Stack v2**  
  Vignette/DOF/grain, etc. (for Built-in pipeline).  
  https://github.com/Unity-Technologies/PostProcessing

- **URP/HDRP**  
  Post-processing is integrated via **Volumes**.  
  URP overview: https://docs.unity3d.com/Packages/com.unity.render-pipelines.universal@7.1/manual/integration-with-post-processing.html

---

## Scope Effects (how-to)

- **3 Ways to Make a Scope Zoom (FOV / Shader / RenderTexture)**  
  https://unitycodemonkey.com/video.php?v=9g2VqJvWnQI

- **Realistic Sniper Scope (Shader Graph, URP)**  
  https://www.youtube.com/watch?v=y7Yn0vhtPLQ

---

## Quick Setup Order

1. **Starter Assets – First Person** → movement + Input System.  
2. **Cinemachine** → scoped FOV zoom & subtle sway.  
3. **UI Scope Overlay** → use a crosshair/scope frame in Screen Space – Overlay.  
4. **Post-processing** → vignette + light DOF when scoped.  
5. **Decals/VFX** → bullet holes (Decal Projector) + muzzle flash sprites.  
6. **Terrain & Sky** → Nature Starter Kit 2 + AllSky/Poly Haven HDRI.  
7. **AI** → A* or NavMesh Components for patrol routes.  
8. **Audio** → footsteps + UI/foley (Kenney).

---

### Notes
- Prefer **Decal Projector** for bullet holes in URP/HDRP—cheaper and cleaner than mesh decals.  
- Keep scoped FOV changes snappy but not instant (ease 0.05–0.15s).  
- For long-range maps, use **fog** + **occlusion culling** to keep performance stable.  
- Always check each asset’s license before shipping (Unity EULA or CC0).
