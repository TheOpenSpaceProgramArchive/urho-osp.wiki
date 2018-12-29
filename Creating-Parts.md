This is a guide on how to create parts for a severely incomplete game. Although there might be some tips, this is not a modelling tutorial.

**warning: incomplete and untested for newest blender, which has glTF exporter built-in**

### You will require:

 * A working urho-osp build
 * Blender
 * Blender official glTF exporter: https://github.com/KhronosGroup/glTF-Blender-Exporter
 * Some Knowledge on Blender, PBR, and glTF

## Modelling

Make something that looks decent. Feel free to use other tools.

Use the cycles PBR nodes from by the glTF exporter, so textures are properly listed when exported.

## Make it into an part recognised by OSP

TODO

Create an empty, and name it something that starts with "part_"

Move this empty to where you want the center of mass to be

Parent the entire model into this empty.

Add custom properties to this empty:

| Property name | DataType | Example                         |
|---------------|----------|---------------------------------|
| country       | String   | United States                   |
| description   | String   | Elon's RP-1 powered Linear Beef |
| manufacturer  | String   | SpaceX                          |
| massdry       | Number   | 22200                           |
| name          | String   | Falcon 9 Block 4                |

### Exporting

 * Triangulate all meshes to properly export tangents, if you want normal maps
 * Tick Export Extras
 * File extension must be .sturdy.gltf to be considered
 * Must be in a `bin/OSPData/*/Parts` folder to be considered
