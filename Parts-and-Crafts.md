A cool feature of urho-osp is that part data is stored in [glTF files](https://www.khronos.org/gltf/). The files have the extension sturdy.gltf. Parts can be created, edited, and viewed without the use of specialized software. For example, the .sturdy.gltf parts in `bin/OSPData/Gotzietek/Parts/*` can be dragged into online glTF viewers [like this](https://gltf-viewer.donmccurdy.com/). The "extras" categories of the glTF nodes are used for OSP specific data.

Warning: the GLTFFile implementation in this repository is not entirely complete

## Part structure

The official glTF exported for Blender was used to create the parts.
https://github.com/KhronosGroup/glTF-Blender-Exporter

![Fan Part in Blender](https://cdn.discordapp.com/attachments/325425261069860875/517464048376348676/unknown.png)  ![Fan in game](https://cdn.discordapp.com/attachments/325425261069860875/517465651519160372/unknown.png)

The glTF scenes and nodes are used to define parts. In Blender, the example fan looks like this:

![Fan structure](https://cdn.discordapp.com/attachments/325425261069860875/517512915138379796/unknown.png)

### part_rootName

Anything prefixed "part_" in the root of the first glTF scene will be interpreted as a part. It is the center of mass, and it's position in the scene does not matter. There can also be multiple parts in a single file, make sure to arrange them nicely so they can be viewed. They have the following properties in the "extras" category:

| Property name | DataType | Example                         |
|---------------|----------|---------------------------------|
| category      | String   | boosters                        |
| cost          | Number   | 90000000                        |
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

| Property name | DataType        | Example                         |
|---------------|-----------------|---------------------------------|
| shape         | String: Shape   | cylinder, cube                  |

Any children colliders have will be ignored/deleted, as they are converted into Urho Collision Shapes.

### attach_attachmentName

TODO

conducts, dockingRules, method, strength, type, there's a pin somewhere on the discord on this.

### Machines

TODO

Machines add functionality to parts, such as resource tanks and computers. Equivalent to PartModules in KSP. GLTF exporter for Blender might need some contributing to allow exporting arrays and objects in custom properties. Currently only MachineRocket exists, accessible only through code. It throttles with pressing F and G, and can mysteriously induce torque with WASD.

Something like `"func_jetEngine" : "{"thrust":25535, "isp": 1012}"`

Separate page to machines go here

### Exporting from Blender

* Triangulate to properly export tangents
* Tick Export Extras

## How Parts are loaded

In main.cpp, parts are queued to load when the loading screen is displayed. Every "Parts" directory in all of the subdirectories of `bin/OSPData` are recursively searched for sturdy.gltf files. A custom Urho3D resource is used: `Urho3D::GLTFFile`

Loaded GLTFFiles are interpreted in `SystemOsp::register_parts`

JS-like comments are allowed, but may break compatibility with other programs.