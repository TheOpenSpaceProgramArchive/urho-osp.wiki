This is a guide on how to create parts for a severely incomplete game. Although there might be some tips, this is not a modelling tutorial.

### You will require:

 * A working urho-osp build
 * Blender 2.8

In case Blender 2.8 is not usable, use the glTF exporter:
https://github.com/KhronosGroup/glTF-Blender-Exporter

## Modelling

The only modelling guidelines for now, is to use metallic-roughness PBR materials, and try to keep the triangle count low.

This model was slightly inspired by the XLR-11. It is made of multiple objects, and will feature multiple engine plumes to demonstrate flexibility.

![unable to load image?](https://cdn.discordapp.com/attachments/325425508483465216/529549585778081792/unknown.png)

## Make it recognisable by OSP

Create an empty; prefer using a cone shape as it points forward. Move the empty to the apparent center of mass of the model, align the two, then set the empty as the parent of all the objects in the model. Give the empty a technical name, prefixed `part_`. This is the name it will be referred to in code.

![unable to load image?](https://cdn.discordapp.com/attachments/325425508483465216/529637561610665986/Screenshot_2019-01-01_04-23-22.png)

Add the following custom properties to the root empty. They should be self-explanatory:

| Property name | DataType    | Example                         |
|---------------|-------------|---------------------------------|
| country       | String      | United States                   |
| description   | String      | Elon's RP-1 powered Linear Beef |
| manufacturer  | String      | SpaceX                          |
| massdry       | Number (kg) | 22200                           |
| name          | String      | Falcon 9 Block 4                |

As simple as that, this can now exported into OSP without causing problems. It just doesn't do anything useful but increase mass. Also, it falls though everything as it has no colliders.

### Colliders

TODO

### Adding functionality

TODO

### Exporting

 * Triangulate all meshes to properly export tangents, if you want normal maps
 * Tick Export Extras
 * File extension must be .sturdy.gltf to be considered
 * Must be in a `bin/OSPData/*/Parts` folder to be considered
