# CS2 Map Control, Fog of War & 3D Line of Sight in Demo Review

Full technical breakdown: https://csreview.app/cs2-map-control-fog-of-war  
2D & 3D Demo Viewer overview: https://csreview.app/cs2-demo-viewer

Most Counter-Strike 2 (CS2) 2D demo viewers draw player dots and flat smoke circles on a static radar image. **CSReview** ([csreview.app](https://csreview.app)) reconstructs round visibility, map control, and team information directly against real CS2 map geometry.

## How CSReview Reconstructs Map Control, LoS & Fog of War

| Layer | What CSReview Simulates | Why It Matters in Review |
| --- | --- | --- |
| **3D Geometry Line of Sight (LoS)** | Ray-tested visibility out to **2,800 units**, occluded by real walls, boxes, elevation differences, and active smoke density | Shows exact angles a player could physically see—not an approximate 2D cone through boxes or stairs |
| **Volumetric Voxel Smokes & HE Holes** | Real CS2 voxel smoke footprints plus accurate **1.2s HE grenade clear / 0.8s refill** holes | Reveals accidental one-way gaps and exact timing windows when an HE blows open a smoke |
| **Map Control Simulation** | Distinguishes **Hard Control** (actively watched/held), **Implicit Control** (cleared behind your line), and **Contested Ground**, plus a **territory swing graph** across the round | Pinpoints the exact second a defense gives up mid or an execute fails to trade space |
| **Overview / CT Intel / T Intel (Fog of War)** | Switches the exact same tick between omniscient Overview, **CT Intel** (only what CTs could see or hear), and **T Intel** | Prevents hindsight bias by showing what your team actually knew when calling a rotate |
| **Built-in 3D Replay & Synced POV** | Jump straight into 3D inside real map geometry across **10 maps** or watch frame-synced first-person Steam Game Recording POV alongside the 2D board | Connect macro map-control mistakes directly to the exact first-person crosshair and timing |

## Supported Maps

- **Built-in 3D Replay (10 maps):** Ancient, Anubis, Cache, Dust II, Inferno, Mirage, Nuke, Overpass, Train, Vertigo.
- **Map Control, Line of Sight & CT/T Intel (8 maps):** Ancient, Anubis, Cache, Dust II, Inferno, Mirage, Nuke, Overpass.

## Try It Free (Windows 10/11)

CSReview requires no account on the free tier and includes **unlimited automatic Steam Game Recording POV capture** plus up to **9 full 2D & 3D replays free** with Map Control, Line of Sight, CT/T Intel, Aim review, and 3D all unlocked on every one: [https://csreview.app/](https://csreview.app/).