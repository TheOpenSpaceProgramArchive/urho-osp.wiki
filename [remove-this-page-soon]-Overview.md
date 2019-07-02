this page is a text wall with no clear direction

# Parts

A convenient feature of urho-osp is that part data is stored in [glTF files](https://www.khronos.org/gltf/). The files have the extension sturdy.gltf. Parts can be created, edited, and viewed without the use of specialized software. For example, the .sturdy.gltf parts in `bin/OSPData/Default/Parts/*` can be dragged into online glTF viewers [like this](https://gltf-viewer.donmccurdy.com/). The "extras" categories of the glTF nodes are used for OSP specific data.
Warning: the GLTFFile implementation in this repository is not entirely complete

Refer to the [Creating Parts](https://github.com/TheOpenSpaceProgram/urho-osp/wiki/Creating-Parts) page for creating parts in Blender.

## How Parts are loaded

In main.cpp, parts are queued to load when the loading screen is displayed. Every "Parts" directory in all of the subdirectories of `bin/OSPData` are recursively searched for sturdy.gltf files. They are stored as a custom Urho3D resource: `Urho3D::GLTFFile`

Loaded GLTFFiles are interpreted in `OspUniverse::register_parts`. An instance of the part is created, and is stored in the SystemOSP hidden scene. This part is known as the "prototype." When using the part in-game, this instance is cloned into the active scene.

# Entities

Entities are nodes that exist in the OSP large universe, differentiated by having a component known as `OSP::Entity`. They contain data on orbits, and can be loaded and unloaded when entering the range of an ActiveArea. Player-built vehicles, projectiles, asteroids, and living beings, are considered entities.

## Spacecraft

Player-built spacecraft is the primary method to explore the OSP universe. They consist of parts combined into as little rigid bodies as possible (only 1 if there's no moving parts). The parts are not arranged in any hierarchy; there is no root part. The xyz origin of the craft should be the center of mass when empty of resources.
