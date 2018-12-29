# Parts

A convenient feature of urho-osp is that part data is stored in [glTF files](https://www.khronos.org/gltf/). The files have the extension sturdy.gltf. Parts can be created, edited, and viewed without the use of specialized software. For example, the .sturdy.gltf parts in `bin/OSPData/Default/Parts/*` can be dragged into online glTF viewers [like this](https://gltf-viewer.donmccurdy.com/). The "extras" categories of the glTF nodes are used for OSP specific data.

Warning: the GLTFFile implementation in this repository is not entirely complete

## Structure

The official glTF exported for Blender was used to create the parts.
https://github.com/KhronosGroup/glTF-Blender-Exporter

![Fan Part in Blender](https://cdn.discordapp.com/attachments/325425261069860875/517464048376348676/unknown.png)  ![Fan in game](https://cdn.discordapp.com/attachments/325425261069860875/517465651519160372/unknown.png)

The glTF scenes and nodes are used to define parts. In Blender, the example fan looks like this:

![Fan structure](https://cdn.discordapp.com/attachments/325425261069860875/517512915138379796/unknown.png)

### part_rootName

Anything prefixed "part_" in the root of the first glTF scene will be interpreted as a part. It is the center of mass, and it's position in the scene does not matter. There can also be multiple parts in a single file, make sure to arrange them nicely so they can be viewed. They have the following properties in the "extras" category:

| Property name | DataType | Example                         |
|---------------|----------|---------------------------------|
| ~~category~~ remove      | String   | boosters                        |
| ~~cost~~ remove         | Number   | 90000000                        |
| country       | String   | United States                   |
| description   | String   | Elon's RP-1 powered Linear Beef |
| manufacturer  | String   | SpaceX                          |
| massdry       | Number   | 22200                           |
| name          | String   | Falcon 9 Block 4                |

In Blender, it looks something like this:

![](https://cdn.discordapp.com/attachments/325425261069860875/517464558802042880/unknown.png)

This root part should not have a mesh.

### col_colliderName

Anything prefixed with "col_" becomes a collider. They have the following extras:

| Property name | DataType        | Values                          |
|---------------|-----------------|---------------------------------|
| shape         | String: Shape   | cylinder, cube, sphere          |

Any children colliders have will be ignored/deleted, as they are converted into Urho3D CollisionShape components.

### attach_attachmentName (not implemented)

conducts, dockingRules, method, strength, type, there's a pin somewhere on the discord on this.

### Machines

Machines add functionality to parts, such as resource containers and propulsion systems. (equivalent to PartModule in KSP) The GLTF exporter for Blender might need some contributing to allow exporting arrays and objects in custom properties. Currently, only MachineRocket exists, accessible only through code. It throttles with pressing F and G, and can mysteriously induce torque with WASD.

Separate page to machines go here

### Exporting from Blender

* Triangulate to properly export tangents
* Tick Export Extras

## How Parts are loaded

In main.cpp, parts are queued to load when the loading screen is displayed. Every "Parts" directory in all of the subdirectories of `bin/OSPData` are recursively searched for sturdy.gltf files. A custom Urho3D resource is used: `Urho3D::GLTFFile`

Loaded GLTFFiles are interpreted in `SystemOsp::register_parts`. An instance of the part is created, and is stored in the SystemOSP hidden scene. This part is known as the "prototype." When using the part in-game, this instance is cloned into the active scene.

JS-like comments are allowed, but may break compatibility with other programs.

# Entities

Entities are nodes that exist in the OSP large universe, differentiated by having a component known as `OSP::Entity`. They contain data on orbits, and can be loaded and unloaded when entering the range of an ActiveArea. Player-built vehicles, projectiles, asteroids, and living beings, are considered entities.

## Spacecraft

Player-built spacecraft is the primary method to explore the OSP universe. They consist of parts combined into as little rigid bodies as possible (only 1 if there's no moving parts). The parts are not arranged in any hierarchy; there is no root part. The xyz origin of the craft should be the center of mass when empty of resources.

## Constructing spacecraft

Parts are connected together through "Attachments:" nodes parented to a part to indicate that another part can be attached there. Rules for different kinds of attachments are defined in configuration files.

| Property name | DataType | Values                                        |
|---------------|----------|-----------------------------------------------|
| attachment    | String   | generic, or defined rules in some config files   |

Rules determine what other attachments this attachment is compatible with, what resources this attachment conducts (including crew), and a few properties unique to its coupling method (read further).

Attachments can be used both in the editor and in-game; for example: generic bolt-together attachments can stack fuel tanks in the editor, and docking port attachments can combine crafts together in game.

OSP has "coupling methods," which defines the shape of the attachment. 3 Ideas exist so far:
 * Point - Typical way to stick two things together
 * Line - A long bar where other parts can be attached along its length. Also imagine hooking a rope to one of these during EVA.
 * Collider - Structural connection when this collider is in contact with another part's collider. The attachment property goes into the collider itself. This usually means the node is both a collider and an attachment at the same time.
