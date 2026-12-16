# Terrain3D for the ground, Material Maker for the textures

> Owner, 2026-12-16: "We should use Material Maker for our textures and
> Terrain3D for our terrain." (After reviewing nine external repos; the
> other seven were already in Godot or did not fit. See the decision log.)

Status: **approved 2026-12-16, gentle hills.** Step 1 (the rename) is in PR `ground3d-rename`.

## What each one is

- **Terrain3D** (TokisanGames, MIT): a GDExtension. v1.1.0-stable
  (2026-10-30) supports Godot 4.5–4.8, so 4.7.2 is fine. It is a clipmap
  terrain: a height map, a control map that says which texture layer is on
  each ground vertex (up to 32 layers, blended), a colour map, LODs and
  foliage instancing, plus painting tools in the editor.
- **Material Maker** (RodZill4, MIT): a separate desktop app, built on
  Godot, for making tileable PBR materials from node graphs. It is a tool on
  the owner's machine, like Blender: it is **not** added to the game. What
  goes in the game is what it exports (albedo, normal, roughness, height
  PNGs). Latest: 1.8 (2026-10-25).

They fit together: Terrain3D's texture layers want exactly the tileable
albedo + normal + height sets Material Maker exports.

## What it changes in the game

Today the 3D ground (`src/stage/terrain_3d.gd`) is one flat quad whose
shader (`shaders/ground.gdshader`) looks every tile up in the same atlas
the 2D stage draws, so both stages look the same. Under this plan:

- **3D only.** The 2D stage keeps the atlas. The two stages will stop
  matching on the ground; that is accepted by choosing this.
- **The sim does not change.** Collision stays one tile bitmap
  (invariant 2), pathing stays on tiles, shots stay flat. Terrain3D is a
  view. Its control map is **written from the sim's tiles at boot**
  (grass → layer 0, road → layer 1, …), exactly as the cell texture is
  today, so a generated town paints itself and the tiles stay the truth.
- **Repaint still works.** A tile that changes (a wall broken open, dug
  ground) rewrites its control-map pixels, as `repaint` does now.
- **Roof blocks and fences** stay the `blocks` MultiMesh (atlas-topped
  boxes); buildings stay `Buildings3D`. Only the ground changes.

## Steps

1. **Rename our `Terrain3D` class.** The addon's main class is also called
   `Terrain3D`; ours must move first or the project will not load. Rename
   to `Ground3D` (`src/stage/ground_3d.gd`), update `stage_3d.gd`,
   `buildings_3d.gd`'s comment, `tests/building_kit_test.gd`, and the docs.
   Its own PR, no behaviour change, tests green.
2. **Vendor the addon.** `addons/terrain_3d/` from the v1.1.0-stable zip,
   Windows and Linux binaries only (the smoke runs on Linux too). Enable the
   plugin in `project.godot`. Check: editor opens, `tools/test.cmd` passes
   headless, the 3D smoke boots on `opengl3` (Terrain3D documents the
   Compatibility renderer; confirm it on our build).
3. **A first texture set.** Owner makes 4–6 tileable materials in Material
   Maker (grass, dirt, asphalt, concrete/sidewalk, sand, water bed).
   Export convention: `assets/textures/terrain/<name>_albedo.png`,
   `_normal.png`, `_rough.png`, `_height.png`, 1024², seamless. Keep the
   `.ptex` source graphs beside them in `assets/textures/terrain/src/` so a
   texture can be changed and re-exported. Until those exist, the atlas
   colours stand in as flat layers so step 4 is not blocked.
4. **Ground3D on Terrain3D.** Build a `Terrain3DData` region covering the
   320 m world at 1 m vertex spacing; write height 0 (see the open question)
   and the control map from the tiles; register the texture layers in a
   `Terrain3DAssets`; map tile kind → layer in a view-side table (like
   `models.gd`, never content). `repaint(tx, ty)` updates that pixel.
   Cursor: still ray ∩ y=0 while the ground is flat.
5. **Tests and proof.** Unit test: tile kind → layer mapping covers every
   ground tile; repaint changes exactly one control pixel. Smoke 3D leg
   screenshots before/after. Bar stays: terrain under 500 ms at boot,
   60 fps on the 4080.
6. **Docs.** PROJECT.md §5 (architecture) and §6 (decision log), this file's
   review section, `tasks/3d-conversion.md` Phase 2 note, `tasks/tools.md`
   for Material Maker.

## Hills: gentle, outside the town (owner, 2026-12-16)

The sim is 2D, so height is for looks only: shots and feet ignore it.
That is why the hills are **gentle** (a slope a zombie visibly walks up,
never a cliff it walks through) and **kept out of the town**.

7. **Gentle hills.** Its own PR, after step 4.
   - Height comes from Godot's built-in `FastNoiseLite`, seeded from the
     world seed, so host and guest see the same hills with nothing sent.
     A view-side `GroundHeight` (RefCounted, no nodes) owns the function
     `h(tx, ty)`; the tunables (amplitude, scale, fade distance, max slope)
     go in `Config.STAGE3D`.
   - Flat (h = 0) inside the town rectangle and on every tile that is not
     open ground (road, building, water, fence, structure); the height
     fades in over a few tiles away from them, so roads and houses never
     sit on a slope.
   - Every 3D view stands things on the ground: `Units.to3` takes the
     height from `GroundHeight`, so actors, props, pickups, vehicles,
     structures, Fx and lights all follow it in one place.
   - The cursor ray hits the terrain (march the ray against `h`), not y=0.
   - Tests: `h` is 0 on every town and non-ground tile; the slope never
     passes the cap; same seed, same hills.

## Review

_(after the work)_
