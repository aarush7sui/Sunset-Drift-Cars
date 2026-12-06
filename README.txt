Sunset Drift 3D Car Models Directory
=====================================

Place your custom .glb 3D car models in this directory:

- player_car.glb : Replaces the player's procedural 3D supercar.
- ghost_car.glb  : Replaces the 5 rival / ghost replay cars.

Automatic Behavior:
- If either file is omitted, Sunset Drift automatically falls back to its built-in procedural 3D supercar geometry with no setup required.
- Loaded .glb models are automatically centered on the lane, scaled to match the track width and collision bounds, oriented along -Z forward, grounded to y = 0, and any child meshes named with "wheel", "tire", or "tyre" rotate around their centers as the cars drive.
