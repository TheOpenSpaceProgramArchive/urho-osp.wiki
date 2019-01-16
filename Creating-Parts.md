This is a guide on how to create parts for a severely incomplete game. Although there might be some tips, this is not a modelling tutorial.

### You will require:

 * A working urho-osp build
 * Blender 2.8

In case Blender 2.8 is not usable, use the glTF exporter:
https://github.com/KhronosGroup/glTF-Blender-Exporter

## Modelling

The only modelling guidelines for now, is to use metallic-roughness PBR materials, and try to keep the triangle count low.

This model was slightly inspired by the XLR-11. It is made of multiple objects, and will feature multiple engine plumes to demonstrate flexibility.

[[images/blender0.png]]

## Make it recognisable by OSP

Create an empty; prefer using a cone shape as it points forward. Move the empty to the apparent center of mass of the model, align the two, then set the empty as the parent of all the objects in the model. Give the empty a technical name, prefixed `part_`. This is the name it will be referred to in code.

[[images/blender1.png]]

Add the following custom properties to the root empty. They should be self-explanatory:

| Property name | DataType    | Example                         |
|---------------|-------------|---------------------------------|
| country       | String      | United States                   |
| description   | String      | Elon's RP-1 powered Linear Beef |
| manufacturer  | String      | SpaceX                          |
| massdry       | Number (kg) | 22200                           |
| name          | String      | Falcon 9 Block 4                |

As simple as that, this can now exported into a .sturdy.gltf file.

[[images/screenshot1.png]]

### Colliders

When brought to life as an OSP::Entity, the object just falls through the ground.

Colliders are defined by any node named with a prefix `col_`. Their transform is used, and shape specified by the `shape` custom property.

Supported shapes:
 * cube
 * cylinder
 * TODO 

In Blender, create a cube empty and name it something that starts with "col_" (there's no cylinder empty unfortunately). Add the `shape` custom property if needed. The axis of a cylinder collider points up like Blender cylinders, so it may help to parent a default cylinder to the empty just to help visualise. Rotate, translate, and scale the cube empty into place, and make sure it's parented to the root empty.

[[images/blender5.png]]

Using 4 identical cylinders, and 1 large cylinder.

[[images/screenshot2.png]]

In-game with CollisionShapes drawn

### Adding functionality

TODO

### Exporting

 * Triangulate all meshes to properly export tangents, if you want normal maps
 * Tick Export Extras
 * File extension must be .sturdy.gltf to be considered
 * Use separate files
 * Must be in a `bin/OSPData/*/Parts` folder to be considered
