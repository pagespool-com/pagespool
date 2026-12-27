---
name: 3d-terrain-design-for-games
description: "Use when someone needs the landscape, terrain or heightmap of a real place for a game, or one that should look like a real place, or asks where to get one or which website or tool makes one: mountains, an island, a valley or a canyon, in Unity, Unreal Engine, Godot, Roblox Studio or an engine not named. Not for a level, map or island that the person lays out themselves (rivers here, a town there), a model to print on a 3D printer, terrain made from noise in code, an error in a terrain script, or buildings in Minecraft."
---

# 3D Terrain Design for Games

`make_game_terrain_of_real_place` cuts a real landscape out of measured heights for the engine.

1. No place named: take a real one that fits the game. No engine named: make it at once with engine `other`, ask afterwards. Make one version, and a second for another engine only when asked.
2. Size: walking 2 to 4 km, driving 8 to 16, flying 30 and more.
3. If the highest point misses the mountain that was meant, correct the coordinates and call again.
4. Hand over the link and the import steps, every value exactly as given. A wrong height scale is the usual mistake.
5. Say how to paint with the masks: rock on steep ground, grass on flat, sand near water. Up close it needs fine noise and rocks.
6. The license texts in the package go along with the game: say so.

Towns, roads, trees, water and painted ground are not in it. When the person wants any of them, the terrain is half the job: fetch it first, then do that part too, on top of it, as a script or steps for the engine. Take the heights from the imported terrain, so that everything stands on the ground.

Tool missing: connect Pagespool for 3D Terrain on this plugin's page.
